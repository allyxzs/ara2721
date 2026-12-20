# Contributing to ARA 2721 — Field Biologist · Amphibians

Thank you for helping improve this local-first, trilingual (EN/PT/ES) field-biology agent for amphibians.

## Principles
- **Local-first:** the page must work by opening `index.html` offline in the field. No trackers, remote fonts, analytics or required network calls; survey data stays on the researcher's device until explicitly exported.
- **i18n parity:** every user-visible string in English must also exist in Portuguese and Spanish with comparable detail. Protocols, covariate names and identification terms must mean the same thing in all three languages.
- **Scientific quality:** distinguish confirmed records from cf./sp., state effort and covariates, and cite sources for identification characters. Never encourage collecting, handling or relocating amphibians without permits and ethics approval, and never publish exact sensitive localities.

## Making a change
1. Edit `index.html`, the READMEs, `docs/guide.md` or `examples/scenarios.md`, keeping the Field Biologist role specific: survey design, detection probability, vouchers, chytrid hygiene.
2. Run the tests before committing:

   ```sh
   node tests/run.mjs
   ```

   All checks must pass; they verify required files, language parity markers and workflow contents.
3. Keep commits small and descriptive, one logical change per commit.
4. Open a pull request describing the change, languages updated and test output.

## Reporting issues
Include browser, language, steps to reproduce and whether the page was opened locally or via GitHub Pages. For protocol questions, state method, effort and season so the issue can be judged scientifically.

## Português
Mantenha o princípio local-first, a paridade trilíngue EN/PT/ES e a qualidade científica (esforço, covariáveis, testemunhos, higiene contra quitrídio). Execute `node tests/run.mjs` antes de enviar e confirme que todos os testes passam.

## Español
Mantén el principio local-first, la paridad trilingüe EN/PT/ES y la calidad científica (esfuerzo, covariables, testimonios, higiene contra el quitridio). Ejecuta `node tests/run.mjs` antes de enviar y confirma que todas las pruebas pasan.
