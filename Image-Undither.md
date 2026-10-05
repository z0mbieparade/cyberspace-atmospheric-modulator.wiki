# Image Undither

Hover a dithered image, focus it, or press and hold it on a touch screen, and the original shows in its place. It shows at the dithered image's size, cropped the same way, so the page does not move.

Switch it off, or change how long a touch must hold, in [Settings](Settings): **Show original image on hover**, and **Press-and-hold time on touch screens**.

## How it works

Cyberspace dithers every image in the browser, with a WebGL Bayer shader in the theme's colors. The `<img>` only ever gets the rendered `blob:` PNG; the original's address never reaches the page.

The script hooks the site's dither pipeline, `drawImage` → `texImage2D` → `toBlob` → `URL.createObjectURL`, to learn which original produced each `blob:`. It swaps the original in while the image is hovered, focused or held.

The hooks run in the page itself, injected as an inline `<script>`. If the page does not run it, they patch `unsafeWindow` directly instead.

## When it doesn't work

Run the Grease/Tampermonkey menu command **Dump Image Undither Diagnostics** on a page with dithered images, then read the `[AtmoMod|image-undither]` lines in the browser console.

| Line | What to look for |
|---|---|
| `dither hooks installed`, `realm` | Where the hooks went in: `page` (the injected script), `unsafeWindow` or `window` (the fallback), or `none` (they could not go in at all) |
| `page hooks = no answer` | The hooks never ran where the page could see them |
| `hooks live` | Whether each hook is still in place, or the site replaced it |
| `pipeline` | How many images reached each stage; the first stage at 0 is where it breaks |
| `image map size`, `blob imgs in DOM` | How many dithered images on the page have a known original |

Paste those lines into a [Report Issue](Backup-and-Troubleshooting#report-issue).
