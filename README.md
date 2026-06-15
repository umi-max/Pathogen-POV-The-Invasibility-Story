# Pathogen POV: The Invasibility Story

A 5-act HTML5 Canvas animation that tells the science of pathogen invasibility from the pathogen's own (very smug) perspective.

**Live Demo:** [https://umi-max.github.io/pathogen-pov](https://youtu.be/EdimHvr1u6s)

---

## What Is This?

Based on peer-reviewed research on **The Invasibility Equation** - three factors that determine how susceptible an ecosystem is to invasive pathogens:

- **Environmental Heterogeneity** - diverse landscapes offer more ecological niches for pathogens to exploit
- **Human Activity** - global trade and travel act as free express delivery for uninvited microscopic guests
- **Climate** - warmer, more humid conditions accelerate pathogen life cycles and expand their geographic range

The animation translates this science into a humorous first-person pathogen narrator with big dreams and zero shame.

---

## The 5 Acts

| Act | Title | What Happens |
|-----|-------|-------------|
| 0 | **Intro** | Meet our protagonist — a smug green blob with flagella |
| 1 | **Getting In** | A cargo ship crossing at night; the pathogen hitches a ride on a mango crate |
| 2 | **Finding Real Estate** | The pathogen bounces across mountains, forests, wetlands, coast, and city — spoiled for choice |
| 3 | **Thriving** | Warm, humid conditions trigger exponential multiplication |
| 4 | **The Equation** | Free ride + too many neighborhoods + perfect weather = you're not leaving |

---

## Features

- Pure HTML5 Canvas — zero dependencies, no build step required
- 30 fps `requestAnimationFrame` animation loop with scene-local timing
- Wobbly procedural pathogen character with animated flagella and expressive face
- Scene transitions with fade-to-black
- Keyboard navigation (`←` `→` `Space` to advance, `P` to pause)
- Dot navigation HUD
- **⏺ Record button** — captures the full animation directly to MP4 (Chrome/Edge) or WebM (Firefox) using the browser's `MediaRecorder` API — no server or software needed
- `prefers-reduced-motion` accessible fallback

---

## How to Use

### View locally
Just open `index.html` in any modern browser. No server required.

### Record the video
1. Open `index.html` in Chrome or Edge
2. Click the **⏺ Record** button in the bottom HUD
3. The animation resets to Act 0 and records automatically
4. After ~41 seconds the video downloads as `pathogen_pov.mp4`
5. Click **⏹ Stop** at any time to end early

### Deploy to GitHub Pages
1. Create a new GitHub repository (e.g. `pathogen-pov`)
2. Upload `index.html` and `README.md`
3. Go to **Settings → Pages**
4. Set Source to **Deploy from a branch → main → / (root)**
5. Save — your animation will be live at `https://YOUR-USERNAME.github.io/pathogen-pov`

---

## Technical Notes

| Property | Value |
|----------|-------|
| Canvas resolution | 1390 × 780 px |
| Frame rate | 30 fps |
| Total runtime | ~40 seconds (auto-loops) |
| Recording bitrate | 10 Mbps |
| Dependencies | None |
| Browser support | Chrome 80+, Edge 80+, Firefox 75+, Safari 15+ |

---

## Credits

**Animation Designed by Hafiz Umair Masood Awan**

Science based on research into pathogen invasibility, ecological heterogeneity, and climate-driven range expansion.
