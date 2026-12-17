<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-privacy-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-privacy-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-privacy-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-privacy-light.webp" width="880" alt="Privacy and security. Where your data is, and who gets to see it."></picture>

**English** · [简体中文](隐私与安全)

The full policy is in [PRIVACY.md](https://github.com/LewisSwan24/resume-autofill/blob/main/PRIVACY.md). This page adds the technical detail.

## Where your data is kept

| Place | What | Protection |
|---|---|---|
| Extension: `chrome.storage.local` | Resumes, settings | Only in this Chrome profile on this computer |
| Extension: IndexedDB | Attachment files | Same |
| Extension: encrypted vault (optional) | Resumes and settings | Your password, a PBKDF2-SHA256 derived key, AES-GCM |
| Android: private storage | Resumes, files, tracker, app state | AES-256-GCM under an Android Keystore key; left out of cloud backup and device transfer; "Delete all" removes the key too |

## Network

- Extension pages run under this CSP: `connect-src 'self' http://127.0.0.1:11434 http://localhost:11434; form-action 'none'; frame-src 'none'`. The only outside address they may reach is an Ollama on your own machine, and only after you switch it on.
- pdf.js's worker and character maps, and the interface fonts, are bundled with the extension; nothing loads from the web.
- No analytics, no error reporting, no update checks.
- Device-to-device sync is a direct WebRTC link on your local network (`iceServers: []`, so no STUN or TURN relay), and the data is encrypted before it is sent.

The Android app goes online only to load the pages you open in its browser.

## How data reaches a page

1. The background first asks each frame **which fields it recognised**. No resume content is sent in this step.
2. Each frame receives only the values for its own fields. Files go only to frames that actually have an upload box.
3. Content scripts run in Chrome's isolated world and talk to the background only over `chrome.runtime`. Resume data never crosses `window.postMessage`, and WXT's content-script startup broadcast is turned off.

In the Android app, a page receives your data only after you tap fill, and a form embedded from another site only after you approve that site by name.

## Extension permissions

| Permission | Why |
|---|---|
| `storage`, `unlimitedStorage` | Keep resumes, settings and attachments |
| `sidePanel` | The side panel report and resume switcher (Chrome 114+) |
| `webNavigation` | List the frames in the current tab so data goes out frame by frame. The `tabs` permission is not requested |
| `<all_urls>` | Recognise and fill forms on any recruitment site |

## The resume keyboard

- Reads only a slim copy of the resume: no attachments and no identity numbers.
- Shows no resume content in password boxes, on the lock screen, or in fields marked not to learn.
- Records nothing you type.
- A unit test inspects the keyboard's bytecode and fails if it refers to any network, broadcast, service or intent class.

## Clipboard (Android)

The app looks for a link on the clipboard only when you bring it to the front. It keeps only the time of the last clip and short fingerprints of the links you dismissed, never the copied text.

## Found a security problem?

Please do not post exploitable details in a public issue. Contact the repository owner privately on GitHub first.
