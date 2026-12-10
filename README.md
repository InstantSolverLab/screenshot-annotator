# Screenshot Annotator

**Mark up screenshots in your browser: free, private, and works offline.**

Paste a screenshot and add arrows, boxes, highlights, text and numbered steps. Blur or black out private details, crop it, add a polished frame, then copy or download the result. Your image never leaves your device.

### ▶ [Open Screenshot Annotator](https://instantsolverlab.github.io/screenshot-annotator/)

No account, no install, no upload. Open the link and start.

---

## Features

- **Arrows, lines, boxes and ovals.** Point at exactly what matters. Boxes and ovals can have a soft tinted fill.
- **Highlighter.** Marks text like a real marker pen.
- **Pen.** Freehand drawing.
- **Text.** Plain text with an outline so it stays readable on any background, or as a solid-color label. Five font sizes.
- **Numbered steps.** Each click places the next number (1, 2, 3…), which is ideal for walkthroughs and instructions.
- **Blur, pixelate or black box.** Hide names, emails, account numbers and anything else private.
- **Spotlight.** Dims everything except the area you choose.
- **Crop.** Trim the image down to the part that matters.
- **Frame.** Adds padding, a background (gradients, dark, light or white), rounded corners and a soft shadow, so screenshots look polished when shared.
- **Edit anything.** Select, move, resize, recolor or delete any mark. Unlimited undo and redo (up to 100 steps).
- **Export.** Copy to the clipboard, or download as PNG or JPEG.
- **Autosave.** Your image and marks are kept in your browser, so they're still there if you close the tab.
- **8 colors and 4 thicknesses.**

## How to use it

1. **Take a screenshot.**
   - Windows: <kbd>Win</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd>
   - Mac: <kbd>Cmd</kbd> + <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>4</kbd>
2. **Paste it** into the page with <kbd>Ctrl</kbd> + <kbd>V</kbd> (<kbd>Cmd</kbd> + <kbd>V</kbd> on a Mac). You can also drag and drop an image file, or click **Open an image**.
3. **Mark it up** with the toolbar.
4. **Hide private details** with Blur. For passwords and account numbers, choose **Black box**: blur and pixelation can sometimes be reversed.
5. **Crop and frame** it if you like.
6. **Copy** it and paste it straight into an email, chat or document, or **Download** it as a PNG or JPEG.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| <kbd>V</kbd> | Select and move |
| <kbd>A</kbd> | Arrow |
| <kbd>R</kbd> | Box |
| <kbd>E</kbd> | Oval |
| <kbd>L</kbd> | Line |
| <kbd>H</kbd> | Highlight |
| <kbd>P</kbd> | Pen |
| <kbd>T</kbd> | Text |
| <kbd>N</kbd> | Numbered step |
| <kbd>B</kbd> | Blur / pixelate / black box |
| <kbd>S</kbd> | Spotlight |
| <kbd>C</kbd> | Crop |
| <kbd>Shift</kbd> while drawing | Snap arrows and lines to straight angles (every 45°) |
| <kbd>Alt</kbd> + click | Select a mark without switching tools |
| Double-click text | Edit it |
| <kbd>Esc</kbd> | Finish text / deselect / leave crop |
| <kbd>Ctrl</kbd> + <kbd>Enter</kbd> | Finish text |
| <kbd>Delete</kbd> / <kbd>Backspace</kbd> | Delete the selected mark |
| Arrow keys | Nudge the selected mark (hold <kbd>Shift</kbd> for 10 px) |
| <kbd>Ctrl</kbd> + <kbd>Z</kbd> | Undo |
| <kbd>Ctrl</kbd> + <kbd>Y</kbd> or <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd> | Redo |
| <kbd>Ctrl</kbd> + <kbd>C</kbd> | Copy the finished image |
| <kbd>Ctrl</kbd> + <kbd>S</kbd> | Download as PNG |

On a Mac, use <kbd>Cmd</kbd> in place of <kbd>Ctrl</kbd>.

## Use it offline

The whole app is a single HTML file with no dependencies, so you can keep your own copy:

- **Easiest:** open the [live page](https://instantsolverlab.github.io/screenshot-annotator/) and save it with <kbd>Ctrl</kbd> + <kbd>S</kbd> (<kbd>Cmd</kbd> + <kbd>S</kbd> on a Mac).
- **Or** download `index.html` from this repository.

Then double-click the file to open it in your browser, with or without an internet connection.

## Privacy

- Everything happens in your browser. There is no server, no account, no analytics and no tracking.
- The page's Content Security Policy blocks all network requests, so the app *cannot* send your image anywhere.
- Your current image and marks are saved only in your browser's local storage (IndexedDB), on your device, so your work survives closing the tab. Opening a new image replaces it.

## Browser support

Works in current versions of Chrome, Edge, Firefox and Safari, on desktop and on touch screens. **Copy** needs a browser that allows copying images to the clipboard. If yours doesn't, the app will tell you, and you can use **Download** instead.

## License

[MIT](LICENSE). Free to use, change and share.
