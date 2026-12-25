# Contracts kept by EDITORS.AdapterBuddy

Line numbers are from the tree at the time of writing.

## The CAD block bridge: `cad.like.audio/host@1`

The schema is in EDITORS.CAD.Like.audio `contract/host@1/`. The client is the vendored `vendor/apk-softapp/apk-softapp.js`. It posts to `location.origin` only, and takes messages from `window.parent` only.

| Item | Value | Kept at |
|---|---|---|
| Block type | `adapter` | `js/adapterHost.js:11` |
| Host link | `connectHost` | `js/adapterHost.js:20` |
| Block fields | `type`, `id`, `name`, `partNumber`, `category`, `passiveOrActive`, `inFormat`, `outFormat`, `attenuationDb`, `pinMap[{fromPin,toPin,status,signal}]`, optional `bimId` | `js/adapterModel.js` |
| Editor sends | `editorReady`, `blockChanged`, `blockSave`, `editorClose` | `vendor/apk-softapp/apk-softapp.js:277` |
| Editor receives | `load`, `request` | `vendor/apk-softapp/apk-softapp.js:257` |

## App declaration (`describe`)

Declared with `APKSoftapp.describe()` at `js/adapterApp.js:42`. The `?` button (F1) shows these lists in the page.

### Inputs

