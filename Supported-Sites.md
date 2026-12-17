<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-sites-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-sites-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-sites-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-sites-light.webp" width="880" alt="Supported sites. Where it works, and how that was checked."></picture>

**English** · [简体中文](支持的网站)

## Campus portals in China

| Platform | Desktop | Phone | Checked on |
|---|---|---|---|
| **Moka** | Yes | Yes | Recorded pages |
| **Feishu Recruiting**, older forms (atsx) | Yes | Yes | Recorded pages |
| **Feishu Recruiting**, newer forms (ud__ and formily) | Yes | Yes | Recorded pages |
| **Beisen** | Yes | Not yet | Practice forms built like it |
| **Tencent**, **ByteDance**, **Nowcoder** | Yes | Not yet | Nothing real yet |

On these portals it fills entries one at a time, skips the ones the page already holds, searches for schools and majors, and works the place trees and the phone's date wheels.

## Applicant tracking systems

| System | How | Checked on |
|---|---|---|
| **Workday** | Its own adapter and drivers, with forms in several steps | Recorded pages |
| **Greenhouse**, **Lever**, **Workable**, **Ashby**, **Rippling** | Their own adapters | Recorded pages |
| **Personio**, **BambooHR**, **JazzHR**, **Jobvite**, **Oracle**, **Zoho** | Their own adapters | Recorded pages |
| **Breezy**, **Gem**, **Manatal**, **Pinpoint**, **Recruitee**, **Teamtailor** | The general engine | Recorded pages |
| **PageUp**, **SmartRecruiters**, **SuccessFactors** | Their own adapters | Nothing real yet |

## What "recorded pages" means

Real application pages were recorded once. They are replayed offline, filled with a made-up resume, and compared box by box with what was written down beforehand: what each box should hold, and which ones should stay empty. One wrong answer fails the run.

On 17 December 2026 the replay covered 31 pages from 20 platforms.

| | Result |
|---|---|
| Boxes that should be filled | 560 of 574 |
| Boxes filled with the wrong answer | 0 |
| Boxes that should stay empty | 293 of 293 |

Ten of the 14 misses need the live site, such as a school search or an address lookup that asks its server. The recordings stay on the developer's computer, because they are pages from other people's sites. [Development](Development) explains how it works.

"Nothing real yet" means the code for that site is written from what is known of its pages and has unit tests, but it has never filled a real form there. Expect to check more of it yourself.

## Other sites

A site that isn't listed still works when it is built from common controls:

- plain HTML: text, lists, radio buttons and checkboxes, dates, files and rich text
- Ant Design: Select and DatePicker
- Element Plus: Select, Date, Cascader and Upload
- `react-select`
- ARIA dropdowns, search boxes and Yes/No button groups
- open Shadow DOM, and frames inside frames

If a site asks a question of its own, press **Pick field** in the side panel to teach it the answer. [How that works](Resume-Data#templates-and-site-recipes)

If something is filled wrong, open an issue with the name of the site and the boxes that went wrong. **Leave out your personal details.**
