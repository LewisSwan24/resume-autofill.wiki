<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-faq-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-faq-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-faq-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-faq-light.webp" width="880" alt="FAQ. When something goes wrong."></picture>

**English** · [简体中文](常见问题)

### I pressed the button and nothing was filled

- If it says "This page has nothing to fill", the form has usually not finished loading. Wait until its inputs appear, or reload the page, and press again.
- Check that the resume chosen in the side panel matches the page's language (a Chinese application wants your Chinese resume).
- A form inside an iframe is fine: every frame is scanned. Pages that Chrome closes to extensions (such as `chrome://` pages and the Chrome Web Store) cannot be filled.

### Why are some fields yellow and empty?

Several candidates scored the same, or the list had no option matching your resume, or the box already held your own answer. It would rather leave the field to you than fill in a value that may be wrong. You can pick a candidate or edit it in the side panel. See [Fill Report](Fill-Report).

### Will it overwrite answers I gave before?

No. Text, dates and list answers you gave yourself are kept. Only your name, contact details and location, which the site brings in by itself, are updated from the resume.

### The school name will not fill

Many campus sites take the school from a search box that asks the site's own server. The extension types the school's name and waits for the results; on a slow connection, or when the site spells the school differently, it may not find a match. Try the school's full official name in your resume.

### Will it press Submit for me?

No. Even **Advance to the last page** presses only Next and stops at the last page. Some sites save a draft when Next is pressed, so keep that in mind.

### Why was my ID number not filled?

By default it only reminds you. Set **Sensitive fields** to **Fill them** in the settings.

### Is my data uploaded anywhere?

No. There is no server and no analytics. See [Privacy and Security](Privacy-and-Security).

### How do I use it on my phone?

Install the Android app and open application links in its browser. Where the browser cannot go, such as WeChat mini programs, use the resume keyboard. See [Android App](Android-App).

### The new Android version won't install

The next version has a permanent signature, so Android won't put it over an app from 0.4.0 or earlier. Export your resumes, uninstall the old app, install the new one and import them. See [Android App](Android-App#moving-to-the-next-version).

### A site fills badly. How do I report it?

Open an issue on GitHub with the site's address, which fields went wrong and what you saw. **Do not paste your resume or screenshots showing your personal details.**
