# Principles of EDITORS.AdapterBuddy

Each principle points at the code that keeps it.

## Suggestions come from the contract

The editor keeps no list of signal formats.

Kept at `js/adapterApp.js:92`.

## Both files or neither

Standalone save writes the block and its IFC twin together.

Kept at `js/adapterHost.js:45`.

## The same block gives the same bytes

The IFC time stamp is fixed and every GlobalId comes from a role.

Kept at `js/ifcSpine.js:25`.

## Never a silent OTHER

An unknown connector spelling is kept as typed.

Kept at `js/ifcConnector.js:11`.

## Same origin only

The block goes to the CAD through the shared client, not through private messages.

Kept at `js/adapterHost.js:3`.
