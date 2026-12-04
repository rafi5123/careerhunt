# CareerHunt — GitHub Pages starter

A bilingual (English/Bangla), responsive static career website with:
- Job search by keyword, country/city text and work type
- Browser location permission button (the included sample jobs do not have coordinates, so true nearby-distance sorting requires coordinates for real job records)
- Free CV builder with live preview and browser Print → Save as PDF
- Clearly marked Adsterra ad placeholders
- No build step, framework, server or database required for this starter

## Publish using GitHub only
1. Create a GitHub repository, for example `careerhunt`.
2. Upload **all files in this folder** to the repository root.
3. Open repository **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select branch `main`, folder `/ (root)`, then Save.
6. Wait for the Pages URL shown in Settings → Pages.

You do not need a separate hosting provider for this static version.

## Add verified job listings
Edit `jobs.js`. Each item needs:
```js
{title:"Job title", company:"Employer", location:"City, Country",
 country:"Country", type:"Full-time", work:"Remote",
 level:"Entry level", posted:"2026-12-04",
 applyUrl:"https://official-employer.example/jobs/123"}
```
Only publish real, current jobs. Replace demo entries and use official employer application URLs. GitHub Pages does not automatically collect jobs; automatic imports require an approved external feed/API and usually a backend or scheduled service.

## Add Adsterra ads
1. Register as a publisher and add/verify your website in Adsterra.
2. Create the ad format you want in your Adsterra dashboard.
3. Copy the exact ad code provided by Adsterra.
4. In `index.html`, find the comments `ADSTERRA ... CODE` and replace the placeholder text inside the matching `.ad-slot` with the supplied code.
5. Commit the change to GitHub. The live site updates after Pages redeploys.

The placeholders are not live ads. Ads only show after you obtain and install valid publisher code and the site is approved/eligible. Follow Adsterra's policies; avoid deceptive placements and excessive pop-ups.

## Important limitations
- This is a static GitHub Pages site. It has no admin dashboard, user accounts, server-side database, automatic job importer, application submission backend or email alerts.
- Location permission is requested only after the visitor clicks “Jobs near me”. For accurate distance sorting, add latitude and longitude to each job and implement distance calculation; the demo dataset intentionally does not pretend to have live nearby vacancies.
- CV data is processed in the visitor's browser and is not uploaded. PDF export uses the browser print dialog; choose “Save as PDF”.
- The language switcher translates the site interface. Job descriptions entered in `jobs.js` remain in the language you write them.
- This starter uses Google Fonts from an external font host. If you want absolutely no external requests, remove the `@import` line in `style.css` and use system fonts.
- Use a real contact email and publish your own Privacy Policy, Terms and Disclaimer before launch.
