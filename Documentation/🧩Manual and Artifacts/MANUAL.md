# Adapter & Media Balun Buddy: user manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

This editor describes one inline adapter, balun or media converter. It records connector A, connector B and the translation of each pin. The result is an `adapter` block for a CAD drawing, or a file pair.

## Before you start

- A web browser.
- The repository served over HTTP. The page uses ES modules, so a `file://` address does not work.

## Start the editor

1. In the APK.audio OS, open **Design → Hardware & Devices → Adapter & Media Balun Buddy**.
2. On the portal, open `http://<host>:8080/Softapps/EDITORS/EDITORS.AdapterBuddy/`.
3. Alone, serve this folder over HTTP and open `index.html`.

The portal serves the copy that is in its image. Rebuild `WEB.Frontend-Assets` after you change this repository.

Without the portal, the page has no bus. File functions still work.

## Screen

![Adapter & Media Balun Buddy](../%F0%9F%93%B8Shots/adapter-buddy.png)

*Standalone page with the built-in sample adapter.*

- The left panel holds the adapter fields.
- The drawing shows each pin row as a line from A to B.
- An `Ignored` pin has a dashed line. An `Inverted` pin has an orange line.
- The table below the drawing is the pin map.
- The **?** button at the bottom left (or F1) lists inputs, outputs and controls.

## Operate

### Edit the adapter

1. Type the name and the part number.
2. Select the category and the circuit architecture.
3. Type the input and output connector formats.
4. Type the attenuation in dB.

### Edit the pin map

1. Press **+ Add Pin Mapping**.
2. Change From, To, Signal and Status in the table.
3. Press the row button to delete a row.

### Save and open

1. Press **Save & Return** to send the block to the CAD.
2. Outside the CAD, the same button writes `adapter_<name>.json` and `adapter_<name>.ifc`.
3. Press **Open Model** to load one of those files.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The format fields give no suggestions | The Interface Map is not on the bus | Open the editor from the APK.audio OS |
| Open Model shows a problem card | The file is not an adapter block or adapter `.ifc` | Open a file that this editor saved, or a BIM adapter part |
| The page says it cannot start | A `vendor/` script did not load | Serve the whole repository folder over HTTP |

## Limits

- One adapter for each block.
- The format suggestions come from the Interface Map only.
- A new page starts with an HDMI to 12G-SDI sample. Change it before you save.
- The header of this page has no header style. The buttons use the browser style.
