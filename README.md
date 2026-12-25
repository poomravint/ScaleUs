# Scale Us Web Edition

A responsive, **100% offline-first** pass-and-play web edition of the cooperative party board game **Scale Us**, built as a standalone single-file application (`index.html`) for PC, tablet, and mobile devices—no backend or internet connection required.

**Live Demo:** https://poomravint.github.io/ScaleUs/

## Features

- **Single-Device Pass-and-Play:** Designed for 4–15 players sharing one phone, tablet, or laptop with distinct color-coded player tiles.
- **5-Phase Game Flow:**
  1. **Setup:** Add/edit player names, choose the number of rounds (default: 8), and toggle sound effects.
  2. **Question Reveal:** Draws a random unused Thai question with a reroll option.
  3. **Secret Numeric Input:** Privacy curtain screen (`ส่งเครื่องให้: [ชื่อผู้เล่น]`) hides previous answers while each player submits their number.
  4. **Ordering Phase:** Players discuss and reorder hidden name tiles from lowest to highest using touch-friendly Up/Down controls (or drag-and-drop).
  5. **Sequential Reveal & Scoring:** Tap to flip each tile one by one from top to bottom—valid ascending values (including ties) score `+1`, while out-of-order values are flagged automatically.
- **123 Thai Questions Included:** Built-in `QUESTIONS` array with numeric, percentage, and `0–100` scale prompts—easy to add, edit, or reorder directly in `index.html`.
- **Responsive & Touch-Friendly:** Optimized for portrait mobile, tablet, and desktop layouts with large touch targets, `touch-action: manipulation`, and safe-area inset support.
- **Local Persistence & Audio:** Saves players, current round, used questions, total score, and round history in `localStorage`, plus optional Web Audio API sound effects.

## Getting Started

1. Clone the repository:
   ```bash
   git clone [https://github.com/poomravint/ScaleUs.git](https://github.com/poomravint/ScaleUs.git)
   cd ScaleUs
