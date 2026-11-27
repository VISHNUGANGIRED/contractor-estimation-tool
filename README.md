# Contractor Estimation Tool

Free, open-source calculators for civil contractors and engineers working on Indian government (municipal / state) works, built around Telangana and Andhra Pradesh formats.

Runs entirely in the browser — on a phone or a computer. No login, no server, no data leaves your device.

## Features

- **Bid capacity (Statement-IV)** — `A × N × M − B`
  - Enter the last 5 years' value of works executed; each year is updated to the current price level (default 10% per year, editable)
  - Completion period N in months, multiplier M as per the NIT (2, 2.5 or 3)
  - List existing commitments (B); checks whether you qualify for a given tender value
- **Line estimate** — Telangana two-part format
  - Part A: civil items (description, qty, unit, rate)
  - Part B: seigniorage, permit fee, DMF, SMET, NAC, labour cess, GST 18%, consultancy 2.36%, electrical deposits, establishment & supervision 5.9%, unforeseen — rounded up as per common practice
  - Copy the full estimate and paste straight into Excel
- **Deviation statement** — agreement vs executed quantities, excess and saving per item, net deviation %

Entries are remembered in your browser between visits.

## How to use

Open `index.html` in any browser. To host it free, turn on **GitHub Pages** (Settings → Pages → Deploy from branch → `main`).

## Planned

- Work orders and payment / bill tracking
- SSR rate library
- Printable PDF output

## Note

Formulas and percentages differ between departments and tenders. Always check them against the conditions in your NIT before submitting.

## Contributing

Suggestions, bug reports and new department formats are welcome — open an issue or a pull request.

## Licence

MIT
