# Panel Buddy — user manual

← [Wiki home](../README.md)

This manual is in ASD-STE100 Simplified Technical English.

## Purpose

Use this app to design a 19 inch rack panel or a wall plate in millimetres. It draws the ports, prints the designation labels and makes fabrication files.

## Before you start

- Use a current web browser.
- Serve the files from a web server. The browser does not load the modules from a `file:` address.
- The panel model list needs the BIM library at `/api/bim`.

## Start the app

1. In the APK.audio OS, open the **Design** group.
2. Select **Panel Buddy & Scribble Strip Editor**.

As an alternative, open `index.html` through your web server. The app then runs standalone.

Inside the CAD, **Save** puts the block in the drawing. Standalone, **Save** writes files to your computer.

## The screen

![Panel Buddy](../%F0%9F%93%B8Shots/panel.png)

*Screenshot of `index.html` served standalone: no CAD and no message broker. The panel is the 24 by 2 sample.*

| Area | Contents |
|---|---|
| Top bar | Label Maker, discovery count, Discovered, Open, Save & Return, close |
| Left panel | Name, room, hardware, label specs, form factor, rack units, ports and batch fill |
| Centre | View tabs, tool buttons, connector palette and the panel drawn in mm |
| Bottom | Paired or linear schedule table |

## Operate the app

### Set up the panel

1. Type the panel label and the room.
2. Select the form factor, rack units and ports per row.
3. To use a real product, select **Library** and pick the panel.

### Fill the ports

1. Select a port on the faceplate.
2. Select a connector in the palette, or drag it to the port.
3. Type the labels and wire endpoints in the table.
4. Set the normalling of each pair.

### Make output

1. Select a view: faceplate, drill blueprint or scribble inserts.
2. Select **Export SVG**, **Export DXF** or **Export IFC**.
3. Select **Print 1:1** for labels.
4. Measure the calibration ruler on the paper before you cut labels.

### Save and open

1. Select **Save & Return**.
2. Select **Open** to read a `.json` or `.ifc` file.

### Look at the back and zoom

1. Select **Rear (Mirror)** to see the back of the panel.
2. Select **All Views** to see the views together.
3. Use the minus and plus buttons, or Ctrl and the wheel, to zoom.
4. Drag the drawing to move it.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| A card shows 404 for `/api/bim/parts` | The BIM library server is not there | Select **Dismiss**. The panel still works; only the model list is empty. |
| A red bar says the message broker is not reachable | No broker | Start the broker, or close the bar and continue. |
| The browser blocks **Open in CAD** | Pop-ups are blocked | Allow pop-ups. The app downloads the DXF instead. |
| A card says the file cannot be read | The file is not JSON, or is not a model of this app | Select a file that this app saved. |
| A connector is refused on a patchbay | A patchbay takes patchbay jacks only | Select a jack from the palette. |

## Limits

- The drawing is 2D.
- Vendor geometry comes from the BIM library. Check the values against the real part before you cut metal.
- The app does not check the wiring against the room.
