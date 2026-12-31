# Happy New Year · 2027

**4,000 wireframe birds** dissolve into **460,000 particles**. The particles build a 3D globe of **"Happy New Year" in 117 languages**, the year **2027** comes up, the globe turns, then it bursts into gold fireworks. Built from the TouchDesigner-style heart reel, with three.js and custom GLSL in a single HTML file.

## Run it in VS Code
1. Open the `happy-new-year-td` folder in VS Code.
2. Open the terminal (Ctrl + `) and run:
   ```bash
   npx serve .
   ```
   (needs [Node.js](https://nodejs.org)). Or right-click `index.html` → **Open with Live Server**.
3. Open the link it prints, e.g. http://localhost:3000.

Don't double-click `index.html`: browsers block `phrases.json` on `file://` pages, so it must be opened through a local server like above.
It needs internet: three.js and the Noto fonts for all 117 scripts load from the jsDelivr CDN.

The page fills the whole window. **Controls:** `Space` pause · `R` restart · add `?t=10` to the URL to jump to 10 s.

## Export the exact MP4 (1080 × 1920, 30 fps)
```bash
pip install playwright imageio-ffmpeg
python -m playwright install chromium
python render.py
```
This renders every frame in order and saves `happy_new_year_2027.mp4`.

## Files
| File | What it does |
|---|---|
| `index.html` | Everything: bird flock, particle globe, dot-matrix greetings, 2027 title, post effects, camera, HUD |
| `phrases.json` | "Happy New Year" in 117 languages and the font each script uses |
| `render.py` | Frame-by-frame MP4 export |
| `fonts/` | Space Grotesk + JetBrains Mono for the titles and HUD |

## Change things
- **Colours:** `GOLD` / `ICE` in the particle shader, and `vC` in the word shader.
- **Bird count / particle count:** `NB`, `NT`, `NS` at the top of the script.
- **Timing:** `TD0…VAN1` (dissolve, assemble, firework) and the `KEYS` camera path.
- **Your own words:** edit `phrases.json` (`[language, text, script]`).
