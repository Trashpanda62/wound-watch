# Wound Watch

A phone-first prototype that tests one idea: can a phone photo track how a wound heals?

The person photographs a wound over several days. The page sorts the wound bed by color and shows the trend.

**This is a prototype. It is not a medical device and it does not diagnose.**

## What it does now

Everything is in one file, `index.html` (inline CSS and JS, no build step, no libraries).

- **Capture**: take a photo or pick one from the gallery (`<input type="file" capture="environment">`). The image is scaled down to 900 px.
- **Mark the wound**: the user drags and resizes an ellipse. Only pixels inside it are counted.
- **Classify**: `classifyPixel(r, g, b)` uses HSV thresholds (named constants at the top of the script) and returns one of
  `granulation` (red), `epithelial` (pale pink), `slough` (yellow), `green`, `necrotic` (black), `other`.
- **Summary**: tissue mix as a stacked bar with percentages, and an overlay that tints each class on the photo.
- **Flags**: `computeFlags(current, previous)` raises `ok` / `watch` / `act` flags
  (black tissue >= 5%, green >= 2%, slough >= 30%, change of 10 points or more since the last check, smaller area).
- **Timeline**: each saved check goes to `localStorage` key `woundwatch.entries.v1` (max 30), with a thumbnail, a note and a trend chart.
- **Second read by an AI model**: optional. See "Hosting notes".

Pure functions are on `window.WW`: `classifyPixel`, `analyzeImageData`, `computeFlags`.

## Run it

Open `index.html` in a browser. Any static host works. There is no server and no data leaves the device, except the optional AI read.

## Hosting notes

The page was first published as a Claude artifact. Two things follow from that:

- It does not use `getUserMedia`, because that host blocks the camera API. A normal HTTPS host can add a live camera view.
- The "Get a second read from Claude" button calls `window.claude.use("sample")`, which exists only inside Claude artifacts.
  Elsewhere the button stays hidden. To keep the feature on another host, replace that call with your own backend that sends the image to a vision model.
  Do not put an API key in the page.

## Known limits

- The HSV thresholds are first guesses. They are not tuned on real wound photos.
- Light, white balance and skin tone change the result. There is no color calibration.
- "Wound is smaller" compares ellipse size, so it depends on how the user places the ellipse. There is no real measurement.
- The trend chart spaces checks evenly, not by time.
- Data lives in one browser only. The browser can clear it.
- Touch dragging of the ellipse is checked in a headless browser only, not on many real devices.

## Suggested next steps

1. **Color reference card** in the photo (a printed card with known color patches and a known size). Use it to correct color and to measure real area in cm².
2. **Wound edge detection**: replace the hand-placed ellipse with segmentation, so the edge line and area are measured, not guessed.
3. **Trained model** for tissue classes, built on labelled wound images, across skin tones. Keep the color method as a baseline to compare against.
4. **Periwound signs**: redness spreading from the edge, swelling, maceration. These matter for infection and the color method does not look at them.
5. **Time-true trend** and side-by-side photo compare.
6. **Durable, private storage** with the user's consent. Wound photos are health data (HIPAA in the US, GDPR in the EU).
7. **Regulation**: software that flags infection or guides wound care is likely a medical device (FDA Software as a Medical Device in the US, MDR in the EU). Decide the intended use and the claims early. Get clinical input before any real patient use.
