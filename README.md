# Satpal Swami — Personal Website

A responsive, single-page personal brand and portfolio website.

## Design
- Obsidian Graphite and Classic Metallic Gold
- Dark-only visual theme
- English-only content
- Responsive desktop, tablet and mobile layouts
- Gallery lightbox and mobile navigation

## Sections
Home, About, Professional Journey, Projects, Maritime Training, Skills, Education, Gallery, Interests and Contact.

## Images
The 15 gallery images and featured portraits are loaded from the public image files in this repository:
`https://raw.githubusercontent.com/satpalswaminehra/satpalswami/main/image_XX.jpg`

If the images are moved to Supabase Storage later, update the image URLs in `index.html`.

## Run locally
This is a static site. Open `index.html` in a browser, or run a local static server:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy
Import this repository into Vercel and use the repository root as the project root. No build command or framework preset is required; the output is the root directory. A custom domain can be connected after it is purchased.

## Notes
- The site does not include a bilingual switch or downloadable profile PDF, as requested.
- No AI Office content is included.
- No database, existing StudentHubHelp infrastructure, DNS or email configuration is modified.
- The contact email and social links are displayed as supplied.
- Add verified certificate scans or further project URLs only after they are provided.
