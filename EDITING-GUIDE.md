# Pinsight Website: Editing Guide

## The golden rules
1. Only change text between > and <, or inside quote marks " ".
2. Never delete a < , > or " symbol.
3. Every save is kept. If something breaks: open the file, click "History", open the last version that worked, and copy it back.
4. After saving, wait 1–2 minutes, then refresh the website (Ctrl+F5 on a laptop).

## What each file does
- index.html: the whole website (all the words, pages and layout)
- images/ (folder): every picture the website uses
- robots.txt: tells Google it is allowed to read the site
- sitemap.xml: gives Google the website address
- EDITING-GUIDE.md: this guide (visitors never see it on the website)

## The easiest way to edit
1. Open the repository on GitHub.
2. Press the full stop key ( . ) on your keyboard. A full editor opens in your browser.
3. Click index.html on the left.
4. Find what you need:
   - Ctrl+F, then type: EDIT HERE  (jumps to every editable spot, marked with a pencil)
   - Ctrl+F, then type any word you can see on the website
5. Change everywhere at once (for example, a new phone number):
   Ctrl+Shift+H, old text in the top box, new text in the second box, then click "Replace All".
6. Save: click the branch icon on the left, type a short note (for example "new phone number"), then click "Commit & Push".

Quick edit without that editor: open index.html on GitHub, click the pencil, edit, then click "Commit changes".

## Where things are (search for these words with Ctrl+F)
| What | Search for |
|---|---|
| Homepage numbers (200+, 9, 6+) | EDIT HERE: HOMEPAGE NUMBERS |
| Founder buttons (About page) | EDIT HERE: FOUNDER CONTACT BUTTONS |
| Contact page email, phone, location | EDIT HERE: CONTACT PAGE DETAILS |
| Contact page social buttons | EDIT HERE: CONTACT PAGE SOCIAL BUTTONS |
| Footer social icons | EDIT HERE: FOOTER SOCIAL ICONS |
| Footer email and phone | EDIT HERE: FOOTER CONTACT DETAILS |
| Floating WhatsApp button | EDIT HERE: floating WhatsApp |
| Where the contact form sends messages | EDIT HERE: where the contact form |
| Details Google reads (email, phone, links) | EDIT HERE: business details Google |

## Changing the email or phone number
Use Replace All (Ctrl+Shift+H) so every copy changes together.
- Email: replace pinsightdigitals@gmail.com with the new email.
- Phone number, which appears in 3 forms. Replace all 3:
  1. 2348109259944     (WhatsApp links: country code, no + and no spaces)
  2. +2348109259944    (call links)
  3. +234 8109259944 and +234 810 925 9944   (text people read)

## Adding a social media page (Instagram, Facebook, TikTok, X, YouTube)
1. Search: ADD A SOCIAL PAGE
2. Below it are ready-made lines that look like this:
   <!-- <a href="PASTE-INSTAGRAM-LINK" ... >Instagram</a> -->
3. Delete <!-- at the start and --> at the end. The line now shows on the site.
4. Replace PASTE-INSTAGRAM-LINK with your real link (keep the quote marks):
   https://instagram.com/yourpagename
5. Repeat under: ADD A SOCIAL ICON (the footer)
6. Optional, for Google: search "sameAs" and add your link to the list in the same style:
   "https://www.linkedin.com/in/yaya-ayomide-128ba9384",
   "https://github.com/yayaayomi",
   "https://instagram.com/yourpagename"
   (every line ends with a comma except the last one)

## Adding or changing photos (no code needed)
Upload the photo with the exact name below. The website finds it by its name.

| Where it shows | File name | Shape |
|---|---|---|
| Homepage top | images/hero-wide.jpg | wide (1600 x 900) |
| About page top | images/about-wide.jpg | wide (1600 x 900) |
| Founder section | images/founder.jpg | portrait (1080 x 1350) |
| Portfolio: Abiodun Global Services | images/portfolio/ags.jpg | wide |
| Portfolio: Silverson College | images/portfolio/silverson.jpg | wide |
| Portfolio: Olaprime Services | images/portfolio/olaprime.jpg | wide |
| Portfolio: Highlight Elect & Mechanical | images/portfolio/highlight.jpg | wide |
| Portfolio: Affluence Global | images/portfolio/affluence.jpg | wide |
| Logo | images/logo.png | transparent PNG |
| Browser tab icon | images/favicon.png | square PNG |

Before uploading:
- Names must be lowercase, with no spaces. (Hero.JPG will NOT work; hero-wide.jpg will.)
- Shrink each photo at squoosh.app or tinypng.com to under 300 KB so the site loads fast.

To upload:
1. Open the right folder on GitHub first (images, or images/portfolio).
2. Add file → Upload files → drag in the photo → Commit changes.
3. To replace a photo, upload a new one with the SAME name into the SAME folder.

To create a folder: Add file → Create new file → type the folder name, a slash, then any file name
(for example: images/portfolio/readme.txt) → Commit. The slash creates the folder.

## Uploading a new version from Claude (a zip)
1. Unzip it on your computer first. GitHub cannot open zip files.
2. On a laptop, drag the files and folders in (do not use the "choose your files" button, because it cannot pick folders).
3. Upload the CONTENTS of the unzipped folder, not the folder itself.
4. Files with the same name are replaced automatically.

## If something looks wrong
| Problem | Fix |
|---|---|
| Site shows "404" | Check that index.html is at the top level (not inside a folder). Check Settings → Pages: main, /(root) |
| A photo does not show | The name or folder doesn't match exactly (check capital letters and .jpg vs .jpeg) |
| Old version still showing | Wait 2 minutes, then Ctrl+F5, or open the site in a private window |
| I broke the page | index.html → History → open the last good version → copy it back |
| Is my update live? | The "Actions" tab shows a green tick when it is published |

## If the website address changes (for example, a new domain)
Replace the old address with the new one in 3 places:
1. robots.txt (the Sitemap line)
2. sitemap.xml (inside <loc> </loc>)
3. index.html: search "canonical" and "og:image"
art 2: The two extra files

You don't need either file for the website to work. Both are for search engines.

robots.txt is a note to search engines like Google. It says "you're allowed to read this whole site, and here's my sitemap." Without it, Google would still find the site, just with less guidance.

sitemap.xml is a short list of your website's address that you hand to Google. Because your site is a single page, it only contains one link. It helps Google find and index you faster.

Why I included them: you asked whether the site can be found in search. These two files are the standard starting point, and every professional site has them.

If you change things later:

Your website address changes (a new domain or a renamed repository). Update the address inside both files, as in the last section of the guide. If you forget, the site still works, and Google may just take a little longer to notice.
You delete them. Nothing breaks, and the site works normally.
You add new pages later. Add a new <url><loc>…</loc></url> line to sitemap.xml for each page, or ask me to update it.
