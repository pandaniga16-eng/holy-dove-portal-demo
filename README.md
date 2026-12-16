# holy-dove-portal-demo
Demonstration school portal using fictional data; not for real records.

## Fictional document QR codes

The isolated QR demo build encodes only fictional document references: report sample ID plus selected term (`DEMO-RPT:<sample-id>:<term>`) and the existing sample receipt reference (`DEMO-RCT-<ledger-entry-id>`). These are identifiers for the demo only; they do not authenticate reports, verify payment, or link to a verification service. QR generation uses the vendored MIT-licensed `qrcode-generator` JavaScript library in `vendor/`, entirely in the browser with no external QR API or network request. The library license is included alongside the source.
