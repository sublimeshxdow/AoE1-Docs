# `learn\*.uh` – AI unit history (Age of Empires / The Rise of Rome)

A `.uh` ("unit history") file stores, **per player profile**, how many of that player's military
units of each category the computer players have encountered in single-player games. At the
start of a game the AI uses it to lean its choice of strategy towards units that counter the
player's favourite category.

> Source: derived from [dcostap/aoe1-decomp](https://github.com/dcostap/aoe1-decomp)
> (a reconstruction of the Rise of Rome beta, July 1998), mainly `taiinfmd.cpp`
> (`TribeInformationAIModule`), `tplayer.cpp` (`intelligentBuildListAndRulesSelection`) and
> `taimdmd.cpp`. The file layout was checked against files written by the game
> (Rise of Rome, UPatch 1.2).

---

## 1. File name and location

| Condition | File |
|---|---|
| A profile is selected | `learn\<profile name>.uh`, e.g. `learn\Lukas.uh` |
| No profile name available | `learn\Default.uh` |

The profile name is the current person from [`game%d.nfo`](game_nfo_format.md). The path is
relative to the game folder; Windows may redirect writes to `VirtualStore` when the game runs
without administrator rights under `Program Files`.

Each profile has its own file. Renaming a profile starts a new, empty history.

---

## 2. Compression

The file is a **raw DEFLATE stream** (RFC 1951, no zlib/gzip header), written with the engine's
normal compressed file functions, like saved games and `game%d.nfo`. A typical file is 14–120
bytes on disk.

```python
import zlib
data = zlib.decompress(open(r"learn\Default.uh", "rb").read(), -15)   # 44 bytes
```

---

## 3. Layout (decompressed)

Exactly **44 bytes**: 11 × `int32`, little-endian, signed. No header, no version field.

| Index | Offset | Category | Counted when the unit … |
|---|---|---|---|
| 0 | 0x00 | Clubman | is unit 73 |
| 1 | 0x04 | Short Swordsman | is unit 75 |
| 2 | 0x08 | Cavalry | is in object group 12 (cavalry) |
| 3 | 0x0C | Hoplite line | is in object group 28 (phalanx) |
| 4 | 0x10 | Siege weapons | is in object group 13 (siege) |
| 5 | 0x14 | Priests | is in object group 18 (priest) |
| 6 | 0x18 | Bowmen | is unit 4 (Bowman), 5 (Improved Bowman) or 39 (Horse Archer) |
| 7 | 0x1C | Chariots | is in object group 35 (chariot) |
| 8 | 0x20 | War ships | is in object group 22 (war boat) |
| 9 | 0x24 | Elephants | is unit 46 (War Elephant) or 25 (Elephant Archer) |
| 10 | 0x28 | Chariot Archer | is unit 41 |

The classification (`convertUnitToIntType`) checks in this order: groups priest → phalanx →
siege → cavalry → chariot, then the unit IDs 73, 75, {4, 5, 39}, 41, {46, 25}, and finally the
war-boat group. The first match wins. **Everything else is not recorded**: villagers,
buildings, and also units such as Axeman, Broad Swordsman, Legion or other archer types that
are neither in a listed group nor among the listed IDs.

Unit IDs and group numbers refer to the standard game data (`empires.dat`); modified data
changes what is counted.

---

## 4. When the counters change

A counter is increased by 1 when the **controlling computer player** records a unit in its
object memory **for the first time**. Updating an existing memory entry does not count again,
so each enemy unit is counted at most once per game.

All of these must be true:

- it is a **single-player** game;
- the AI is the controlling computer player (see below);
- the unit belongs to a **human** player (player number > 0, not a computer player);
- the AI rule (strategic number) 201 is 1. The AI setup always sets it to 1.

The **controlling computer player** is the single AI that owns the history in a game. When the
first AI is set up, the game picks it: the only computer player, or one chosen at random (game
RNG) if there are several. Only this AI counts, and only it writes the file.

The counters only ever increase. The game never resets or lowers them; an `int32` would overflow
after about 2.1 billion units.

---

## 5. When the file is read and written

| When | What happens |
|---|---|
| Game start, AI setup | Each computer player reads the file of the **current profile** into its own copy. If it does not exist, all counters are 0. Skipped in Death Match. |
| End of a game (when the AI is destroyed: quitting, leaving, restarting, loading another game, exiting) | The controlling computer player writes its 44 counters, replacing the file. |

The file is written after every game that had a controlling computer player, even if nothing
was counted. A game without computer players does not touch it.

---

## 6. How the AI uses it

During AI setup (`intelligentBuildListAndRulesSelection`, used when the AI's build list is set
to "random", the normal case for random maps), each AI computes a weight for each of its
125 possible build lists (strategies). The unit history then adds a bonus that depends only on
the **largest counter**:

| Largest counter | Weight change (Bronze and Iron Age variants) |
|---|---|
| 0 Clubman | Cavalry +25 |
| 1 Short Swordsman | Cavalry +30 |
| 2 Cavalry | Hoplite +40, War Elephant (Iron) +20, Elephant Archer (Iron) +20 |
| 3 Hoplite line | Archers +40 (Bronze) / +20 (Iron), Priests +20, War Elephant and Elephant Archer (Iron) −60 |
| 4 Siege | Cavalry +15, Priests +20 |
| 5 Priests | Cavalry +15, Archers +10 |
| 6 Bowmen | Cavalry +15 |
| 7 Chariots | Priests −60 |
| 8 War ships | Priests +40; Triremes +50 under an extra condition (`selectedBuildListCount > 0`, set by the earlier map-type rules) |
| 9 Elephants | Priests +100 |
| 10 Chariot Archer | Priests −60 |

After further adjustments (some weights divided by 3, negative weights clamped), one build list
is chosen at random in proportion to the weights, using the game's synchronized random number
generator.

Details:

- **Ties** go to the lower index (the comparison is strictly "greater than").
- **All counters 0** (new profile or no file) → index 0 is "largest", so a fresh profile gets
  the Clubman bonus (cavalry +25).
- Only the largest counter is used. The code also determines the second-largest and the least
  built categories, but those results are not used for the choice.
- Every computer player in the game applies the same bonus, because all of them read the same
  file.

---

## 7. Notes

**Multiplayer:** counting is restricted to single player, but in the decomp the *reading* at AI
setup has no such check: in a multiplayer game each PC would read the `.uh` of its own current
profile. This has not been verified in the released game. If multiplayer games with computer
players go out of sync right at the start, comparing these files between the PCs is a cheap
check.

**Unrelated use of the array:** `calculatePlayVariation` (AI attack "plays") reads
`unitHistory[0]` where the play history is expected. It looks like a leftover bug; it does not
affect the file.

---

## 8. Example reader / writer (Python 3)

```python
import struct, sys, zlib

CATEGORIES = [
    "Clubman", "Short Swordsman", "Cavalry", "Hoplite line", "Siege weapons",
    "Priests", "Bowmen", "Chariots", "War ships", "Elephants", "Chariot Archer",
]

def read_uh(path):
    data = zlib.decompress(open(path, "rb").read(), -15)
    if len(data) != 44:
        raise ValueError("expected 44 bytes, got %d" % len(data))
    return list(struct.unpack("<11i", data))

def write_uh(path, counters):
    co = zlib.compressobj(9, zlib.DEFLATED, -15)
    open(path, "wb").write(co.compress(struct.pack("<11i", *counters)) + co.flush())

if __name__ == "__main__":
    counts = read_uh(sys.argv[1])
    for i, (name, n) in enumerate(zip(CATEGORIES, counts)):
        print("%2d  %-16s %d" % (i, name, n))
    print("largest:", CATEGORIES[max(range(11), key=lambda i: (counts[i], -i))])
```

Edit the file only while the game is closed; the game rewrites it at the end of each game with
computer players.

---

## 9. Quick reference

```
raw DEFLATE {
  int32 count[11]   // 0 Clubman, 1 Short Swordsman, 2 Cavalry, 3 Hoplite line, 4 Siege,
                    // 5 Priests, 6 Bowmen, 7 Chariots, 8 War ships, 9 Elephants, 10 Chariot Archer
}
```
