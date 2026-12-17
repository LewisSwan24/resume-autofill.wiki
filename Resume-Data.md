<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-resume-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-resume-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-resume-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-resume-light.webp" width="880" alt="Resume data. What a resume can hold, and how to bring one in."></picture>

**English** · [简体中文](简历资料)

<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/editor-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/editor-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/editor-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/editor-light.webp" width="880" alt="Two resumes, side by side. Keep one in Chinese and one in English, and switch with one button. Import a PDF or Word file, and check each value before it is saved. The screenshot shows the resume library with a Chinese and an English resume."></picture>

## The 21 modules

| Kind | Modules |
|---|---|
| Single | Basics (including native place, household registration, student origin and current location), contact, work rights, job intention, application questions, emergency contact, diversity, self-introduction and hobbies |
| Repeatable | Education, work, projects, work samples, campus activities, awards, languages, certificates, skills, family, referees, custom answers |
| Files | Attachments |

Dates are `YYYY-MM` or `YYYY-MM-DD`; a wrong format is flagged in place. Changes save on their own.

## Attachments

Four slots: **resume**, **ID photo**, **transcript** and **portfolio**. Files are kept in IndexedDB, up to 10 MB each.

During a fill a file goes only to the frame that actually has an upload box. A box labelled 作品集, 作品附件 or Portfolio gets the portfolio; a box that asks for "resume/portfolio" in one gets the resume only. In the next version, each work sample can have a file of its own. Without one, it uses the portfolio file.

## Importing a PDF or Word resume

Upload a `.pdf` or `.docx` (up to 10 MB) on the options page. Parsing runs entirely on your machine (pdf.js for PDF, mammoth for Word), and every value it finds is shown next to the line it came from. Save it as a new resume, or merge it into an existing one after looking at the differences.

In the next version, the merge becomes an update. What the file says replaces the education, work, projects and skills in the resume you have open. Anything the file doesn't mention stays, and you can undo it. You can also leave out entries you don't want. A form takes skills and projects one at a time, so a shorter list makes a shorter fill.

## Chinese and English resumes

Each resume has its own language (`zh-CN` or `en-AU`), and a Chinese and an English resume can be paired. The `中 / EN` switch, in the side panel, at the top of the options page or on the floating button, changes both the resume and the interface language at once.

## Resume variants

You can keep several resumes with a different emphasis, such as one for engineering roles and one for product roles: hide sections, reorder them, highlight certain skills. Switch between them in the side panel at any time.

## Backup, vault and sync

| Feature | What it does |
|---|---|
| JSON export / import | Exports every resume and the settings (not the attachments). Importing replaces what you have, after asking. |
| Encrypted vault | Keeps your data encrypted under a password you choose (a PBKDF2-SHA256 derived key, AES-GCM). |
| Device-to-device sync | Two devices on the same local network scan a QR code to open a direct WebRTC link and send encrypted `.raf` data, with no relay server. A zip export works for moving it by hand. |

## Resume health check

Scores the resume on five things: complete contact details, numbers in your experience, varied verbs, a consistent timeline, and skills and common answers ready to go. Each item links straight to what needs changing.

## Templates and site recipes

- **Templates.** Free text such as a self-introduction can be a template with `{{company}}`, `{{role}}`, `{{name}}`, `{{school}}` and `{{major}}` placeholders, filled in per page. Resumes can also be exported as Word or HTML.
- **Site recipes.** Some sites ask questions of their own, such as "How did you hear about us?". Press **Pick field** in the side panel, then click that field on the page, to record a fixed answer or map it to an item of your resume. Recipes can be exported as a pack carrying a SHA-256 checksum, and importing a pack shows how it differs from your own recipes first.
