# `scenario.inf` – scenario index cache (Age of Empires / The Rise of Rome)

`scenario\scenario.inf` is a **cache** of the scenario folder. For every scenario file
(`*.scn`, `*.scx`) it stores the file name, the file's modification time and a copy of the
scenario's small **uncompressed header**: the description text shown in the scenario lists and
the number of players. With it, the scenario selection screens don't have to open every scenario
file each time.

The file holds no data of its own. Deleting it is safe: the game rebuilds it from the scenario
files the next time it starts.

> Source: derived from [dcostap/aoe1-decomp](https://github.com/dcostap/aoe1-decomp)
> (a reconstruction of the Rise of Rome beta, July 1998), mainly `sceninfo.cpp`,
> `scenario.cpp`, `tscenaro.cpp` and `basegame.cpp`.
> **Verification:** checked against a real `scenario.inf` written by UPatch 1.2 (21,202 bytes,
> 42 entries: 26 `.scn`, then 16 `.scx`).
> - The example reader below parsed every byte with nothing left over.
> - Every entry has `header_size = description_size + 20`.
> - Names and descriptions decode as Windows-1252.
> - The `time` values are plausible file dates (2009–2019).
> - Two entries cached from broken scenario files show the cases described in 3.3 and 4.

---

## 1. When it is read and written

| When | What happens |
|---|---|
| Program start | `scenario\scenario.inf` is read, then immediately **refreshed** against the scenario folder (see 4). |
| Opening the scenario selection screens (single player, multiplayer setup) | Refreshed again. |
| Program exit | The whole file is **rewritten** from the in-memory list. |

The path is relative to the game folder (`scenario_dir` = `scenario\`). As with other files in
the game folder, Windows may redirect writes to `VirtualStore` when the game runs without
administrator rights under `Program Files`.

---

## 2. Compression

None. Unlike scenarios, saved games and `game%d.nfo`, `scenario.inf` is written and read with the
engine's *uncompressed* I/O functions and can be parsed directly.

---

## 3. Layout

All integers are **32-bit little-endian, signed**. Strings are in the Windows ANSI code page
(Windows-1252 on Western systems).

### 3.1 File

| Offset | Type | Field | Notes |
|---|---|---|---|
| 0 | `int32` | `scenario_num` | number of entries |
| 4 | `Entry[scenario_num]` | entries | variable size, see 3.2 |

There is no magic number or version field.

### 3.2 Entry

| Size | Type | Field | Notes |
|---|---|---|---|
| 4 | `int32` | `time` | modification time of the scenario file, Unix time (seconds since 1970, UTC) |
| 260 | `char[260]` | `name` | file name **without** directory, e.g. `Mein Szenario.scx`; NUL-terminated |
| var. | `Header` | scenario header | see 3.3 |

### 3.3 Scenario header

This is the same structure that every `.scn` / `.scx` file stores **uncompressed** right after
its 4-byte version string (`"1.xx"`), in front of the compressed scenario body. `scenario.inf`
keeps a copy of it.

| Size | Type | Field | Notes |
|---|---|---|---|
| 4 | `int32` | `header_size` | size of the header **after** this field (see below); **ignored when reading** |
| 4 | `int32` | `header_version` | the editor writes `2`; the cache copies whatever the scenario file contains, unchecked (see 4) |
| 4 | `int32` | `timestamp` | only if `header_version >= 2`. Called `checksum` in the source, but it is `time()` at the moment the scenario was saved in the editor |
| 4 | `int32` | `description_size` | length of the description **including** its NUL; `0` = no description. An empty description is also stored as `1` (just the NUL); both occur in real files |
| `description_size` | `char[]` | `description` | scenario description (the text shown when selecting a scenario) |
| 4 | `int32` | `any_sp_victory` | 1 if any active player has single-player victory conditions set, else 0 |
| 4 | `int32` | `active_player_count` | number of active players in the scenario (1–16) |

When writing, the game sets `header_size = description_size + 12 + 8`. That is the version,
timestamp and description-size fields, the description, and the two trailing fields. The 12 is
counted even for `header_version < 2`, where the timestamp field is absent, so for such old
headers the value is 4 too high. Readers should not rely on it; the game itself parses the header
field by field.

`description_size` is not copied either. It is recomputed as `strlen(description) + 1`, so a
description containing an embedded NUL is cut off there when the cache is written.

The two trailing fields are read only if the description could be allocated. In practice they are
always present.

### 3.4 How the game uses the header fields

The scenario lists show `description` as the scenario's text and build the player-count label
from the two trailing fields:

- `any_sp_victory = 0` and `active_player_count >= 3` → shown as a range, `2 - N` players;
- otherwise → a fixed number, `N` players.

---

## 4. Refresh logic

Each refresh (`reload_scenarios`) rebuilds the list from the folder contents:

1. Enumerate `scenario\*.scn`, then `scenario\*.scx`, in the order the file system returns them.
   This order becomes the order of the entries in the file.
2. For each file, look for an entry with the **same name** (case-sensitive comparison):
   - found **and** the file's modification time is **not newer** than the stored `time` → keep the
     stored header;
   - otherwise → open the file, skip its 4-byte version string, read the header, and store the
     file's current modification time.
3. Entries whose file no longer exists are dropped.

Consequences:

- **Replacing a scenario with a file of the same name and an older or equal timestamp keeps the
  old cached header.** Copy tools, archive extractors and sync programs often preserve the
  original modification time, so the list can keep showing the old description and player count.
  Fix: touch the file (update its modification time) or delete `scenario.inf`.
- Renaming a file, even only its case, creates a new entry.
- The version string of the scenario file is not checked during a refresh, and neither are the
  header values. A damaged or non-scenario file named `*.scn` / `*.scx` is parsed as if it were a
  scenario, and whatever its first bytes contain is cached and written back at exit. The real
  sample has two such entries, both Windows Explorer copies (`… - Kopie.scx`):
  - one with `header_version = 1227180735`, a garbage timestamp, no description, and garbage
    `any_sp_victory` and `active_player_count` values;
  - one with `header_version = -1`, so its entry has **no timestamp field** at all, and
    `active_player_count = 0`.

  Readers must therefore handle both header shapes, and should treat out-of-range values as
  "unknown" rather than errors.

---

## 5. Known bugs

**Empty folder keeps stale entries.** If the scenario folder contains no `.scn` or `.scx` files
at all, the refresh returns early without touching the list. The previously cached entries
remain, are shown in the menus, and are written back at exit.

**Unreadable scenario file → crash at exit.** If a scenario file is new or changed but cannot be
opened during a refresh (for example, locked by another program or no read permission), its entry
is created with **no header**. The selection screens tolerate that, but at program exit the save
routine writes every entry's header without checking it: an access violation while the game shuts
down. The game then also never writes a new `scenario.inf`.

---

## 6. Example reader (Python 3)

```python
import struct, sys, datetime

def read_scenario_inf(path):
    d = open(path, "rb").read()
    p = 0

    def i32():
        nonlocal p
        v = struct.unpack_from("<i", d, p)[0]
        p += 4
        return v

    def cstr(raw):
        return raw.split(b"\0", 1)[0].decode("cp1252")

    entries = []
    for _ in range(i32()):
        e = {"time": i32()}
        e["mtime_utc"] = datetime.datetime.fromtimestamp(e["time"], datetime.timezone.utc).isoformat()
        e["name"] = cstr(d[p:p + 260]); p += 260

        e["header_size"] = i32()
        e["header_version"] = i32()
        e["timestamp"] = i32() if e["header_version"] >= 2 else None
        n = i32()
        e["description"] = cstr(d[p:p + n]) if n > 0 else ""
        p += max(n, 0)
        e["any_sp_victory"] = i32()
        e["active_player_count"] = i32()
        entries.append(e)

    if p != len(d):
        print("warning: %d trailing bytes" % (len(d) - p), file=sys.stderr)
    return entries

if __name__ == "__main__":
    for e in read_scenario_inf(sys.argv[1]):
        print("%-40s %s  players=%d  sp_victory=%d" %
              (e["name"], e["mtime_utc"], e["active_player_count"], e["any_sp_victory"]))
```

The same header parser (from `header_size` on) reads the uncompressed header at offset 4 of any
`.scn` / `.scx` file.

---

## 7. Quick reference

```
int32 scenario_num
scenario_num × {
  int32     time                  // file mtime, Unix seconds
  char[260] name                  // file name only
  int32     header_size           // ignored on read
  int32     header_version        // 2
  int32     timestamp             // only if header_version >= 2
  int32     description_size      // incl. NUL, 0 = none
  char      description[description_size]
  int32     any_sp_victory
  int32     active_player_count
}
```
