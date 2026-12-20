# Contributing to ARA 2610 — Mountaineer · Rivers

Thank you for helping this local-first, trilingual (EN/PT/ES) earth and climate agent grow. Contributions that sharpen river-crossing judgement, headwater weather awareness and mountain safety are especially welcome.

## Ground rules
- **Local-first:** the page must keep working by opening `index.html` directly, with no server, account, tracker or network dependency for core features. Store user data only in the browser.
- **i18n parity:** every user-facing string must exist in English, Portuguese and Spanish with the same meaning. When you add or change a label, hint, result or document section in one language, update the other two in the same change. Keep `README.md`, `README.pt-BR.md` and `README.es.md` in step.
- **Safety first:** never present a crossing, route or forecast as guaranteed safe. Encourage checking official forecasts, local bulletins and topographic maps, and make turnaround criteria explicit.
- **Small, focused changes:** one topic per commit or pull request, with a clear message.

## Before you submit
1. Run the test suite:

   ```bash
   node tests/run.mjs
   ```

   All checks must pass. The suite verifies repository structure and trilingual parity; if you add a file or a language string, extend the tests when appropriate.
2. Open `index.html` in a browser and try the feature in EN, PT and ES.
3. Update `CHANGELOG.md` and, when behaviour changes, `docs/guide.md` and `examples/scenarios.md` in all three languages.

## Style
- Plain HTML, CSS and JavaScript; no build step.
- Accessible markup: labels for inputs, sufficient contrast, keyboard-friendly controls.
- Specific, real content over placeholder text: name the river feature, season, hazard and decision you are describing.

## Reporting problems
Open an issue describing the language, browser, steps to reproduce, and what you expected. For safety-related content, cite the official source you believe we should follow.
