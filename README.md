# Morse Key

Learn Morse code by ear and by thumb, with a real telegraph key, a paper tape and a coach that adds one letter at a time.

**Live site:** https://vadym-rogynskyi.github.io/morse-key/

![Screenshot of Morse Key](cover.jpg)

## What it does

- Straight key input by mouse, touch or space bar with live decoding
- Koch-style lessons that unlock letters as you improve
- Translator with sound, light and paper tape
- Speed control from 5 to 30 words a minute
- Progress saved on your device

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
