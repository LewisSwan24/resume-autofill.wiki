**English** · [简体中文](简历资料)

## The 19 modules

| Kind | Modules |
|---|---|
| Single | Basics (including native place, household registration, student origin and current location), contact, work rights, job intention, emergency contact, diversity, self-introduction and hobbies |
| Repeatable | Education, work, projects, campus activities, awards, languages, certificates, skills, family, referees, custom answers |
| Files | Attachments |

Dates are `YYYY-MM` or `YYYY-MM-DD`; a wrong format is flagged in place. Changes save on their own.

## Attachments

Four slots: **resume**, **ID photo**, **transcript** and **portfolio**. Files are kept in IndexedDB, up to 10 MB each.

During a fill a file goes only to the frame that actually has an upload box. A box labelled 作品集, 作品附件 or Portfolio gets the portfolio; a box that asks for "resume/portfolio" in one gets the resume only.

## Importing a PDF or Word resume

Upload a `.pdf` or `.docx` (up to 10 MB) on the options page. Parsing runs entirely on your machine (pdf.js for PDF, mammoth for Word), and every value it finds is shown next to the line it came from. Save it as a new resume, or merge it into an existing one after looking at the differences.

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
