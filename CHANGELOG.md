# Changelog

## 1.0.1

Version numbering restarts at 1.0. This version replaces the earlier 3.x builds, which are discontinued and no longer supported.

### Recorder

- A hover is kept only when it reveals something the next action needs.
- No redundant hover after a menu is opened with a click.
- Pressing Enter in a form is recorded once, without the extra click the browser generates.
- Checkboxes are recorded as a single action.
- Custom dropdowns are recognized without relying on site-specific markup.
- Lower overhead on the page while recording.

### Locators and Element Inspector

- Executable locators must match exactly one element, the recorded target.
- Test attributes and role + accessible name come first; very long locators are penalized.
- Dynamic IDs, transition classes and session links are no longer used as identity.
- Better contextual anchors for tables, images and repeated content.

### Runner and reports

- Redesigned HTML report: result, pass rate, step map, timeline, filters, failure analysis and screenshots.
- **View HTML report** opens the report in a new tab after a run.
- Runs start from a clean session, and only the windows opened by TestFlow are closed.
- Flow JSON files are named `testflow-json-YYMMDD-HHMMSS.json`.

### Export

- Corrected Playwright Python output.
- Steps inside iframes keep their frame context.

### Interface

- Redesigned popup and responsive Runner layout, in English and Spanish.
