# Interactive Profile Card

[Live website](https://adithyakumarjha21.github.io/interactive-profile-card/) · [Adithya Kumar Jha](https://github.com/AdithyaKumarJha21)

A single-page profile for the AveFold Software Engineer practical assignment. Visitors can explore a pixel-art landscape, switch between sunset and moonlight, and save my contact details without filling out a form.

## Screenshots

| Light · Sunset | Dark · Moonlight |
| --- | --- |
| ![Golden sky and orange lake reflections above the light profile card](screenshots/light.jpg) | ![Moonlit mountains and purple lake above the dark profile card](screenshots/dark.jpg) |

## Features

- Open a draft in the configured email app or copy the address with a confirmation message. A selectable address is available if automatic copying fails.
- Download a vCard 3.0 with my name, job title, email and GitHub URL.
- Visit GitHub in a separate tab with opener isolation.
- Switch themes with the sun and moon button. Both themes keep the same landscape geometry.

## Run locally

The page uses semantic HTML, CSS Grid and Flexbox, inline SVG, vanilla JavaScript and the Canvas 2D API. All runtime code lives in **index.html**. The screenshots are documentation only.

Open index.html directly, or use a local server for a consistent browser origin and clipboard support. With Git and Python 3 installed, run the following commands.

```sh
git clone https://github.com/AdithyaKumarJha21/interactive-profile-card.git
cd interactive-profile-card
python -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/` in your browser. No build step, package installation or API key is required.

## Rendering and theme persistence

A seeded drawing routine creates mountains and pine trees on a 240 × 108 pixel grid. The renderer caches the terrain, foreground and sky gradient for each active theme. It mirrors thin strips of the shoreline with small horizontal offsets to simulate waves. Drifting clouds and twinkling stars share the same animation loop.

The page reads `profile-theme` from localStorage before rendering. Without a saved choice it follows the system colour scheme. Selecting a theme overrides that default. If storage is unavailable the switch still works for the current visit.

## Responsive design and accessibility

The contact row becomes a two-column grid on small screens. Skill badges wrap, and the controls have visible focus indicators and keyboard labels. Use Tab to move between actions, Enter to follow links, and Space or Enter to activate buttons. A live status region announces copy feedback.

## Performance

The browser schedules frames with requestAnimationFrame and limits drawing to about 15 frames per second. The loop stops when the document is hidden. Reduced-motion mode displays a still scene and disables animated transitions. The vCard uses one reusable object URL.

## Testing and limitations

| Check | Observed result |
| --- | --- |
| Layout in both themes | No horizontal overflow or unintended collisions at 320, 375, 425, 768, 1024 and 1440 CSS pixels |
| Keyboard and contrast | Five controls reachable in order with visible focus. Lowest sampled text contrast was 5.62 to 1 in light mode and 8.74 to 1 in dark mode |
| Theme | Both manual selections survived refresh |
| Contact actions | Verified clipboard text, copy feedback, downloaded vCard fields and GitHub destination |
| Offline operation | Theme, copy and download worked after the local server stopped with the page already open |
| Motion | Simulated hidden-tab and reduced-motion events stopped frame scheduling |

Tests used browser viewports rather than physical devices. Native mail application launch and contact imports were not verified. Clipboard permissions vary by browser. The hosted URL requires a connection for an uncached first load, and visiting GitHub requires network access.

## Author

[Adithya Kumar Jha](https://github.com/AdithyaKumarJha21) · Software Engineer · Bengaluru, India
