# Frame planner

A single-page tool for trying out mats and picture frames around a piece of artwork, then getting the sizes to order.

Open `index.html` in a browser. There is no build step and nothing to install; the page is one self-contained file (it only fetches two Google Fonts, and falls back to system fonts without them).

## What it does

- Enter the image size. Optionally enter a larger paper size, and where the image sits on it.
- Pick a starting point (Classic, Gallery, Float, Double mat, Narrow mat, No mat, Traditional, Dark mat). Each one scales to your artwork. "Random look" picks a random profile, finish, frame width, mat colour, border widths and sometimes a double mat.
- Fine-tune the mat: overlap onto the image (negative for a float gap), border widths (even, deeper bottom, or each side), colour, bevel core, double mat and reveal, backing board.
- Fine-tune the frame: profile, finish (paints, woods, metals or any colour), face width, depth, rebate lip and fitting gap.
- The fitting gap (2 mm, or ⅛ in, by default) is how much bigger the rebate is than the mat, glass and backing, so they drop in without forcing. Frames are ordered by the mat, glass and backing size and the frame maker adds this gap, so "Frame size to order" is the mat size and the rebate is shown separately. When cutting a mat for a frame you already have, make it this much smaller than the measured rebate.
- Switch the preview between a close-up and "In a room": the frame on a wall, to scale, above a sofa or sideboard, with a floor lamp and a standing person. The frame hangs at 1450 mm (57 in) to its centre, raised if it would crowd the furniture; furniture, centre height and person height can all be changed.
- Click any part of the preview (wall, frame, mat, inner mat, backing, paper or artwork) for a small pop-up with its main settings, and a link to the rest.
- Every colour row (mat, inner mat, backing, paper, frame) has an eyedropper: click it, then click anywhere on the preview, such as your artwork, to use that colour.
- Every colour row, including the wall, has a colour wheel (hue and saturation on the disc, plus brightness and a hex field) and a random button. Random colours stay within what suits each part: mats mostly soft and light, inner mats richer, walls muted. The frame's random button picks either another finish or a painted colour.
- Add a photo of the artwork to see it in place (kept in the browser only, never uploaded).
- With a photo added, "From your artwork" shows the colours found in it and suggests mat and frame combinations built from them (see below).
- Works in millimetres or inches; values are stored in millimetres and converted for display.
- The close-up has a size key in its corner: frame outside, frame inside (the opening you see), frame size to order, rebate, mat outside and inside, and the width of each mat border as seen, with sides that match grouped together ("Top and sides", "Bottom"). Hovering a row outlines or shades that part of the preview. "Show sizes" turns the key and the dimension lines on and off.
- Shows the outside frame size, frame size to order, mat board and window sizes, and ready-made frame sizes that fit. Clicking one sets the borders to fill it.
- Every setting is kept in the address bar as readable pairs that differ from the defaults (for example `#unit=mm&img.w=300&frame.finish=oak`), so copying the URL, or using "Copy link", shares that exact set-up. Photos are not included. "Save image" downloads a PNG of the preview.

## How the colour suggestions work

The photo is reduced to a palette of up to six colours (k-means on a small copy). The main colour is the hue family covering most of the image; the accent is a noticeable, fairly saturated minor colour of a different hue. Suggestions then follow common framing advice:

- Neutral off-white mats are the default, and most professional framing uses them. The off-white is tinted towards the artwork's own lightest tone, because bright white can look harsh and a mat should not be brighter or darker than the art.
- Colour goes in a thin inner mat (a 5 to 6 mm reveal), not a wide mat, and is taken from a minor colour rather than the dominant one.
- Gold suits warm palettes and silver suits cool ones; black frames suit almost anything; monochrome images get a white mat with a black inner mat.
- A pale, muted tint of the main colour, and a complementary (opposite hue) accent, are offered as further options.

Sources: [custompictureframes.com mat colour guide](https://www.custompictureframes.com/resources/mat-color-selection-guide), [Logan Graphic: selecting colour](https://www.logangraphic.com/learning-center/complete-picture-framing-guide/selecting-color.php), [Level Frames: double matting](https://www.levelframes.com/blog/your-guide-to-double-matting), [Frame Destination: white mat boards](https://framedestination.com/blog/mat-board/white-mat-boards-for-picture-frames-understanding-the-differences-in-color), [Houzz: the right mat for your artwork](https://www.houzz.in/magazine/the-right-mat-for-your-artwork-stsetivw-vs~653859), [Bluethumb: choosing a frame](https://bluethumb.com.au/blog/buying-and-collecting-art/how-to-choose-the-right-frame-for-your-art/), [Eden Art: frame colour for painting](https://www.edenart.com/news/frame-color-for-painting).
