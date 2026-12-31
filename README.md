# MathRise Academy website

A static site (HTML, CSS, JavaScript). No build step and no server code.
Address once published: https://ahmeoo9.github.io/MathRise/

To view it on your computer, unzip and double-click `index.html`.

## 1. Add your contact details

Edit **only** `js/config.js`, in any text editor or on GitHub (open the file, click the pencil).

| Setting | What to enter |
|---|---|
| `whatsappNumber` | Country code then number, digits only (`91` followed by 10 digits for India) |
| `contactEmail` | Your academy email |
| `whatsappCommunityUrl` | `https://chat.whatsapp.com/...` invite, or a WhatsApp channel link |
| `googleFormUrl` | Full form link (section 2) |
| `googleFormProgramEntry` | Optional (section 3) |

Keep the quotation marks and commas. Anything missing or in the wrong format shows as "coming soon" and never links to a fake destination.

## 2. Create the Google Form and link a Google Sheet

1. Go to https://forms.google.com and create a blank form named "MathRise Academy: Demo Class Registration".
2. Suggested questions (keep it short):
   - Student name (short answer, required)
   - Parent or guardian name (short answer, required)
   - WhatsApp number (short answer, required)
   - Class (multiple choice: SSC Class 10, Intermediate 1st Year, Intermediate 2nd Year)
   - Program of interest (multiple choice, spelled exactly: `SSC Excellence`, `SSC Concept Builder`, `Intermediate Achievers`, `Intermediate Concept Mastery`, `Not sure yet`)
   - Preferred timing (short answer, optional)
   - "I am the parent or guardian, or have their permission, and agree to be contacted about this demo." (checkbox, required)
3. Open the **Responses** tab and choose **Link to Sheets**, then create a new spreadsheet. Google then adds each response to that sheet.
4. Publish the form, allow anyone with the link to respond, and leave sign-in requirements and file-upload questions off.
5. Copy the responder link, open it once in your browser, and copy the address that ends in `/viewform`. Put it in `googleFormUrl`.

A short `https://forms.gle/...` link also opens the form, but the on-page embed and program pre-fill need the full `/viewform` address.

Keep the response sheet private: it holds children's and parents' details.

## 3. Pre-fill the program (optional)

1. In the form editor, open the three-dot menu and choose the pre-filled link option.
2. Select any program, then get and copy the link.
3. In it, find `entry.123456789=...` for the program question.
4. Set `googleFormProgramEntry: "entry.123456789"` with your own number.

Without this, the site asks the visitor to pick the same program inside the form.

## 4. Publish on GitHub Pages

1. On GitHub, under the account `ahmeoo9`, create a **public** repository named exactly `MathRise`.
2. Choose **Add file > Upload files**. Drag in the **contents** of the unzipped `MathRise-Academy` folder (`index.html` must be at the top level of the repository). Commit.
3. Open **Settings > Pages**. Under "Build and deployment" choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and Save.
4. Wait a few minutes, then open the address above.

`.nojekyll` and `404.html` are included. Files beginning with a dot can be hidden on your computer; the site still works if `.nojekyll` is left out. If you rename the repository, change `/MathRise/` in `404.html` and the addresses near the top of `index.html`.

## 5. Change the logo, text or pictures

- Logo files are in `assets/logo/`: `mathrise-logo.png` (hero and footer), `mathrise-logo-horizontal.png` (header), `mathrise-emblem.png` (registration card), `favicon.png`, `apple-touch-icon.png`. Replace a file keeping the same name. There is no SVG logo because the original was supplied as a PNG.
- Wording is in `index.html`.
- Pictures in `assets/images/` are original vector illustrations made for this site. To use photographs, add them there and change the matching `src` in `index.html`. Use only photos you have the right to use, with consent for any student shown.

## 6. Checklist

**Tested in Chromium at widths from 320 to 1440 px, served under `/MathRise/`**
- [x] No horizontal overflow, broken images, dead in-page links or console errors
- [x] Navigation, active section marker, mobile menu
- [x] Program buttons scroll to registration and preselect the program
- [x] FAQ accordion and teaching-approach steps
- [x] With made-up test values: WhatsApp, email, community and form links are built correctly, and the embed loads a stand-in page
- [x] Content still visible with JavaScript off

**Needs your details, then a real test**
- [ ] Google Form link, and one test response appearing in your Sheet
- [ ] WhatsApp number
- [ ] Email address
- [ ] Community invite link
- [ ] Optional program pre-fill code

**Please confirm before publishing**
- [ ] Who earned "Intermediate State Rank 7" and "SSC Class 10 Mandal 1st Rank", and in which year. The site does not say whether these belong to a teacher or a student; adding that, truthfully, will help parents.
- [ ] The demo and enrollment process as written: the demo is free, you contact the family to arrange it, registering carries no commitment, and fees and timings are discussed directly.
- [ ] Program descriptions match what you teach.

**Also check yourself:** Safari on a real iPhone, and a real Android phone.
