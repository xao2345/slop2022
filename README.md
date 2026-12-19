# Still / 2022

A single-file image and video editor for soft, distorted visuals inspired by early AI art. It uses procedural filters and Canvas in your browser. No model downloads, API keys, accounts or build steps.

## Try it in a minute

1. Open `index.html` in a recent desktop version of Chrome or Edge. The built-in portrait and still life are drawn in code.
2. Select **Uncanny** for melting features, **Still Life** for warm light or **Porcelain** for cool, glossy details.
3. Pick **Melt** and click a feature. Use **Clone** to drag a copy to a different spot. **Compare** reveals the original.
4. In **Video**, choose a **Motion mode**. Try **Repaint** with **Uncanny** for restless, changing details.
5. Choose **Save PNG**, or try **Render and save WebM** with 4 seconds, 10 fps and 480 px. A still image works as a video source.

To use your own media, choose **Open image or video**, drop a file on the page or paste from the clipboard.

## Controls

| Control | What it changes |
| --- | --- |
| Strength | Blends the original and the processed image. |
| Distortion | Changes how far the shapes bend. |
| Motion strength | Controls added movement. At zero, the source keeps its original timing with no added motion. |
| Brushwork, Grain, Shape bleed, Glow | Adjust smoothing, texture, overlapping features and highlights. |
| Warp silhouette (alpha) | Lets the outline of a transparent image move with its contents. Turn it off to preserve the outline. |
| Push, Melt, Clone, Shadow | Drag to move or duplicate a feature. Click to melt or darken it. Edits stay at the same screen coordinates across frames. |
| New seed | Generates a different pattern with the current settings. |

## Transparent backgrounds

- **Already transparent PNG** — Leave **Remove background** off. PNG export keeps the alpha channel. Enable **Transparent WebM** to keep it in a video too.
- **Solid background** — Turn on **Remove background** under Adjustments. The editor samples the most common edge color and enables **Transparent WebM**. Use **Pick color** and tap the preview to sample the unfiltered source, or choose a color with the swatch. **Auto** samples the current frame again.
- **Refine the cutout** — Raise **Tolerance** to remove a wider range of colors. Increase **Softness** for smoother edges. Leave **Connected to edges only** on to protect isolated areas inside the subject. Turn it off to remove matching colors in gaps, such as between arms.
- **Export** — The checkerboard marks transparent areas and is never baked into the file. **Save PNG** keeps the cutout even at zero filter strength. **Transparent WebM** stores an alpha track. Some players display transparent areas as black. For best results, use a browser with VP8 WebCodecs support. If it is unavailable, the editor warns you and uses a WebP fallback that can leave a faint background. PNG is unaffected.

A video uses one key color throughout the clip. This works best with a consistent green screen, white wall or similar plain backdrop. Complex scenery and subjects that match the backdrop may require manual preparation. Opening new media resets background removal.

## Video motion modes

Combine any mode with any of the three styles. The timeline previews one frame and sets the start of the export. A still image can be animated using the same controls. **Reset** returns to Liquid at 75% motion strength.

| Mode | Result |
| --- | --- |
| Liquid | Continuous flowing distortion. Increase **Distortion** to push contours further. |
| Repaint | Six new arrangements of painted patches per second. The source video keeps moving underneath. |
| Stop Motion | Four poses per second with small changes to edges and framing. Both the source and the effect hold between poses. Try 24 fps for evenly spaced holds. |
| Echo | A drifting trail of earlier frames. A single-frame preview uses one offset copy. Render a few seconds to see the trail build up. |
| Glitch | Broken horizontal strips and shifting red and blue channels. |
| Camera | Smooth pan, tilt and zoom. Works well for turning a still into a short clip. |
| Static | Apply the look with no added motion. A still stays still and a video keeps its original movement. |

For a transparent cutout, **Warp silhouette (alpha)** allows the outline to follow the motion, including the Echo trail. Turn it off to keep the source alpha mask fixed for each frame. The filters are procedural and do not synthesize new actions or objects.

## Formats and limits

- **Input** — PNG, JPEG, WebP and video formats your browser can decode. Try H.264 MP4 or WebM. The size limit is 36 megapixels and 16,384 pixels per side.
- **PNG** — Export at original dimensions or set the long edge to 512, 1024 or 2048 px. Effects use a working preview of up to 1152 px for images and 560 px for video frames. Larger exports scale that preview.
- **WebM** — Silent VP8, optional alpha, up to 60 seconds. Choose 6, 10, 15 or 24 fps and a long edge of 320, 480, 640 or 960 px. The slider sets the start time. The clip ends at the selected duration or the end of the source.
- **Performance** — Frames are processed locally. Keep the tab open. If rendering is slow, shorten the clip or reduce the resolution. Use **Cancel** to stop. If the automatic download is blocked, click **Download last render**.

## Privacy

The editor reads selected files in memory. It uses local Blob URLs and Web Workers. It has no upload endpoint, analytics, external assets, cookies or persistent project storage. The interface and suggested download names omit the source filename. Your browser controls its own downloads and history.

When you visit a hosted copy, your browser contacts the host to load the page. To use the editor offline, download `index.html` and open it directly. Review what is visible in an image or clip before sharing an export.

## Publish on GitHub Pages

1. Extract the archive. Add `index.html`, `README.md`, `.gitignore` and `.nojekyll` to the root of your repository on the `main` branch. Keep `index.html` at the top level.
2. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then click **Save**. Open the published URL shown in Pages after deployment.

Only the HTML file is needed to run the editor. Keep private media, exports and credentials out of the repository. The included `.gitignore` allows only the four release files for normal Git staging. Check uploads and commit history separately.

[GitHub Pages publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Editing the source

The CSS, filter worker and editor are all in `index.html`. The worker sits in a plain-text script element with the ID `engine`. The following executable script handles the UI and export.

The Content Security Policy pins the executable script by its SHA-256 hash. If you edit that script, update the hash before testing. Run this from the repository root with Node.js. The command prints the new value for `script-src`, including its prefix.

```sh
node -e "const fs=require('node:fs'), crypto=require('node:crypto'), s=fs.readFileSync('index.html','utf8').replace(/\r\n?/g,'\n').split('<script>')[1].split('</script>')[0]; console.log('sha256-'+crypto.createHash('sha256').update(s).digest('base64'))"
```
