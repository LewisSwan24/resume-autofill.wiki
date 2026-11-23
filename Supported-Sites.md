**English** · [简体中文](支持的网站)

## Chinese campus-recruitment portals

| Platform | Desktop | Phone | Notes |
|---|---|---|---|
| **Moka** | Yes | Yes | Fills entries one at a time, skips entries the page already holds, school and major searches, multi-step forms |
| **Feishu Recruiting** (atsx generation) | Yes | Yes | Lists, place trees, school search, start and end months, the phone's year and month wheels |
| **Feishu Recruiting** (ud__ / formily generation) | Yes | Yes | Forms that open with your last application filled in; the two-level country and city tree for preferred locations |
| **Beisen** | Yes | — | Beisen Phoenix widgets |
| ByteDance, Nowcoder, Tencent | Yes | — | Company-run sites |

## International applicant tracking systems

| System | How |
|---|---|
| **Workday** | Its own adapter and drivers, including multi-step forms |
| **Greenhouse**, **Lever**, **Workable** | Their own adapters (Workable takes several education and work entries) |
| **Ashby**, **Rippling** | Their own adapters |
| PageUp, SmartRecruiters, SuccessFactors | Their own adapters, not yet checked against a recorded page |
| Breezy, Gem, Manatal, Pinpoint, Recruitee, Teamtailor, Zoho | The general engine, checked against recorded pages |

## UI libraries

A site that is not listed still works when it is built from common controls:

- Native HTML: text, select, radio and checkbox, date, file, rich text
- Ant Design: Select, DatePicker
- Element Plus: Select, Date, Cascader, Upload
- `react-select`
- ARIA comboboxes, search boxes and Yes/No button groups
- Open Shadow DOM and nested iframes

## What "checked against a recorded page" means

Each site marked that way has real application pages recorded and replayed offline on the developer's machine, then scored field by field. What every field should hold, and which ones should stay empty, is written down beforehand. The target is **zero wrong fills**: an empty field is better than a wrong one.

The recordings and their expectations stay on the developer's machine and are not in the repository, because they are pages from other people's sites. See [Development](Development) for how it works.

## Your site is not listed?

Try it. The general engine handles most forms. Fields it cannot fill are marked red or yellow, and you can:

1. record the site's own questions with **Pick field** in the side panel (see [Resume Data](Resume-Data#templates-and-site-recipes));
2. or open an issue on GitHub naming the site and the fields that went wrong. **Do not paste your personal details.**
