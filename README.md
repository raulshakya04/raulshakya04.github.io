# raulshakya04.github.io

My personal site. It's a single HTML file with no framework, no build step and no dependencies.

## Stack

| Layer | What | Why |
|---|---|---|
| Markup | Semantic HTML5 | Fast, accessible, works everywhere |
| Styling | Hand-written CSS: custom properties (design tokens), CSS Grid, Flexbox, scroll-snap, `clamp()` fluid type | Full control over the design, no Tailwind or Bootstrap look |
| Logic | Vanilla JavaScript (ES2020+) | No React needed for a static page; loads instantly |
| Graphics | HTML Canvas 2D (hero) + inline SVG with SMIL animation (project visuals) | Interactive and animated without any libraries |
| Fonts | Instrument Serif (display), Geist (body), Geist Mono (labels) via Google Fonts | Editorial serif + technical mono = "research engineer" |
| Hosting | GitHub Pages | Free, HTTPS, deploys on `git push` |

## How it works

**Data-driven rendering.** All content lives in one `SITE` object at the top of `index.html`. The script renders every section from it with template literals, and escapes text to prevent HTML injection. To update the site, edit the data and leave the markup alone.

**The hero is a 2D ray tracer** (`frame()` / `cast()` in the script):
- 160 rays are cast from the transmitter (your cursor) in a full circle.
- Each ray is intersected against every wall segment using **parametric line–segment intersection**: solve `p + t·d = a + u·(b − a)` and keep the nearest hit with `t > 0` and `0 ≤ u ≤ 1`.
- At each hit the ray **reflects** off the surface normal: `r = d − 2(d·n)n`, for up to 3 bounces.
- Energy falls off by 50% per bounce. Direct paths are drawn orange and reflected paths blue, with additive blending (`globalCompositeOperation = "lighter"`) so overlapping rays glow.
- The transmitter follows the cursor with **linear interpolation** for smoothness. When idle, it moves along a **Lissajous curve**.
- Performance: it renders at device pixel ratio (capped at 2×), pauses when the hero scrolls off-screen (IntersectionObserver), and respects `prefers-reduced-motion`.

This is a simplified 2D version of the ray tracing behind my DT-Radar and RF-Vision research, which uses NVIDIA Sionna in 3D.

**Project case studies.** A project with a `detail` object in `SITE` gets a "Case study →" link. Clicking it sets the URL hash to `#p/<slug>` (for example `#p/style-files`). A `hashchange` listener sees that, renders the case study into a full-screen panel, and locks page scrolling. Because it's driven by the URL, you can send someone straight to one project, and the browser's Back button closes it. Esc, the ✕ button or clicking outside also close it, and `history.replaceState` clears the hash so Back doesn't reopen it.
- Screenshots scroll sideways (CSS scroll-snap). A gallery entry can carry an optional third value to show a small tag on the image.
- Clicking a screenshot opens a lightbox; ← → step through the gallery and Esc closes it.
- Cards with a case study get an orange "View case study & screenshots" button and a "See the app" tag on their animation, and the whole card is clickable.
- To add a case study for another project, give it a `slug` and a `detail` object (`meta`, `gallery`, `sections`, `links`) and put its images in `images/projects/<slug>/`.

Set `wideGallery: true` in a project's `detail` for landscape images such as charts; the gallery then uses wider slots. The Drone Acoustic Classifier case study uses it. Its figures come from the REU results archive (training logs, few-shot, open-set, forgetting, Grad-CAM and noise experiments, plus the ROS 2 / Gazebo robot demo). The summer confusion matrix is left out because it's from a run whose accuracy differs from the published 94.8%.

The MavRides screenshots were taken from the real Android app running on the Android Studio emulator, driven over `adb` (tap by on-screen text from `uiautomator dump`, capture with `screencap`). For those shots the app was pointed at the Firebase Local Emulator Suite (Auth + Realtime Database) filled with made-up users, rides, reviews and posts, so nothing touched the real project. Address search needs Places billing, so pick-up and destination were filled in by a screenshot-only build change. The birthday in Settings and the third-party car art on Find a Ride are blurred.

The Style Files screenshots were taken by running the team's app locally with a fake in-memory Supabase client and sample data, since the class project's database isn't available anymore.

**Other details**
- **Ctrl/⌘ + K command palette** with fuzzy filter and keyboard navigation (↑ ↓ Enter Esc).
- **Scroll-reveal animations** using IntersectionObserver (no scroll listeners doing layout work).
- **Per-project SVG visuals**: sensor-fusion pipeline (camera, mic and RF streams merging into packets sent to a USRP antenna), a drone landing on an AprilTag on a moving rover, animated spectrogram, follower graph, ray reflections, detection boxes with a scan line, and a GPS route using `animateMotion`.
- **Open Graph tags** so the link shows a rich preview on LinkedIn, Slack and iMessage.
- **Responsive** down to 375px; on touch devices the hero hint text changes.

## Run locally

```
python -m http.server 5500
```
Then open http://localhost:5500

## Editing

- Content: the `SITE` object at the top of `index.html`
- Colors: CSS variables in `:root` (`--signal` is the orange accent)
- Photos: `images/` (keep them under ~200 KB each)

The Resilient Aerial Detection case study also uses `wideGallery`. Its figures are crops from the Spring 2026 REU poster. Scores are from the validation split, so don't describe them as "unseen" data. The aerial footage itself is left out because it's lab data.

The Multimodal Semantic Sensing (FUSE-SDR) case study uses figures from the team's October 2026 kickoff deck and December 2026 mid-project report. It's in progress: sensor fusion, acoustic sensing, RF motion sensing and the operator dashboard were still planned as of that report, so only describe them as working once they are. Don't publish the report itself; it contains teammates' resumes and contact details.

The MARS case study uses lab photos, a Gazebo screenshot and diagrams from the November 2026 project charter. It's in progress: autonomous navigation, person detection, drone flight tests and precision landing were still planned as of the charter and requirements spec, so only describe them as working once they are. Crop photos and strip their metadata before adding them, and get a teammate's OK before showing their face.
