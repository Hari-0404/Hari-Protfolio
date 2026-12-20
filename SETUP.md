# Hari N. Portfolio — quick setup

## Included
- `index.html` — responsive professional portfolio with contrast palette, resume sections, mini work-style quiz and contact form
- `hari-professional.png` — studio-style edited portrait
- `GoogleAppsScript.gs` — Google Sheets form receiver

## Personal details / resume content
Resume details were used for the work history, internship, projects, education, skills and certifications. Review the dates/details before publishing. Your resume lists Cognizant September 2025–December 2026; the portfolio displays that as supplied.
- Gmail: Hari786.n@gmail.com
- Phone: 8939166638 (not displayed on the site to reduce spam; add it if you want)
- LinkedIn: currently a generic LinkedIn link because the resume only says “Hari N || LinkedIn.” Replace it with your exact profile URL in the footer.

## Connect form to Google Sheets
1. Create a Google Sheet named `Hari Portfolio Leads`.
2. Open **Extensions → Apps Script**.
3. Replace the editor contents with `GoogleAppsScript.gs` from this folder and save.
4. Choose **Deploy → New deployment → Web app**.
5. Set **Execute as: Me** and **Who has access: Anyone** (the public site needs access to submit leads). Deploy and authorize.
6. Copy the Web App URL ending in `/exec`.
7. In `index.html`, find `PASTE_YOUR_GOOGLE_APPS_SCRIPT_WEB_APP_URL_HERE` and replace it with your URL.
8. Save and publish the website. On first form submit, the script creates a `Website Leads` tab and records timestamp, name, email, phone, reason, message and quiz answer.

## Publish the site
For a simple static site, upload `index.html` and `hari-professional.png` to GitHub Pages, Netlify, or your hosting provider. Keep them in the same folder. No build tools required.

## Important privacy / production notes
- The form asks for contact details. Add a short privacy notice and collect only what you need.
- Apps Script “Anyone” deployment allows public submissions. Consider adding spam protection / CAPTCHA and validation before using at scale.
- The form uses `no-cors` for simple Apps Script submission, so the browser cannot verify the server's response; its success message means the request was sent, not that every field was confirmed in Sheets.
- The page is a starter portfolio and should be reviewed for factual accuracy, exact LinkedIn URL, and any preferred wording before business use.
