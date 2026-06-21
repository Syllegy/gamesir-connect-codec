# Known issues

## GameSir Connect can't re-import its own exported profiles (multi-paddle pads)

**Summary.** GameSir Connect exports a profile to a `GAMESIR:` share code that its
**own importer then rejects** with *"invalid profile contents."* It affects
controllers whose profiles use buttons/fields outside the app's base profile
template — confirmed on the **GameSir G7 Pro** (`G7ProCE`), whose two upper back
paddles are stored as `FL2` / `FR2`.

This is an app bug, **not** a problem with this codec: the codec decodes and
re-encodes the payload faithfully (verified by byte-exact round-trips). The app's
*importer* is the strict party.

### Reproduce with only the official app (no tools needed)

1. On a G7 Pro, map the two **upper** back paddles (L5 / R5) to anything.
2. **Export** the profile (copy the `GAMESIR:…` share code).
3. Select a different profile slot and **Import** that code.
4. → **"invalid profile contents."**

Importing the *same* code into yet another slot fails identically — ruling out
clipboard/copy corruption. The failure is deterministic and content-driven.

### Root cause

The app handles "a field that isn't in its base profile template" in two opposite
ways:

| Step   | Function             | Behavior on a field missing from the template            |
|--------|----------------------|----------------------------------------------------------|
| Export | `buildDiff`          | **keeps** it → `FL2`/`FR2` get written into the code      |
| Import | `validateDiffStrict` | **rejects** it → `DiffUnknownField` → "invalid contents"  |

The base template the importer validates against (the `fc` object literal in the
share-code module) defines 29 buttons — the standard set plus `FL1`/`FR1` and nine
generic `Ext1`–`Ext9` slots — but **no `FL2`/`FR2`**. The app even ships a separate
template that *does* include `FL2`/`FR2`; the share-code path simply doesn't use
it. The same applies to `Sticks.*.advanceMap.antiJitter`.

Net: the exporter writes `FL2`/`FR2`/`antiJitter`, and the importer throws them out.

### Suggested fix (for GameSir)

Validate imports against the same device-aware default model the export diffs
against — or have `validateDiffStrict` tolerate known device fields — so the app
can read the codes it writes.

### Workaround (this tool)

`encode --importable` strips exactly the fields the importer rejects and lists them
so you can re-add them by hand in the app after importing:

```
$ python gamesir_codec.py encode profile.json --importable -o code.txt
note: stripped 4 field(s) the app's importer would reject (re-add them in-app):
  - KeyProfiles.FL2
  - KeyProfiles.FR2
  - Sticks.Left.advanceMap.antiJitter
  - Sticks.Right.advanceMap.antiJitter
```

The base template used for the filter is bundled as
[`base_model.json`](base_model.json).
