# Public repository review

Reviewed **2026-11-01** with the paginated GitHub public-user repositories API,
repository README/content/tree APIs, authenticated read-only Pages configuration
requests, HTTPS checks, and browser inspection. No other repository was modified.
The original API snapshots and local investigation files were kept outside this
checkout and are not part of the published artifact.

The index covers **20 repositories**. The directory lists 13 projects.
Six other repositories retain source metadata only, including the public
Orbital Inference archive. The central index itself accounts for the last
repository. Historical labels describe age and context. The archive flag
records the repository's actual GitHub status.

| Repository | Last push | Provenance / role | Verified website | Assets and evidence inspected |
| --- | --- | --- | --- | --- |
| reversi | 2026-11-01 | Original; recent; interactive browser game and coach | GitHub Pages; playable, engine responds after a move | README, index, Pages workflow/settings, public app, icon, research diagrams; fresh screenshot captured |
| orbital-inference | 2026-12-27 UTC | Public read-only archive. The AI Economics entry links to the active series. | [Orbital series](https://rharriszzz.github.io/ai-economics/orbit/), [hardware calculator](https://rharriszzz.github.io/ai-economics/orbit/hardware.html), [original edition](https://rharriszzz.github.io/orbital-inference/) | Reviewed the history import, links, calculators and citation downloads. |
| ai-economics | 2026-12-27 UTC | AI profitability, computing capacity and orbital inference | [Capacity study](https://rharriszzz.github.io/ai-economics/capacity/), [PDF](https://rharriszzz.github.io/ai-economics/capacity/capacity.pdf), [campus calculator](https://rharriszzz.github.io/ai-economics/#test) and [orbital series](https://rharriszzz.github.io/ai-economics/orbit/) | Verified 37 deployed files against the build and exercised the calculators in Chrome. |
| ai-works | 2026-12-17 UTC | Searchable calendar of creative works and research | [Public calendar](https://rharriszzz.github.io/ai-works/) on GitHub Pages | Checked public repository metadata, README, calendar source, Pages URL and live search in Chrome. |
| arxiv-shelf | 2026-11-01 | Original; recent; local PDF library | GitHub Pages introduction; separately hosted browser edition may require permission | README, docs/index.html, public screenshot, workflow/settings; no catalog files copied |
| recipes | 2026-11-01 | Original; new static recipe collection | GitHub Pages recipe browser and print-friendly pages; production deployment documented | README, migration report, Pages workflow, production QA; reviewed actual homepage screenshot and reproducible Playwright capture script |
| beads | 2027-01-02 UTC | Original pattern, geometry and photographic research with the full archive on its research branch | [Beads](https://rharriszzz.github.io/beads/) and [Reading a necklace backwards](https://rharriszzz.github.io/beads/reading-the-necklace.html) on GitHub Pages | Illustrated article and PDF, original photographs, R344–R346 figures, R347 assessment, pattern viewer, graph-paper tools and historical gallery |
| madweave | 2026-11-01 | Original; interactive JavaScript/SVG weaving app, with preserved historical material | GitHub Pages introduction, live editor, guide, and static SVG artwork export | New README, development/testing docs and improvement backlog; original SVG assets; browser-tested restoration fixes and artwork export |
| navier-stokes-vortex-lab | 2026-12-19 UTC | Water vortex research | Illustrated summary on the research branch of GitHub | Single-ring section data, plot, research summary and public image checked |
| navier-stokes-physical-approximation | 2026-09-10 | Original; recent numerical/physical research | No published site found; Pages disabled | README, source/config/test tree and committed baseline/reference plots; no accepted nonlinear core claimed |
| symphonium-disc-studio | 2026-12-13 | Original music-box design and playback project | [GitHub Pages demo](https://rharriszzz.github.io/symphonium-disc-studio/) and public Listening Room | Checked public source, Pages deployment and audio. Tested the turning disc, both instruments, seeking and the link to the Listening Room in Chrome. |
| fft-image-explorer | 2026-11-02 | Original; interactive local Python image analysis | No published site found; Pages disabled | README, Gaussian FFT figure generator and numerical tests, original necklace and saved centerline; reviewed Candidate 5 scientific figure (not an app screenshot) |
| bead_map | 2026-11-02 | Original; bead-detection and photographic-mask experiments | No published site found; Pages disabled | README, Python image-analysis scripts, original mask images and reproducible two-panel illustration in docs/figures |
| hsv_tools | 2026-11-02 | Original; interactive HSV selection and pixel-count utilities | No published site found; Pages disabled | README, actual HSV Picker mask illustration, histogram figure, reproducible generator, tests, original photo and masks |
| sound | 2017-07-30 | Original; historical Fourier/audio experiments | No published site found; Pages disabled | No README; test.c, fft.c, harmonics.c and plotting scripts |
| HIS_profile | 2020-06-22 | Original repository; historical Rocket Software / z/OS tooling | No published site found; Pages disabled | README, C/Python package, notebook tree, and published `images/Tree.jpg` Bokeh radial profiling example; no ownership claim over employer code |
| zos_python | 2020-09-21 | Original repository; historical z/OS tooling | No published site found; Pages disabled | No README; setup.py, package initialization, system-service source/test tree |
| izODA.github.io | 2017-10-13 | Original repository; historical IBM documentation | Metadata homepage https://IzODA.github.io/ returns 404; account copy has Pages disabled | README, index.html and documentation/image tree; no internal IBM links copied to the index |
| numpy | 2019-03-14 | Fork; historical | Upstream homepage is not this fork’s live site; no live link offered | README and scientific package/build/test tree; no upstream branding copied |
| rharriszzz.github.io | 2026-11-01 | This index; empty public repository at task start | Pages already configured for Actions, with no previous homepage | No existing files or commits to overwrite; no separate card for the index itself |

The Madweave README names `http://fiberwoman.com/madweave/MadWeaver.html`.
Both HTTP and HTTPS probes returned HTTP 465 in this environment, so availability
could not be established. The updated entry links to the newly verified GitHub Pages site;
it does not claim the independent historical site is down. IzODA’s homepage is omitted
because the actual GET returned 404. NumPy’s upstream site is not presented as
a personal project deployment.

## Image provenance

The unlisted Orbital Inference entry retains an unmodified copy of the series’
[satellite illustration](https://github.com/rharriszzz/orbital-inference/blob/6726669f1997d5ffe13f561e9e50baf5dba68489/website/orbit.svg).
It shows how the solar array and radiator serve different roles on a conceptual spacecraft.

The AI Economics card uses the original [cost breakdown](https://github.com/rharriszzz/ai-economics/blob/7ac90653fc558b134023a5a79475ad5e524e7384/costs.svg)
from the 100 MW calculator. The source repository's `figure.py` generates
that illustration from the assumptions in `analysis.py`.

The AI Works image is a 1056 × 660 Chrome capture of the public calendar
on December 16, 2026 (New York time). To refresh it, open the calendar in a
fresh profile at that viewport size with default filters and capture the
visible page at 1× scale. Save it as `assets/images/ai-works.png` and update
the month and visible details in the caption and alt text.

Every `image.source` in `projects.json` identifies the public origin. Assets are
copied without visual alterations. The Reversi screenshot contains only the
public app viewport, captured after Black D3 and the computer’s White C5 reply;
it contains no browser toolbar, account information, or local filesystem paths.

The arXiv Shelf screenshot comes from the already public `docs/assets/` landing
page asset, not from a private local library. It is labeled as a browser-edition
screenshot, not as the public introduction’s UI. Beads uses an original input
photograph. MadWeave embeds its original fiberwoman.com design rendered in the
current editor, selected on 2026-11-05 as documented below. Vortex Lab uses the computed ring cutaway described below. Physical Approximation uses the published
explicit comparison plot, whose title states that nonlinear core corrections
are omitted. Symphonium uses a 1152 × 720 Chrome screenshot of the public
Pavane demo before playback, captured on 2026-12-13. The animated disc uses
the 98-hole layout for measures 27–34. FFT Image Explorer uses a computed two-panel scientific
illustration from its original necklace photograph and actual Gaussian-windowed
2D FFT, not an application screenshot. Recipes embeds its reviewed actual
homepage screenshot from
[`images/homepage-card.png`](https://github.com/rharriszzz/recipes/blob/main/images/homepage-card.png).
The Recipes repository's `scripts/capture_homepage_card.mjs` rebuilds and serves
the current homepage, then measures the text in `main.simple-index` to capture
the title, introduction, and complete recipe list without the empty right side.
Its README documents regeneration and refreshing the image after list/layout
changes. The index references the original PNG through `image.url`; no copy is
stored here.

Supporting tools appear toward the end of the same card grid. The only
listed historical repository is HIS Profile. Sound, z/OS Python, IzODA
documentation, and the NumPy fork are intentionally unlisted,
but retain their metadata in source control. Sound may be restored later.
The Python IBM DB fork was deleted from GitHub by its owner and was removed
from this source catalog; the original 2026-11-01 review is historical. The
published projects.json contains listed entries only.
The HIS Profile card embeds the authentic public `images/Tree.jpg` from its
own repository without copying it into the index; image-mask figures were
inspected but not copied into the index. Historical forks retain explicit fork labels.

### FFT Image Explorer — 2026-11-01 illustration

The selected [Candidate 5 two-panel figure](https://github.com/rharriszzz/fft-image-explorer/blob/main/docs/figures/local-fft-card.png)
is a **1600 × 1000 computed illustration**, not an application screenshot.
The left panel shows the original necklace, a selected centerline point, and
Gaussian contours; the right panel shows the corresponding actual 2D FFT.
The card references `docs/figures/local-fft-card.png` from the FFT repository
directly, with provenance in `projects.json`. The index does not copy it.

The FFT repository contains a reproducible
[figure-generation script](https://github.com/rharriszzz/fft-image-explorer/blob/main/scripts/generate_fft_figures.py),
numerical tests and
[figure documentation](https://github.com/rharriszzz/fft-image-explorer/blob/main/docs/fft-figures.md).
Regenerate and review the figure in that repository when refreshing it here.

### Bead Map — 2026-11-01 card image

The owner selected the [two-panel bead-map illustration](https://github.com/rharriszzz/bead_map/blob/main/docs/figures/bead-map-card.png).
It juxtaposes an actual cropped necklace photograph and the same crop of the
existing hand-selected yellow, red and black masks, recolored to show their
respective categories. It is an illustration of intermediate mask results,
not a claim of validated bead-center identification or a completed sequence.

The Bead Map repository owns the source 1200 × 660 PNG, its
[generator](https://github.com/rharriszzz/bead_map/blob/main/scripts/generate_bead_map_figures.py),
400 × 220 preview, candidate sheet, and
[README instructions](https://github.com/rharriszzz/bead_map/blob/main/README.md).
The central index embeds its main-branch image URL rather than copying it into
the deployment artifact.

### HSV Tools — 2026-11-01 card illustration

The [two-panel HSV Picker figure](https://github.com/rharriszzz/hsv_tools/blob/main/docs/figures/hsv-tools-card.png)
shows a crop of the original necklace photograph with a real sampling line
on a red bead, alongside the actual black-on-white HSV match mask generated
from that line. This is a computed composition based on the tool's algorithm,
not a screenshot of the running interactive window or a completed bead map.

The HSV Tools repository owns the 1600 × 1000 figure, its 400 × 250 preview,
the independent color-count histogram, mask outputs and a reproducible
[generator](https://github.com/rharriszzz/hsv_tools/blob/main/scripts/generate_hsv_figures.py).
Its [README](https://github.com/rharriszzz/hsv_tools/blob/main/README.md) and
[figure notes](https://github.com/rharriszzz/hsv_tools/blob/main/docs/figures.md)
record the source photograph, exact sample coordinates, tolerance settings and
checks. The central directory references the source image rather than
duplicating it.

### MadWeave — 2026-11-05 corner preview

An earlier refresh selected the source repository's
[`images/homepage-card.png`](https://github.com/rharriszzz/madweave/blob/master/images/homepage-card.png),
a 527 × 524 screenshot of the colored corner diagram. Translucent blue, coral
and violet strips overlap two opaque gold/teal accents. The source capture
script cropped the actual diagram viewport; the directory embedded the hosted PNG.

MadWeave commit `ab2ae12` published this reviewed image before the directory
update. This preview was later replaced by the original design below.
The card description mentions flat/corner views and transparency; the note
retains the mouse/trackpad guidance and identifies corner views as diagrams.
This refresh changes only the existing MadWeave card.

### MadWeave — 2026-11-05 original design

At the author's request, the card now uses
[`images/homepage-original.png`](https://github.com/rharriszzz/madweave/blob/master/images/homepage-original.png):
the original pink, gold and violet weave from fiberwoman.com, rendered by the
current editor with its controls. It is identical to the first README screenshot,
920 × 753 pixels. The capture verifies all 18 strip paths and three clipping
paths against the original SVG. MadWeave commit `25fbd35` published it first;
`npm run screenshots` reproduces it. Only the card's image metadata changes.

## Editorial note — the Navier–Stokes projects

On 2026-11-01, Navier–Stokes Vortex Lab was removed from the central index
at the owner's request, without deleting, archiving, or otherwise modifying
its public repository. The old preview mainly depicted a tank and tracer
particles, while the interesting physical behavior and boundary-control
questions were hard to see in the image.
The owner subsequently chose to hide Navier–Stokes Physical Approximation as
well. Its research investigated extremely separated mathematical scales,
and its published work has not established an accepted nonlinear core or
a physically realizable vortex. The owner would prefer to understand the
Reynolds-number, physical-scale, and laboratory-feasibility questions
before presenting it as a public project.

On 2026-12-18 (New York time), the owner approved relisting Vortex Lab.
The [illustrated summary](https://github.com/rharriszzz/navier-stokes-vortex-lab/blob/research/water-vortex-limits/docs/physics-first/OVERVIEW.md)
describes one simulated ring and the proposed two-ring experiment. The
separate Physical Approximation project remains unlisted.

The new image is an unmodified copy of the [published ring cutaway](https://github.com/rharriszzz/navier-stokes-vortex-lab/blob/e204b040d4eb49fdc171dc4fedfacac7ab0a4574/docs/figures/ring-section.png).
The source project sweeps the saved 20 ms vorticity section through 270°
to expose the core. Its percentages come from the full section of a viscous,
constant-density simulation. For a refresh, follow the summary's figure
instructions, review the 1600 × 1000 plot and 400 × 250 preview, then copy
the published PNG and update its source commit. The old tank preview stays
out of the deployment. This scoped update leaves the full review date intact.

## Verification scope

The Beads entry was updated separately on 2026-11-01 after its curated site was
published. Its production build/deploy completed successfully. Live browser checks
covered desktop, tablet, 390px and 320px widths, both evidence epochs, strict and
provisional masks, source lists, selection, zoom, keyboard access, image loading,
the original gallery and JavaScript-disabled content. The candidate remains
conditional: 201 supported / 0 conflicting / 7 insufficient, with 1040/1040
retained-label agreement, is not independent chart/object validation. The existing
index photograph and all other catalog entries remain unchanged. This scoped
follow-up is not a new full review of the other repositories.

On 2027-01-02 UTC the Beads card gained a link to the illustrated account
of recovering the pattern. The web edition was checked in Chrome on desktop
and at 320 and 390 pixels. The published PDF and both illustrations matched
the repository copies. The project link still opens the pattern viewer site.

The MadWeave entry was updated separately on 2026-11-01 after its project site
was deployed and exercised in Chromium. The follow-up covers the landing page,
user guide, embedded SVG editor, pattern/size/spacing controls, and static artwork
export. The existing authentic interface image is retained. The description
now includes complete offline editable project saving and original SVG import,
and keeps the original editor's mouse/trackpad limitation visible. This scoped
follow-up does not re-review unrelated projects.

The link checker verifies URLs and assets; manual app and responsive checks are
recorded in `docs/VALIDATION.md`. A current last-push timestamp is not evidence of
scientific validity. Descriptions intentionally omit unverified theorem claims,
hardware performance claims, and predictions about experiment success.
