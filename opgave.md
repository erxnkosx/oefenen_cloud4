# Oefening 1 — GitHub Actions: tests draaien (npm ci + npm run test)

Dit is de cursusoefening uit hoofdstuk 13. Je krijgt een kleine Express-applicatie met
een testbestand. Je hoeft de code niet aan te passen.

## Gevraagd
1. Maak een (publieke) repo en zet deze applicatie erin.
2. Schrijf een workflow die bij elke push:
   a. de dependencies installeert met `npm ci`
   b. de tests uitvoert met `npm run test`

## Tips
- Vergeet `actions/checkout` niet als eerste stap (anders staat je code niet op de runner).
- De workflow-file hoort in `.github/workflows/` met de extensie `.yml`.
- Lever de repo in zonder de `.git`-map, maar MET de workflow-file.

Zet je oplossing in een mapje `vraag-github-actions`.
