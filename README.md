# NANDHA.DEV

[Live portfolio](https://nandha-001.github.io/) · [KeepMind AI v4 live demo](https://keepmind-ai.shirs-nandhakumar-40e.workers.dev/) · [KeepMind AI v4 source](https://github.com/nandha-001/KeepMind-AI-ver4)

KeepMind AI v4 is the featured independently built project. The portfolio includes actual sample screenshots and links to the live application and source repository.

Personal portfolio of Nandha Kumar P. — final-year B.Tech Artificial Intelligence & Data Science student, Anand Institute of Higher Technology (2023–2027), CGPA 8.2/10.

## Project structure

| File | Purpose |
|---|---|
| index.html | Semantic HTML: navigation, animated hero, projects, experience, education, skills, certifications, résumé, contact, and dialog container |
| style.css | Dark emerald theme, responsive bento layout, gradients, portrait effects, animation keyframes, breakpoints, focus and reduced-motion styles |
| script.js | Project data, card rendering, category filters, case-study dialogs, recruiter mode, mobile menu, scroll progress, scroll reveal, mouse tilt, animated canvas particles |
| portrait.webp | Original user-supplied portrait |
| Nandha-AI-Developer.pdf | AI developer résumé |
| Nandha-Software-Engineer.pdf | Software engineer résumé, CGPA corrected to 8.2/10 |
| README.md | Setup, deployment and code explanation |

No npm dependencies, backend, API keys, or build command are needed.

## Preview locally

Open index.html in a browser. Alternatively, use a Python static server from the extracted folder:

    python -m http.server 8000

Then open http://localhost:8000.

## Publish to GitHub Pages

Before publishing, review the résumé PDFs. They include personal contact information (including a phone number and email). Only publish details you want accessible on the public internet. Consider updating the PDFs to remove the phone number if you prefer. The two PDFs are downloadable assets, not private files when deployed.

1. Sign in to GitHub as nandha-001.
2. Create a new repository named nandha-001.github.io (for a user site), if this name is not already used. If it is used, do not overwrite it; create a separate repository named portfolio instead.
3. Unzip the source package. Upload the files from inside this folder at the root of the repository, not the whole zipped folder. Commit to the main branch.
4. Go to repository Settings > Pages.
5. Under Build and deployment choose Deploy from a branch, then main and / (root). Save.
6. Wait for deployment and open the URL displayed in Pages settings. The expected URL for the user site is https://nandha-001.github.io/; for the portfolio project repository, it is https://nandha-001.github.io/portfolio/.
7. Test navigation, project filters, project details, recruiter mode, résumé downloads, email link, and mobile layout.

Official guide: https://docs.github.com/en/pages/quickstart

### Optional Git commands (college computer)

Run from the extracted source directory after creating an empty GitHub repository and authenticating to GitHub. If the repository already has commits, clone it first and copy these files into that clone instead.

    git init
    git add .
    git commit -m "Build NANDHA.DEV portfolio"
    git branch -M main
    git remote add origin https://github.com/nandha-001/nandha-001.github.io.git
    git push -u origin main

If you chose portfolio instead, replace the remote URL with https://github.com/nandha-001/portfolio.git. Do not enter your account password or access token into source code.

## Edit the portfolio

- Name, intro, email, education, work history, certifications and résumé URLs: index.html.
- Project information: the data array near the top of script.js. Each project has title, type, label, description, technologies, icon, illustrative preview label, glow color and case study details. Keep source and demo links accurate.
- Recruiter summary: the recruiter click handler in script.js. Update this separately if education or experience changes.
- Theme: CSS custom properties at the top of style.css (background, text, accent and border colors).
- Animations: @keyframes enter, pulse, rotate, float and marquee in style.css. IntersectionObserver in script.js reveals content on scroll; pointermove handlers create mouse-light and portrait tilt; canvas animation draws moving particles. Visitors with reduced motion preferences get reduced or disabled motion.
- Navigation: fragment links jump to named sections. The mobile menu switches the open class and updates aria-expanded.
- Project filters: each button sets the active category and hides nonmatching cards; aria-pressed keeps filter state accessible.
- Case studies: native HTML dialog showModal() renders the selected project's details, then restores focus after closing.
- Résumés and photo: replace the corresponding local file using the same filename (or update its references in both HTML and JavaScript).
- Illustrative project artwork does not represent actual project screenshots; repository and demo links are not individually verified.

## Important

This is a standalone copy of the current private portfolio, without hosting credentials, Git history or platform configuration. Both uploaded résumé variants now use CGPA 8.2/10. Review all claims and contact details before public publication. The portfolio is deployed via GitHub Pages.
