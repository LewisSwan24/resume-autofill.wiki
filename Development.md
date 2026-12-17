<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-development-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-development-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-development-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-development-light.webp" width="880" alt="Development. Run it, test it, record a page."></picture>

**English** · [简体中文](开发)

## Commands

| Command | What it does |
|---|---|
| `pnpm dev` | WXT development mode |
| `pnpm build` | Builds the extension to `.output/chrome-mv3` |
| `pnpm zip` | Packages the extension |
| `pnpm typecheck` | `wxt prepare`, then `tsc --noEmit` for the extension and the test sites |
| `pnpm test` / `pnpm test:watch` | Unit tests (Vitest + jsdom) |
| `pnpm harness:build` | Builds the in-page driver test harness |
| `pnpm test:drivers` | Playwright driver tests and whole-page accuracy tests |
| `pnpm e2e` / `pnpm e2e:headed` | End-to-end runs on the test sites, headless / with a window |
| `pnpm visual` | Light and dark screenshot tests of the interface |
| `pnpm fixtures:dev` / `fixtures:build` / `fixtures:preview` | The test sites: dev server, build, preview on port 4173 |
| `pnpm capture` | Records a real application page |
| `pnpm build:recorder` | Builds an extension that records a page from your own browser, for forms behind a login |
| `pnpm capture:import` | Turns such a recording into a sample, with personal details taken out |
| `pnpm test:captured` | Replays recorded pages and scores them |
| `pnpm accuracy:table` | Writes the per-platform accuracy table |
| `pnpm coverage:triage` | Lists the boxes left empty in the recorded pages, with the reason |
| `pnpm store:screenshots` | Takes the store pictures, in both languages and themes |
| `pnpm live-check` | One guarded run on a live page |

## Test layers

| Layer | Where | What |
|---|---|---|
| Unit | `tests/unit/` | Dictionaries, classification, planning, driver logic, storage, interface components |
| Drivers | `tests/drivers/` | Each UI library's controls, driven in a real browser |
| End to end | `tests/e2e/` | The built extension filling all three test sites |
| Replay | `tests/captured/` | Recorded real pages, scored field by field |
| Screenshots | `tests/visual/` | Options page, side panel and floating button, light and dark |

When you change the engine, first write a test that fails because the behaviour is missing, then change the code.

## Recording and replay

Real sites cannot be visited on every run, so pages are recorded once and replayed offline.

```powershell
# A public page, recorded headless
pnpm capture --ats greenhouse --name sample-a --url <url>
# A page behind a login: opens a window and waits while you sign in
pnpm capture --ats workday --name step-1 --url <url> --login
# Recorded as a phone
pnpm capture --ats moka --name phone-a --url <url> --device mobile --locale zh-CN --login
```

Recording **only loads the page**: no filling, no clicking, and phone numbers, identity numbers and resume values are scrubbed out. A recording lives in `fixtures/captured/<platform>/<sample>/`, with the page's HAR and an `expected.json`:

| Key | Meaning |
|---|---|
| `fields` | Every field that should be filled: selector, expected value, field key |
| `__leaveEmpty` | Fields that must stay as they are (the applicant's own answers, consent boxes) |
| `__knownGaps` | Fields known not to fill, with the reason (for example, a search that needs the live site) |
| `__review` | Fields that should be reported as needing review |
| `__pageOwn` | The page's own inputs, such as a search box, which are not answers |

`pnpm test:captured` replays each sample, fills it with the sample resume and compares the page with `expected.json`. **A single wrong fill fails the run** (`__wrongGuessesMax` defaults to 0).

`fixtures/captured/` is excluded by `.gitignore` as a whole: these are pages from other people's sites and do not belong in a public repository. Expectations use only the fictional sample resumes, never a real person's details.

## Live check

```powershell
pnpm live-check --url <url> [--locale en-AU] [--advance]
```

Runs the built extension with the fictional resume on a real page, with **every write request blocked**. It is still a visit to someone's site, so use it rarely. `--advance` also presses **Advance to the last page** and reports where it stopped.

## Continuous integration

| Workflow | When | What it does |
|---|---|---|
| `extension.yml` | Pushes to `main` and `feat/**`, pull requests | Checks types, runs the unit tests, builds the extension |
| `mobile-build.yml` | The same | Runs the Android native unit tests, including the keyboard's no-network check, and builds the shrunk prod APK and AAB |
| `release.yml` | A pushed version tag | Builds the extension and the signed app, and opens a draft release |

The browser tests run on the developer's computer: drivers, the built extension, replay and screenshots. [`RELEASING.md`](https://github.com/LewisSwan24/resume-autofill/blob/main/RELEASING.md) has the steps of a release.

## Commits

- Say what behaviour changed, for example `fix: read a Feishu phone date box that shows Invalid date as empty`.
- Never commit real personal data, recordings or signing keys. Sample data is always fictional.
