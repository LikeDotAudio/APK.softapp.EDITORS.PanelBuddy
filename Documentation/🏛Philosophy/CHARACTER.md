# Character — EDITORS.PanelBuddy

← [Wiki home](../README.md)

A workshop editor. It thinks in millimetres, screw recesses and paper labels.

## What it cares about

- Dimensions that are right on paper and on metal.
- The hardware decides which jacks fit.
- A file that depends on the panel only, not on the clock.

## Its voice

- "Robertson (square-drive) recess — never a slotted/flat head" ([`js/cadPanelVisualizer.js:209`](../../js/cadPanelVisualizer.js#L209))
- "fixed: the file is a function of the panel, never of the clock" ([`js/panelIfc.js:32`](../../js/panelIfc.js#L32))
- "PATCHBAYS take patchbay jacks and nothing else: which symbols, and the jack a" ([`js/cadConnectorSymbols.js:504`](../../js/cadConnectorSymbols.js#L504))
- "A discovered thing's identity: MAC, else serial, else the agent — never an IP." ([`js/portTables.js:70`](../../js/portTables.js#L70))

## Odd choices and scars

- The app was one file of 1,410 lines. ROAD-3766 split it into modules, and the common part moved to `js/shared/` (commit 11fa0db).
- ROAD-3597 removed the built-in list of makers and models; panels now come from the BIM library ([`js/patchPanelVendorCatalog.js:5`](../../js/patchPanelVendorCatalog.js#L5)).
- ROAD-3783 made a saved connector equal to the symbol label in both panel editors (commit 1434615).
