# `aoe.ply` – AI playbook (Age of Empires / The Rise of Rome)

`aoe.ply` is a plain-text **playbook** of attack manoeuvres ("plays") for the computer players. A
play splits the attacking army into up to five groups and moves them through up to ten phases: for
example, stage beside the target, attack, and retreat once half of the group is dead. One playbook
serves every computer player in every game, and the AI only uses it when strategic number 162
(`SNUsePlayAttacking`) is set.

> **Source:** derived from the decompilation of the Rise of Rome beta (17 July 1998),
> [dcostap/aoe1-decomp](https://github.com/dcostap/aoe1-decomp): the parser
> `AIPlayBook::loadPlays` and the records in `aipbook.cpp`, the unit types in `taipbook.cpp`, play
> selection in `taiinfmd.cpp` (`objectToAttackWithPlay`), execution in `aiuaimod.cpp`, and the
> SN 162 checks in `taitacmd.cpp`.
> **Verification:** the example reader below was run on the `data2\aoe.ply` of a UPatch 1.2
> installation (4,189 bytes, 6 plays) and on synthetic files covering the limits and error cases.
> The real file uses only the keywords, unit types and values the parser knows. It ends plays with
> phase 254, as the beta code expects, and contains one `Trigger 255`, which the code treats as a
> no-op (see 7). How the AI behaves with these plays has not been tested in the game.
>
> **Related:** Rasher's ["Findings on the Play (Ply) File"](https://aoe.heavengames.com/siegeworkshop/ply/)
> (HeavenGames) describes the keywords from experiments. Where it differs from the code, this
> document follows the code; the differences are listed in section 9.

---

## 1. File name and location

| | |
|---|---|
| Path | `data\aoe.ply`, relative to the game folder (hard-coded in the beta). |
| Installations | A UPatch 1.2 / Rise of Rome installation has one in `data\` and one in `data2\`. **Which one a released build loads has not been verified.** To find out, make the two differ in a visible way (for example, remove all plays from one) and test. |
| Encoding | Plain text, Windows-1252, CR LF or LF line ends. No compression, no header, no version number. |

## 2. When it is read

The playbook is loaded whenever a game world is created (`TRIBE_World` constructor): starting or
loading a game, and opening the scenario editor. It is never written.

- **Missing file:** the playbook is silently empty. With SN 162 = 1 the AI then never attacks
  (see 6.1).
- **Same file for everyone:** all computer players share one playbook. Individual players can
  only switch play attacking on or off with SN 162 in their `.per` file.
- **Saved games** do not contain the playbook. They store each AI's 16,000 play-usage counters
  (`playHistory`) and the state of running plays, which refer to plays **by index**. Changing the
  playbook between saving and loading makes those indices point to different plays.

---

## 3. General syntax

The parser reads the file line by line (`fgets` with a 256-byte buffer) and looks at the **first
word** of each line.

- **Comments:** a line whose first non-blank characters are `//` is skipped. There are no
  trailing comments: everything after the values is ignored anyway, so `Power 50 // note` works.
- **Blank lines** are skipped.
- **Case:** keywords and all names are case-sensitive (`strcmp`).
- **Unknown or misplaced lines** are ignored silently. A misspelt keyword (`Tigger`) or an unknown
  command or trigger name therefore just does nothing.
- **Numbers** are read with `sscanf("%d")`. Missing values become 0; anything after them is
  ignored.
- **Long lines:** lines longer than 254 characters are split, and the rest is read as a separate
  line.
- **Order:** each play starts with `Play` and must end with `EndPlay`. Header keywords and group
  definitions must come **before the first `Phase`** of the play. After a `Phase` line, `Group`
  lines are read as commands.

```
Play "<name>"
  <header keywords>
  Group <g> <UnitType> <min> - <max>      // group definitions, optional
  Phase <p>
    Group <g> <Command> [<v1> <v2> <v3>]  // up to 5 per phase
    Trigger <next> <Type> [<v1> <v2>]     // up to 3 per phase
  Phase <p> ...
EndPlay
```

---

## 4. Keywords

### 4.1 Play header

| Keyword | Arguments | Default | Stored as | Used by the AI? |
|---|---|---|---|---|
| `Play` | `"<name>"`, in double quotes | – | up to 64 characters | yes: names starting with `HP` are "human plays", never chosen by the AI and not copied (see 4.5) |
| `PlayType` | `Attack` (1), `Annoy` (2), `Flank` (3), `Recon` (4); anything else = 0 | `Attack` | `uint8` | only in the play rating, which has no effect (see 6.2) |
| `MinUnits` | integer | 1 | `uint8` (wraps) | **no** |
| `MaxUnits` | integer | 255 | `uint8` (wraps) | yes: maximum number of units put into the play |
| `Power` | integer | 0 | `uint8` (wraps) | **no** |
| `Overflow` | `Balance` (1) or `FirstGroup` (2); anything else keeps the old value | `Balance` | `uint8` | yes: how units beyond the group minimums are distributed (see 6.2) |
| `Intelligence` | 0–100, clamped | 50 | `uint8` | **no** |
| `DeathPercentage` | 0–100, clamped | 50 | `uint8` | only in the play rating, which has no effect (see 6.2) |
| `TargetChar` | `Stationary` (1), `Moving` (2), `Slow` (3), `Fast` (4), `Any` (5); one per line, up to 5 | all `Any` | 5 × `uint8` | **no** |
| `TargetType` | `Any` (5) is the only known value | all `Any` | 5 × `uint8` | **no** |
| `NumberGroups` | 0–5 | **not initialised**: always set it | `uint8` (wraps) | yes: only groups below this number are filled and checked. A value above 5 makes the play unusable. |

### 4.2 Group definitions

```
Group <g> <UnitType> <min> - <max>
```

Before the first `Phase`, a `Group` line sets how many units of one type group `<g>` (0–4) needs
(`<min>`) and accepts (`<max>`). One line per unit type; a group can have up to six. Types without
a line have minimum 0 and maximum 254. Each AI unit is classified like this:

| Name | Index | Units |
|---|---|---|
| `Hand` | 0 | everything else (melee units, range ≤ 1) |
| `Ranged` | 1 | units with a weapon range above 1 that are not in another class |
| `Cavalry` | 2 | object groups cavalry and chariot |
| `Legion` | 3 | object group phalanx (hoplite line) |
| `Priest` | 4 | object group priest |
| `Siege` | 5 | object group siege weapon (stone throwers, ballistas) |

- **Values:** `<max>` is limited to 50. If `<max>` is missing or 0, the group accepts no extra
  units of that type beyond the minimum. `<min>` is not checked (see 8).
- **Errors:** a line with an unknown type name or a group number outside 0–4 is ignored.

### 4.3 Phases and commands

`Phase <p>` starts phase `<p>` (0–9; phase 0 is where every play begins). A phase can be given in
several blocks; all its lines are collected. Within a phase:

```
Group <g> <Command> [<v1> <v2> <v3>]
```

| Command | Values | Effect on every member of group `<g>` |
|---|---|---|
| `Move` | x y z | Move to the **target's position plus (x, y, z) tiles**. Members already within the phase's `Gather` distance (default 2) are not reordered. |
| `Attack` | – | Attack the play's target. |
| `AttackSavedTarget` | – | Attack the unit that last damaged any member of the play (see 8). |
| `Retreat` | – | Move back to the point where the play started (normally the group leader's position at that moment). |
| `Heal` | g2 | Heal the first member of group `g2` that is missing more than 1 HP. |
| `ResetHitPoints` | – | Store the group's current total HP as the new 100 % for `HealthLost`. |
| `ResetAliveCount` | – | Drop dead members from the group, so `Death` percentages start again from the survivors. |
| `Wait` | x y z | Wait (order `WAIT` with the position target + (x, y, z)). |

Up to **5 commands** per phase; more are ignored. When a phase starts, its commands are issued
once; while the phase is running, they are reissued to idle members.

### 4.4 Triggers

```
Trigger  <next> <Type> [<v1> <v2>]
RTrigger <next> <Type> <v1> <v2> <randomness>
```

When a trigger fires, the play switches to phase `<next>`; **`254` ends the play**. Up to
**3 triggers** per phase, checked in file order, so the first one that fires wins. `RTrigger` also
stores a randomness value, but nothing reads it.

| Trigger | v1 | v2 | Fires when … |
|---|---|---|---|
| `Gather` | distance | – | every member of each group with a `Move` in this phase is within *distance* tiles of its move point. v1 is also that phase's gather tolerance for `Move`. |
| `Death` | group | percent | at least *percent* % of the group is dead or dying (or the group is empty). |
| `HealthLost` | group | percent | the group has lost at least *percent* % of its HP since the play started or the last `ResetHitPoints`. |
| `DamageToGroup` | group | – | a member of that group is attacked (checked when the attack happens). |
| `DamageToAnyGroup` | – | – | any member of the play is attacked. |
| `DeathOfGroup` | group | – | no member of the group is still alive. |
| `HealOfGroup` | group | – | every member of the group has full HP. |
| `Immediate` | – | – | always, on the next check. |
| `Time` | seconds | – | more than *seconds* have passed since the phase began. |
| `Level1EnemySighted`, `Level2EnemySighted` | – | – | **never**: parsed but not implemented. |

### 4.5 `EndPlay` and the automatic copies

`EndPlay` closes the play. Unless the name starts with `HP`, the game then adds **seven rotated
copies** named `<name>F1` … `<name>F7`. Each copy has every `Move` offset rotated by
45° × n around the target (`XYZ::rotateXYByFacet`, 32-bit floats, truncated to whole tiles), so
the AI can approach from eight directions. Other commands and all triggers are copied unchanged.
Rotation can lose a tile: `Move 3 4 0` becomes `-4 2 0` in `F2`, not `-4 3 0`.

So a file with *n* normal plays and *h* `HP` plays holds 8*n* + *h* plays in memory, in file order,
each followed by its copies. `RUNPLAY` and saved games refer to plays by that order and name.

### 4.6 Limits

| Item | Limit |
|---|---|
| Plays | 16,000 slots in memory, i.e. 2,000 `Play` entries; further plays are not loaded |
| Play name | 64 characters (longer names cut off; copies whose suffix is cut off get identical names) |
| Groups per play | 5 (0–4) |
| Unit types per group | 6 |
| Units per type per group | 50 (`<max>` is clamped) |
| Units per play | 50 (size of the play's unit list), and `MaxUnits` |
| Phases | 10 (0–9) |
| Commands per phase | 5 |
| Triggers per phase | 3 |

---

## 5. The real `data2\aoe.ply` (UPatch 1.2)

| Play | Type | Groups | Idea |
|---|---|---|---|
| `SimpleAttack` | Attack | 1 | stage 15 tiles beside the target, attack, retreat at 50 % dead |
| `FlankAttack` | Flank | 2 | stage on opposite sides, attack together, retreat when either group is half dead |
| `HPPatrol1` | Recon | 4 × 1 cavalry | human play: four riders circling the target in four phases, forever |
| `HPEscort` | Recon | 4 × 1 cavalry | human play: four riders holding a square around the target |
| `HealAttack` | Attack | 2 (one priest) | attack; at 60 % HP lost, fall back and let the priest heal; then attack again |
| `HandRanged1` | Attack | 4–50 melee + 5–50 ranged | stage melee ahead of ranged, then attack; meant to end at 60 % HP lost |

That makes 4 × 8 + 2 = **34 plays** in memory. `HandRanged1` ends its last phase with
`Trigger 255 HealthLost 0 60`. Phase 255 does not exist, so in the beta code this trigger never
changes anything and the play keeps attacking.

---

## 6. How the AI uses the playbook

### 6.1 Switching it on

Strategic number **162** (`SNUsePlayAttacking`) controls it, normally set in the player's `.per`
file (`162 1`).

- **Any non-zero value:** idle soldiers attack through plays.
- **Exactly 1:** the AI also stops forming normal attack groups. With an empty or missing playbook,
  or no play that fits its army, it then never attacks.

Boat attack groups never use plays.

### 6.2 Choosing a play (`objectToAttackWithPlay`)

1. The AI first picks a **target object** as usual. Plays don't influence the target.
2. It collects its soldiers that are not in an attack group and tries every play that is not an
   `HP` play.
3. **Filling the groups:** for each group, units are taken by type up to each type's minimum.
   Remaining units are then distributed by `Overflow`, within each type's maximum:
   - `Balance` puts each unit into the smallest group that still accepts its type;
   - `FirstGroup` puts it into the first such group.

   Filling stops when `MaxUnits` units are in the play.
4. **A play is valid only if:**
   - every group minimum is met;
   - every `Move` point (target + offset, in every phase) lies on the map;
   - no `Move` point is inside the line of sight or weapon range of any object the AI remembers
     belonging to the target's owner.
5. A rating is computed for each valid play, but the play is taken whenever its rating is above 0,
   which is practically always (see 8). In effect, **the last valid play in memory order wins.**
   A random member becomes the group leader. The play's usage counter is incremented.

### 6.3 Running a play

Each running play keeps its own state:
- the target;
- the starting point, used by `Retreat`;
- the group membership of up to 50 units;
- the group HP at the start;
- the unit that last damaged a member;
- the current phase and when it began.

Triggers are checked during the group leader's updates. `DamageToGroup` and `DamageToAnyGroup`
are checked when an attack notification arrives. When the play switches to phase 254, it ends and
the units return to normal AI control.

### 6.4 `RUNPLAY` cheat command

With cheats allowed, typing `RUNPLAY <id1> <PlayName> <id2>` in the chat starts a play with the
player's **selected** units (up to 25). From how the two numbers are passed on, `<id1>` is the
object ID used as the group's leader and `<id2>` the target object ID (the decomp's variable names
say the opposite; not tested). The name is read as a single word, so `RUNPLAY` only works with play
names without spaces, which is the case for all plays in the real file. `HP` plays are meant for
this.

---

## 7. Phase numbers

| `<next>` | Result |
|---|---|
| 0–9 | switch to that phase |
| 254 | end the play |
| 10–253, 255 | no effect: the play stays in its phase and the trigger is checked again |

The real file follows this (it uses 254) apart from the one `Trigger 255` in `HandRanged1`.
Community documentation gives 255 as the end value. Either that is wrong, or a released build
differs from the beta; the real file suggests the former.

---

## 8. Known bugs

- **The play rating is never compared.** The selection loop takes a valid play when
  `rating > 0` rather than when it beats the best rating so far, and ratings are practically
  always positive. File order decides instead.
- **The rating uses an unrelated value.** `calculatePlayVariation` ignores the play and divides
  the **Clubman counter of the `.uh` unit history** by the total play count. Before any play has
  run, that total is 0, so it divides by zero, and the result is undefined.
- **50-soldier stack array.** With SN 162 on, the AI copies all soldiers not in an attack group
  into a fixed `int[50]` array, and later into `int[6][50]` per type, without checking the count.
  More than 50 such soldiers overflow the stack. The standard population limit makes that rare;
  with a raised limit (for example, 255) it is likely.
- **Phase outside 0–9 crashes.** `Phase 10` (or higher, or negative) is accepted. The next command
  or trigger line then writes through a NULL phase pointer, so the game crashes while loading the
  file.
- **Missing closing quote.** A `Play` line without two `"` makes the parser scan past the end of
  the line buffer for a quote: garbage names or a crash.
- **Missing `NumberGroups`.** The field is not initialised, so a play without it has an arbitrary
  group count.
- **Group minimum.** The parser checks `<max> < 0` where it should check `<min> < 0`. A negative
  minimum is stored as a large unsigned value (for example, −1 becomes 255), so the play can never
  be filled.
- **`Gather` height.** The distance check compares the unit's height with the move point's y
  offset instead of its z offset. Harmless while z is 0, as in every real play.
- **`AttackSavedTarget` can target allies.** The "last attacker" is stored without an owner check.
  After friendly splash damage, the group is ordered to attack an ally, the order is rejected, and
  it is reissued over and over.
- **`Trigger 255`** in the shipped `HandRanged1` never fires a phase change (see 7).

---

## 9. Differences from earlier community documentation

| Topic | Rasher (HeavenGames) | Code and real file |
|---|---|---|
| End of a play | phase 255 | **254**; 255 does nothing |
| Unit types | lists `Catapult` and `Ballista` | the parser knows only `Siege`; those two names make the line ignored |
| Command names | descriptive names (for example, "Reset Group Hit Point Tracker") | exact keywords: `AttackSavedTarget`, `ResetHitPoints`, `ResetAliveCount` |
| Move coordinates | unclear | tile offsets from the target's position |
| `DeathPercentage`, `Power`, `Intelligence`, `TargetChar`, `TargetType` | effects unclear | not used, or only in the ineffective rating |
| Level1/Level2EnemySighted | meaning unclear | not implemented |
| Trigger values | single value | two values: `Death 0 50` = group 0, 50 % |
| Not mentioned | – | `RTrigger`, the automatic `F1`–`F7` copies, the `HP` prefix, the end value 254 |

---

## 10. Example reader (Python 3)

Parses a playbook the way the game does: same keywords, defaults, clamping, group rules and
rotated copies. It prints the plays as the game holds them and warns about lines the game would
ignore or mishandle. Run with `python3 ply_reader.py data2/aoe.ply`.

```python
#!/usr/bin/env python3
"""Parse an Age of Empires AI playbook (aoe.ply) the way the game does.

Usage:  python3 ply_reader.py data2/aoe.ply
Prints every play as the game holds it in memory, including the
automatic rotated copies <name>F1 ... <name>F7, and warns about lines
the game would ignore or mis-handle.
"""
import math
import struct
import sys

PLAY_TYPES = {"Attack": 1, "Annoy": 2, "Flank": 3, "Recon": 4}
TARGET_CHARS = {"Stationary": 1, "Moving": 2, "Slow": 3, "Fast": 4, "Any": 5}
UNIT_TYPES = {"Hand": 0, "Ranged": 1, "Cavalry": 2, "Legion": 3, "Priest": 4, "Siege": 5}
COMMANDS = {"Move": 1, "Attack": 2, "AttackSavedTarget": 3, "Retreat": 4, "Heal": 5,
            "ResetHitPoints": 6, "ResetAliveCount": 7, "Wait": 8}
TRIGGERS = {"Gather": 1, "Death": 2, "HealthLost": 3, "DamageToGroup": 4, "DamageToAnyGroup": 5,
            "Level1EnemySighted": 6, "Level2EnemySighted": 7, "DeathOfGroup": 8,
            "HealOfGroup": 9, "Immediate": 10, "Time": 11}
END_PHASE = 254
u8 = lambda v: v & 0xFF


def ints(tokens, n):
    """Mimic sscanf %d: read up to n leading integers, missing ones stay 0."""
    out = []
    for t in tokens[:n]:
        try:
            out.append(int(t))
        except ValueError:
            break
    return out + [0] * (n - len(out))


def new_play(name):
    return {"name": name[:64], "type": 1, "min_units": 1, "max_units": 255, "power": 0,
            "overflow": 1, "intelligence": 50, "death_percentage": 50,
            "target_types": [5] * 5, "target_chars": [5] * 5, "number_groups": None,
            "groups": [{t: [0, 254] for t in range(6)} for _ in range(5)],
            "phases": [{"commands": [], "triggers": []} for _ in range(10)]}


def add_slot(slots, v):
    for i, s in enumerate(slots):
        if s in (0, 5):
            slots[i] = v
            return


def f32(v):
    return struct.unpack("<f", struct.pack("<f", v))[0]


def rotate(x, y, facet):
    """XYZ::rotateXYByFacet: 45-degree steps, 32-bit floats, C truncation."""
    a = f32(facet * f32(0.7853982))
    s, c = f32(math.sin(a)), f32(math.cos(a))
    return int(c * x - s * y), int(c * y + s * x)


def parse(text, warn=print):
    plays, play, phase = [], None, -1
    for lineno, line in enumerate(text.splitlines(), 1):
        if len(line) > 254:
            warn(f"{lineno}: line longer than 254 characters; the game splits it")
        s = line.strip()
        if not s or s.startswith("//"):
            continue
        tok = s.split()
        kw, args = tok[0], tok[1:]
        if kw == "Play":
            if line.count('"') < 2:
                warn(f"{lineno}: Play without two quotes; the game reads past the line (crash risk)")
                continue
            play = new_play(line.split('"')[1])
            plays.append(play)
            continue
        if play is None:
            warn(f"{lineno}: {kw} before the first Play is ignored")
            continue
        if kw == "PlayType":
            play["type"] = PLAY_TYPES.get(args[0] if args else "", 0)
        elif kw in ("MinUnits", "MaxUnits", "Power"):
            play[{"MinUnits": "min_units", "MaxUnits": "max_units", "Power": "power"}[kw]] = u8(ints(args, 1)[0])
        elif kw == "Overflow":
            if args and args[0] in ("Balance", "FirstGroup"):
                play["overflow"] = 1 if args[0] == "Balance" else 2
        elif kw in ("DeathPercentage", "Intelligence"):
            v = min(max(ints(args, 1)[0], 0), 100)
            play["death_percentage" if kw == "DeathPercentage" else "intelligence"] = v
        elif kw == "TargetChar":
            v = TARGET_CHARS.get(args[0] if args else "", 0)
            if v:
                add_slot(play["target_chars"], v)
        elif kw == "TargetType":
            if args and args[0] == "Any":
                add_slot(play["target_types"], 5)
        elif kw == "NumberGroups":
            play["number_groups"] = u8(ints(args, 1)[0])
        elif kw == "Group" and phase == -1:            # Group <n> <UnitType> <min> - <max>
            g = ints(args, 1)[0]
            unit = args[1] if len(args) > 1 else ""
            nums = [t for t in args[2:] if t != "-"]
            mn, mx = ints(nums, 2)
            if not 0 <= g < 5 or unit not in UNIT_TYPES:
                warn(f"{lineno}: group definition ignored ({s})")
                continue
            t = UNIT_TYPES[unit]
            play["groups"][g][t] = [u8(0 if mx < 0 else mn), u8(min(mx, 50))]
        elif kw == "Phase":
            phase = ints(args, 1)[0]
            if not 0 <= phase < 10:
                warn(f"{lineno}: Phase {phase} is outside 0-9; a following command or trigger crashes the game")
        elif kw == "Group":                              # Group <n> <Command> [v1 v2 v3]
            g, = ints(args, 1)
            cmd = COMMANDS.get(args[1] if len(args) > 1 else "", 0)
            v = ints(args[2:], 3)
            if not 0 <= g < 5:
                continue
            cmds = play["phases"][phase]["commands"] if 0 <= phase < 10 else []
            if cmd == 0:
                warn(f"{lineno}: unknown command ({s}); the slot stays empty")
            elif len(cmds) < 5:
                cmds.append({"group": g, "command": cmd, "values": v})
            else:
                warn(f"{lineno}: more than 5 commands in phase {phase}; ignored")
        elif kw in ("Trigger", "RTrigger"):              # Trigger <next> <Type> <v1> <v2> [rand]
            nxt = u8(ints(args, 1)[0])
            typ = TRIGGERS.get(args[1] if len(args) > 1 else "", 0)
            v = ints(args[2:], 3 if kw == "RTrigger" else 2)
            trigs = play["phases"][phase]["triggers"] if 0 <= phase < 10 else []
            if typ == 0:
                warn(f"{lineno}: unknown trigger type ({s})")
            if nxt != END_PHASE and nxt >= 10:
                warn(f"{lineno}: next phase {nxt} does not exist (end is 254); the trigger does nothing")
            if len(trigs) < 3:
                trigs.append({"next": nxt, "trigger": typ, "values": v[:2],
                              "randomness": v[2] if kw == "RTrigger" else 0})
            else:
                warn(f"{lineno}: more than 3 triggers in phase {phase}; ignored")
        elif kw == "EndPlay":
            phase = -1
            if not play["name"].startswith("HP"):
                for f in range(1, 8):
                    c = new_play(f"{play['name']}F{f}")
                    for k in ("type", "min_units", "max_units", "power", "overflow",
                              "death_percentage", "intelligence", "target_types",
                              "target_chars", "number_groups"):
                        c[k] = list(play[k]) if isinstance(play[k], list) else play[k]
                    c["groups"] = [{t: list(r) for t, r in g.items()} for g in play["groups"]]
                    for p, src in zip(c["phases"], play["phases"]):
                        p["triggers"] = [dict(t) for t in src["triggers"]]
                        for cm in src["commands"]:
                            cm = dict(cm, values=list(cm["values"]))
                            if cm["command"] == 1:
                                cm["values"][:2] = rotate(*cm["values"][:2], f)
                            p["commands"].append(cm)
                    plays.append(c)
            play = None
        else:
            warn(f"{lineno}: unknown keyword {kw!r} ignored")
    if play is not None:
        warn("last play has no EndPlay")
    for p in plays:
        if p["number_groups"] is None:
            warn(f"play {p['name']!r}: no NumberGroups (the game leaves it uninitialised)")
    return plays


def main(path):
    with open(path, encoding="cp1252", newline="") as f:
        plays = parse(f.read(), warn=lambda m: print("warning:", m, file=sys.stderr))
    names = {v: k for k, v in COMMANDS.items()}
    tnames = {v: k for k, v in TRIGGERS.items()}
    ptypes = {v: k for k, v in PLAY_TYPES.items()}
    print(f"{len(plays)} plays in memory")
    for p in plays:
        ai = "human only" if p["name"].startswith("HP") else "AI"
        print(f"\n{p['name']} ({ptypes.get(p['type'], 'Invalid')}, {ai}, groups={p['number_groups']}, "
              f"max units={p['max_units']}, overflow={'Balance' if p['overflow'] == 1 else 'FirstGroup'})")
        for g, grp in enumerate(p["groups"][:p["number_groups"] or 0]):
            mins = {k: v for k, v in grp.items() if v != [0, 254]}
            if mins:
                print(f"  group {g}: " + ", ".join(f"{[n for n, i in UNIT_TYPES.items() if i == t][0]} "
                                                   f"{lo}-{hi}" for t, (lo, hi) in mins.items()))
        for i, ph in enumerate(p["phases"]):
            if ph["commands"] or ph["triggers"]:
                cmds = "; ".join(f"G{c['group']} {names[c['command']]} {c['values']}" for c in ph["commands"])
                trs = "; ".join(f"{tnames.get(t['trigger'], 'Invalid')} {t['values']} -> "
                                f"{'end' if t['next'] == END_PHASE else t['next']}" for t in ph["triggers"])
                print(f"  phase {i}: {cmds} | {trs}")


if __name__ == "__main__":
    main(sys.argv[1])
```

---

## 11. Quick reference

```
text file, one keyword per line, "//" comment lines, case-sensitive
Play "<name>"                       name ≤ 64 chars; "HP…" = human play (no AI, no copies)
  PlayType  Attack|Annoy|Flank|Recon
  MinUnits n   MaxUnits n (used)   Power n   Intelligence n   DeathPercentage n
  Overflow  Balance|FirstGroup
  TargetChar Any|Stationary|Moving|Slow|Fast   TargetType Any     (unused)
  NumberGroups 1-5                  (required)
  Group <0-4> <Hand|Ranged|Cavalry|Legion|Priest|Siege> <min> - <max ≤ 50>
  Phase <0-9>
    Group <0-4> Move x y z | Attack | AttackSavedTarget | Retreat | Heal <g>
                | ResetHitPoints | ResetAliveCount | Wait x y z          ≤ 5 per phase
    Trigger <next 0-9 | 254 = end> Gather d | Death g % | HealthLost g % | DamageToGroup g
                | DamageToAnyGroup | DeathOfGroup g | HealOfGroup g | Immediate | Time s
    RTrigger <next> <type> v1 v2 rand                                  ≤ 3 per phase
EndPlay                             + copies <name>F1…F7, Move rotated by 45° steps
AI uses plays only with SN 162 != 0 (162 = 1 also disables normal attack groups)
```