| Name | From | Line |
|---|---|---|
| Adapter block | the CAD (when opened from a drawing), or Open Model: an adapter .ifc (this editor's twin or a BIM adapter part) or block .json | 46 |
| Interface Map | the bus: retained Gui/Interfaces/Map/Interfaces panel (format suggestions only) | 47 |

### Outputs

| Name | To | Line |
|---|---|---|
| Adapter block | the CAD on Save & Return and live on every edit; outside the CAD Save Model writes adapter_<name>.json AND adapter_<name>.ifc (IFC4X3_ADD2: IfcCableFittingType TRANSITION or IfcCommunicationsApplianceType TRANSITIONCOMPONENT, two ports) | 50 |

### Controls

| Name | How | Line |
|---|---|---|
| Open Model | pick an adapter .ifc or block .json to edit | 53 |
| Save & Return | send the block to the CAD; standalone, Save Model: the .json and its .ifc twin | 54 |
| Name / Part / Category / Active / In / Out / Attenuation | type or pick; the drawing updates as you type | 55 |
| + Add Pin Mapping | adds a pin row; edit From / To / Signal / Status in the table, delete with its row button | 56 |
| Close (x) | closes the editor inside the CAD | 57 |

Problem codes from `contracts/problems/problems.json`: `bad_json`, `bad_input`, `file_unreadable`, `not_in_cad`, `bus_missing`, `save_failed`.

## Files

- `adapter_<name>.json`: the native block, from `AdapterModel.toBlock()`.
- `adapter_<name>.ifc`: IFC4X3_ADD2 twin. An active adapter is `IfcCommunicationsApplianceType` TRANSITIONCOMPONENT. A passive adapter is `IfcCableFittingType` TRANSITION.

The IFC code is `js/adapterIfc.js`. It follows ISO 16739-1:2024 (IFC4X3_ADD2) as ISO 10303-21 text.

## Bus

Reads the retained `Gui/Interfaces/Map/Interfaces` panel through `APKSoftapp.interfaces()`. It publishes no topic of its own.

## Shared web files (vendored)

| File | What it gives |
|---|---|
| `vendor/apk-contracts/` | `window.APKContracts`: topic builders, presence rule, problem catalogue, design tokens |
| `vendor/apk-softapp/apk-softapp.js` | `window.APKSoftapp`: host bridge, `describe`, problem cards, `saveModel`, `openModel`, `discovered` |
| `vendor/apk-table/` | `window.APKTable`: every table on the page |
| `/FrontEnd/shared/apk-bus.js` | `window.APKBus`, from the portal, not vendored |

The copies are generated. Do not edit them here. The source is `shared/` in the APK.audio monorepo.

## Exported functions and classes

| Name | Kind | Kept at | What the source says |
|---|---|---|---|
| `AdapterApp` | class | `js/adapterApp.js:12` |  |
| `EDITOR` | const | `js/adapterHost.js:10` |  |
| `BLOCK_TYPE` | const | `js/adapterHost.js:11` |  |
| `saveMeta(model)` | function | `js/adapterHost.js:14` | What Save sends along: the CAD names the block, standalone it is the file name. |
| `connectAdapterHost(S, model, { onLoaded, notice } = {})` | function | `js/adapterHost.js:19` | One host@1 link for one AdapterModel. |
| `interfaceFamilies(rows)` | function | `js/adapterHost.js:34` | Format suggestions: the Interfaces table's families ("3 Audio" → "Audio"), unique, in table order. |
| `saveAdapter(S, host, model)` | function | `js/adapterHost.js:48` | Save: inside the CAD the block goes back (Save & Return). |
| `openAdapter(S, model, opts = {})` | function | `js/adapterHost.js:56` | Open Model: an adapter .ifc (this editor's twin, or a BIM adapter part's file) or an adapter block .json, into the model. |
| `adapterToIfc(block, { name } = {})` | function | `js/adapterIfc.js:30` | The adapter block (AdapterModel.toBlock) as IFC4X3_ADD2 STEP text. |
| `adapterFromIfc(text)` | function | `js/adapterIfc.js:101` | An IFC model → the adapter block. |
| `AdapterModel` | class | `js/adapterModel.js:4` |  |
| `idsFromWords({ subtype, types, genders })` | function | `js/ifcConnector.js:20` | The canonical id(s) a set of port words names, joined ' / ' (a combo), or '' when they name none uniquely. |
| `connectorWords(text)` | function | `js/ifcConnector.js:34` | A connector spelling → its port words; |
| `cableProps(W, words, protocols = [])` | function | `js/ifcConnector.js:53` | The Pset_DistributionPortTypeCable properties of a port with these words (W: an IfcWriter). |
| `connectorFromPsets(ps)` | function | `js/ifcConnector.js:64` | Back from a port's sets: ConnectorAsDeclared, else the ids its words name, else ConnectionSubtype as said. |
| `IFC_SCHEMA` | const | `js/ifcSpine.js:24` |  |
| `str` | const | `js/ifcSpine.js:27` |  |
| `label` | const | `js/ifcSpine.js:28` |  |
| `ident` | const | `js/ifcSpine.js:29` |  |
| `int` | const | `js/ifcSpine.js:30` |  |
| `bool` | const | `js/ifcSpine.js:31` |  |
| `num` | const | `js/ifcSpine.js:32` |  |
| `flat` | const | `js/ifcSpine.js:36` | A property value as plain JS (typed values unwrapped; |
| `schemaOf(text)` | function | `js/ifcSpine.js:43` | The schema an .ifc text declares (FILE_SCHEMA), '' when none. |
| `systemTypeOf(text)` | function | `js/ifcSpine.js:49` | The IfcDistributionSystemEnum word a signal reads as (the wirelist's and the panel's rule). |
| `protocolsOf(signal)` | function | `js/ifcSpine.js:62` | The transports a network signal names (Pset_DistributionPortTypeCable.Protocols); |
| `stemOf` | const | `js/ifcSpine.js:74` | A file stem from a name: what Save Model calls the .json / .ifc pair. |
| `IfcWriter` | class | `js/ifcSpine.js:80` | One IFC file being written. |
| `readIfc(text)` | function | `js/ifcSpine.js:158` | A parsed file and the lookups every reader needs: get(ref), the nests of a host, psets of an entity. |
| `strings` | const | `js/ifcSpine.js:173` | A list property's values as strings ([] when absent). |

## Launcher entry and tests

`display.json` names the launcher entry. `npm test` runs `node --test` (`package.json`).

## Audit additions

### Block rules

| Item | Value | Kept at |
|---|---|---|
| Block `id` | `adapter_` + name in lower case, each character outside `a-z0-9` replaced by `_` | `js/adapterModel.js:54` |
| `bimId` | `<maker>/<model>` of the BIM part; omitted when empty | `js/adapterModel.js:13` |
| Pin `status` values offered | `Mapped`, `Inverted`, `Resistor-Drop`, `Ignored`, `Ground` | `js/adapterApp.js:10` |
| `category` values offered | `Media Converter`, `Audio Balun`, `Barrel Turnaround`, `Gender Changer`, `Pin Translation`, `Attenuator / Pad` | `index.html:119` |
| `passiveOrActive` values | `Active`, `Passive` (any text that starts with "active" is active) | `index.html:130`, `js/adapterIfc.js:26` |
| Load rule | an empty or absent field keeps the present value; `attenuationDb` and `bimId` load when defined | `js/adapterModel.js:68` |
| File stem | `adapter_<name>`, the name is not cleaned | `js/adapterHost.js:15` |

### IFC content of `adapter_<name>.ifc`

| Item | Content | Kept at |
|---|---|---|
| Type GlobalId | `ifcGuid('part', bimId)` when the block has `bimId`, else from the block id | `js/adapterIfc.js:41` |
| Type attributes | Name = adapter, Tag = block id, ElementType = category, Description `<in> → <out>` | `js/adapterIfc.js:59` |
| `Pset_ManufacturerTypeInformation` | `ModelReference` = part number, `ModelLabel` = name | `js/adapterIfc.js:46` |
| `APK_Adapter` | `Category`, `Architecture` (`active`/`passive`), `Attenuation`, `PinStatus`, `PinSignal` | `js/adapterIfc.js:50` |
| `APK_Part.PartId` | the BIM part id | `js/adapterIfc.js:57` |
| Ports A and B | nested with `IfcRelNests` "Terminals"; active A `SINK`, B `SOURCE`; passive both `SOURCEANDSINK` | `js/adapterIfc.js:66` |
| Port sets | `Pset_DistributionPortTypeCable`, `Pset_DistributionPortCommon.PortNumber`, `APK_Terminal` (`TerminalId`, `Side`, `ConnectorAsDeclared`, `PinCount`, `Pinout`) | `js/adapterIfc.js:77` |
| Cable properties | `ElectricalConnectionType`, `ConnectionSubtype`, `ConnectionGender`, `ConductorFunction`, `Protocols` | `js/ifcConnector.js:53` |
| Header | ViewDefinition [ReferenceView], time stamp fixed at `1970-01-01T00:00:00` (same block, same bytes) | `js/ifcSpine.js:25` |
| Signal to `SystemType` | word rules: earth, power, data, speaker, audio/video, control, else `SIGNAL` | `js/ifcSpine.js:49` |
| Read rule | first type with `APK_Adapter`, else a TRANSITION type with ports, else any such type with ports; else the error "no adapter in this IFC" | `js/adapterIfc.js:103` |

`js/ifcConnector.js` states that EDITORS.PortBuddy keeps the same bytes. `js/ifcSpine.js` states the same for EDITORS.PortBuddy and EDITORS.PortalBuddy.

### Command line and environment

| Item | Use | Kept at |
|---|---|---|
| `node scripts/vendor-ifc.mjs [--check]` | writes `vendor/apk-contracts/apk-ifc.js` from `contracts/src/ifc`; `--check` exits 1 when stale | `scripts/vendor-ifc.mjs:60` |
| `node scripts/vendor-connectors.mjs [--check]` | the same for `vendor/apk-contracts/apk-connectors.js` | `scripts/vendor-connectors.mjs:65` |
| `python3 -I scripts/validate-ifc.py model.ifc …` | one JSON line per file: `file`, `schema`, `statements`, `first`, `pset_problems`, `connections`, `ids_failed`, `ports`, `oracle`; exit 1 on a finding | `scripts/validate-ifc.py:52` |
| `APK_IFC_PYTHON` | a Python with `ifcopenshell` and `ifctester`; enables the oracle test | `tests/adapterIfc.test.mjs:140` |

### Page globals and storage

`window.adapterApp` holds the app (`js/adapterApp.js:214`). The pin table has the `APKTable` id `adapterbuddy-pins` (`js/adapterApp.js:21`). The page loads `/FrontEnd/shared/apk-bus.js` from the portal (`index.html:167`).

## Audit coverage

Read in full: `js/` (5 files), `index.html`, `display.json`, `package.json`, `README.md`, `scripts/` (3 files), `tests/` (4 files).
Not read line by line: `css/theme.css` (design tokens only were searched). Not read: `vendor/` (generated copies).
