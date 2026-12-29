# YouTube Clone

A static YouTube-inspired interface built with HTML, CSS, and JavaScript. The page includes a sidebar, category chips, video cards, and embedded video previews.

## Getting started

You need a modern web browser. No package installation or build step is required.

1. Clone the repository and enter the project directory.

   ```bash
   git clone https://github.com/vanshgupta9090/YouTube-Clone.git
   cd YouTube-Clone
   ```

2. Start a local server with Python 3.

   ```bash
   python3 -m http.server 8000
   ```

3. Open [http://localhost:8000](http://localhost:8000) in your browser. Press Ctrl+C in the terminal to stop the server.

You can also open `index.html` directly. Video thumbnails and embedded playback require an internet connection and may be affected by browser or YouTube restrictions.

## Project structure

- `index.html` — Page markup, navigation, and video cards.
- `style.css` — Layout and visual styles.
- `app.js` — Sidebar toggle and video preview interactions.
- `categories/` — Image assets used by the interface.

## Using the interface

- Use the menu button to toggle the sidebar.
- Hover over a video thumbnail to load a muted preview.
- Focus a video card and press Enter or Space to pin playback. Press Escape to unpin it.

The interface is a front-end demo. Search and category controls are visual elements and do not implement a search or filtering service.

## Checking changes

After editing, refresh the page and verify that the sidebar toggles, thumbnails load, and video previews respond to pointer and keyboard input. Check the browser console for errors. There is no automated test command configured in this repository.
