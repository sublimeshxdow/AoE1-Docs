# Scenario learn files (`learn\<scenario><profile>.<player>`)

A scenario learn file holds one computer player's memory of one scenario between plays: where
it attacked and was attacked, the Town Centers it knew about, resource sites, artifacts and flags,
and the objects it was defending. The file is written at the end of a game and read back the next
time the same profile plays the same scenario. Writing is off by default; a scenario designer turns
it on per player in that player's `.per` file (strategic number 105).

> **Source.** This was derived from the decompilation of the Rise of Rome beta (17 July 1998),
> [dcostap/aoe1-decomp](https://github.com/dcostap/aoe1-decomp):
> `TribeInformationAIModule::loadLearnInfo` and `~TribeInformationAIModule` (`taiinfmd.cpp`),
> `TRIBE_Player::loadAIInformation` (`tplayer.cpp`), `VictoryConditionRuleSystem::loadRules` /
> `execute` (`taistrmd.cpp`), and the record definitions in `include/taiinf_records.h`.
> **Verification:** the example reader was tested on a synthetic file built with the MSVC x86 record
> layout (round trip and truncation checks). It was also checked against one real learn file
> (230 bytes on disk, 696 after decompression): it parsed with no bytes left over, all fields held
> plausible values, and the file showed the full-table slot bug described below.

## File name and location

```
learn\<scenario name><profile name>.<player number>
```

| Part | Value |
|---|---|
| `learn\` | Relative to the game folder. The game does not create this folder; if it is missing, the open fails and nothing is written. |
| scenario name | The name stored **inside** the scenario file. It is the file name, extension included, under which the scenario was last saved in the editor (e.g. `Siege.scn`). Renaming the file on disk does not change it. The editor's default is `default<N>.scx`. |
| profile name | The current player profile from `game%d.nfo`, appended directly with no separator. |
| player number | The in-game player number of the computer player, `1`–`8`. |

For example, if profile **Bob** plays `Siege.scn` and computer player 2 has SN 105 set,
that player uses `learn\Siege.scnBob.2`.

If no profile is selected, the profile name is a NULL pointer passed to `sprintf("%s")`. The MSVC
runtime prints that as `(null)`, giving `learn\Siege.scn(null).2`. This follows from the runtime's
behaviour and has not been tested in the game.

`loadLearnInfo` also has a `learn\default.<player>` branch for a NULL scenario name. That branch is
unreachable: the only caller skips the call when the name is empty.

## Enabling: strategic number 105 in the `.per` file

The writer runs only when `SNSaveScenarioInformation` (105) is exactly **1** for that player. The
default is 0. In this build, only the player's AI rules file (`.per`) can set it:

```
105 1
```

`.per` parser (`VictoryConditionRuleSystem::loadRules`): it reads text lines and parses each as
`<index> <value>`, using indices 0–225. After leading white space, lines starting with `//`,
`DE` or `VC` are skipped, and a line starting with `EN` stops parsing. For a scenario player, the file is
the `.per` embedded in the scenario for that player (extracted to a temporary `temp_AiRules<n>.tmp`
and deleted after parsing), or `ai\<name>.per` when nothing is embedded.

The value reaches the AI at the computer player's first update. Rule 45 (0x2D) is one of the
setup-only rules 0x1D–0x31, and it copies SN 105 to the tactical AI; `setStrategicNumber(105, v)`
then sets the module's save flag.

## When the file is read and written

**Read** at AI setup (`loadAIInformation`), once per computer player, if the world's scenario name
is not empty:

- Random-map games outside a campaign clear the scenario name in `TRIBE_World::new_game`, so they
  never read a learn file.
- Reading does **not** depend on SN 105. An existing file is loaded even if the current `.per` no
  longer sets it.
- The code does not limit reading to single player or exclude Death Match (not verified in a real
  multiplayer game).
- A missing file is silently ignored.

**Written** in the information-AI destructor. That runs when the game world is destroyed: leaving
a finished or abandoned game, restarting, loading another game, or quitting. Each computer player
whose flag is 1 rewrites its own file (`O_TRUNC`), whether or not a file was loaded at the start.
Memories therefore carry over from one play to the next.

Saved games (information-AI save version ≥ 1.6) store the flag and the learn file name, so a game
resumed from a save still writes to the same file.

## Compression

The file is one **raw DEFLATE** stream (`rge_open` / `rge_write` / `rge_read`), like the `.uh`
unit-history file. Python: `zlib.decompress(data, -15)` to read and
`zlib.compressobj(9, zlib.DEFLATED, -15)` to write. As with every compressed engine file,
`rge_read` lets the inflater read one byte past its input buffer.

## Layout (after decompression)

Little-endian; `int32` is signed. The file has no header, version or signature.

| Size | Type | Field | Notes |
|---|---|---|---|
| 4 | int32 | `mapX` | Map width in tiles when written. |
| 4 | int32 | `mapY` | Map height in tiles. |
| 4 | int32 | `attackCount` | Number of attack records that follow (≤ 25; the module has 25 slots). |
| 24 × n | `AttackMemory` | attacks | Only slots with `id != -1` are written. |
| 4 | int32 | `objectCount` | Number of object records that follow. |
| 36 × n | `ObjectMemory` | objects | Only entries with `id != -1` **and** `type == 109` (Town Center). |
| | | resources ×4 | Four blocks, in order food, wood, stone, gold (see below). |
| 4 | int32 | `miscCount` | |
| 4 × n | int32 | `importantMiscs` | Object IDs of artifacts and flags. |
| 4 | int32 | `defendCount` | |
| 4 × n | int32 | `itemsToDefend` | Object IDs the AI defends (ruins, artifacts, resource sites, …, depending on the `*DefendPriority` SNs). |

Each resource block:

| Size | Type | Field | Notes |
|---|---|---|---|
| 4 | int32 | `maxResources` | Allocated slots: 0, 100, 200, 400, … The **whole** array is written, unused slots included. |
| 4 | int32 | `numResources` | Slots in use; entries `0 … numResources-1`. |
| 20 × max | `ResourceMemory` | entries | |

Resource classes: wood = tree group, stone = stone source, gold = gold source; anything else is
counted as food.

### `AttackMemory` (24 bytes)

| Offset | Size | Type | Field | Notes |
|---|---|---|---|---|
| 0 | 4 | int32 | `id` | Slot index, except 25 for a record that replaced another in a full table (see known bugs). Ignored on read (reassigned). |
| 4 | 1 | uint8 | `type` | Always 0 in this build. |
| 5 | 1 | uint8 | `minX` | Area, tile coordinates. |
| 6 | 1 | uint8 | `minY` | |
| 7 | 1 | uint8 | `maxX` | |
| 8 | 1 | uint8 | `maxY` | |
| 9 | 1 | uint8 | `attackingOwner` | Player number. |
| 10 | 1 | uint8 | `targetOwner` | Player number. |
| 11 | 1 | — | padding | |
| 12 | 2 | int16 | `kills` | Always 0 in this build. |
| 14 | 1 | uint8 | `success` | Always 0 in this build. |
| 15 | 1 | — | padding | |
| 16 | 4 | uint32 | `timeStamp` | World time of the attack, in milliseconds. |
| 20 | 4 | int32 | `play` | Playbook play; always -1 in this build. |

Two kinds of records are stored:

- **Attacks by this player:** an area around the target (±7 tiles), stretched towards the last
  attack waypoint.
- **Attacks on this player:** a single point, where its unit was hit (`min == max`).

### `ObjectMemory` (36 bytes)

| Offset | Size | Type | Field | Notes |
|---|---|---|---|---|
| 0 | 4 | int32 | `id` | Object ID. |
| 4 | 2 | int16 | `type` | Master object ID; always 109 (Town Center) in this file. |
| 6 | 2 | int16 | `group` | Object group. |
| 8 | 1 | uint8 | `x` | Tile position. |
| 9 | 1 | uint8 | `y` | |
| 10 | 1 | uint8 | `z` | |
| 11 | 1 | uint8 | `owner` | Player number. |
| 12 | 2 | int16 | `hitPoints` | |
| 14 | 2 | — | padding | |
| 16 | 4 | int32 | `attackAttempts` | |
| 20 | 1 | uint8 | `kills` | |
| 21 | 3 | — | padding | |
| 24 | 4 | float | `damageCapability` | |
| 28 | 4 | float | `rateOfFire` | |
| 32 | 4 | float | `range` | |

### `ResourceMemory` (20 bytes)

| Offset | Size | Type | Field | Notes (value in an unused slot) |
|---|---|---|---|---|
| 0 | 4 | int32 | `id` | Object ID (-1). |
| 4 | 1 | uint8 | `x` | Tile position (0). |
| 5 | 1 | uint8 | `y` | (0) |
| 6 | 1 | uint8 | `gatherAttempts` | (0) |
| 7 | 1 | — | padding | |
| 8 | 4 | int32 | `gatherValue` | (255) |
| 12 | 1 | uint8 | `valid` | (0) |
| 13 | 1 | uint8 | `gone` | (0) |
| 14 | 1 | uint8 | `dropDistance` | (255) |
| 15 | 1 | uint8 | `resourceType` | 0 food, 1 wood, 2 stone, 3 gold (255). |
| 16 | 4 | int32 | `dropsiteID` | Nearest drop site's object ID (-1). |

The records are written straight from memory, so padding bytes may hold garbage. Writers should
write zeros there.

## Behaviour on load

- **Map size:** read into the module, then overwritten with the real map size at the AI's first
  update. Its only lasting effect is on the quadrant calculation for the loaded attacks.
- **Attacks:** each record is passed to `storeAttackMemory`, which gives it a new slot ID and
  increments the 4 × 4 per-quadrant attack counters.
- **Objects:** each record is added to object memory and to the AI's important-unit list. No
  unit-history (`.uh`) counting happens here.
- **Resources:** each array is replaced wholesale by the file's array, including the `gone` and
  `valid` flags and the drop-site IDs from the end of the last game. A later sighting of the same
  object ID updates the entry in place.
- **Miscs and items to defend:** appended to their lists.

All records are keyed by object ID, so they only make sense if the next play produces the same IDs.
That is likely for objects placed in the scenario, but not for anything built during play (not
verified).

Effect on the AI (summary, not traced in full):

- Its own earlier attacks on a player mark those areas in the path-influence map when it attacks
  that player again.
- Attacks it suffered raise the influence map used for several building placement types around
  those areas.
- They also add +25 per attack to a quadrant's score when it picks an exploration target.

## Known bugs

- **Uninitialised file name.** `learnFileName` (256 bytes) is never initialised by the
  constructors, and only `loadLearnInfo` sets it. In a random-map game whose `.per` sets
  `105 1`, the writer opens whatever the heap memory contains. If it happens to start with a NUL,
  `open("")` fails and nothing is written. A saved game made in that state also stores the
  undefined string.
- **Name overflow.** `learn\` + scenario name (up to 223 characters) + profile name (up to 254)
  + `.N` can exceed the 256-byte buffer, and `sprintf` does not check.
- **Full attack table.** When all 25 slots are used, `storeAttackMemory` overwrites the slot with
  the *newest* time stamp instead of the oldest, and sets that record's `id` to 25 (the loop
  counter). Once the table is full, the most recent attack keeps being replaced while the 24 older
  ones stay. In a real file this shows up as IDs 0–23 followed by 25.
- **No validation on read.** Counts and `maxResources` are trusted. A negative or huge value leads
  to a bad allocation, and a truncated file reads past the end of the data.

## Example reader (Python 3)

Reads a learn file and prints a summary; `build()` is the inverse of `parse()` and writes padding
as zeros. Run with `python3 learn_reader.py "learn/Siege.scnBob.2"`.

```python
#!/usr/bin/env python3
import struct
import sys
import zlib

ATTACK = struct.Struct("<i7Bxh B x I i")            # 24 bytes
OBJECT = struct.Struct("<i hh 4B h 2x i B 3x fff")  # 36 bytes
RESOURCE = struct.Struct("<i 3B x i 4B i")          # 20 bytes
assert (ATTACK.size, OBJECT.size, RESOURCE.size) == (24, 36, 20)

ATTACK_FIELDS = ("id", "type", "minX", "minY", "maxX", "maxY",
                 "attackingOwner", "targetOwner", "kills", "success",
                 "timeStamp", "play")
OBJECT_FIELDS = ("id", "type", "group", "x", "y", "z", "owner", "hitPoints",
                 "attackAttempts", "kills", "damageCapability", "rateOfFire",
                 "range")
RESOURCE_FIELDS = ("id", "x", "y", "gatherAttempts", "gatherValue", "valid",
                   "gone", "dropDistance", "resourceType", "dropsiteID")
RESOURCE_NAMES = ("food", "wood", "stone", "gold")


class Reader:
    def __init__(self, data):
        self.data, self.pos = data, 0

    def take(self, n):
        if n < 0 or self.pos + n > len(self.data):
            raise ValueError(f"truncated file at offset {self.pos} (need {n} bytes)")
        chunk = self.data[self.pos:self.pos + n]
        self.pos += n
        return chunk

    def i32(self):
        return struct.unpack("<i", self.take(4))[0]

    def records(self, rec, names, count):
        return [dict(zip(names, rec.unpack(self.take(rec.size)))) for _ in range(count)]


def parse(raw):
    r = Reader(zlib.decompress(raw, -15))
    out = {"mapX": r.i32(), "mapY": r.i32()}
    out["attacks"] = r.records(ATTACK, ATTACK_FIELDS, r.i32())
    out["objects"] = r.records(OBJECT, OBJECT_FIELDS, r.i32())
    out["resources"] = []
    for _ in range(4):
        max_res, num_res = r.i32(), r.i32()
        out["resources"].append({"max": max_res, "num": num_res,
                                 "entries": r.records(RESOURCE, RESOURCE_FIELDS, max_res)})
    out["miscs"] = [r.i32() for _ in range(r.i32())]
    out["defend"] = [r.i32() for _ in range(r.i32())]
    if r.pos != len(r.data):
        raise ValueError(f"{len(r.data) - r.pos} unexpected trailing bytes")
    return out


def build(d):
    """Inverse of parse(); padding bytes are written as zeros."""
    p = [struct.pack("<ii", d["mapX"], d["mapY"])]
    for key, rec, names in (("attacks", ATTACK, ATTACK_FIELDS), ("objects", OBJECT, OBJECT_FIELDS)):
        p.append(struct.pack("<i", len(d[key])))
        p += [rec.pack(*(e[n] for n in names)) for e in d[key]]
    for res in d["resources"]:
        p.append(struct.pack("<ii", len(res["entries"]), res["num"]))
        p += [RESOURCE.pack(*(e[n] for n in RESOURCE_FIELDS)) for e in res["entries"]]
    for key in ("miscs", "defend"):
        p.append(struct.pack(f"<i{len(d[key])}i", len(d[key]), *d[key]))
    c = zlib.compressobj(9, zlib.DEFLATED, -15)
    return c.compress(b"".join(p)) + c.flush()


def main(path):
    with open(path, "rb") as f:
        d = parse(f.read())
    print(f"map {d['mapX']} x {d['mapY']}")
    print(f"{len(d['attacks'])} attack memories")
    for a in d["attacks"]:
        print(f"  P{a['attackingOwner']} -> P{a['targetOwner']} "
              f"({a['minX']},{a['minY']})-({a['maxX']},{a['maxY']}) t={a['timeStamp']} ms")
    print(f"{len(d['objects'])} remembered Town Centers")
    for o in d["objects"]:
        print(f"  id {o['id']} owner P{o['owner']} at ({o['x']},{o['y']}) hp {o['hitPoints']}")
    for name, res in zip(RESOURCE_NAMES, d["resources"]):
        used = sum(1 for e in res["entries"] if e["id"] != -1)
        print(f"{name}: {res['max']} slots, numResources={res['num']}, {used} in use")
    print(f"important miscs: {d['miscs']}")
    print(f"items to defend: {d['defend']}")


if __name__ == "__main__":
    main(sys.argv[1])
```

## Quick reference

```
Name      learn\<scenario name incl. .scn/.scx><profile>.<player 1-8>
Enable    "105 1" in the player's .per (SN 105 SNSaveScenarioInformation, default 0)
Read      AI setup, scenario/campaign games only, regardless of SN 105
Written   when the game world is destroyed, if SN 105 == 1
Encoding  raw DEFLATE, little-endian, no header

int32 mapX, mapY
int32 n; AttackMemory[n]     (24 B; slots with id != -1)
int32 n; ObjectMemory[n]     (36 B; Town Centers, type 109)
4 x { int32 max; int32 num; ResourceMemory[max] (20 B) }   food, wood, stone, gold
int32 n; int32 importantMiscs[n]   (artifact/flag object IDs)
int32 n; int32 itemsToDefend[n]    (object IDs)
```