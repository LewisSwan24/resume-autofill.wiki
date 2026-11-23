**English** · [简体中文](填写报告)

After each fill you see the result in three places: **outlines** on the page, the **summary card** beside the button, and the full **report** in the side panel.

## Outline colours

| Outline | Meaning |
|---|---|
| Green, 2px solid | Filled |
| Yellow, 2px dashed | Needs review: not written, or your own earlier answer kept |
| Red, 3px solid | Not recognised, or the fill failed |
| None | Nothing in your resume for it, or a field left alone on purpose |

## The seven outcomes

| Outcome | When | What to do |
|---|---|---|
| Filled `filled` | Written, then read back from the page and checked | A quick look is enough |
| Needs review `needs_review` | Several candidates score the same, or the box already holds your own answer | Pick a candidate in the side panel, or edit it |
| No option `no_option` | Your resume has a value, but the list has no matching option | Choose the closest one yourself |
| Unmatched `unmatched` | It cannot tell what the field asks | Fill it yourself |
| Failed `action_failed` | Recognised, but the control would not take the value | Fill it yourself, and report it if it keeps happening |
| No data `no_data` | Recognised, but your resume has nothing for it | **Add them to your profile** on the summary card opens that exact input in the editor |
| No control `no_control` | Your resume has it, but the page has nowhere to put it | Usually nothing |

## Boxes that already hold an answer

Some sites, Feishu for one, open the form already filled in with what you sent last time. The rules:

- **Your own answers stay.** An answer already in a text box, a date box or a UI library's list is never overwritten. If it differs from the resume, the report marks it for review with the resume's value beside it.
- **What the site brought in by itself is replaced.** Account details such as your name, contact details and current location follow the resume.
- A plain `<select>` always shows its first option, so there is no telling whether you chose it. Those are filled as usual.

## Fields it never touches

Captchas, privacy and terms checkboxes, referral codes and employee numbers, and bot-trap fields are always left alone.

**Identity numbers** (ID card, passport, Hong Kong, Macau and Taiwan permits) are left empty by default too, and the report reminds you to type them. Set **Sensitive fields** to **Fill them** in the settings to have them written; the report still marks them as sensitive.

## Preview before filling

With **Preview before fill** on in the settings, pressing the button writes nothing yet. The side panel lists the values it is about to fill; untick fields or change text, then confirm.

## Multi-page forms

For applications split over several steps (Workday, for example), press **Advance to the last page**. The extension presses the page's own Next button, fills each step and carries on, and stops wherever you are needed. **It never presses a submit button**: the last page is yours to check, page by page, and submit. Some sites save a draft when Next is pressed, so keep that in mind.

## Entry cards

If your resume has three internships and the page shows one card, it presses that section's add button until there are enough cards, then fills them one by one. A card already on the page that matches one of your entries is not added again.
