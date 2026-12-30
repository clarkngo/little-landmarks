# Little Landmarks

Cozy, scroll-driven 3D days out at famous places. Each landmark is a short story in five scenes, built with [Three.js](https://threejs.org/) in a single HTML file. No build step.

Live site: https://clarkngo.github.io/little-landmarks/

## Landmarks

| Landmark | Folder | Status |
| --- | --- | --- |
| Space Needle, Seattle | [`space-needle/`](space-needle/) | Live |
| Pike Place Market, Seattle | [`pike-place/`](pike-place/) | Live |
| City University of Seattle | [`cityu-seattle/`](cityu-seattle/) | Live |
| Snoqualmie Falls, Washington | [`snoqualmie-falls/`](snoqualmie-falls/) | Live |
| McCormick Park, Duvall | [`mccormick-park/`](mccormick-park/) | Live |
| Bonifacio Monument, Caloocan | [`bonifacio-monument/`](bonifacio-monument/) | Live |
| Mount Sinai, Egypt | [`mount-sinai/`](mount-sinai/) | Live |
| Raohe Street Night Market, Taipei | [`raohe-night-market/`](raohe-night-market/) | Live |
| Akihabara, Tokyo | [`akihabara/`](akihabara/) | Live |
| Canton Fair, Guangzhou | [`canton-fair/`](canton-fair/) | Live |
| PAX West, Seattle | [`pax-west/`](pax-west/) | Live |
| PAX Unplugged, Philadelphia | [`pax-unplugged/`](pax-unplugged/) | Live |
| Gen Con, Indianapolis | [`gen-con/`](gen-con/) | Live |
| CES, Las Vegas | [`ces/`](ces/) | Live |
| Leavenworth, Washington | [`leavenworth/`](leavenworth/) | Live |
| Fremont Troll, Seattle | [`fremont-troll/`](fremont-troll/) | Live |
| Bellevue Downtown Park | [`bellevue-downtown-park/`](bellevue-downtown-park/) | Live |

## Animated prototype

[Troll Sketchbook](https://clarkngo.github.io/animation-styles/pencil-troll/) redraws the Fremont Troll story as a pencil sketchbook: construction lines, contours, hatching, smudges, eraser highlights and margin notes, page by page.

## Adding a landmark

1. Copy `space-needle/` to a new folder, such as `golden-gate/`, and change the scene and chapter text.
2. Add one entry to the `LANDMARKS` array in the root `index.html`, with `slug` matching the folder name and `live: true`.

## Music

Each landmark page has its own track in `audio/`. It plays only after a visitor presses the music button or Play the day.

| Page | File | Credit |
| --- | --- | --- |
| Space Needle | `audio/morning-stroll.mp3` | Music by [Alexandr Kazantsev](https://pixabay.com/users/greenrocketaudio-57483102/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=604528) from [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=604528) |
| Pike Place Market | `audio/village-market.mp3` | Music by [Omar Faruque](https://pixabay.com/users/desifreemusic-28163210/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=608552) from [Pixabay](https://pixabay.com/music//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=608552) |
| City University of Seattle | `audio/back-to-school.mp3` | Music by [Andrii Poradovskyi](https://pixabay.com/users/lnplusmusic-47631836/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=502575) from [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=502575) |
| McCormick Park | `audio/morning-stroll.mp3` (shared with Space Needle for now) | Music by [Alexandr Kazantsev](https://pixabay.com/users/greenrocketaudio-57483102/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=604528) from [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=604528) |
| Bonifacio Monument | `audio/village-market.mp3` (shared with Pike Place for now) | Music by [Omar Faruque](https://pixabay.com/users/desifreemusic-28163210/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=608552) from [Pixabay](https://pixabay.com/music//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=608552) |
| Mount Sinai | `audio/the-egypt.mp3` | Music by [Aleksandar Curcic](https://pixabay.com/users/echobrainz-55095840/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=637064) from [Pixabay](https://pixabay.com/music//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=637064) |
| Raohe Night Market | `audio/chinese-holidays.mp3` | Music by [JonasBlakewood](https://pixabay.com/users/jonasblakewood-48502311/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=649435) from [Pixabay](https://pixabay.com/music//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=649435) |
| Akihabara | `audio/japan-international.mp3` | Music by [Patrick Evans](https://pixabay.com/users/croxroc-31683855/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=376426) from [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=376426) |
| Canton Fair | `audio/chinese-holidays.mp3` (shared with Raohe Night Market for now) | Music by [JonasBlakewood](https://pixabay.com/users/jonasblakewood-48502311/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=649435) from [Pixabay](https://pixabay.com/music//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=649435) |
| PAX West | `audio/back-to-school.mp3` (shared with City University of Seattle for now) | Music by [Andrii Poradovskyi](https://pixabay.com/users/lnplusmusic-47631836/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=502575) from [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=502575) |
| PAX Unplugged | `audio/village-market.mp3` (shared with Pike Place for now) | Music by [Omar Faruque](https://pixabay.com/users/desifreemusic-28163210/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=608552) from [Pixabay](https://pixabay.com/music//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=608552) |
| Gen Con | `audio/weekend-at-the-beach.mp3` (shared with Snoqualmie Falls for now) | Music by [EVGENY](https://pixabay.com/users/crab_audio-47493304/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=278154) from [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=278154) |
| CES | `audio/japan-international.mp3` (shared with Akihabara for now) | Music by [Patrick Evans](https://pixabay.com/users/croxroc-31683855/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=376426) from [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=376426) |
| Leavenworth | `audio/village-market.mp3` (shared with Pike Place for now) | Music by [Omar Faruque](https://pixabay.com/users/desifreemusic-28163210/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=608552) from [Pixabay](https://pixabay.com/music//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=608552) |
| Fremont Troll | `audio/morning-stroll.mp3` (shared with Space Needle for now) | Music by [Alexandr Kazantsev](https://pixabay.com/users/greenrocketaudio-57483102/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=604528) from [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=604528) |
| Bellevue Downtown Park | `audio/village-market.mp3` (shared with Pike Place for now) | Music by [Omar Faruque](https://pixabay.com/users/desifreemusic-28163210/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=608552) from [Pixabay](https://pixabay.com/music//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=608552) |
| Snoqualmie Falls | `audio/weekend-at-the-beach.mp3` | Music by [EVGENY](https://pixabay.com/users/crab_audio-47493304/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=278154) from [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=278154) |

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/.
