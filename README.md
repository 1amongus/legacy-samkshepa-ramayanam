# सङ्क्षेपरामायणम् — Saṅkṣēpa Rāmāyaṇam (Legacy Edition)

The original-themed e-learning tool for studying **Saṅkṣēpa Rāmāyaṇam** (Summary of Rāmāyaṇa) — the first 100 ślokas from the Bālakāṇḍa of Vālmīki Rāmāyaṇam.

> This is the **legacy/classic** version with the original UI theme, fixed to work in modern browsers. For the modernized version with updated fonts, colors, and UX, see [samkshepa-ramayanam-study](https://github.com/1amongus/samkshepa-ramayanam-study).

## 🌐 Live Demo

**[Open the App →](https://1amongus.github.io/legacy-samkshepa-ramayanam/)**

## ✨ Features

- **Split-View Interface** — Ślokas on the left, word-by-word analysis on the right
- **पदपाठः (Padapāṭha)** — Original Sanskrit text with sandhi-split forms
- **शब्दविश्लेषणम्** — Word-by-word morphological analysis
- **समासविग्रहः** — Compound analysis with tree diagrams (hover tooltips)
- **कारकविश्लेषणम्** — Sentence-level syntactic role diagrams (click links)
- **Trilingual** — Sanskrit, Hindi, and English meanings
- **9 Parts** — Covering all 100 ślokas

## 🚀 Getting Started

### Online (GitHub Pages)

Visit: **https://1amongus.github.io/legacy-samkshepa-ramayanam/**

The landing page provides an overview. Click **"Enter"** to open the study interface.

### Offline / Local

1. Clone this repository:
   ```bash
   git clone https://github.com/1amongus/legacy-samkshepa-ramayanam.git
   ```
2. Open `index.html` in any modern browser — no server required.

## 📁 Project Structure

```
├── index.html                  # Landing page with overview
├── ramayana-interface/
│   ├── index.html              # Main study interface (iframe-based)
│   ├── input.html              # Section selector
│   ├── style.css               # Interface styles
│   ├── sloka_infrm.htm         # Ślokas Part 1
│   ├── sloka2-9_infrm.html    # Ślokas Parts 2-9
│   ├── anusaaraka/             # Word-by-word analysis
│   │   ├── 1.html - 9.html    # Analysis pages per part
│   │   ├── wz_tooltip.js      # Tooltip engine
│   │   └── script.js          # Row visibility controls
│   ├── sr/karaka-analysis/     # Kāraka diagrams
│   ├── dot/                    # Samāsa tree diagrams
│   ├── pix/                    # Images and logos
│   └── help/                   # Help pages
├── COPYING.txt                 # GNU GPL v2 License
└── Instructions.txt            # Original instructions
```

## 🔧 Fixes Applied (v0.7)

This version includes the following fixes over the original v0.6 distribution:

1. **Removed frameset** — Replaced legacy `<frameset>` with modern `<iframe>` layout
2. **Removed broken dependencies** — Removed references to missing `imgbubbles.css/js` and external jQuery
3. **Fixed CSS** — Corrected invalid CSS comments (`//` → `/* */`)
4. **Fixed navigation** — Updated `input.html` to target parent iframes correctly

## 🙏 Credits

- **Content:** Rashtriya Sanskrit Sansthan, New Delhi
- **Interface:** Department of Sanskrit Studies, University of Hyderabad
- **Guidance:** Prof. Amba Kulkarni
- **Contributors:** Anil Kumar, Devanand Shukl, Sheetal Pokar, Monali Das

## 📄 License

Licensed under the **GNU General Public License v2** — see [COPYING.txt](COPYING.txt).
