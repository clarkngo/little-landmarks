# Little Landmarks

Cozy, scroll-driven 3D days out at famous places. Each landmark is a short story in five scenes, built with [Three.js](https://threejs.org/) in a single HTML file. No build step.

Live site: https://clarkngo.github.io/little-landmarks/

## Landmarks

| Landmark | Folder | Status |
| --- | --- | --- |
| Space Needle, Seattle | [`space-needle/`](space-needle/) | Live |
| Pike Place Market, Seattle | [`pike-place/`](pike-place/) | Live |
| Snoqualmie Falls | | Planned |
| Fremont Troll, Seattle | | Planned |
| Leavenworth | | Planned |
| Bellevue Downtown Park | | Planned |

## Adding a landmark

1. Copy `space-needle/` to a new folder, such as `golden-gate/`, and change the scene and chapter text.
2. Add one entry to the `LANDMARKS` array in the root `index.html`, with `slug` matching the folder name and `live: true`.

## Music

Background music: Music by [Alexandr Kazantsev](https://pixabay.com/users/greenrocketaudio-57483102/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=604528) from [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=604528). The file is `audio/morning-stroll.mp3`, shared by every landmark page. It plays only after a visitor presses the music button or Play the day.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/.
