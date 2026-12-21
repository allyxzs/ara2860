# Contributing to ARA 2860 — Historian · Manuscripts

Thank you for helping improve this local-first, trilingual history and heritage agent.

## Ground rules
- **Local-first:** the page must keep working from `index.html` without a server, account or network call. Do not add trackers, remote fonts or third-party scripts.
- **i18n parity:** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. A change that adds or edits one language must update the other two in the same commit, keeping terminology for manuscripts, folios, shelfmarks and provenance consistent.
- **Evidence first:** historical claims in docs or examples cite collection, shelfmark and folio, and mark uncertain readings instead of presenting guesses as fact.
- **Small commits:** one concern per commit with a clear message, matching the existing history.

## Before you commit
1. Open `index.html` locally and switch through EN, PT and ES.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

   It verifies the required files, the banner and the language markers. CI runs the same command on every push and pull request.
3. If you touched documentation, check `docs/guide.md` and `examples/scenarios.md` still describe the same workflow in all three languages.

## Reporting problems
Open an issue with the browser, the language selected, the manuscript workflow step you were on, and what you expected versus what happened. Never paste unpublished transcriptions or restricted archive images into an issue.

## Português
Contribua mantendo o caráter local-first, a paridade EN/PT/ES e as citações por cota e fólio. Antes do commit, abra `index.html`, alterne os três idiomas e execute `node tests/run.mjs`.

## Español
Contribuya manteniendo el carácter local-first, la paridad EN/PT/ES y las citas por signatura y folio. Antes del commit, abra `index.html`, cambie entre los tres idiomas y ejecute `node tests/run.mjs`.
