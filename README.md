# Cube & Sphere A-Frame Example

This project is a small A-Frame scene demonstrating a rotating cube whose color cycles through the hue spectrum and a stationary sphere. Clicking the cube pauses/resumes the animation and performs a strict RGB comparison between the cube and sphere color. A simple sky has also been added.

Files
- `index.html` — single-file scene containing the A-Frame markup and all JavaScript logic.

High-level behavior
- The cube rotates and continuously cycles its color by changing hue.
- Clicking the cube toggles pause/resume. When paused the script compares the cube color and sphere color strictly by RGB values.
  - If the normalized hex values are identical, it displays a message "Colors match exactly: rgb(r, g, b)".
  - If different, it displays both RGB tuples and the per-channel difference (cube - sphere), e.g.:
    `Cube RGB: (0,238,0) — Sphere RGB: (0,255,0) — Difference (cube - sphere): (0,-17,0)`.

Key functions and logic in `index.html`

- hslToHex(h, s, l)
  - Converts an HSL triple into a `#rrggbb` hex string. Used to set the cube color as the hue cycles.

- normalizeColorToHex(input)
  - Normalizes CSS color inputs (named colors like `green`, `#rgb` or `#rrggbb`, and `rgb(r,g,b)`) into a lowercase `#rrggbb` string.
  - Uses a temporary canvas 2D context to leverage browser color parsing for named colors and other CSS formats.

- hexToRgb(hex)
  - Converts a `#rrggbb` (or `#rgb`) hex string into an object `{ r, g, b }` with 0..255 integers.

- rgbDifference(a, b)
  - Returns per-channel difference `{ r: a.r - b.r, g: a.g - b.g, b: a.b - b.b }`.
  - This is used to show exactly how the cube differs from the sphere in each channel.

- showMessage(text, ms = 2000)
  - Writes the message to an overlay `<div id="message">` and hides it after `ms` milliseconds.

- Click handler on the cube
  - Toggles `paused` boolean.
  - When pausing, it reads `color` attributes from `#cube` and `#sphere`, normalizes them, converts to RGB and compares.
  - Comparison is strict: the normalized hex strings are compared directly (`cHex === sHex`). No fuzzy matching, rounding, or nearest-color mapping is used.

- Animation loop (requestAnimationFrame)
  - While not paused the loop updates rotation and advances the hue value. The cube color is updated via `hslToHex(currentHue, saturation, lightness)`.

Skybox
- A simple `<a-sky id="sky" color="#87CEEB"></a-sky>` was added to the top of the scene. It provides a pleasant sky blue background.
- Replacing the sky with an equirectangular texture is straightforward. Example (add inside `<a-scene>` and use `<a-assets>`):

  ```html
  <a-assets>
    <img id="my-sky" src="path/to/equirectangular.jpg">
  </a-assets>

  <a-sky src="#my-sky"></a-sky>
  ```

  If you prefer a cubemap (6 images), use an external cubemap shader or prepare a single equirectangular image.

How to test
1. Open `index.html` in a modern browser (Chrome, Edge, Firefox). For best results, serve it from a local static server (`http://`), though double-clicking the file will also work for basic testing.
2. Observe the cube rotating and cycling colors. Click the cube to pause. The overlay message will show either exact-match text or the RGB difference.
3. Modify `color` attributes on the `<a-box id="cube">` or `<a-sphere id="sphere">` to test different inputs (named colors, hex, `rgb()` strings).

Customization ideas
- Make the message overlay multi-line and use monospace for numbers to improve readability.
- Add an on-screen panel with the RGB values updated in realtime.
- Provide a toggle between strict and fuzzy comparison modes (strict = exact hex equality; fuzzy = allow small per-channel differences via a threshold).
- Load an HDR/equirectangular sky for a more realistic environment.

Notes
- The comparison logic intentionally avoids any nearest-color or named-color rounding: only normalized hex/RGB values are used for equality and differences.
- If you want me to wire an equirectangular URL or six cubemap images into the scene, provide the URLs and I will add them to the assets and update `index.html` accordingly.

---

If you want, I can improve the README with screenshots, code snippets from the current `index.html` (annotated), or add a small test page that exercises several color combos automatically.