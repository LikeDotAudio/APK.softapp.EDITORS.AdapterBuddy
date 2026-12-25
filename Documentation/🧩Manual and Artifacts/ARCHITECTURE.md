# Architecture of EDITORS.AdapterBuddy

Plain ES modules and one HTML page. No build step. No server of its own.

## Flow

```text
index.html
  vendor scripts: APKContracts, APKBus (from the portal), APKSoftapp, APKTable
  js/adapterApp.js  (the page)
    -> js/adapterModel.js  (model)
    -> js/adapterHost.js  (CAD link)
    -> js/adapterIfc.js  (IFC twin)
  parent window (CAD)  <-- cad.like.audio/host@1: adapter -->  this page
```

## Modules

| File | Lines | First line of its own description |
|---|---:|---|
| `js/adapterApp.js` | 216 | No header comment |
| `js/adapterHost.js` | 67 | The adapter block in and out of the CAD over cad.like.audio/host@1, through |
| `js/adapterIfc.js` | 139 | adapterIfc.js — THE ADAPTER'S .IFC TWIN (ROAD-3583). Save Model writes the native adapter block (toBlock) |
| `js/adapterModel.js` | 80 | No header comment |
| `js/ifcConnector.js` | 70 | ifcConnector.js — A PORT'S CONNECTOR AS ISO 16739 WORDS, BY THE CLOSED VOCABULARY (contracts/ifc/connectors.json, |
| `js/ifcSpine.js` | 173 | ifcSpine.js — THE SMALL IFC4X3_ADD2 WRITER THE BUDDY EDITORS SHARE (ROAD-3583: every page that saves a |

## State and tests

The page holds the model in memory. It writes nothing to `localStorage`. Tests run under Node with `npm test`; they drive the model, the IFC writer and the host link without a browser.
