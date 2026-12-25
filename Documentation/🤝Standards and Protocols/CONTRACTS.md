# Contracts — EDITORS.PanelBuddy

← [Wiki home](../README.md)

Each row names the code that keeps the contract. Line numbers are correct for the commit that wrote this page.

## Block format

`{type: "patch_panel" | "panel", id, name, room, formFactor, hardwareType, portsPerRow, rackUnits, pairCount, pairs, ports, bimId?, hardwareName?, bimRef?, timestamp}` ([`js/panelBuddyApp.js:395`](../../js/panelBuddyApp.js#L395)). The type is `patch_panel` in the paired table mode, else `panel`. The bridge registers the block type `panel`.

## IFC twin and DXF

The panel is an `IfcDistributionBoard` (a wall plate is an `IfcOutlet`), each port an `IfcDistributionPort`, with `APK_Panel` and `APK_Terminal`; same input gives the same bytes ([`js/panelIfc.js:31`](../../js/panelIfc.js#L31)). The DXF is AutoCAD R2000 ([`js/cadDxfGenerator.js:272`](../../js/cadDxfGenerator.js#L272)) and carries the IFC on the hidden layer `APK_IFC`, format `apk-ifc-dxf/1` ([`js/cadDxfGenerator.js:6`](../../js/cadDxfGenerator.js#L6)).

## Files written

`panel_<name>.json` and `.ifc`, `<name>_schedule.csv`, `<name>_cad_<view>.svg`, `<name>_fabrication.dxf`, `<name>_fabrication.ifc`, a label strip `.svg`, a labels `.csv` and a 1:1 print sheet.

## BIM library

`/APK%3AOS/system/bim/library/picker.js` gives `APKLibrary.pick({filter, multiple})`, which returns `[{bim, ref}]` ([`js/bimLibrary.js:21`](../../js/bimLibrary.js#L21)). Drag data type `application/x-apk-bim` ([`js/bimLibrary.js:26`](../../js/bimLibrary.js#L26)). Shortcut Ctrl+Shift+L. The models are class Patch Panel from `/api/bim/parts`.

## Config

`config/discovery.json` key `kinds` ([`config/discovery.json:3`](../../config/discovery.json#L3)). `config/vocabulary.json` keys `connectors.aliases`, `symbols` and `patchbay` ([`config/vocabulary.json:10`](../../config/vocabulary.json#L10)).

## Shared code

`js/shared/` is the source for the methods that Patch Panel also uses. A test in Patch Panel fails when the two copies differ.

## CAD block bridge: `cad.like.audio/host@1`

The app sends and receives window messages with the CAD that frames it. The block type is `panel`.

| Direction | `type` | Fields | Kept by |
|---|---|---|---|
| to CAD | `editorReady` | `editor`, `blockType` | [`vendor/apk-softapp/apk-softapp.js:277`](../../vendor/apk-softapp/apk-softapp.js#L277) |
| to CAD | `blockChanged` | `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:281`](../../vendor/apk-softapp/apk-softapp.js#L281) |
| to CAD | `blockSave` | `editor`, `blockType`, `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:289`](../../vendor/apk-softapp/apk-softapp.js#L289) |
| to CAD | `editorClose` | `editor` | [`vendor/apk-softapp/apk-softapp.js:294`](../../vendor/apk-softapp/apk-softapp.js#L294) |
| from CAD | `load` | `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:257`](../../vendor/apk-softapp/apk-softapp.js#L257) |
| from CAD | `request` | none | [`vendor/apk-softapp/apk-softapp.js:262`](../../vendor/apk-softapp/apk-softapp.js#L262) |

The app takes a message only from `window.parent` at its own origin, with the same protocol string ([`vendor/apk-softapp/apk-softapp.js:254`](../../vendor/apk-softapp/apk-softapp.js#L254)). It never posts to `*`.

## Message bus (read only unless a section above says otherwise)

| Item | Contract | Kept by |
|---|---|---|
| discovery feed | subscribes `Topics.protocols.wildcard()`, `Topics.bareMetal.wildcard()`, then each protocol's discovery and `/verified` wildcards | [`vendor/apk-softapp/apk-softapp.js:698`](../../vendor/apk-softapp/apk-softapp.js#L698) |
| identity | MAC, else serial, else agent name; never an IP address | [`vendor/apk-softapp/apk-softapp.js:79`](../../vendor/apk-softapp/apk-softapp.js#L79) |
| trust | verified within 5 minutes is `good`, older is `kinda`, lost or offline is `dead` | [`vendor/apk-softapp/apk-softapp.js:178`](../../vendor/apk-softapp/apk-softapp.js#L178) |

## Problem reports on the bus

A problem card also publishes a retained record on `APK.audio/System/Problems/{source}/{key}` and a log line on `APK.audio/System/Log/{source}/{level}` ([`vendor/apk-softapp/apk-softapp.js:1153`](../../vendor/apk-softapp/apk-softapp.js#L1153)). Without a broker the app sends nothing.

## Loaded scripts and shared contracts

| File | Origin |
|---|---|
| `/FrontEnd/shared/apk-bus.js` | the site root; not part of this repository |
| `vendor/apk-contracts/` | generated from the APK.audio `contracts/` tree |
| `vendor/apk-softapp/` | generated from `shared/apk-softapp/` ([`vendor/apk-softapp/apk-softapp.js:3`](../../vendor/apk-softapp/apk-softapp.js#L3)) |

## The app description

`APKSoftapp.describe()` declares the inputs, outputs and controls, and the **?** panel shows them ([`js/panelBuddyApp.js:54`](../../js/panelBuddyApp.js#L54)). The package script `npm test` runs the node test files.

## OS registration

`display.json` gives the name, icon and menu group to the OS ([`display.json:2`](../../display.json#L2)).

## External standards

| Standard | Use here |
|---|---|
| EIA-310 | rack unit and width geometry |
| AutoCAD R2000 DXF | fabrication export |
| ISO 16739-1:2024 (IFC4X3_ADD2) | the `.ifc` twin of the saved model |

## Window messages and hand-over

| Item | Contract | Kept by |
|---|---|---|
| Open in CAD | opens `../EDITORS.CAD.Like.audio/dist/index.html#/drawing?host=panel`; waits for `{protocol: "cad.like.audio/host@1", type: "ready"}` from that window at this origin; answers once with `{protocol, type: "floorplan", file}` (the DXF) | [`js/cadLikeAudioBridge.js:73`](../../js/cadLikeAudioBridge.js#L73) |
| pop-up blocked | the DXF downloads instead | [`js/cadLikeAudioBridge.js:96`](../../js/cadLikeAudioBridge.js#L96) |

## IFC details and file formats

| Item | Contract | Kept by |
|---|---|---|
| property sets | `APK_Panel` (FormFactor, Layout, PortsPerRow, HardwareType), `APK_Terminal` (TerminalId, Connector, Group, Normalling, FansOutOf), `APK_AVDevice.RackUnits`, `APK_Part.PartId` | [`js/panelIfc.js:111`](../../js/panelIfc.js#L111) |
| endpoint text | `DEV / PORT`; it becomes a far device and port joined by `IfcRelConnectsPorts` | [`js/panelIfc.js:87`](../../js/panelIfc.js#L87) |
| exports | `systemTypeOf`, `protocolsOf`, `connectorWords`, `endpointOf`, `panelToIfc`, `panelFromIfc`, `pairsOf`, `schemaOf` | [`js/panelIfc.js:41`](../../js/panelIfc.js#L41) |
| DXF | `$ACADVER` `AC1015`; MIME `application/dxf`; the `.ifc` download is `application/x-step` | [`js/cadDxfGenerator.js:123`](../../js/cadDxfGenerator.js#L123) |
| schedule CSV (paired) | `Channel, Top Label (Output/Source), Top Wire Endpoint, Bottom Label (Input/Destination), Bottom Wire Endpoint, Normalling` | [`js/shared/files.js:45`](../../js/shared/files.js#L45) |
| schedule CSV (linear) | `Port Number, Connector, Port Label, Destination, Signal Format` | [`js/shared/files.js:71`](../../js/shared/files.js#L71) |

## Audit coverage

Line-by-line audit of the source. Files under `vendor/` and `Documentation/` are not included.

Read: display.json, js/panelIfc.js, js/cadLikeAudioBridge.js, js/shared/files.js, js/vocabulary.js, config/vocabulary.json; the block-writing part of js/panelBuddyApp.js; js/cadDxfGenerator.js header only.

Not read: the rest of js/panelBuddyApp.js and js/cadDxfGenerator.js, js/bimLibrary.js (compared with EDITORS.PowerChain picker: same code), js/cadConnectorSymbols.js, js/cadPanelVisualizer.js, js/panelView.js, js/panelLabels.js, js/panelLabelStock.js, js/patchLabelGeometryEngine.js, js/patchPanelVendorCatalog.js, js/portTables.js, js/shared/{common,hardware,labelMaker,panelEvents,ports}.js, index.html, css/*, config/discovery.json, package.json, scripts/vendor-ifc.mjs, tests/*, README.md.

Rows above that concern the files that were not read were not re-checked.
