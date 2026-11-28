# `game%d.nfo` – player profile file (Age of Empires / The Rise of Rome)

`game0.nfo` (or `game1.nfo`, …) in the game folder stores the **player profiles** shown on the
"Enter name" screen, and each profile's **campaign progress**: which campaigns were started,
which scenario of each is selected, and which scenarios are completed or unlocked.

It holds nothing else: no settings (those live in the registry), no saved games, no
statistics, no AI learning data (`learn\`).

> Source: derived from [dcostap/aoe1-decomp](https://github.com/dcostap/aoe1-decomp)
> (a reconstruction of the Rise of Rome beta, July 1998), mainly `gameinfo.cpp`,
> `basegame.cpp`, `rge_fio.cpp` and `campaign.cpp`.
> **Verification:** checked against two real files written by UPatch 1.2:
> - one with an empty profile list (12 bytes on disk);
> - one with one profile and 16 campaigns (1,686 bytes, 4,659 decompressed).
>
> The example reader below parsed both with nothing left over, and the second matches the size
> formula in 3.4 exactly. That file also shows leftover bytes after the names' NUL and the
> load-path bug described in section 4.

---

## 1. Which file is used

At startup (`RGE_Base_Game::setup`):

1. The game reads the DWORD **`Game File Number`** from its machine registry key,
   `HKEY_LOCAL_MACHINE\Software\Microsoft\Games\Age of Empires\1.00`. A 32-bit game on 64-bit
   Windows sees this under `HKLM\SOFTWARE\WOW6432Node\…`. Without administrator rights, Windows
   registry virtualization may redirect it to
   `HKCU\Software\Classes\VirtualStore\MACHINE\…`.
2. If the value exists (≥ 0), it loads `game<N>.nfo`.
3. If not, it looks for the first `game<N>.nfo` (N = 0 … 9998) that does **not** exist, stores N
   in the registry, and uses that name (the file is then created on exit).

The path is relative, i.e. the game's working directory (the game folder). If the game folder
is under `Program Files` and the game runs without administrator rights, Windows file
virtualization may store the file under
`%LOCALAPPDATA%\VirtualStore\Program Files (x86)\…` instead.

The file is **read once at startup** and **written once at program exit**
(`RGE_Base_Game::shutdown`). It is written only if `Game File Number` is readable at that point.
Changes made while the game runs only reach the disk when the game exits normally; a crash loses
them.

---

## 2. Compression

The whole file is a single **raw DEFLATE stream** (RFC 1951; no zlib or gzip header, no
checksum). This is the same scheme as scenarios and saved games (`rge_open` / `rge_read` /
`rge_write` with compression enabled). There is no uncompressed header; the version marker below
is inside the compressed data.

```python
import zlib

data = zlib.decompress(open("game0.nfo", "rb").read(), -15)   # -15 = raw DEFLATE

co = zlib.compressobj(9, zlib.DEFLATED, -15)                    # not zlib.compress(): that adds a header
packed = co.compress(data) + co.flush()
```

---

## 3. Layout (decompressed)

All integers are **32-bit little-endian, signed**. Strings are **fixed 255-byte fields**,
NUL-terminated, in the Windows ANSI code page (Windows-1252 on Western systems).

### 3.1 File

| Offset | Type | Field | Notes |
|---|---|---|---|
| 0 | `char[4]` | version marker | `"1.00"` (`31 2E 30 30`, `0x30302E31` as an int) |
| 4 | `int32` | `current_person` | index of the selected profile, −1 = none |
| 8 | `int32` | `people_num` | number of profiles |
| 12 | `Person[people_num]` | profiles | variable size, see 3.2 |

If the marker does not match, the game ignores the file completely: no profiles, nothing
selected. At exit it is **overwritten** with the current (possibly empty) state.

### 3.2 Person (one profile)

| Size | Type | Field | Notes |
|---|---|---|---|
| 255 | `char[255]` | `name` | profile name as typed |
| 4 | `int32` | `current_campaign` | index into this person's campaign list, −1 = none |
| 4 | `int32` | `campaign_info_num` | number of campaign entries |
| var. | `Campaign[campaign_info_num]` | campaign progress | see 3.3 |

### 3.3 Campaign (progress of one person in one campaign)

| Size | Type | Field | Notes |
|---|---|---|---|
| 255 | `char[255]` | `name` | campaign name **as stored inside the campaign file** (its header, not the file name) |
| 4 | `int32` | `current_scenario` | selected scenario, −1 = none |
| 4 | `int32` | `scenario_num` | number of status bytes that follow |
| 4 | `int32` | `last_scenario` | highest unlocked scenario index |
| `scenario_num` | `uint8[]` | scenario status | one byte per scenario, present only if `scenario_num > 0` |

Note the order on disk: `current_scenario`, `scenario_num`, `last_scenario`. In memory there is
a pointer between the last two; it is not written.

Scenario status values:

| Value | Meaning |
|---|---|
| 0 | locked |
| 1 | completed |
| 2 | available (unlocked, not yet completed) |

A campaign entry is added to a person the first time that campaign is selected. It starts with
`current_scenario = 0`, `last_scenario = 0`, all statuses 0 except `status[0] = 2`.

### 3.4 Size

Total decompressed size = `12 + Σ_persons (263 + Σ_campaigns (267 + scenario_num))` bytes.
The file contains no trailing data.

---

## 4. Behaviour worth knowing

**Completing a scenario** (`notify_of_scenario_complete`):

1. `status[current_scenario] = 1`;
2. `last_scenario = max(last_scenario, current_scenario + 1)`, limited to `scenario_num − 1`;
3. `status[last_scenario] = 2`.

**Selecting a scenario** is allowed only if its status is not 0, and never beyond
`last_scenario`.

**Matching campaigns on load:** each campaign entry is linked to a campaign file in the
campaign folder (`campaign\*.cpn` and `*.cpx`) by comparing names (case-sensitive `strcmp`).
Entries without a matching file are kept and written back unchanged, so progress survives a
campaign file being removed temporarily.

**Changed scenario count:** if the matching campaign file now has a different number of
scenarios, the game adjusts `scenario_num`, `last_scenario` and `current_scenario` to the new
count.

> **Bug (load path):** when the campaign file has **more** scenarios than the stored entry, the
> loading constructor raises `scenario_num` but does **not** enlarge the status array. Later
> accesses to the new scenarios read and write past the end of a heap block. The separate
> `rehook_campaigns` function (called when campaigns are rescanned) handles this case
> correctly. Editing `scenario_num` or replacing a campaign file with a longer version of the
> same name can therefore corrupt memory.
>
> At exit, the save routine writes `scenario_num` status bytes from the old, shorter block, so
> unrelated heap data ends up in the file. The real sample shows this: one campaign entry has 26
> status bytes, of which only the first 8 are valid. Bytes 8–25 hold `17, 0, 0, 0, 17, 0, 0, 0, 2,
> 0, …, 33, 0`, including values that are no status at all. Readers should treat status values
> other than 0–2 as corrupt; tools can repair such an entry by setting those bytes to 0.

**Unused bytes:** names are copied with `strcpy` into a 256-byte buffer, and 255 bytes are
written. The bytes after the terminating NUL are not cleared and can contain leftover data.
Readers must stop at the first NUL; writers should pad with zeros.

**What else uses the profile:** the **current profile's name** is used elsewhere as a key, for
example for AI learn files (`learn\<scenario><name>.<n>`, `learn\<name>.uh`) and AI logs
(`AILog\<name>.log`). Renaming a profile in this file detaches it from those files.

Removing a profile in the game only drops it from the in-memory list, and the file is rewritten
at exit. No other files are deleted, so the profile's learn files stay in `learn\` and are picked
up again by a new profile with the same name.

---

## 5. Example reader (Python 3)

```python
import struct, sys, zlib

def read_nfo(path):
    d = zlib.decompress(open(path, "rb").read(), -15)
    if d[:4] != b"1.00":
        raise ValueError("unknown version marker %r" % d[:4])
    p = 4

    def i32():
        nonlocal p
        v = struct.unpack_from("<i", d, p)[0]
        p += 4
        return v

    def name():
        nonlocal p
        s = d[p:p + 255]
        p += 255
        return s.split(b"\0", 1)[0].decode("cp1252")

    info = {"current_person": i32(), "people": []}
    for _ in range(i32()):
        person = {"name": name(), "current_campaign": i32(), "campaigns": []}
        for _ in range(i32()):
            camp = {"name": name(), "current_scenario": i32()}
            n = i32()
            camp["last_scenario"] = i32()
            camp["status"] = list(d[p:p + n]) if n > 0 else []
            p += max(n, 0)
            person["campaigns"].append(camp)
        info["people"].append(person)
    if p != len(d):
        print("warning: %d trailing bytes" % (len(d) - p), file=sys.stderr)
    return info

if __name__ == "__main__":
    import json
    print(json.dumps(read_nfo(sys.argv[1]), indent=2, ensure_ascii=False))
```

Writing is the same in reverse: names padded to 255 bytes with zeros, the three campaign
integers in the order `current_scenario`, `scenario_num`, `last_scenario`, and the result
compressed as raw DEFLATE. Edit the file only while the game is closed; the game overwrites it on
exit.

---

## 6. Quick reference

```
raw DEFLATE {
  char[4]  "1.00"
  int32    current_person
  int32    people_num
  people_num × {
    char[255] name
    int32     current_campaign
    int32     campaign_info_num
    campaign_info_num × {
      char[255] campaign_name
      int32     current_scenario
      int32     scenario_num
      int32     last_scenario
      uint8     status[scenario_num]      // 0 locked, 1 completed, 2 available
    }
  }
}
```
