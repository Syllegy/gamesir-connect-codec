# The `GAMESIR:` share-code format

Reverse-engineered from the GameSir Connect desktop app (an Electron app; the
logic lives in `resources/app.asar`). Documented here so the format outlives any
single app version.

## Pipeline

Encoding a profile to a share code:

```
profile JSON
  --> JSON.stringify
  --> gzip                       (Node zlib.gzipSync)
  --> base64                     (ascii string `a`)
  --> AES-256-CBC encrypt(a)     (Node legacy createCipher, see "Key" below)
  --> hex                        (intermediate)
  --> bytes --> base64
  --> "GAMESIR:" + that base64
```

Decoding reverses it:

```
strip "GAMESIR:" prefix
  --> base64 decode  --> ciphertext bytes
  --> AES-256-CBC decrypt        --> base64 string `a`
  --> base64 decode  --> gzip bytes
  --> gunzip         --> JSON
```

Net effect (the intermediate hex round-trips to the same bytes):

```
GAMESIR: + base64( AES-256-CBC( base64( gzip( JSON ) ) ) )
```

## Cipher &amp; key

The app uses Node's **legacy** `crypto.createCipher('aes-256-cbc', password)` /
`createDecipher(...)`. That API derives the key and IV from a password string
using OpenSSL's `EVP_BytesToKey`:

- hash: **MD5**
- salt: **none**
- iterations: **1**
- output: 48 bytes → `key = bytes[0:32]`, `iv = bytes[32:48]`

```
D_1 = MD5(password)
D_2 = MD5(D_1 + password)
D_3 = MD5(D_2 + password)
key || iv = (D_1 || D_2 || D_3)[:48]
```

- **password:** `SZHJC` — hardcoded in the app as the default and never
  overridden per product, so the same key is used for every controller the app
  supports.
- **prefix:** `GAMESIR:`
- padding: PKCS#7 (AES-CBC block padding)

Because there is no random salt or IV, encoding is deterministic: the same
profile always produces the same code.

## Packet

The decrypted, decompressed payload is JSON:

| field         | meaning                                                        |
|---------------|----------------------------------------------------------------|
| `v`           | schema version (currently `1`)                                 |
| `appVer`      | app version that exported it, e.g. `"1.11.3"`                  |
| `productType` | controller model id, e.g. `"G7ProCE"` (import compatibility gate) |
| `ts`          | export timestamp, ms since epoch                               |
| `diff`        | sparse overlay of settings that differ from the default profile |

On import the app validates `v`, checks `productType` against the connected
controller, then deep-merges `diff` onto that controller's default profile.

## `diff` contents (observed on the G7 Pro)

- `ProfileName`
- `BasicInfo.motor` (rumble), `BasicInfo.extend` (e.g. `stickResolution`, report rate)
- `KeyProfiles.<BUTTON>.key` — remaps: `keyType` ∈ `Self` / `Mapped` / `Keyboard`,
  plus `keyName` / `mapKeys`
- `KeyProfiles.<L2|R2>.hairTrigger` + trigger `curve`
- `Sticks.<Left|Right>` — `rawEnabled`, `deadzone.beginDeadzone` (≈ value ÷ 10 = %),
  `curve.points`, `advanceMap`

Field names and value scales mirror the app's internal Vuex model; treat this
list as illustrative rather than exhaustive.

## Import validation (and an app bug)

On import, the app runs `validateDiffStrict(defaultModel, diff)`: every key in the
diff must exist in the default-profile model (recursively, with a matching JS
type), or it throws `DiffUnknownField`. Export, however, uses `buildDiff`, which
**keeps** keys that are in your live profile but not in the default model.

Those two policies disagree, and the default model the share-code path uses (the
`fc` literal) omits some real device fields — notably the G7 Pro's upper paddles
`FL2`/`FR2` and `Sticks.*.advanceMap.antiJitter`. The result: the app exports
codes its own importer rejects as *"invalid profile contents."* See
[KNOWN_ISSUES.md](KNOWN_ISSUES.md); `encode --importable` filters a diff down to
what the importer accepts.
