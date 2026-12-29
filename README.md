# Vedic Mathematics Website — Mathematics by Randhir Sir

A responsive, multi-page static website with a navy-blue and gold academic design.

## Included
- `index.html` — landing page and flyer-style hero
- `courses.html` — guided lessons and worked examples
- `calculator.html` — interactive near-base multiplication, square-ending-in-5 and product tools
- `quiz.html` — five-question interactive MCQ practice with instant explanations
- `register.html` — student enquiry form (browser-local demo only)
- `admin.html` — local enquiry preview and CSV export (demo only)
- `assets/css/style.css` — responsive visual design
- `assets/js/app.js` — interactions and demo logic

## Run locally
Open `index.html` in a modern browser. No build step is required.

## Publish with GitHub Pages
1. Create a GitHub repository, for example `vedic-mathematics-website`.
2. Upload all files and folders while preserving the structure.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Open the published URL shown by GitHub Pages.

## Important production notes
This package is a static front-end demo. The enquiry form saves data in the current browser's `localStorage`; it does not transmit submissions to the site owner. The admin page is intentionally not secure and must not be used for real personal data.

Before accepting real registrations:
- Add a secure backend/API and database.
- Add admin authentication, role-based access and server-side validation.
- Use HTTPS, rate limiting, backups and appropriate security monitoring.
- Publish a privacy policy and terms, and obtain appropriate consent.
- Configure email notifications through a trusted server-side service.
- Never place secret keys or passwords in front-end JavaScript.

## Educational accuracy
Examples are intended as introductory demonstrations. Learners should understand the reasoning, verify answers and also practise standard mathematical methods. The site does not claim that every technique is faster or universally applicable.
