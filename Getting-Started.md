<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-start-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-start-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-start-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-start-light.webp" width="880" alt="Getting started. Install it and fill your first form."></picture>

**English** · [简体中文](安装与上手)

## Install the release

1. Download `resume-autofill-<version>-chrome.zip` from [the latest release](https://github.com/LewisSwan24/resume-autofill/releases/latest) and unzip it.
2. Open `chrome://extensions` and turn on **Developer mode** at the top right.
3. Click **Load unpacked** and choose the folder you unzipped.

You need Chrome 114 or later, because the extension uses the side panel. For the phone, see [Android App](Android-App).

On first install the welcome page opens with two **made-up** sample resumes, one Chinese (`zh-CN`) and one English (`en-AU`). They are only for trying it out, so replace them with your own.

## Add your own resume

Open the **options page** from the extension icon, the side panel or the summary card:

- fill in the 21 modules directly (changes save on their own);
- or import a PDF or Word resume and check each value before saving (see [Resume Data](Resume-Data));
- put your resume PDF, ID photo, transcript and portfolio file under **Attachments**.

## Fill your first form

1. Open an application page.
2. Open the side panel from the toolbar icon and pick the resume to use. The `中 / EN` switch flips between your Chinese and English resumes.
3. Press the floating button at the bottom right. You can drag it, each site remembers where you put it, and `Alt` + arrow keys move it too.
4. Check the outlines on the page and the summary card, and deal with the yellow and red fields (see [Fill Report](Fill-Report)).
5. Look the form over yourself, then submit it yourself.

## Try it on the test pages first

The repository ships three test sites, for native HTML, Ant Design and Element Plus:

```powershell
pnpm fixtures:build
pnpm fixtures:preview     # fixed port 4173
```

| Page | Address | Sample resume |
|---|---|---|
| Native HTML (English) | <http://localhost:4173/native/> (with an iframe) | English sample |
| Ant Design (Chinese) | <http://localhost:4173/antd/> | Chinese sample |
| Element Plus (Chinese) | <http://localhost:4173/element/> | Chinese sample |

## Build it yourself

You need Node.js 22 or later and pnpm.

```powershell
git clone https://github.com/LewisSwan24/resume-autofill.git
cd resume-autofill
pnpm i
pnpm build          # output in .output/chrome-mv3
```

Load `.output/chrome-mv3` the same way as a release. After each new `pnpm build`, press the reload icon on the extension's card.
