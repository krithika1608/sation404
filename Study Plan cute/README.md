# Station 404: The Last Transmission

An original 404 page for the haX.baby 404 Hackathon (theme: The Last Transmission, Haunted).
A missing URL is the last frequency of a station that went silent. Play a 10-level haunted
match-3 to recover the night operator's final broadcast. Run out of moves and the signal is lost.

**Broken URL to submit:** `https://YOUR-SITE.netlify.app/signal/last-night`  (any missing path works)

## Run locally
The whole page is one self-contained file (`404.html`: CSS, JS, image and audio inline).
```
python3 -m http.server 8080 --directory site
```
Open any missing path to see it served with a real 404 (see Deploy). Opening `404.html` directly also works.

## Deploy on Netlify (real HTTP 404 on any missing path)
Netlify serves `404.html` from the publish root with status 404 for every unknown path, including nested ones, on direct request and reload. No redirect rules needed.
- **Drag and drop:** open https://app.netlify.com/drop and drop the `site` folder (it holds `index.html` and `404.html`).
- **From Git:** push this repo, then Add new site > Import from Git. `netlify.toml` sets the publish folder to `site`.
- **Check:** open `https://YOUR-SITE.netlify.app/signal/last-night`, then DevTools > Network > the document request should show Status 404. Reload it and try a second invented URL.

## Controls
Tap two neighbouring candies, or swipe one. Keyboard: arrow keys move, Enter selects.
Match 4 = striped, L/T = cursed blast, match 5 = blood moon.
Sound is off by default (toggle on the home screen). A Jump scares toggle turns the ghost off. Reduced-motion settings are respected (the ghost fades in without movement, no flash or vibration).
Home buttons return to the game's home screen. To add a link back to your real site on that screen, set `SITE_URL` near the end of `404.html`.

## Credits
- Scream: dragon-studio-scary-scream-401725.mp3 (source and licence: FILL IN)
- Ghost moan: dragon-studio-creepy-ghosts-moan-sfx-482866.mp3 (source and licence: FILL IN)
- Ghost face image: scary.png (source and licence: FILL IN)
- Candy art, background and other sounds: drawn or synthesised in code.

## AI disclosure
Code, design iteration and image cleanup were produced with Claude (Anthropic) as a design partner.
The three assets above were supplied by the team. Describe your own work: FILL IN.

## Story (short)
The station kept broadcasting after everyone left. Each frequency you tune returns one line of
the night operator's last night, and the way out was never a broadcast.
