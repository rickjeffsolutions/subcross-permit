# SubCross Permit Intelligence
> Track pipeline river crossing permits from dozens of agencies in one place instead of a spreadsheet

SubCross is an early-stage prototype aimed at pipeline operators who manage federal, state, and railroad permits for waterway crossings. The concept: pull permit data from the agencies that matter, surface it in a single dashboard, and fire renewal alerts before a lapse turns into a regulatory action.

## Features
- Unified permit dashboard consolidating crossing agreements from multiple agency types
- Countdown timers for permit expiration dates with alerts at 90, 60, and 30 days out
- Inspection milestone tracking tied to individual permit records
- Support for Army Corps, EPA, state DOT, and railroad right-of-way permit categories

## Integrations
None yet. The prototype models data from Army Corps of Engineers Section 404/408 permits, EPA authorizations, state DOT encroachment agreements, and railroad right-of-way licenses as structured records — but no live API connections to those agencies are wired up at this stage.

## Architecture
This is a concept-stage application. The current codebase scaffolds a permit data model and a frontend dashboard view. There is no production database or external data pipeline yet — permit records are loaded from local fixtures for demonstration purposes.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT