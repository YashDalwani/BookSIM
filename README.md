<div align="center">

# BookSIM

### *Experience books differently.*

An immersive, tactile 3D PDF book reader that turns any local PDF into a physical hardcover volume resting on a wooden reading table—running entirely in the browser with zero backend and zero paid APIs.

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-yashdalwani-FF5F5F?style=for-the-badge&logo=buy-me-a-coffee&logoColor=white)](https://www.buymeacoffee.com/yashdalwani)
[![Single File](https://img.shields.io/badge/Architecture-Single%20HTML%20File-222222?style=for-the-badge)](#getting-started)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local%20Browser-2e7d32?style=for-the-badge)](#privacy)

</div>

---


## Features

### Tactile 3D Hardcover & Reading Table
- **The Book *Is* Your PDF:** Drop or upload any `.pdf` file and BookSIM prints Page 1 directly onto the front hardcover, adapts the book's physical aspect ratio, and stamps the title in gold foil along the spine.
- **Closed-to-Open Mechanics:** Starts closed on a procedural walnut reading desk, swings open 180° onto the table with textured linen endpapers, and closes cleanly onto an embossed hardcover back cover.
- **Articulated Flexing Spine:** Features sculpted raised binding hubs, French-joint hinge creases, crimson-and-gold woven silk headbands, and a flexible spine that rounds when closed and flattens beneath the open gutter.
- **Natural Page-Turn Physics:** Subdivided pages rest along a realistic curved book-gutter arch and curl dynamically when clicked, dragged, or swiped.

### Atmosphere & Immersion
- **Three Desk Lighting Themes:** Switch between **Warm Study**, **Sunlit Desk**, and **Midnight Lamp**.
- **Procedural Ambient Soundscapes:** Built-in **Rainy Window**, **Crackling Fireplace**, and **Quiet Library** audio—plus subtle paper-rustle effects—synthesized locally with the Web Audio API (no external audio files or API keys).
- **Animated Silk Ribbon Bookmark:** Pressing `B` or tapping the bookmark icon lifts a 3D crimson swallowtail ribbon from behind the top edge of the book and drapes it onto the page. Bookmarks persist per book in `localStorage`.
- **Built-in Demo Edition:** Ships with *"The Art of Paper & Light"*, an illustrated 10-page hardcover demo book so anyone can try the experience immediately.

### Desktop & Mobile Ready
- **Dynamic Orientation Framing:** Automatically adjusts 3D camera distance and angle across desktop widescreens and mobile **portrait & landscape** layouts.
- **Native Touch & Mouse Gestures:** Supports drag/swipe page turns, pinch-to-zoom, two-finger orbit/tilt, and double-tap reading zoom.

---

## Controls

| Action | Desktop | Mobile / Touch |
| :--- | :--- | :--- |
| **Open / Turn Page** | Click or drag page edge, or `←` / `→` keys | Tap edge or quick-flick swipe |
| **Bookmark Spread** | Press `B` or click ribbon icon | Tap ribbon icon in dock |
| **Orbit Camera** | Right-click drag (or toggle Free Orbit) | Two-finger drag |
| **Zoom** | Scroll wheel / dock zoom controls | Pinch-to-zoom or double-tap |
| **Load PDF** | Click Upload in dock or drag & drop `.pdf` | Tap Upload in dock |

---

## Getting Started

BookSIM is built as a self-contained single-file web app (`folio3d-reader.html`) with no build step required.

### Option 1: Open Directly
1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/booksim.git
   cd booksim
   ```
2. Open `folio3d-reader.html` directly in any modern WebGL-enabled browser (Chrome, Safari, Firefox, Edge)—or serve it locally:
   ```bash
   npx serve .
   ```

### Option 2: Deploy to GitHub Pages
1. Rename `folio3d-reader.html` to `index.html` (or keep it in the root).
2. Go to **Settings → Pages** in your GitHub repository.
3. Set the source branch to `main` and folder to `/ (root)`.

---

## Tech Stack

- **[Three.js](https://threejs.org/)** — WebGL 3D scene, procedural wood/linen/foil textures, soft shadows, curved page-curl geometry, and animated silk ribbon mesh.
- **[PDF.js](https://mozilla.github.io/pdf.js/)** — Client-side PDF parsing and progressive sliding-window page rendering.
- **Web Audio API** — Procedural ambient soundscapes and synthesized page-turn audio.
- **`localStorage`** — Persistent per-book bookmark storage (`booksim_bookmarks_v1`).

---

## Privacy

All PDF files are processed locally inside your browser using PDF.js. Your documents are never uploaded to a server, tracked, or stored externally.

---

## Support

If **BookSIM** made reading feel a little more magical, consider supporting its development:

<a href="https://www.buymeacoffee.com/yashdalwani" target="_blank">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-red.png" alt="Buy Me A Coffee" height="48" />
</a>

---

## License

MIT License — feel free to fork, customize, and build upon it.
