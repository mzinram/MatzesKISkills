# Angebotsposition konfigurieren

Model-driven Power Apps grid customizer. It adds a **Konfigurieren** action to
the product-name cell of an existing quote line. Other cells and editors fall
back to the grid. The action checks the draft status, variant-item flag, product
number and quantity using the current user's Dataverse permissions.

The solution must provide the text environment variable `modus_ConfiguratorUrl`;
its configured value must use the origin declared in the manifest. The user
must be able to read the variable. Existing selections are passed to the iframe.
The iframe's Dataverse protocol support and the authenticated server-side
Custom API are not yet available: applying a selection explicitly returns
`SERVICE_NOT_CONFIGURED` and does not change any record.

## Configurator URL

Include the text environment variable `modus_ConfiguratorUrl` in the solution.
Set its current value in each environment to
`https://bcproductconfigurator.azurewebsites.net`. This is the iframe application
URL, not the Configuration Service URL or the PCF control name. Do not put
credentials in the URL.

The control requires exactly one definition and at most one current value. It
uses the current value when present, otherwise the definition's default value.
A missing definition or empty URL displays "Die Konfigurator-URL ist nicht
eingerichtet." After configuring it, close and reopen the configurator dialog
to reload the setting. No PCF rebuild is needed.

The existing Sales-specific quote product grid is not itself a Power Apps grid.
Using this customizer requires configuring a Power Apps grid on the target
subgrid and verifying Sales-specific editing, actions, views and accessibility
before publication. Grid virtualization can dispose cell components; live
runtime testing is required. External service use can require premium licensing.

## Build, lint and test

Run package bins directly with Node so arguments are preserved on every shell:

```powershell
node node_modules/pcf-scripts/bin/pcf-scripts.js build --buildMode production
node node_modules/pcf-scripts/bin/pcf-scripts.js lint
node node_modules/jest/bin/jest.js --config jest.config.cjs --runInBand
```

The project pins its PCF toolchain from the skill compatibility matrix and keeps generated build output out of source control.
