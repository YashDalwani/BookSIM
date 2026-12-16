<div align="center">

# BookSIM

### *Experience books differently.*

An immersive, tactile 3D PDF book reader and personal 3D library that turns your local PDFs into physical hardcover volumes—stored on a smoked-walnut bookcase and read on a wooden desk, entirely in your browser.

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-yashdalwani-FF5F5F?style=for-the-badge&logo=buy-me-a-coffee&logoColor=white)](https://www.buymeacoffee.com/yashdalwani)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local%20Browser-2e7d32?style=for-the-badge)](#privacy)

</div>

---

## Features

### 3D Library Room & Persistent Bookshelf
- **Walk From Desk to Bookshelf:** Leave your reading table and glide smoothly across the study room to a 3-tier smoked-walnut bookcase (`L` key or **Library** in the dock), complete with warm brass picture sconces, brushed-brass inlays, recessed gallery lighting, and archival shelf stacks.
- **Physical 3D Volumes:** Every PDF you add stands upright on the wooden shelves as a bound hardcover whose thickness scales to its page count—featuring gold-foil stamped spines, woven headbands, recessed cream page blocks, an "On Desk" gold medallion for your active book, a peeking crimson ribbon on read volumes, and a crisp rendered Page 1 front cover.
- **Pick Up, Inspect & Carry to Desk:** Hover any spine to pull it gently forward, click or tap to lift the book into your hand at a framed 3/4 gallery angle, drag to turn it in 3D, and carry it smoothly back onto your wooden desk—resuming right at the spread where you left off.
- **Shift, Search & Manage Your Shelf:** Reorder books directly along the 3D shelves (`‹ Shift` / `Shift ›` or `Shift + ←` / `Shift + →`), filter larger collections with live shelf search (auto-appears at 4+ volumes), add multiple PDFs at once via drag-and-drop or the glowing 3D **+ ADD PDF** slot, and safely remove volumes with inline two-step confirmation.
- **Offline Local Persistence:** Full PDF binaries and high-resolution covers stay saved on your device in **IndexedDB** (with a `localStorage` fallback for compact PDFs), while your shelf order, active volume, per-book reading progress, and bookmarks persist in **`localStorage`**.

### Tactile 3D Hardcover & Reading Table
- **The Book *Is* Your PDF:** Drop or upload one or multiple `.pdf` files and BookSIM prints Page 1 onto the front hardcover, adapts the book's physical aspect ratio and block thickness, and stamps the title in gold foil along the spine.
- **Closed-to-Open Mechanics:** Starts closed on a procedural walnut reading desk, swings open 180° onto the table with textured linen endpapers, and closes cleanly onto an embossed hardcover back cover.
- **Articulated Flexing Spine:** Features sculpted raised binding hubs, French-joint hinge creases, crimson-and-gold woven silk headbands, and a flexible spine that rounds when closed and flattens beneath the open gutter.
- **Natural Page-Turn Physics:** Subdivided pages rest along a realistic curved book-gutter arch, respond to desktop hover corner-peels, and curl dynamically with spring-damped momentum and landing settle when clicked, dragged, or swiped.
- **Pages Overview & Direct Jump:** Open the slide-up thumbnail drawer to browse lazy-rendered page previews or jump straight to any page number.

### Atmosphere, Audio & Liquid Glass UI
- **Three Study Lighting Themes:** Switch smoothly between **Warm Study**, **Sunlit Desk**, and **Midnight Lamp**—synchronizing 3D desk lamps, library brass sconces, drifting dust motes, and the Liquid Glass interface.
- **Adaptive Liquid Glass Interface:** Floating capsules, popovers, and library inspector cards with pointer-tracking specular sheen, spring transitions, and `prefers-reduced-motion` support.
- **Procedural Ambient Soundscapes:** Built-in **Rainy Window**, **Fireplace**, and **Quiet Library** audio—plus synthesized page-rustle, page-land, and hardcover-thud effects—generated locally with the Web Audio API (no external audio files or API keys).
- **Animated Silk Ribbon Bookmark:** Pressing `B` or tapping the bookmark icon lifts a 3D crimson swallowtail ribbon from behind the top edge of the book and drapes it onto the current spread. Bookmarks persist per book in `localStorage`.
- **Built-in Demo Edition:** Ships with *"The Art of Paper & Light"*, an illustrated 10-page hardcover demo book so anyone can explore the desk and 3D library right away.

### Desktop & Mobile Ready
- **Four Camera Presets & Dynamic Framing:** Cycle between **Reading**, **Top-Down**, **Desk 3/4**, and **Free Orbit** views, with automatic framing across desktop widescreens and mobile **portrait & landscape** layouts.
- **Smart Single-Page Portrait Mode:** On narrow phone screens, next/previous steps cleanly from the left page to the right page before turning the sheet so text stays comfortable to read.
- **Native Touch & Mouse Gestures:** Supports drag/swipe page turns, pinch-to-zoom, two-finger orbit/tilt, double-tap reading zoom, and touch panning across the 3D library shelves.

---

## Controls

### Reading Desk

| Action | Desktop | Mobile / Touch |
| :--- | :--- | :--- |
| **Open / Turn Page** | Click or drag page edge, `←` / `→`, or `Space` | Tap edge or quick-flick swipe |
| **Enter 3D Library** | Press `L` or click **Library** in dock | Tap **Library** in dock |
| **Bookmark Spread** | Press `B` or click ribbon icon | Tap ribbon icon in dock |
| **Orbit Camera** | Right-click drag (or toggle **Free Orbit**) | Two-finger drag |
| **Zoom** | Scroll wheel, `+` / `-`, or dock zoom buttons | Pinch-to-zoom or double-tap |
| **Add PDFs** | Click **Add PDF** in dock or drag & drop `.pdf` files | Tap **Add** in dock |

### 3D Library Room

| Action | Desktop | Mobile / Touch |
| :--- | :--- | :--- |
| **Pick Up / Inspect Book** | Click any book spine (or `←` / `→` to step through) | Tap any book on the shelf |
| **Turn Held Book** | Drag left or right while holding a book | Drag left or right while holding |
| **Carry Book to Desk** | Click **Carry to Desk**, double-click spine, or press `Enter` | Tap **Carry to Desk** or tap held book again |
| **Shift Shelf Order** | Click `‹ Shift` / `Shift ›` or press `Shift + ←` / `→` | Tap `‹` / `›` in the inspector |
| **Pan Shelves** | Drag empty space or scroll wheel | Drag across the shelves |
| **Put Back / Return to Desk** | Click empty space, press `Esc`, or press `L` | Tap empty space or **Desk** |
| **Add PDFs to Shelf** | Click the 3D **+ ADD PDF** slot, **Add PDFs**, or drop `.pdf` files | Tap the 3D **+ ADD PDF** slot or **Add** |

---

## Tech Stack

- **[Three.js](https://threejs.org/)** — WebGL 3D study room, procedural walnut desk and bookcase textures, brass sconces, dust motes, soft shadows, curved page-curl geometry, interactive 3D shelf volumes, and animated silk ribbon mesh.
- **[PDF.js](https://mozilla.github.io/pdf.js/)** — Client-side PDF parsing, high-resolution cover rendering, and progressive sliding-window page caching.
- **Web Audio API** — Procedural ambient soundscapes and synthesized tactile page/cover audio.
- **IndexedDB & `localStorage`** — Local multi-PDF binary and cover persistence (`booksim_library_db_v1`), library catalog/order/reading progress (`booksim_library_meta_v1`), and per-book bookmarks (`booksim_bookmarks_v1`).

---

## Privacy

All PDF files are processed and stored locally inside your browser using PDF.js, IndexedDB, and `localStorage`. Your documents are never uploaded to a server, tracked, or stored externally.

---

## Support

If **BookSIM** made reading feel a little more magical, consider supporting its development:

<a href="https://www.buymeacoffee.com/yashdalwani" target="_blank">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-red.png" alt="Buy Me A Coffee" height="48" />
</a>

---

## License

MIT License — feel free to fork, customize, and build upon it.
