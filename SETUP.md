# Sanjay Kumar — Animated GitHub Profile Kit

## Included
`README.md`, `hero.svg`, `about-life.svg`, `stack.svg`, `id-dashboard.svg`, `connect.svg`, and `.github/workflows/profile-3d.yml`.

## Publish
1. Create a public GitHub repository named exactly your GitHub username.
2. Upload README and the five SVG files to the repository root.
3. Add the workflow at `.github/workflows/profile-3d.yml`.
4. Replace `YOUR_GITHUB_USERNAME` in README and workflow/connect SVG with your actual username.
5. Add your hobbies in `about-life.svg` and actual public project links in README.
6. Commit and open your GitHub profile.

## Notes
- Both supplied character PNGs and two WOFF2 font files are embedded as base64 in each SVG; no external image/font network requests.
- Animations use SVG SMIL/CSS only; no JavaScript.
- The uploaded set did not include the 2-second waving video. `hero.svg` animates its UI and still portrait; it does not fabricate video frames.
- CV does not list hobbies, GitHub username, public project URLs, or repository-star data. These remain marked for completion rather than invented.
- GitHub sanitization and SVG viewer support vary; some surfaces may show static fallbacks instead of animation or embedded fonts.
- The dashboard uses CV-grounded experience metrics and intentionally does not invent GitHub repository stats.
