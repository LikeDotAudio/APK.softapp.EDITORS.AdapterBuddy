# Design ideas in EDITORS.AdapterBuddy

These ideas are visible in the code and its history. Roadmap items live only in the root `roadmap.htm`.

## One connector vocabulary

The editor writes port words from `contracts/ifc/connectors.json`. An alias is kept in `APK_Terminal.ConnectorAsDeclared`, so the user spelling survives a round trip.

## Part identity

When a block names a `bimId`, the type takes the GlobalId of that BIM part. A viewer can then join the adapter to the library.

## IFC as the second truth

ROAD-3583 makes every page that saves a model write its `.ifc` twin.

## Read next

[Character](../%F0%9F%8F%9BPhilosophy/CHARACTER.md) and [Principles](../%F0%9F%8F%9BPhilosophy/PRINCIPLES.md).
