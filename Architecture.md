<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-architecture-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-architecture-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-architecture-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-architecture-light.webp" width="880" alt="Architecture. How the code is put together."></picture>

**English** · [简体中文](架构)

## One core, two shells

<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/shells-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/shells-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/shells-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/shells-light.webp" width="880" alt="One engine, two places to use it. The shared engine in src holds the resume model, the dictionaries, the engine that finds, matches, plans, fills and reports, and the drivers and adapters. The Chrome extension adds the floating button, side panel, resume editor and a script in every frame. The Android app adds a fill browser, resume keyboard, tracker and encrypted storage."></picture>

## The steps of one fill

<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/steps-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/steps-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/steps-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/steps-light.webp" width="880" alt="What happens when you press fill. Look: it finds the boxes in every frame of the page, and no resume data is sent yet. Match: it reads labels in Chinese and English and works out what each box asks. Fill: it writes one box at a time and reads each one back. Tell you: it outlines each box and lists what went in and what did not. Rules and word lists do the matching, with no AI model."></picture>

| Step | Code | What happens |
|---|---|---|
| Scan | `src/engine/scan.ts`, `discover.ts`, `shadow.ts`, `visibility.ts` | Finds the visible controls, open Shadow DOM included |
| Evidence | `src/engine/evidence.ts` | Each control's label, placeholder, nearby text and section title |
| Grouping | `src/engine/grouping.ts`, `addButtons.ts` | Puts controls into sections and cards (which school, which internship) and finds each section's add button |
| Classify | `src/engine/classify.ts`, `assign.ts` | Scores every control against the bilingual dictionaries and hands out field keys across the form; on a tie it hands out none |
| Plan | `src/engine/plan.ts` | Decides each control's value, how many cards are needed, and which fields are only reported |
| Cards | `src/fill/ensureCards.ts` | Presses add buttons until there are enough cards |
| Fill | `src/fill/runFill.ts`, `runStep.ts` | Writes through the drivers one control at a time, reading every result back from the page |
| Report | `src/fill/report.ts`, `highlight.ts` | Outlines, summary card, side panel report |

Site adapters (`src/adapters/`) can replace or add to these steps before classification, for example for Workday's question widgets or a campus portal's own layout.

## Drivers

A driver knows how to put a value into one kind of control, and how to read what that control shows now.

- `src/drivers/native/`: native HTML controls
- `antd*.ts`, `element/`: Ant Design and Element Plus
- `aria.ts`, `searchBox.ts`, `dropdown.ts`, `asyncCascader.ts`, `virtualScroll.ts`: general lists, searches, async cascaders and virtual-scroll lists
- `wheel.ts`: phone wheel pickers
- `moka.ts`, `mokaMobile.ts`, `feishu.ts`, `feishuDesktop.ts`, `feishuMobile.ts`, `beisen.ts`, `workday/`: platform drivers

## Across frames

The background (`src/background/`) lists every frame in the tab, collects the fields each one recognised, and cuts the resume down per frame (`subset.ts`). A frame that does not answer in time is skipped. A frame that is still filling reports its progress every two seconds, and the background keeps waiting while it does, so a long form's report is not lost to a timeout.

Multi-page forms are walked by `autoAdvance.ts` and `wizardSession.ts`: press the page's own Next, wait for the next step, fill again, and stop at the last page or wherever you are needed.

## The resume model

`src/schema/` defines the resume with Zod v4: 21 modules, with field keys such as `education.school` and `attachments.portfolio`. `src/schema/fieldKeys.ts` lists every key, and the migrations upgrade older data. `src/editor/` holds the editor's logic, shared by the extension and the Android app.
