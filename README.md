# Age of Empires (1997) file formats

Documentation of the file formats used by **Age of Empires** and its expansion
**The Rise of Rome**: what each file stores, when the game reads and writes it, and its exact
binary layout, so that tools can read and write these files.

## Documented formats

| File | Purpose | Document |
|---|---|---|
| `game%d.nfo` | Player profiles and their campaign progress | [game_nfo_format.md](game_nfo_format.md) |
| `scenario\scenario.inf` | Cache of the scenario folder (names, descriptions, player counts) | [scenario_inf_format.md](scenario_inf_format.md) |
| `learn\*.uh` | AI unit history per profile (which unit types the player fields) | [uh_format.md](uh_format.md) |
| `learn\<scenario><profile>.<player>` | AI learn data per scenario, profile and computer player (attacks, Town Centers, resource sites), enabled by strategic number 105 in the `.per` file | [scenario_learn_format.md](scenario_learn_format.md) |
| `data\aoe.ply`, `data2\aoe.ply` | AI playbook: text file of attack manoeuvres ("plays") used when strategic number 162 is set | [aoe_ply_format.md](aoe_ply_format.md) |

## Planned

These formats may follow:

| File | Purpose |
|---|---|
| `*.scn` / `*.scx` | Scenarios (map, players, units, triggers/victory conditions) |
| `*.cpn` / `*.cpx` | Campaigns (bundles of scenarios) |
| `*.gmx` | Saved games |

## Common conventions

Unless a document says otherwise:

- Integers are **little-endian**; `int32` is signed 32-bit.
- Strings are fixed-size, NUL-terminated fields in the Windows ANSI code page
  (Windows-1252 on Western systems). Bytes after the NUL are not guaranteed to be zero.
- Many files are compressed as a **raw DEFLATE stream** (RFC 1951, no zlib/gzip header).
  In Python: `zlib.decompress(data, -15)` to read,
  `zlib.compressobj(9, zlib.DEFLATED, -15)` to write.
- Paths are relative to the game folder. On modern Windows, files and registry values the game
  writes may be redirected by UAC virtualization (`VirtualStore`).

## Game versions

The documents are written for Age of Empires / The Rise of Rome on Windows. Where versions
differ, the document says so. Formats are checked against real files where possible; each
document states how it was verified.

## How this was made

The formats were **reverse-engineered**, mainly from the community source reconstruction
[dcostap/aoe1-decomp](https://github.com/dcostap/aoe1-decomp) (CC0), and checked against files
written by the game. The analysis and writing were **AI-assisted**, and reviewed and tested by
the author.

Corrections and test files from other game versions are welcome: please open an issue or a
pull request.

## Disclaimer

This project is not affiliated with or endorsed by Microsoft or Ensemble Studios.
Age of Empires is a trademark of Microsoft Corporation. No game files are included in this
repository.
