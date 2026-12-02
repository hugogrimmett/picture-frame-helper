# Frame planner

A single-page tool for trying out mats and picture frames around a piece of artwork, then getting the sizes to order.

Open `index.html` in a browser. There is no build step and nothing to install; the page is one self-contained file (it only fetches two Google Fonts, and falls back to system fonts without them).

## What it does

- Enter the image size. Optionally enter a larger paper size, and where the image sits on it.
- Pick a starting point (Classic, Gallery, Float, Double mat, Narrow mat, No mat, Traditional, Dark mat). Each one scales to your artwork.
- Fine-tune the mat: overlap onto the image (negative for a float gap), border widths (even, deeper bottom, or each side), colour, bevel core, double mat and reveal, backing board.
- Fine-tune the frame: profile, finish (paints, woods, metals or any colour), face width, depth and rebate lip.
- Switch the preview between a close-up and "In a room": the frame on a wall, to scale, above a sofa or sideboard, with a floor lamp and a standing person. The frame hangs at 1450 mm (57 in) to its centre, raised if it would crowd the furniture; furniture, centre height and person height can all be changed.
- Click any part of the preview (wall, frame, mat, inner mat, backing, paper or artwork) for a small pop-up with its main settings, and a link to the rest.
- Every colour row (mat, inner mat, backing, paper, frame) has an eyedropper: click it, then click anywhere on the preview, such as your artwork, to use that colour.
- Add a photo of the artwork to see it in place (kept in the browser only, never uploaded).
- Works in millimetres or inches; values are stored in millimetres and converted for display.
- Shows the outside frame size, frame size to order, mat board and window sizes, and ready-made frame sizes that fit. Clicking one sets the borders to fill it.
- "Copy link" puts the whole set-up in the URL so it can be shared. "Save image" downloads a PNG of the preview.
