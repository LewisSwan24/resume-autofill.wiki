**English** · [简体中文](架构)

## One core, two shells

```mermaid
flowchart TB
    subgraph Core["Shared core: src/"]
        Schema["schema: the resume model (Zod)"]
        Dict["dictionary: bilingual words, options, places"]
        Engine["engine + fill: scan, classify, plan, fill, report"]
        Drivers["drivers + adapters: UI libraries, platforms, sites"]
        Import["import: offline PDF and Word"]
    end
    subgraph Ext["Chrome extension (WXT + React, MV3)"]
        BG["background"]
        CS["content script (every frame)"]
        Pages["options / side panel / floating button"]
    end
    subgraph Mobile["Android app (Capacitor)"]
        App["mobile/app: screens"]
        Inject["mobile/inject: the engine inside pages"]
        Native["native: vault, fill browser, keyboard"]
    end
    Core --> Ext
    Core --> Mobile
```

## The steps of one fill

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

`src/schema/` defines the resume with Zod v4: 19 modules, with field keys such as `education.school` and `attachments.portfolio`. `src/schema/fieldKeys.ts` lists every key, and the migrations upgrade older data. `src/editor/` holds the editor's logic, shared by the extension and the Android app.
