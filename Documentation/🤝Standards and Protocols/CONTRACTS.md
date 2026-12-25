# Contracts: INSTRUMENT.Distortion

Every entry, one by one: [Command tables](COMMAND-TABLES.md).

← [Repo README](../../README.md)

Paths that start with `_komand/` or name another stack are in the parent repository or in the APK.audio tree. Line numbers are as of this page.

## `thing.json` (authored)

| Field | Value here |
|---|---|
| `family` | `Distortion` |
| `folder` | `INSTRUMENT.Distortion` |
| `roles` | inputs, metering, monitoring, source |
| `about` | Audio analysers: a generator, distortion and level meters, and a scope view. |

Read by `_komand/family_sdk_docs.py` (`_komand/family_sdk_docs.py:391`) and by WEB.OsApi at `/api/instrument/families`.

## Family entry in the parent `manifest.json`

- `tab` = `9_Distortion`. The leading digit fixes the port lane (`_komand/generate_device_apis.py:159`).
- `bim.models`: 3 keys that map a model name to a BIM part.

## `<Model>.gui` (model record)

Schema: `_komand/schemas/gui.schema.json`. Required: `model`, `manufacturer`, `type`, `notes`. Keys used in this family: `model`, `manufacturer`, `type`, `notes`, `vocabulary`.
`manufacturer`, `type` and `notes` must agree with `_komand/knownDevices.json` (`_komand/generate_device_apis.py:75`).

## `<Model>.komand` (command table)

Schema: `_komand/schemas/komand.schema.json` and `command.schema.json`. Top level: `model`, `family`, `set`, `do`, `rig`, `nab`.
Each command: `scpi`, `description`; optional `scpiFast`, `arg`, `args`, `returns`, `group`, `subsystem`, `notes`, `unverified`, `alias_of`, `retired`, `retired_because`, `model_only`, `utopia`.
The AUDIO.komand agent loads the file (`AUDIO.komand/src/repository.rs:121`).

| Table | set | do | rig | nab | unverified | retired |
|---|---:|---:|---:|---:|---:|---:|
| Porta_one | 670 | 45 | 0 | 289 | 969 | 0 |

## `<Model>.api.json` (generated)

Top level: `api_version`, `model`, `family`, `manufacturer`, `notes`, `inherited_from`, `service`, `transport`, `verb_mapping`, `summary`, `endpoints`. Do not edit it.

| Model | Port | Commands from | get | set | nab | rig | do |
|---|---:|---|---:|---:|---:|---:|---:|
| HP_8903B | 15900 | `Porta_one` | 288 | 670 | 289 | 0 | 45 |
| Porta_one | 15901 | own table | 288 | 670 | 289 | 0 | 45 |

The port is `15000 + 9 * 100 + model index` (`_komand/generate_device_apis.py:115`). It is an address in the specification. No per-model process listens on it.

### HTTP (served by WEB.OsApi)

- `GET /api/instrument/api?model=<Model>&family=Distortion`: the whole command surface.
- `GET /api/instrument/Distortion/<Model>`, `…/<verb>/<command>`, `…/health`: descriptions only.
- `GET /api/instrument/status?protocol=visa&resource=…`: one discovered box and its write topic.
- `POST /api/instrument/send`: one SCPI command; the reply returns in the response.
- Each `api.json` also names `/ws/instrument/Distortion/<Model>` and `/run/apk/instruments/Distortion.<Model>.sock` (`_komand/generate_device_apis.py:195`).

### Instrument transport (outbound)

VISA resource templates for LAN, raw socket, HiSLIP, GPIB, USB and serial. Socket ports: raw SCPI 5025, HiSLIP 4880, VXI-11 111, telnet 5024 (`_komand/generate_device_apis.py:138`).

## Bus (MQTT)

| Topic | Direction | Retained | Payload |
|---|---|---|---|
| `APK.audio/Gui/Komands/Distortion/<Command>` | in | no | `{"command": …}` or a control value |
| `<control>/config` | in | as the panel sends it | `komand_handler`: `enable`, `komand_type`, `command`, `model`, `input_name`, `target` |
| `APK.audio/System/Protocols/visa/Device/Distortion/<Model>/<Dev>/Write` | out to the box | no | SCPI text |
| `…/<Dev>/Reading/<command>` | out | yes | the split reply |
| `APK.audio/System/Gui/Panels/<device>` | out | yes | the stamped panel |

KOMAND never acts on a retained publish (`AUDIO.komand/src/mqtt.rs:10`). The device root is defined at `PLUGIN.VISA/SRC/src/bus_topics.rs:28`. Panels are published at `ORCHESTRATOR.hunter.VISA/src/instruments/present.rs:183`.

## Panel files (`gui/`)

Files: `Distortion.cad.json`, `Distortion.dxf`, `Distortion.json`, `Distortion.probe.json`.

- `Distortion.json`: an OCA-style tree (`OcaBin`, `OcaBlock`, fields). The orchestrator stamps it once per device.
- `.cad.json`, `.probe.json`, `.dxf`: the drawing, its probe points and the DXF export.
- Commands that the panel files name: `Reset_Device`, `Set_Input`, `Set_Mode`.

