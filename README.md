# Inven Tory — Concept Art Portfolio

A personal portfolio site of AI-generated concept art: speculative worlds, industrial designs, and atmospheric environment studies.

- [Portfolio Site](https://inventory50.github.io/portfolio-site/): AI-generated concept art portfolio with four speculative-world series

<img src="https://inventory50.github.io/portfolio-site/portrait.jpg" alt="Portrait of Inven Tory" width="200">

## Projects

| Project | Frames | Theme |
| --- | --- | --- |
| **Iron Frontier** | 8 | Colossal walkers, quarry excavators, and heavy haulers on rugged frontier terrain |
| **Futuristic City** | 4 | Rain-slicked megacity canyons, sunlit harbors, and neon waterfronts |
| **Elysian Heights** | 4 | A peaceful utopian counterpoint: white stone, gardens, and cities in the clouds |
| **Jungle Occupation** | 4 | An industrial military outpost pressing into an alien rainforest |

## About the artwork

All images in the four projects are **AI-generated concept art**, not photographs. Futuristic City is inspired by the cyberpunk genre and Jungle Occupation by science-fiction jungle-colony worlds. Any fictional brand names shown in the images belong to their respective owners, and these projects are not affiliated with any film, game, or company.

## Site features

- Single-page layout: About, Skills, Selected work, Contact
- Four project tiles with a 2×2 image cover and a full-screen viewer (arrow keys, Esc to close, captions and series labels)
- Light and dark themes (follows the system setting, with a manual toggle)
- Responsive design with a mobile menu
- Accessibility: skip link, keyboard navigation, alt text on every image, reduced-motion support
- No frameworks or build step, just one HTML file with inline CSS and JavaScript

## Repository structure

```
portfolio-site/
├── index.html     # the whole site (HTML, CSS, JavaScript)
├── portrait.jpg   # hero portrait
├── README.md
└── images/        # concept art used by the project tiles and viewer
```

## Editing the site

- **Text and layout:** edit `index.html` directly.
- **Add or change an image in a series:** save the file in `images/`, then edit that series' list in the `SERIES` section near the bottom of `index.html` (file name, caption, and alt text). To change a tile's cover, edit the four `<img>` tags in that project's tile.
- **Add a new project tile:** copy an existing `<article class="project reveal">` block in the Selected work section, change the series name, titles, and images, and add a matching entry to `SERIES`.

## Running locally

Open `index.html` in a browser. No server or install is needed.

## Hosting

The site is published with GitHub Pages from the `main` branch (root folder). Changes go live a minute or two after they are pushed.

## Contact

GitHub: [@InvenTory50](https://github.com/InvenTory50)
