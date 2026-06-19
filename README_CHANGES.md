# What was changed

1. **SEO / professionalism**: added meta description, Open Graph tags, a generated favicon, and a more descriptive `<title>`.
2. **Resume download**: added a "Resume ↗" link in the nav bar and a "Download Resume" button in the hero. Upload your actual PDF as `resume.pdf` in the same folder as `index.html` (next to `style.css`) — the links will then work automatically. This is the single highest-impact addition for recruiters, since most award-winning portfolios put a one-click resume download front and center.
3. **Scroll progress bar**: a thin gradient bar at the top of the page that fills as the visitor scrolls — a small polish detail common on top-tier portfolio sites.
4. **Accessibility / ATS hygiene**: decorative SVG icons now have `aria-hidden="true"`, which keeps screen readers and ATS parsers focused on your actual text content (all of your info is in real HTML text, not images, which is already great for ATS).
5. **Nav branding**: added a small "Saranya." wordmark to the left of the nav for a more designed, "personal brand" feel.

## Suggested next steps (not done automatically)
- Add `resume.pdf` to the project root.
- Consider adding 1–2 live demo links (Vercel/Render/Netlify) next to the GitHub icons on your project cards — working live links are one of the biggest differentiators on award-site portfolios vs. student portfolios.
- Add a real headshot/avatar in the About section glass card for a more personal touch (optional, but common in award-winning portfolios).
