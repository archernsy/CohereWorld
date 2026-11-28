# CohereWorld project page

A buildless static research website for GitHub Pages. No npm installation, server inference, analytics, or third-party font requests are required.

## Preview

Serve this directory with a static HTTP server, or use the supplied local preview launcher in the parent delivery folder. HTTP preview is recommended for frame capture and synchronized media controls. `index.html` also supports direct local opening; browser restrictions may limit frame capture.

## Publish with GitHub Pages

1. Put the **contents of this directory** at the root of the chosen GitHub repository. Preserve `.nojekyll`.
2. Push to the publishing branch, normally `main`.
3. In **Settings → Pages**, select **Deploy from a branch**, the publishing branch, and **/(root)**.
4. Save and verify the URL returned by GitHub. Relative asset paths support project URLs such as `/CohereWorld/`.

Official instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

Public project page: https://archernsy.github.io/CohereWorld/

Repository: https://github.com/archernsy/CohereWorld

GitHub Pages publishes the main branch from the repository root. Keep this account and repository path to preserve the public URL across updates. Open Graph and canonical URLs use this address.

## Edit

- `index.html`: academic text, authors, resource links, section structure.
- `styles.css`: responsive layout, colors and typography.
- `app.js`: synchronized video player, matched-pose comparisons, Cross views, training stages and result tables.
- `data.js`: eight cases, 32 model videos, exact keyframes, prescribed camera paths, Cross values and manuscript results.
- `assets/videos/`: byte-identical original selected evaluation MP4s; no added compression, interpolation, grading or upscaling.
- `assets/images/`: exact selected frame web derivatives, unchanged scientific intermediate PNGs, paper figure web previews.
- `assets/data/`: public media hashes and result exports.
- `assets/documents/`: approved vector method figure.

Use existing public resource URLs only. Do not invent an arXiv ID or code/model/data release URL. Paper and BibTeX are intentionally empty until the arXiv release. Code and CohereData are visible as Coming soon, with locally bundled SVG platform icons. Contact uses `xiao-jy24@mails.tsinghua.edu.cn`. Disabled resource anchors have no `href`, avoiding accidental reloads or fabricated destinations. Author names are plain text, without profile links.

## Scientific interpretation

Selected videos are illustrative examples, synchronized by frame index. Camera paths are prescribed input trajectories, not reconstructed predictions. Pose matching concerns target camera poses; generated views may drift. Model inference protocols differ: HY-based models use formal 50-step AR inference; LingBot-v2 uses native 4-step inference. The page does not assert equal inference budgets or statistical significance from displayed means.

Cross visualizations replay frozen scoring functions on an existing CohereWorld evaluation rollout. They explain reward computation, not a multi-model Cross performance comparison. Mask coverage is not a quality score. Projection holes are preserved. Source assets and numeric results remain unchanged.

Paper, GitHub and CohereData buttons are intentionally not linked until public release destinations are supplied. All source videos, stills and scientific values must retain their provenance when the page is updated.

## Updated demo selection — 2026-11-28

Outdoor courtyard and Palace courtyard were removed from the active page. Demos are organized into two tabs:

- **Repeated Loop — 3 scenes:** Living room, Woodland, Park path.
- **Single Loop — 5 scenes:** Sports court, Office, Rocky shoreline, Waterfront trail, Colorful stairwell.

Repeated Loop appears first; Living room is the default scene. Each tab remembers its last selected scene, and switching tabs pauses playback and resets the player to the selected scene's initial frame. The categories distinguish one closed trajectory with pose-matched revisits from four successive returns along repeated action cycles.

All eight scenes include WorldPlay, WorldCompass, LingBot-v2 and CohereWorld. Colorful stairwell uses the recovered original WorldPlay evaluation video, verified against its historical archive and matched scene/action/noise-seed inputs. Original evaluation media remain unchanged.

## Activate release links

- Paper: set the arXiv URL on all `[data-resource="paper"]` anchors.
- Code: set the repository URL on all `[data-resource="github"]` anchors.
- CohereData: set the Hugging Face dataset URL on all `[data-resource="dataset"]` anchors.
- For each released resource, remove `aria-disabled`, the `release-pending` class and the Coming soon badge; set `href` and appropriate external-link attributes.
- Citation: insert the verified arXiv BibTeX into `#bibtex`, remove its `hidden` attribute, remove `#citation-status`, and enable `#copy-citation`.

Do not insert guessed URLs or an empty `href`.

## Platform icons

Locally bundled SVGs are from [GitHub Primer Octicons](https://github.com/primer/octicons/blob/main/icons/mark-github-16.svg) and [Hugging Face brand assets](https://huggingface.co/brand). Source URLs and hashes are retained in `assets/icons/SOURCES.json`. These images do not require third-party requests at page load.

The approved hero positioning is “Consistency-Driven RL Post-Training for Interactive World Models”. Paper buttons use the [arXiv SVG from Simple Icons](https://github.com/simple-icons/simple-icons/blob/develop/icons/arxiv.svg); Demos uses a native SVG magnifier. The paper destination remains unset.

## Floating contents

Desktop layouts at 1200px and wider reserve a right gutter for the “On this page” navigation. The active section follows scrolling; anchors support keyboard navigation and direct section URLs. The rail hides on narrower screens so it cannot cover media. Section entries live in `#page-toc`; tracking is at the end of `app.js`.

## Native media and vector figures

All 32 MP4 files are byte-identical native 832×480, 24 fps evaluation videos. The 156 selected frames are lossless PNG extracts at native resolution. The method, CohereBench and CohereData figures are self-contained SVGs exported from the original uncompressed PDFs, with vector glyphs/lines and original-resolution embedded raster images. All three original PDFs are available alongside the figures. Cross visualizations are unchanged original PNGs. No super-resolution, frame interpolation, video recompression, or scientific rerun is used.


## Current page structure

Overview, Demos, Motivation, CohereWorld, Reward computation, CohereBench, Results and Resources form the reading order. CohereWorld remains the primary method contribution. CohereBench and CohereData provide the accompanying evaluation and data contributions. The top navigation ends with Paper and Code, both pending release.

Styles and application scripts use content-hash query parameters in index.html. After changing styles.css or app.js, update its query hash so returning visitors receive the matching asset version.