The panels and tables come from the BIM part (ROAD-3565). `generate_panels.py --check` in DATABASE.server.BIM compares them.

## Checks

- `python3 _komand/generate_device_apis.py --check`
- `python3 _komand/family_sdk_docs.py --check Distortion`
- `_komand/check.sh` runs all checks of the library.

## External standards

- SCPI-99: header paths, short forms and the `;` path rule (`_komand/scpi_paths.py`).
- IEEE 488.2: common commands such as `*IDN?`; `*IDN?` goes last in a stacked message.
- VISA resource strings for LAN, GPIB, USB and serial.

## Model folders

A model is a folder that holds `<Model>.gui`. This family has 2. Every folder has `<Model>.gui` and `<Model>.api.json`; the table lists the other files.

| Model | Other files |
|---|---|
| `Porta_one` | `Porta_one.komand`, `Porta_one.scpi.json`, `SOURCES.md`, `commands_tree.md` |

`<Model>.scpi.json` is the SCPI tree of the model (`_komand/schemas/scpi.schema.json`, checked by `_komand/scpi_paths.py`). Keys used here: `manual`, `model`, `native`, `optional`, `roots`, `spellings`, `unresolved`.

## Argument and reply vocabulary of the command tables

- `arg` / `args` keys: `default`, `kind`, `unit`, `values`.
- argument `kind` values: `bool`, `enum`, `integer`, `numeric`, `unknown`.
- `returns` keys: `count`, `fields`, `separator`, `type`, `unit`; `returns.type` values: `BLOCK`, `BOOL`, `CRD`, `ERROR`, `NR1`, `NR3`.
- `utopia` marks (the `UTOPIA` stacked read, `_komand/generate_device_apis.py:450`): none.

## Panel field contract

Keys and values that the files in `gui/` carry, with the line of the first use in that file. The reader column names one place in the code that uses the key.

### `gui/Distortion.cad.json` (293 lines)

- Widget `type`: `OcaBin` :3, `OcaTable` :12.
- Bus topics: `APK.audio/Gui/CaptureDrawing/Distortion/groups` :100 (and 4 more under `APK.audio/Gui/CaptureDrawing/Distortion/`); `APK.audio/System/CapturePoints/Distortion/<serial>/<terminal>` :72 (and 3 more under `APK.audio/System/CapturePoints/Distortion/`).

### `gui/Distortion.json` (313 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :15, `OcaSeparator` :305, `_GuiActuator` :55, `_GuiButtonToggle` :156, `_GuiDropDownOption` :33, `_TextInput` :100.
- `komand_type`: `do` :29, `set` :32.
- `sub_path`: `Distortion` :2.
- `command`: `Reset_Device` :262, `Set_Input` :228, `Set_Mode` :81.
- `input_name`: `state` :199, `value` :82.

### `gui/Distortion.probe.json` (145 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :12, `OcaTable` :36, `_GuiSweepStatus` :22.
- HTTP endpoints: `/api/discovery/sweep` :27, `/api/poke` :62.
- Bus topics: `APK.audio/Gui/CapturePoints/Distortion` :40; `APK.audio/System/CapturePoints/Distortion/<serial>/<terminal>` :120 (and 3 more under `APK.audio/System/CapturePoints/Distortion/`); `APK.audio/System/CapturePoints/Poke` :63; `APK.audio/System/CapturePoints/Sweep` :26.

| Key | First use | A reader |
|---|---|---|
| `command` | `gui/Distortion.json:81` | `AUDIO.komand/src/models.rs:31` |
| `converter` | `gui/Distortion.json:83` | `AUDIO.komand/src/models.rs:35` |
| `enable` | `gui/Distortion.json:78` | `AUDIO.komand/src/models.rs:25` |
| `endpoint` | `gui/Distortion.probe.json:27` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/special/SweepStatus/SweepStatus.jsx:44` |
| `input_name` | `gui/Distortion.json:82` | `AUDIO.komand/src/models.rs:33` |
| `komand_handler` | `gui/Distortion.json:77` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/MqttProvider.jsx:82` |
| `komand_type` | `gui/Distortion.json:79` | `AUDIO.komand/src/models.rs:27` |
| `poke` | `gui/Distortion.probe.json:61` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:168` |
| `refresh` | `gui/Distortion.cad.json:90` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:196` |
| `source` | `gui/Distortion.cad.json:91` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaSchematicRail.jsx:36` |
| `stream` | `gui/Distortion.probe.json:63` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:409` |
| `sub_path` | `gui/Distortion.json:80` | `AUDIO.komand/src/models.rs:29` |

## Audit coverage

Read (2026-12-24): `thing.json`, this page, and the parent library's Python tools, Rust crate and schemas. The 1 command table(s), the files in `gui/` and the `.scpi.json` files were analysed by script (keys, counts, values, line numbers), not read line by line; samples were read by eye. `<Model>.gui` and `api.json` files: counts and keys by script, a sample read. Not read: `README.md` (generated), `commands_tree.md`, most `SOURCES.md`, `.dxf` drawings and any spreadsheet.
