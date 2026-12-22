# The Special One — José Mourinho Tribute

A cinematic, multi-page tribute to José Mourinho. The site explores his story, career, touchline personality, and legacy through bold typography, dark styling, gold accents, and football photography.

## Pages

- **Home** (`index.html`) — introduction, chapter cards, and career highlights.
- **About** (`about.html`) — a short profile of Mourinho and his approach to management.
- **Career** (`career.html`) — selected clubs, milestones, and trophy highlights.
- **Passion** (`passion.html`) — his touchline presence and emotional side of football.
- **Legacy** (`legacy.html`) — a closing tribute to “The Special One.”

The navigation links connect all five pages. The layout includes responsive breakpoints for smaller screens and reduced-motion support.

## Run locally

No build tools or package installation are required. Open `index.html` in a browser, or serve the folder with Python:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

The site loads the Anton and Inter fonts from Google Fonts when an internet connection is available; CSS fallback fonts are provided.

## Project files

```text
.
├── index.html
├── about.html
├── career.html
├── passion.html
├── legacy.html
├── style.css
└── images/
    ├── mourinho-celebration.jpg
    ├── mourinho-emotion.jpg
    ├── mourinho-photographers.jpg
    ├── mourinho-shush.jpg
    └── mourinho-trophy.jpg
```

All page layout and visual effects are defined in `style.css`. Replace the images in `images/` or update the image paths in the HTML to customize the photography.
