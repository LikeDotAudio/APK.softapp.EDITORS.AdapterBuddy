# Character of EDITORS.AdapterBuddy

The quotes are lines from this repository.

## Voice

### It refuses to start half-loaded

> window.addEventListener('DOMContentLoaded', () => { if (!window.APKSoftapp || !window.APKTable) { document.body.prepend(Object.assign(document.createElement('p'), { textContent: 'vendor/apk-softapp or vendor/apk-table did not load: this editor cannot start.', }));
>
> `js/adapterApp.js:207`

### It explains IFC choices in place

> IfcProject 'adapter' ─ IfcRelDeclares ─ the adapter, a TYPE (a part: one kind of adapter, not a placed unit) passive   IfcCableFittingType TRANSITION             a gender changer, barrel, balun, pad, pin translation active    IfcCommunicationsApplianceType             a powered media converter: it changes the transmission TRANSITIONCOMPONENT                        medium (contracts/ifc/mapping.json: the same two rules)
>
> `js/adapterIfc.js:6`

### Shared files carry their own warning

> EDITORS.PortBuddy and EDITORS.PortalBuddy: change them together.
>
> `js/ifcSpine.js:5`

### A status line, not silence

> else if (!t.rows().length) this.statusEl.textContent = 'Waiting for the Interface Map on the bus (nothing retained yet, or no broker).';
>
> `js/adapterApp.js:108`

## Odd choices and why

- The connector words live in `ifcConnector.js`. The same bytes are also in `EDITORS.PortBuddy`, so the two editors cannot describe one connector in two ways.
- A part type is saved as an IFC **type**, not an occurrence. An adapter is a kind of thing until somebody places it.

## Scars shared with the family

- The editor uses the one softapp client. It replaced a private block bridge in each editor (see the header of `vendor/apk-softapp/apk-softapp.js`).
- The client shows a problem as a card with a code, a cause, steps and Retry (`showProblem`).
