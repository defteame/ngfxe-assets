# Device content

What the emulated phones get from neither their firmware nor ngfxe's code, archived byte for byte with its provenance. A
scenario names this folder `{device-content}`; ngfxe's guard holds each archived file to the record of its folder. The
archived files are Nokia's software as Nokia distributed it, with no terms recorded ([`../NOTICE.md`](../NOTICE.md)).
This page and the records are MPL-2.0; the JAD attributes an `app.yaml` quotes (`jad_shared` and `jad_own`, Nokia's
certificate among them) are Nokia's.

## The functional covers' applications

`xpresson-shell-apps/` holds the software of Nokia's functional covers, Xpress-on shells with Java applications in their
memory. On first attach a cover installs *Cover browser*, which then installs the cover's other applications. No
firmware package holds them; ngfxe tests its cover models with them.

| Cover (`<cover>`) | Type | Fits | Installs, by slug | Archived here |
|---|---|---|---|---|
| Nokia Xpress-on Fun Shell (`cc-140d-fun-shell`) | CC-140D | `rh-37` (3220) | `cover-browser`, `wave-message`, `airexpress`, `swampracer` | — |
| Nokia Xpress-on RFID Reader Shell (`cc-197d-rfid-reader-shell`) | CC-197D | `npl-5` (5140) | `cover-browser`, `shortcut`, `recorddata` | — |
| Nokia NFC Shell (`cc-229d-nfc-shell`) | CC-229D | `rh-37` | `cover-browser`, `service-discovery` | — |
| Nokia NFC shell for Payment and Ticketing (`cc-239d-nfc-payment-shell`) | CC-239D | `rh-37` | `cover-browser`, `service-discovery` | — |
| Nokia Field Force NFC Shell (`cc-244d-field-force-nfc-shell`) | CC-244D | `npl-5` | `cover-browser`, `service-discovery` | — |
| Nokia Xpress-on GPS shell (`cc-70d-gps-shell`) | CC-70D | `npl-5` | `cover-browser`, `gps`, `travel-guide` | `gps`: GPS 1.0.28, Nokia's download, three language sets (a JAD and a JAR each) |

## Layout

```text
xpresson-shell-apps/<cover>/cover.yaml            the cover: its type, name, phones, functions and sources
xpresson-shell-apps/<cover>/apps/<app>/app.yaml   one application's record, its files among it
xpresson-shell-apps/<cover>/apps/<app>/original/  its files exactly as found: the JAD, the JAR
xpresson-shell-apps/<cover>/memory/               a whole memory image of the cover, where one is found
```

`<cover>` is the cover's product type and name in lower case with hyphens; `<app>` is a short slug of the application's
name. A phone is named by its type designator in lower case. Another kind of device content gets its own folder beside
`xpresson-shell-apps/`, laid out the same way.

## The rules

- Byte for byte. A file under `original/` or `memory/` is never rebuilt, re-zipped, re-signed or converted, nor are its
  line endings or manifest changed; `.gitattributes` keeps them binary. Two different copies of one application are
  two folders (`<app>`, `<app>-2`), each with its record.
- Provenance for every file, in the record of its folder: where it was found, the archive's copy with its timestamp, the
  date retrieved, its size and SHA-256.
- Facts only. The applications are read for facts: what they send and expect over `lcif`, their permissions and
  attributes. Decompiled code is never committed, here or in ngfxe. A record's statements carry ngfxe's
  [evidence tags](https://github.com/defteame/ngfxe/blob/main/CONTRIBUTING.md#evidence-tags).
- Documents stay out. A cover's guides and FCC records are Nokia's: recorded as sources by address and SHA-256,
  never committed.
- Downloads are untrusted. Each goes into a new, empty folder, and no request carries a person's identity.

## The records

Each record is YAML, in ngfxe's subset of it (the product catalog's: two-space indents, every string in double quotes,
a long one folded at 120 columns as a `>-` paragraph, `null` where there is nothing). A JSON Schema in ngfxe's
`schemas/` describes each:
[`ngfxe.device-content.cover-1.schema.json`](https://ngfxe.com/schemas/ngfxe.device-content.cover-1.schema.json) and
[`ngfxe.device-content.app-1.schema.json`](https://ngfxe.com/schemas/ngfxe.device-content.app-1.schema.json).

An archived file is named by the record of its folder: a file of `<cover>/apps/<app>/original/` by that application's
`app.yaml`, a file of `<cover>/memory/` by the cover's `cover.yaml`. ngfxe's checks refuse an archived file no record
names with its size and SHA-256, a file out of those places, a record not valid to its schema or named otherwise than
its folder, and a record not in its canonical form (`cargo xtask assets attribution` writes it so).

## `cover.yaml`

| Key | What |
|---|---|
| `id`, `type`, `name` | the folder's name, Nokia's product type (`CC-70D`), the cover's name |
| `fits` | the phones it fits, by type designator in lower case |
| `fcc_id` | its FCC ID, or `null` where none was found |
| `functions` | what it has: LEDs, a sensor, a reader, its own memory |
| `installs` | the applications it installs, by slug, as found |
| `evidence` | where each fact comes from, with its evidence tag |
| `sources` | each document read: `what`, `file`, `url`, `archived_url` (or `null`), `retrieved`, `size`, `sha256` |
| `memory` | where a memory image is archived, each file of `memory/`: `file`, `url`, `archived_url` (or `null`), `retrieved`, `size`, `sha256` |

## `app.yaml`

| Key | What |
|---|---|
| `name`, `slug`, `accessory` | the JAD's `MIDlet-Name`, its folder's name, its cover's folder's name |
| `role` | `cover-browser`, `application` or `game` |
| `vendor`, `version` | `MIDlet-Vendor` and `MIDlet-Version`; the vendor is whose the files are |
| `retrieved` | the date its files were fetched |
| `source` | `url`, the download that holds its files; `archived_url`, the archive's copy (or `null`); `how_found`, the search in a sentence |
| `files` | each file of `original/`: `name`, `kind` (`jad`, `jar` or `other`), `size`, `sha256`; a JAD's own attributes in `jad_own` |
| `jad_shared` | the attributes all its JADs share, verbatim and in their order |
| `facts` | what was read, with evidence tags: `signed`, the `certificate`, what it does over `lcif`, `notes` |

A file of `files` is a member of the download, found at `<url>!/<name>` (and `<archived_url>!/<name>`). A JAD's
attributes are lists of `name` and `value` pairs in the JAD's order, its own (`jad_own`) and those every JAD of the
application has alike (`jad_shared`), each value as written.
