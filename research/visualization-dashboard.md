# Flobratory: Visualization & Dashboard Design Report

## Table of Contents

### Core Design Sections
1. [Executive Summary](#executive-summary)
2. [Dashboard Layout Recommendations](#dashboard-layout-recommendations)
3. [Calendar & Timeline View Design](#calendar--timeline-view-design)
4. [Z-Stack Preview Component Design](#z-stack-preview-component-design)
5. [Summary Plot Gallery & Lightbox Design](#summary-plot-gallery--lightbox-design)
6. [Chart Library Recommendations](#chart-library-recommendations)
7. [Filtering & Search UI Design](#filtering--search-ui-design)
8. [Statistics & Overview Metrics](#statistics--overview-metrics)
9. [Activity Feed Design](#activity-feed-design)
10. [Component Specifications & Layout Mockups](#component-specifications--layout-mockups)
11. [CDN Script Tags Summary](#cdn-script-tags-summary)

### Deep Dive Sections
12. [DEEP DIVE: Z-Stack Web Viewer Technical Implementation](#deep-dive-z-stack-web-viewer-technical-implementation)
13. [DEEP DIVE: Fluorescence Channel Visualization](#deep-dive-fluorescence-channel-visualization)
14. [DEEP DIVE: Behavior Data Visualization](#deep-dive-behavior-data-visualization)
15. [DEEP DIVE: Calcium Imaging dF/F Trace Visualization](#deep-dive-calcium-imaging-dff-trace-visualization)
16. [DEEP DIVE: Chart Library Comparison](#deep-dive-chart-library-comparison)
17. [DEEP DIVE: Color Systems for Scientific Data](#deep-dive-color-systems-for-scientific-data)
18. [DEEP DIVE: Supabase Storage for Images](#deep-dive-supabase-storage-for-images)
19. [DEEP DIVE: Benchling Dashboard Architecture](#deep-dive-benchling-dashboard-architecture)
20. [DEEP DIVE: Laboratory KPI Dashboard Metrics](#deep-dive-laboratory-kpi-dashboard-metrics)
21. [Research Sources (Expanded)](#research-sources-expanded)

---

## Executive Summary

This report synthesizes research across lab management tools (Benchling, Labguru, Labstep, Quartzy), scientific image viewers (OMERO, Vizarr, Neuroglancer), chart libraries, and dashboard design patterns to recommend a visualization and analytics system for Flobratory. All recommendations are constrained to what is achievable in a **single-file React 18 app loaded via CDN** (no build tools, no npm).

### Key Decisions

| Component | Recommendation | Rationale |
|-----------|---------------|-----------|
| Charts/Plots | **Plotly.js basic bundle** via CDN | Scientific chart types, 215 kB gzipped, scatter/bar/pie, hover interactivity |
| Z-stack viewer | **Custom HTML5 Canvas** component | Zero dependencies, canvas ImageData pixel manipulation for channel blending |
| Lightbox | **Custom inline lightbox** (~40 lines) | No external dependency, tailored for plot images |
| Calendar | **Custom SVG heatmap** | GitHub-style activity calendar, pure inline React + SVG |
| Timeline | **CSS Grid Gantt** | Pure CSS/HTML, no library needed for 3-5 person lab |
| Filtering | **Chip-based filter bar** | Tailwind pills, dropdowns, date range -- all inline |

---

## Dashboard Layout Recommendations

### Research Findings

Benchling Insights uses a block-based dashboard where each block holds a query result displayed as a table or chart (bar, line, scatter, heatmap). Labguru's dashboard add-on assembles SQL query blocks into repositionable panels. Labstep uses color-coded status workflows (planned/in-progress/complete) for at-a-glance experiment state. All three tools place **summary metrics at the top** and **detail lists below**.

Dashboard design best practices (PatternFly, UXPin, DataCamp) converge on:
- **Cards as the atomic unit** -- each card conveys a single metric or tightly-related group
- **Grid layout** -- consistent spacing, scannable, responsive
- **Status at top, trend below, details at bottom** -- progressive disclosure
- **Most critical KPIs in the first viewport** -- no scrolling to see what matters

### Recommended Layout: Three-Zone Dashboard

```
+-----------------------------------------------------------------------+
|  HEADER: App name / User selector / Settings gear                      |
+-----------------------------------------------------------------------+
|  TAB BAR: [Experiments]  [Dashboard]  [Calendar]  [Settings]           |
+-----------------------------------------------------------------------+
|                                                                         |
|  ZONE 1: METRIC CARDS (horizontal scroll on mobile)                    |
|  +----------+ +----------+ +----------+ +----------+ +----------+      |
|  | Total    | | Active   | | This     | | Completed| | By Type  |      |
|  | Expts    | | (in-prog)| | Week     | | Rate     | | Donut    |      |
|  | 147      | | 8        | | 5        | | 82%      | | [chart]  |      |
|  +----------+ +----------+ +----------+ +----------+ +----------+      |
|                                                                         |
|  ZONE 2: TWIN PANELS                                                   |
|  +----------------------------------+ +-------------------------------+ |
|  | RECENT EXPERIMENTS               | | EXPERIMENTS BY TYPE           | |
|  | (sorted by date, 5 most recent) | | (horizontal bar or pie chart) | |
|  | - GCaMP7f optostim batch 3      | |                               | |
|  |   [2p] [in-progress] @Flo 3/1   | | optogenetics  ======== 34    | |
|  | - TH-Gal4 x UAS-ChR2 disco     | | 2p            ====== 28      | |
|  |   [flydisco] [complete] @Kai    | | behavior      ===== 22       | |
|  | - ...                            | | immunostain   ==== 18        | |
|  +----------------------------------+ | ...                           | |
|                                       +-------------------------------+ |
|  ZONE 3: ACTIVITY HEATMAP CALENDAR                                    |
|  +------------------------------------------------------------------+ |
|  | Jan  Feb  Mar  Apr  May  Jun  Jul  Aug  Sep  Oct  Nov  Dec       | |
|  | [GitHub-style heatmap: experiments per day, color = intensity]    | |
|  +------------------------------------------------------------------+ |
|                                                                         |
|  ZONE 4: ACTIVITY FEED (optional, collapsible)                         |
|  +------------------------------------------------------------------+ |
|  | [avatar] Flo created "GCaMP7f optostim batch 3" -- 2 hours ago   | |
|  | [avatar] Kai completed "TH-Gal4 disco run 7" -- 5 hours ago     | |
|  | [avatar] Flo added z-stack to "anti-GFP brain #12" -- yesterday  | |
|  +------------------------------------------------------------------+ |
+-----------------------------------------------------------------------+
```

### Implementation Notes

- **Zone 1** (metric cards): Pure React components computing counts from the `experiments` array in state. Each card is a `<div>` with Tailwind classes: `bg-zinc-900 border border-zinc-800 rounded-xl p-4`.
- **Zone 2** (twin panels): Left panel is a filtered/sorted list rendering the 5 most recent experiments as compact cards. Right panel uses Plotly.js to render a horizontal bar chart or donut chart of experiment type distribution.
- **Zone 3** (heatmap calendar): Custom SVG component (see Calendar section below).
- **Zone 4** (activity feed): Derived from `editHistory` arrays across all experiments (see Activity Feed section).

---

## Calendar & Timeline View Design

### Research Findings

Labguru provides an integrated calendar for scheduling equipment and meetings. TeamGantt, GanttPRO, and Instagantt all use horizontal bar timelines with drag-and-drop. Labguru specifically supports Gantt charts for research project planning. For small teams (3-5 people), a simple timeline is more useful than a full Gantt with dependencies.

GitHub-style contribution calendars (react-calendar-heatmap, cal-heatmap, @uiw/react-heat-map) use SVG rectangles colored by intensity to show activity over time. These are purely visual and require no interactivity libraries.

### Design A: Activity Heatmap Calendar

A GitHub-contribution-style heatmap showing experiment activity density per day. This answers "how busy was the lab?" at a glance.

```
EXPERIMENT ACTIVITY -- 2026
         Jan      Feb      Mar      Apr      May      ...
Mon  [ ][ ][ ][ ][#][ ][ ][ ][#][#][ ][ ][#][ ][ ][ ]...
Tue  [ ][ ][#][ ][ ][ ][ ][#][ ][ ][#][ ][ ][ ][ ][ ]...
Wed  [#][ ][ ][ ][ ][#][ ][ ][ ][#][ ][ ][ ][#][ ][ ]...
Thu  [ ][#][ ][#][ ][ ][ ][ ][#][ ][ ][ ][ ][ ][#][ ]...
Fri  [ ][ ][ ][ ][#][ ][#][ ][ ][ ][ ][#][ ][ ][ ][ ]...

Legend: [ ] = 0  [.] = 1  [o] = 2-3  [#] = 4+

Hover tooltip: "March 2, 2026: 3 experiments (1 optogenetics, 2 behavior)"
```

**Implementation** (pure SVG in React, no library):

```jsx
function ActivityCalendar({ experiments }) {
  // 1. Build a map: dateString -> count
  const countByDate = {};
  experiments.forEach(e => {
    const d = e.date;
    countByDate[d] = (countByDate[d] || 0) + 1;
  });

  // 2. Generate 52 weeks x 7 days of SVG <rect> elements
  // 3. Color by intensity: 0 = zinc-800, 1 = violet-900, 2 = violet-700, 3+ = violet-500
  // 4. Wrap in <svg viewBox="0 0 720 100"> for responsiveness

  return (
    <svg viewBox="0 0 722 112" className="w-full">
      {weeks.map((week, wi) =>
        week.map((day, di) => (
          <rect
            key={`${wi}-${di}`}
            x={wi * 14 + 20}
            y={di * 14 + 20}
            width="11"
            height="11"
            rx="2"
            fill={getColor(countByDate[day.dateStr] || 0)}
          />
        ))
      )}
    </svg>
  );
}
```

### Design B: Experiment Timeline (Mini Gantt)

For a per-experiment or per-week timeline view, showing experiment durations and overlaps. Useful for the "Calendar" tab.

```
MARCH 2026

         1   2   3   4   5   6   7   8   9  10  11  12
Flo      [====GCaMP optostim====]
              [==anti-GFP stain #12===]
Kai                  [===TH-Gal4 disco===]
                         [=behavior batch 5=]
Max          [=====2p+VR navigation====]
```

**Implementation** (pure CSS Grid):

```jsx
function ExperimentTimeline({ experiments, dateRange }) {
  const days = getDaysInRange(dateRange);
  return (
    <div style={{
      display: 'grid',
      gridTemplateColumns: `80px repeat(${days.length}, 1fr)`,
      gap: '2px'
    }}>
      {/* Header row: day numbers */}
      <div />
      {days.map(d => <div key={d} className="text-xs text-zinc-500 text-center">{d.getDate()}</div>)}

      {/* One row per owner */}
      {owners.map(owner => (
        <React.Fragment key={owner}>
          <div className="text-xs text-zinc-400 py-1">{owner}</div>
          <div style={{ gridColumn: `2 / -1`, position: 'relative', height: '28px' }}>
            {getExperimentsForOwner(owner).map(exp => (
              <div
                key={exp.id}
                className="absolute h-5 rounded bg-violet-600 text-xs text-white px-1 truncate"
                style={{
                  left: `${getLeftPercent(exp.date, dateRange)}%`,
                  width: `${getDaySpan(exp) * (100 / days.length)}%`
                }}
                title={exp.title}
              >
                {exp.title}
              </div>
            ))}
          </div>
        </React.Fragment>
      ))}
    </div>
  );
}
```

### Recommendation

Use **both** views on a "Calendar" tab:
1. The heatmap calendar at the top (always visible, provides yearly context)
2. A week/month timeline below (zoomable by date range selector) showing per-person experiment bars

---

## Z-Stack Preview Component Design

### Research Findings

Full z-stack viewers like OMERO.iviewer, Neuroglancer, and Vizarr are heavyweight solutions designed for research-grade image exploration. OMERO.iviewer uses OpenLayers for 2D multi-z, multi-channel viewing with z-sliders. Neuroglancer is a WebGL-based volumetric viewer with four-pane layout. Vizarr is client-side only but requires OME-Zarr format data.

For Flobratory's use case (a **preview**, not a full viewer), none of these are appropriate. The plan specifies:
- Upload thumbnail or paste URL
- Slider to scrub through z-slices (if multi-slice)
- Channel toggle (merge / individual)

The minimum viable z-stack preview needs:
1. A set of pre-rendered slice images (PNG/JPEG URLs) -- not raw volumetric data
2. A range slider to select which slice to display
3. Optional: channel compositing via Canvas ImageData manipulation

### Approach: Pre-Rendered Slice Images

Rather than loading raw microscopy data into the browser, the workflow is:
1. User exports z-stack slices from ImageJ/Fiji as individual PNGs (or a pre-rendered montage)
2. Each slice URL is stored in the `zStackPreview` JSONB field: `{ slices: ["url1.png", "url2.png", ...], channels: ["merge", "green", "red", "blue"] }`
3. The viewer displays one slice at a time with a slider

For **multi-channel compositing**, the browser can blend per-channel grayscale images using Canvas ImageData pixel manipulation (RGBA array) without any library.

### Component Design

```
+------------------------------------------------------------------+
|  Z-STACK PREVIEW                                     [Edit URLs]  |
+------------------------------------------------------------------+
|                                                                    |
|  +------------------------------------------------------------+  |
|  |                                                              |  |
|  |                                                              |  |
|  |              [Canvas: current slice image]                   |  |
|  |              512 x 512 px (or aspect-ratio preserved)        |  |
|  |                                                              |  |
|  |                                                              |  |
|  +------------------------------------------------------------+  |
|                                                                    |
|  Z Position:  [<] =====[O]============= [>]   Slice 12 / 30     |
|                                                                    |
|  Channels:  [Merge]  [Green]  [Red]  [Blue]  [Cyan]              |
|             ^active   dim     dim     dim     dim                 |
|                                                                    |
|  Click image to open full-size lightbox                           |
+------------------------------------------------------------------+
```

### Implementation Strategy

**Single-Channel Mode (simplest, recommended for Phase 1):**

```jsx
function ZStackViewer({ slices, channels }) {
  const [sliceIdx, setSliceIdx] = React.useState(0);
  const [channel, setChannel] = React.useState('merge');

  // slices = { merge: ["url0.png", "url1.png", ...],
  //            green: ["url0.png", ...], red: [...], blue: [...] }
  // OR simpler: slices = ["url0.png", "url1.png", ...] (merge only)

  const currentUrl = Array.isArray(slices)
    ? slices[sliceIdx]
    : (slices[channel] || slices.merge)[sliceIdx];

  return (
    <div className="bg-black rounded-xl p-4">
      <img
        src={currentUrl}
        alt={`Z-slice ${sliceIdx}`}
        className="w-full max-w-lg mx-auto rounded"
        style={{ imageRendering: 'pixelated' }}  // preserve pixel sharpness
      />
      <input
        type="range"
        min={0}
        max={(Array.isArray(slices) ? slices.length : slices.merge.length) - 1}
        value={sliceIdx}
        onChange={e => setSliceIdx(+e.target.value)}
        className="w-full mt-3"
      />
      <div className="text-center text-zinc-400 text-sm mt-1">
        Slice {sliceIdx + 1} / {Array.isArray(slices) ? slices.length : slices.merge.length}
      </div>
      {!Array.isArray(slices) && (
        <div className="flex gap-2 mt-3 justify-center">
          {Object.keys(slices).map(ch => (
            <button
              key={ch}
              onClick={() => setChannel(ch)}
              className={`px-3 py-1 rounded-full text-xs font-medium ${
                channel === ch
                  ? 'bg-violet-600 text-white'
                  : 'bg-zinc-800 text-zinc-400 hover:bg-zinc-700'
              }`}
            >
              {ch.charAt(0).toUpperCase() + ch.slice(1)}
            </button>
          ))}
        </div>
      )}
    </div>
  );
}
```

**Canvas Compositing Mode (Phase 2, for real-time channel blending):**

For cases where users provide separate grayscale channel images and want to blend them in the browser:

```jsx
function CompositeViewer({ greenUrl, redUrl, blueUrl, width, height }) {
  const canvasRef = React.useRef(null);
  const [activeChannels, setActiveChannels] = React.useState({
    green: true, red: true, blue: true
  });

  React.useEffect(() => {
    const canvas = canvasRef.current;
    const ctx = canvas.getContext('2d');
    const output = ctx.createImageData(width, height);

    async function composite() {
      const channels = [];
      if (activeChannels.green && greenUrl) channels.push({ url: greenUrl, idx: 1 }); // G
      if (activeChannels.red && redUrl) channels.push({ url: redUrl, idx: 0 });   // R
      if (activeChannels.blue && blueUrl) channels.push({ url: blueUrl, idx: 2 }); // B

      // Reset output to black
      for (let i = 0; i < output.data.length; i += 4) {
        output.data[i] = 0; output.data[i+1] = 0;
        output.data[i+2] = 0; output.data[i+3] = 255;
      }

      for (const ch of channels) {
        const img = new Image();
        img.crossOrigin = 'anonymous';
        img.src = ch.url;
        await new Promise(r => img.onload = r);

        const tmp = document.createElement('canvas');
        tmp.width = width; tmp.height = height;
        const tctx = tmp.getContext('2d');
        tctx.drawImage(img, 0, 0, width, height);
        const src = tctx.getImageData(0, 0, width, height);

        for (let i = 0; i < src.data.length; i += 4) {
          const val = src.data[i]; // Grayscale: R channel of source
          output.data[i + ch.idx] = Math.min(255, output.data[i + ch.idx] + val);
        }
      }

      ctx.putImageData(output, 0, 0);
    }

    composite();
  }, [activeChannels, greenUrl, redUrl, blueUrl]);

  return (
    <div>
      <canvas ref={canvasRef} width={width} height={height}
              className="rounded bg-black max-w-full" />
      {/* Channel toggle buttons */}
    </div>
  );
}
```

### Key Design Decisions

1. **Pre-rendered slices over raw data**: Users export from ImageJ/Fiji. This avoids needing TIFF/Zarr parsers in the browser.
2. **Image URLs over base64**: For Supabase mode, images are stored as URLs (Supabase Storage or external). For localStorage mode, small thumbnails can be base64-encoded.
3. **Pixel-art rendering**: `image-rendering: pixelated` CSS preserves the crispness of microscopy images when scaled up.
4. **Black background**: Fluorescence images are always displayed on black (standard in microscopy).

---

## Summary Plot Gallery & Lightbox Design

### Research Findings

Benchling embeds charts directly in Notebook entries -- each chart sits inline with surrounding context. Labstep uses a similar inline approach. For Flobratory, summary plots are images (screenshots of trajectory plots, ethograms, response curves from MATLAB/Python/Fiji) rather than live interactive charts.

Lightweight lightbox libraries include basicLightbox (zero dependencies, ~2KB), SimpleLightbox (<3KB), and fslightbox. However, since Flobratory is a single-file app, a custom 40-line lightbox is simpler than loading another CDN script.

Drosophila behavior analysis produces several standard plot types:
- **Trajectory plots**: X-Y paths of fly movement in an arena
- **Ethograms**: Color-coded horizontal bars showing behavior state over time
- **Response curves**: Time-series of calcium signals, optogenetic responses
- **Arena heatmaps**: Density maps of fly position
- **Fly Disco plots**: Per-genotype summary statistics with error bars

### Gallery Design

```
+------------------------------------------------------------------+
|  SUMMARY PLOTS                                        [+ Add Plot] |
+------------------------------------------------------------------+
|                                                                    |
|  +------------+  +------------+  +------------+  +------------+   |
|  |            |  |            |  |            |  |            |   |
|  | [img]      |  | [img]      |  | [img]      |  | [img]      |   |
|  |            |  |            |  |            |  |            |   |
|  +------------+  +------------+  +------------+  +------------+   |
|  trajectory      ethogram        response curve  arena heatmap    |
|  "Run 1 path"    "Grooming vs    "dF/F trace    "Position        |
|                   walking"        channel 3"     density"         |
|                                                                    |
|  Click any image to enlarge. Drag to reorder.                     |
+------------------------------------------------------------------+
```

### Lightbox Implementation

A minimal inline lightbox (no external library):

```jsx
function Lightbox({ images, initialIndex, onClose }) {
  const [idx, setIdx] = React.useState(initialIndex);
  const img = images[idx];

  React.useEffect(() => {
    const handler = (e) => {
      if (e.key === 'Escape') onClose();
      if (e.key === 'ArrowRight') setIdx(i => Math.min(i + 1, images.length - 1));
      if (e.key === 'ArrowLeft') setIdx(i => Math.max(i - 1, 0));
    };
    window.addEventListener('keydown', handler);
    return () => window.removeEventListener('keydown', handler);
  }, []);

  return (
    <div className="fixed inset-0 z-50 bg-black/90 flex items-center justify-center"
         onClick={onClose}>
      <div className="relative max-w-5xl max-h-[90vh]" onClick={e => e.stopPropagation()}>
        <img src={img.url} alt={img.caption} className="max-h-[85vh] rounded-lg" />
        <div className="text-center text-white mt-2">
          <span className="text-sm font-medium">{img.caption}</span>
          {img.plotType && (
            <span className="ml-2 text-xs bg-zinc-800 px-2 py-0.5 rounded-full">
              {img.plotType}
            </span>
          )}
        </div>
        <div className="absolute top-1/2 -translate-y-1/2 -left-12">
          <button onClick={() => setIdx(i => Math.max(i - 1, 0))}
                  className="text-white text-2xl hover:text-violet-400">&#8592;</button>
        </div>
        <div className="absolute top-1/2 -translate-y-1/2 -right-12">
          <button onClick={() => setIdx(i => Math.min(i + 1, images.length - 1))}
                  className="text-white text-2xl hover:text-violet-400">&#8594;</button>
        </div>
        <button onClick={onClose}
                className="absolute -top-8 right-0 text-white text-xl hover:text-violet-400">
          &times;
        </button>
      </div>
    </div>
  );
}
```

### Gallery Grid Component

```jsx
function PlotGallery({ plots, onEdit }) {
  const [lightboxIdx, setLightboxIdx] = React.useState(null);

  return (
    <div>
      <div className="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3">
        {plots.map((plot, i) => (
          <div key={i}
               className="group relative bg-zinc-900 rounded-lg overflow-hidden cursor-pointer
                          border border-zinc-800 hover:border-violet-600 transition-colors"
               onClick={() => setLightboxIdx(i)}>
            <img src={plot.url} alt={plot.caption}
                 className="w-full aspect-square object-cover" />
            <div className="p-2">
              <div className="text-xs text-zinc-300 truncate">{plot.caption}</div>
              {plot.plotType && (
                <span className="text-[10px] bg-zinc-800 text-zinc-400 px-1.5 py-0.5
                                 rounded-full mt-1 inline-block">
                  {plot.plotType}
                </span>
              )}
            </div>
            <button
              onClick={(e) => { e.stopPropagation(); onEdit(i); }}
              className="absolute top-1 right-1 opacity-0 group-hover:opacity-100
                         bg-zinc-900/80 text-zinc-300 rounded p-1 text-xs">
              Edit
            </button>
          </div>
        ))}
      </div>

      {lightboxIdx !== null && (
        <Lightbox
          images={plots}
          initialIndex={lightboxIdx}
          onClose={() => setLightboxIdx(null)}
        />
      )}
    </div>
  );
}
```

### Plot Type Labels

Standard plot type options for the dropdown:

| Plot Type | Icon Idea | Typical Experiment Types |
|-----------|-----------|------------------------|
| `trajectory` | Curvy line | behavior, flydisco, vr |
| `ethogram` | Horizontal bars | behavior, flydisco |
| `response-curve` | Line graph | optogenetics, 2p |
| `dF/F-trace` | Squiggly line | 2p, 2p+vr |
| `arena-heatmap` | Grid | behavior, flydisco, vr |
| `histogram` | Bars | any |
| `raster-plot` | Dots | optogenetics |
| `tuning-curve` | Bell curve | 2p, 2p+vr |
| `other` | Generic image | any |

---

## Chart Library Recommendations

### Research Findings

For CDN-loadable chart libraries with no build step:

| Library | CDN Size (gzip) | Chart Types | Interactivity | Scientific Focus |
|---------|-----------------|-------------|---------------|-----------------|
| **Plotly.js basic** | ~215 KB | scatter, bar, pie | zoom, pan, hover, export | High |
| **Plotly.js cartesian** | ~400 KB | +box, heatmap, histogram, contour, violin | same | Very High |
| **Chart.js** | ~65 KB | bar, line, scatter, pie, doughnut, radar, polar | tooltips, responsive | Low-Medium |
| **ApexCharts** | ~125 KB | bar, line, area, scatter, heatmap, treemap | zoom, pan, tooltips | Medium |
| **SciChart.js** | ~2.3 MB | 70+ types, waterfall, error bars, heatmaps | Full | Very High (commercial) |

### Recommendation: Plotly.js Basic Bundle

**Primary choice: `plotly.js-basic-dist` via CDN**

```html
<script src="https://cdn.plot.ly/plotly-basic-2.35.2.min.js"></script>
```

Rationale:
1. **Scientific pedigree**: Plotly is the JavaScript equivalent of matplotlib/ggplot2, built for scientific data. The Fly Disco and similar tools already output Plotly-compatible data.
2. **Declarative JSON API**: Charts are defined as JSON objects -- perfect for storing chart configs alongside experiment data.
3. **215 KB gzipped** for the basic bundle (scatter, bar, pie) is reasonable for a CDN-loaded single-file app.
4. **Built-in interactivity**: Zoom, pan, hover tooltips, image export -- all free with no additional code.
5. **No build step**: Load via `<script>` tag, call `Plotly.newPlot(divId, data, layout)`.

**Secondary option: upgrade to cartesian bundle** if heatmaps/histograms/box plots are needed:
```html
<script src="https://cdn.plot.ly/plotly-cartesian-2.35.2.min.js"></script>
```

### Usage Patterns for Flobratory

**Dashboard: Experiments by Type (Horizontal Bar)**
```javascript
Plotly.newPlot('type-chart', [{
  type: 'bar',
  orientation: 'h',
  x: [34, 28, 22, 18, 15, 12, 10, 8],
  y: ['optogenetics', '2p', 'behavior', 'immunostain', 'flydisco',
      '2p+vr', 'vr', 'dissection'],
  marker: { color: '#8b5cf6' }
}], {
  margin: { l: 100, r: 20, t: 10, b: 30 },
  paper_bgcolor: 'transparent',
  plot_bgcolor: 'transparent',
  font: { color: '#a1a1aa' },
  xaxis: { gridcolor: '#27272a' },
  yaxis: { gridcolor: '#27272a' }
});
```

**Dashboard: Experiments per Week (Line)**
```javascript
Plotly.newPlot('weekly-chart', [{
  type: 'scatter',
  mode: 'lines+markers',
  x: weekDates,
  y: weekCounts,
  line: { color: '#8b5cf6', width: 2 },
  marker: { size: 6 }
}], {
  margin: { l: 40, r: 20, t: 10, b: 30 },
  paper_bgcolor: 'transparent',
  plot_bgcolor: 'transparent',
  font: { color: '#a1a1aa' },
  xaxis: { gridcolor: '#27272a' },
  yaxis: { gridcolor: '#27272a', title: 'Experiments' }
});
```

**Dashboard: Experiments per Owner (Pie/Donut)**
```javascript
Plotly.newPlot('owner-chart', [{
  type: 'pie',
  labels: ['Flo', 'Kai', 'Max'],
  values: [52, 48, 47],
  hole: 0.5,
  marker: { colors: ['#8b5cf6', '#6d28d9', '#a78bfa'] },
  textfont: { color: '#fff' }
}], {
  paper_bgcolor: 'transparent',
  font: { color: '#a1a1aa' },
  showlegend: true,
  legend: { font: { color: '#a1a1aa' } },
  margin: { l: 20, r: 20, t: 10, b: 10 }
});
```

### Fallback: Chart.js for Ultra-Lightweight Needs

If Plotly.js feels too heavy, Chart.js at 65 KB is a viable fallback for simple bar/line/pie charts on the dashboard:

```html
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.4"></script>
```

However, Chart.js lacks the scientific chart types (heatmaps, contour plots, box plots) that may be needed in Phase 2.

---

## Filtering & Search UI Design

### Research Findings

Benchling's search supports filtering by schema fields, custom tags, and saved searches. PubMed uses sidebar facets with checkboxes for article type, text availability, publication date, species, etc. Labstep uses color-coded status workflows. All successful lab tools share a common pattern: a **horizontal filter bar** with dropdowns and chips, plus a **text search** field.

### Recommended Design: Chip-Based Filter Bar

```
+------------------------------------------------------------------+
|  EXPERIMENTS                                                       |
+------------------------------------------------------------------+
|  [Search by title or genotype...          ]  [Clear all filters]  |
|                                                                    |
|  Type: [All v]  Status: [All v]  Owner: [All v]  Date: [Any v]   |
|                                                                    |
|  Tags: [+ Add tag filter]                                         |
|                                                                    |
|  Active filters:  [type: 2p x] [status: in-progress x] [Flo x]  |
+------------------------------------------------------------------+
```

### Filter Dimensions

| Filter | UI Element | Options |
|--------|-----------|---------|
| **Text search** | Text input with search icon | Searches title, sourceName, notes, protocol |
| **Type** | Dropdown (single or multi-select) | optogenetics, 2p, 2p+vr, behavior, flydisco, vr, dissection, immunostain, other |
| **Status** | Dropdown or toggle chips | planned, in-progress, complete, abandoned |
| **Owner** | Dropdown | User list (same as Flomington) |
| **Date range** | Two date inputs (from/to) | Calendar date pickers |
| **Tags** | Autocomplete tag input | Tags from `tags` table |
| **Source** | Text search with autocomplete | Stock/cross names from Flomington |
| **Antibodies** | Autocomplete tag input | Antibody names (for immunostain filtering) |

### Implementation: Inline Filter Components

Since we cannot use npm packages, all filter components are built inline with Tailwind.

**Dropdown Filter:**

```jsx
function FilterDropdown({ label, options, value, onChange }) {
  const [open, setOpen] = React.useState(false);
  return (
    <div className="relative">
      <button
        onClick={() => setOpen(!open)}
        className={`flex items-center gap-1 px-3 py-1.5 rounded-lg text-sm border
          ${value !== 'all'
            ? 'bg-violet-600/20 border-violet-600 text-violet-300'
            : 'bg-zinc-900 border-zinc-700 text-zinc-400'
          } hover:border-violet-500 transition-colors`}
      >
        {label}: {value === 'all' ? 'All' : value}
        <span className="text-xs">&#9662;</span>
      </button>
      {open && (
        <div className="absolute top-full mt-1 left-0 bg-zinc-900 border border-zinc-700
                        rounded-lg shadow-xl z-10 min-w-[160px] py-1">
          <div onClick={() => { onChange('all'); setOpen(false); }}
               className="px-3 py-1.5 text-sm text-zinc-300 hover:bg-zinc-800 cursor-pointer">
            All
          </div>
          {options.map(opt => (
            <div key={opt} onClick={() => { onChange(opt); setOpen(false); }}
                 className="px-3 py-1.5 text-sm text-zinc-300 hover:bg-zinc-800 cursor-pointer">
              {opt}
            </div>
          ))}
        </div>
      )}
    </div>
  );
}
```

**Active Filter Chips:**

```jsx
function ActiveFilters({ filters, onRemove }) {
  const active = Object.entries(filters).filter(([_, v]) => v !== 'all' && v !== '' && v !== null);
  if (active.length === 0) return null;

  return (
    <div className="flex flex-wrap gap-1.5 mt-2">
      {active.map(([key, val]) => (
        <span key={key}
              className="inline-flex items-center gap-1 bg-violet-600/20 text-violet-300
                         text-xs px-2 py-1 rounded-full border border-violet-600/30">
          {key}: {val}
          <button onClick={() => onRemove(key)} className="hover:text-white">&times;</button>
        </span>
      ))}
    </div>
  );
}
```

**Tag Autocomplete Filter:**

```jsx
function TagFilter({ tags, selectedTags, onToggle }) {
  const [query, setQuery] = React.useState('');
  const [open, setOpen] = React.useState(false);
  const filtered = tags.filter(t =>
    t.name.toLowerCase().includes(query.toLowerCase()) &&
    !selectedTags.includes(t.name)
  );

  return (
    <div className="relative">
      <div className="flex flex-wrap gap-1 items-center bg-zinc-900 border border-zinc-700
                      rounded-lg px-2 py-1.5 min-h-[36px]">
        {selectedTags.map(tag => (
          <span key={tag}
                className="bg-violet-600/20 text-violet-300 text-xs px-2 py-0.5 rounded-full
                           border border-violet-600/30 flex items-center gap-1">
            {tag}
            <button onClick={() => onToggle(tag)} className="hover:text-white">&times;</button>
          </span>
        ))}
        <input
          value={query}
          onChange={e => { setQuery(e.target.value); setOpen(true); }}
          onFocus={() => setOpen(true)}
          placeholder={selectedTags.length ? '' : '+ Add tag filter'}
          className="bg-transparent text-sm text-zinc-300 outline-none flex-1 min-w-[100px]"
        />
      </div>
      {open && filtered.length > 0 && (
        <div className="absolute top-full mt-1 left-0 right-0 bg-zinc-900 border border-zinc-700
                        rounded-lg shadow-xl z-10 max-h-48 overflow-auto py-1">
          {filtered.slice(0, 10).map(tag => (
            <div key={tag.name}
                 onClick={() => { onToggle(tag.name); setQuery(''); setOpen(false); }}
                 className="px-3 py-1.5 text-sm text-zinc-300 hover:bg-zinc-800 cursor-pointer
                            flex items-center gap-2">
              <span className="w-2 h-2 rounded-full" style={{ background: tag.color }} />
              {tag.name}
              <span className="text-zinc-500 text-xs ml-auto">{tag.usageCount} uses</span>
            </div>
          ))}
        </div>
      )}
    </div>
  );
}
```

### Filter Logic

All filters are applied as an AND chain:

```javascript
function applyFilters(experiments, filters) {
  return experiments.filter(exp => {
    if (filters.search && !matchesSearch(exp, filters.search)) return false;
    if (filters.type !== 'all' && exp.type !== filters.type) return false;
    if (filters.status !== 'all' && exp.status !== filters.status) return false;
    if (filters.owner !== 'all' && exp.owner !== filters.owner) return false;
    if (filters.dateFrom && exp.date < filters.dateFrom) return false;
    if (filters.dateTo && exp.date > filters.dateTo) return false;
    if (filters.tags.length > 0 && !filters.tags.every(t => (exp.tags || []).includes(t))) return false;
    if (filters.source && !exp.sourceName?.toLowerCase().includes(filters.source.toLowerCase())) return false;
    return true;
  });
}

function matchesSearch(exp, query) {
  const q = query.toLowerCase();
  return (
    exp.title?.toLowerCase().includes(q) ||
    exp.sourceName?.toLowerCase().includes(q) ||
    exp.notes?.toLowerCase().includes(q) ||
    exp.protocol?.toLowerCase().includes(q) ||
    (exp.tags || []).some(t => t.toLowerCase().includes(q))
  );
}
```

---

## Statistics & Overview Metrics

### Research Findings

Benchling Insights dashboards monitor key metrics across projects. Labguru dashboards enable real-time data-driven decisions with visualized SQL query results. Labstep's status workflows enable visual progress tracking.

For a small Drosophila lab (3-5 people), the most useful metrics track **throughput**, **completion**, and **distribution** of work.

### Recommended Metrics

#### Tier 1: Summary Cards (always visible on Dashboard tab)

| Metric | Computation | Display |
|--------|------------|---------|
| **Total Experiments** | `experiments.length` | Large number |
| **Active (In-Progress)** | `experiments.filter(e => e.status === 'in-progress').length` | Number + green dot |
| **This Week** | Experiments where `date` is within current ISO week | Number |
| **Completion Rate** | `complete / (complete + abandoned)` as percentage | Percentage + small bar |
| **Most Active Type** | Type with highest count this month | Type pill + count |

#### Tier 2: Charts (Dashboard tab, below summary cards)

| Chart | Type | Data |
|-------|------|------|
| **Experiments by Type** | Horizontal bar (Plotly) | Count per experiment type |
| **Experiments per Week** | Line chart (Plotly) | Weekly counts over last 12 weeks |
| **Status Distribution** | Donut chart (Plotly) | planned / in-progress / complete / abandoned |
| **Experiments by Owner** | Stacked bar or donut (Plotly) | Count per owner |
| **Activity Heatmap** | SVG calendar (custom) | Experiments per day over the year |

#### Tier 3: Derived Insights (computed inline, shown as small text annotations)

| Insight | Example Output |
|---------|---------------|
| Average experiments per week | "Avg: 4.2 experiments/week over last 8 weeks" |
| Most common genotype | "Most used source: elav-Gal4 > UAS-GCaMP7f (12 experiments)" |
| Busiest day | "Most active day: Wednesday (avg 1.8 experiments)" |
| Staining frequency | "Top antibody: anti-GFP (Chicken, 1:1000) -- used in 8 experiments" |
| Time from planned to complete | "Median turnaround: 3 days" |

### Metric Card Component

```jsx
function MetricCard({ label, value, sublabel, icon, color }) {
  return (
    <div className="bg-zinc-900 border border-zinc-800 rounded-xl p-4 min-w-[140px]">
      <div className="text-xs text-zinc-500 uppercase tracking-wide mb-1">{label}</div>
      <div className={`text-2xl font-bold ${color || 'text-white'}`}>{value}</div>
      {sublabel && <div className="text-xs text-zinc-500 mt-1">{sublabel}</div>}
    </div>
  );
}
```

---

## Activity Feed Design

### Research Findings

Activity feeds are a standard UI pattern for team collaboration. They provide a centralized, chronological list of actions performed by team members. Best practices include:
- **Timestamp + user + action + target** as the core structure
- **Relative time** ("2 hours ago") for recent items, absolute date for older ones
- **Compact format** to maximize scan-ability
- **Filtering by user** to see one team member's contributions

### Data Source

Flobratory already stores `editHistory` as a JSONB array on each experiment:
```json
[
  { "user": "Flo", "field": "status", "oldValue": "planned", "newValue": "in-progress", "timestamp": "2026-03-01T14:30:00Z" },
  { "user": "Kai", "field": "notes", "oldValue": "", "newValue": "Flies responding well...", "timestamp": "2026-03-01T15:00:00Z" }
]
```

The activity feed aggregates edit histories across all experiments, sorts by timestamp, and displays them.

### Feed Item Types

| Action | Display |
|--------|---------|
| Experiment created | "[User] created **[title]**" |
| Status changed | "[User] marked **[title]** as [new status]" |
| Field edited | "[User] updated [field] on **[title]**" |
| Z-stack added | "[User] added z-stack preview to **[title]**" |
| Plot added | "[User] added summary plot to **[title]**" |
| Experiment completed | "[User] completed **[title]**" |
| Experiment abandoned | "[User] abandoned **[title]**" |

### Feed Component

```
+------------------------------------------------------------------+
|  RECENT ACTIVITY                           [Filter by user: All v] |
+------------------------------------------------------------------+
|                                                                    |
|  Today                                                            |
|  .  Flo created "GCaMP7f optostim batch 3"         2 hours ago   |
|  .  Flo updated source on "GCaMP7f optostim..."    2 hours ago   |
|  .  Kai marked "TH-Gal4 disco run 7" as complete   5 hours ago   |
|                                                                    |
|  Yesterday                                                        |
|  .  Flo added z-stack to "anti-GFP brain #12"      Mar 1         |
|  .  Max updated protocol on "VR nav session 4"     Mar 1         |
|  .  Kai created "CsChrimson x UAS-GFP stain"       Mar 1         |
|                                                                    |
|  This Week                                                        |
|  .  Flo completed "2p calcium batch 2"             Feb 28         |
|  .  ...                                                           |
|                                                                    |
|  [Show more]                                                      |
+------------------------------------------------------------------+
```

### Implementation

```jsx
function ActivityFeed({ experiments, maxItems = 20 }) {
  const [userFilter, setUserFilter] = React.useState('all');

  // Aggregate all edit history entries across experiments
  const allEvents = React.useMemo(() => {
    const events = [];
    experiments.forEach(exp => {
      // Add creation event
      events.push({
        user: exp.owner,
        action: 'created',
        target: exp.title,
        expId: exp.id,
        timestamp: exp.createdAt
      });
      // Add edit history events
      (exp.editHistory || []).forEach(edit => {
        events.push({
          user: edit.user,
          action: describeEdit(edit),
          target: exp.title,
          expId: exp.id,
          timestamp: edit.timestamp
        });
      });
    });
    return events
      .filter(e => userFilter === 'all' || e.user === userFilter)
      .sort((a, b) => new Date(b.timestamp) - new Date(a.timestamp))
      .slice(0, maxItems);
  }, [experiments, userFilter, maxItems]);

  // Group by day
  const grouped = groupByDay(allEvents);

  return (
    <div className="bg-zinc-900 border border-zinc-800 rounded-xl p-4">
      <div className="flex items-center justify-between mb-3">
        <h3 className="text-sm font-semibold text-zinc-300">Recent Activity</h3>
        <FilterDropdown
          label="User"
          options={getUniqueUsers(experiments)}
          value={userFilter}
          onChange={setUserFilter}
        />
      </div>
      {Object.entries(grouped).map(([dayLabel, events]) => (
        <div key={dayLabel} className="mb-3">
          <div className="text-xs text-zinc-500 uppercase tracking-wide mb-1.5">{dayLabel}</div>
          {events.map((event, i) => (
            <div key={i} className="flex items-start gap-2 py-1.5 text-sm">
              <div className="w-1.5 h-1.5 rounded-full bg-violet-500 mt-1.5 shrink-0" />
              <div className="flex-1 text-zinc-400">
                <span className="text-zinc-200 font-medium">{event.user}</span>
                {' '}{event.action}{' '}
                <span className="text-violet-400 cursor-pointer hover:underline"
                      onClick={() => navigateToExperiment(event.expId)}>
                  "{event.target}"
                </span>
              </div>
              <div className="text-xs text-zinc-600 shrink-0">{formatRelativeTime(event.timestamp)}</div>
            </div>
          ))}
        </div>
      ))}
    </div>
  );
}

function describeEdit(edit) {
  if (edit.field === 'status') return `marked as ${edit.newValue}`;
  if (edit.field === 'zStackPreview') return 'added z-stack preview to';
  if (edit.field === 'summaryPlots') return 'updated summary plots on';
  return `updated ${edit.field} on`;
}
```

---

## Component Specifications & Layout Mockups

### Overall App Tab Structure

```
+-----------------------------------------------------------------------+
|  FLOBRATORY                                    [Flo v]  [Settings]     |
+-----------------------------------------------------------------------+
|  [Experiments]  [Dashboard]  [Calendar]  [Settings]                    |
+-----------------------------------------------------------------------+
```

**Tab descriptions:**
- **Experiments**: Filterable list + detail/editor (primary view, same as PLAN.md)
- **Dashboard**: Metrics, charts, activity feed (new)
- **Calendar**: Heatmap + timeline view (new)
- **Settings**: Same as PLAN.md

### Full Dashboard Tab Mockup

```
+-----------------------------------------------------------------------+
|  FLOBRATORY                                    [Flo v]  [Settings]     |
+-----------------------------------------------------------------------+
|  [Experiments]  [*Dashboard*]  [Calendar]  [Settings]                  |
+-----------------------------------------------------------------------+
|                                                                         |
|  +----------+ +----------+ +----------+ +----------+ +----------+      |
|  | TOTAL    | | ACTIVE   | | THIS     | | COMPLETE | | TOP TYPE |      |
|  | 147      | | 8        | | WEEK: 5  | | RATE:82% | | 2p (28)  |      |
|  | expts    | | in-prog  | | +2 vs    | |          | |          |      |
|  |          | |          | | last wk  | |          | |          |      |
|  +----------+ +----------+ +----------+ +----------+ +----------+      |
|                                                                         |
|  +----------------------------------+ +-------------------------------+ |
|  | EXPERIMENTS PER WEEK             | | BY TYPE                       | |
|  |                                  | |                               | |
|  |  6 |       *                     | | optogenetics =========== 34  | |
|  |  4 |    *     *  *              | | 2p           ========= 28    | |
|  |  2 | *           *     *        | | behavior     ======= 22     | |
|  |  0 +----+----+----+----+--      | | immunostain  ====== 18      | |
|  |    W5   W6   W7   W8   W9       | | flydisco     ===== 15       | |
|  |                                  | | 2p+vr        ==== 12        | |
|  +----------------------------------+ | vr           === 10         | |
|                                       | dissection   == 8           | |
|  +----------------------------------+ +-------------------------------+ |
|  | BY OWNER          | BY STATUS   |                                   |
|  |                   |             |                                   |
|  |     [Donut]       | [Donut]     |                                   |
|  |  Flo: 52          | Complete:   |                                   |
|  |  Kai: 48          |   112       |                                   |
|  |  Max: 47          | In-prog: 8  |                                   |
|  |                   | Planned: 19 |                                   |
|  |                   | Abandoned:8 |                                   |
|  +----------------------------------+                                   |
|                                                                         |
|  ACTIVITY HEATMAP -- 2026                                              |
|  +------------------------------------------------------------------+ |
|  |  J   F   M   A   M   J   J   A   S   O   N   D                  | |
|  | [GitHub-style heatmap grid, ~52x7 colored squares]               | |
|  |                                                                   | |
|  | Less [_][_][_][_][_] More                                        | |
|  +------------------------------------------------------------------+ |
|                                                                         |
|  +------------------------------------------------------------------+ |
|  | RECENT ACTIVITY                            [User: All v]          | |
|  |                                                                   | |
|  |  Today                                                           | |
|  |  . Flo created "GCaMP7f optostim batch 3"       2h ago          | |
|  |  . Kai marked "TH-Gal4 disco 7" as complete     5h ago          | |
|  |                                                                   | |
|  |  Yesterday                                                       | |
|  |  . Flo added z-stack to "anti-GFP brain #12"    Mar 1           | |
|  |  . Max updated protocol on "VR nav 4"           Mar 1           | |
|  |                                                                   | |
|  |  [Show more]                                                     | |
|  +------------------------------------------------------------------+ |
|                                                                         |
+-----------------------------------------------------------------------+
```

### Full Calendar Tab Mockup

```
+-----------------------------------------------------------------------+
|  FLOBRATORY                                    [Flo v]  [Settings]     |
+-----------------------------------------------------------------------+
|  [Experiments]  [Dashboard]  [*Calendar*]  [Settings]                  |
+-----------------------------------------------------------------------+
|                                                                         |
|  ACTIVITY HEATMAP -- 2026                                              |
|  +------------------------------------------------------------------+ |
|  | [same heatmap as dashboard, click a week to zoom below]          | |
|  +------------------------------------------------------------------+ |
|                                                                         |
|  WEEK OF MARCH 2 -- 8, 2026            [< Prev]  [Today]  [Next >]  |
|  +------------------------------------------------------------------+ |
|  |       Mon 2   Tue 3   Wed 4   Thu 5   Fri 6   Sat 7   Sun 8    | |
|  | Flo  [===optostim===]                                            | |
|  |            [====anti-GFP stain #12======]                        | |
|  | Kai              [===TH-Gal4 disco===]                           | |
|  |                        [=behavior batch 5=]                      | |
|  | Max       [======2p+VR navigation=====]                          | |
|  +------------------------------------------------------------------+ |
|                                                                         |
|  Experiments on March 2:                                               |
|  +------------------------------------------------------------------+ |
|  | [2p] GCaMP7f optostim batch 3     Flo    in-progress   [Open]   | |
|  | [immunostain] anti-GFP brain #12  Flo    in-progress   [Open]   | |
|  +------------------------------------------------------------------+ |
|                                                                         |
+-----------------------------------------------------------------------+
```

### Experiment Detail: Z-Stack Section Mockup

```
+------------------------------------------------------------------+
|  Z-STACK PREVIEW                            [Edit] [Remove]       |
+------------------------------------------------------------------+
|                                                                    |
|  +------------------------------------------------------------+  |
|  |                                                              |  |
|  |                                                              |  |
|  |            [512x512 image on black background]               |  |
|  |            Current slice from confocal z-stack               |  |
|  |                                                              |  |
|  |                                                              |  |
|  +------------------------------------------------------------+  |
|                                                                    |
|  Z: [<] ==============[O]==================== [>]  12 / 30      |
|                                                                    |
|  [*Merge*]  [Green]  [Red]  [Blue]                                |
|   ^active    dim      dim    dim                                  |
|                                                                    |
|  Tip: Export slices from ImageJ as PNG series, paste URLs below.  |
|  Merge URL pattern: https://.../{z}.png                          |
+------------------------------------------------------------------+
```

### Experiment Detail: Summary Plots Section Mockup

```
+------------------------------------------------------------------+
|  SUMMARY PLOTS (4)                                    [+ Add Plot] |
+------------------------------------------------------------------+
|                                                                    |
|  +------------------+  +------------------+  +------------------+ |
|  | [trajectory img] |  | [ethogram img]   |  | [dF/F trace img] | |
|  |                  |  |                  |  |                  | |
|  | trajectory       |  | ethogram         |  | dF/F-trace       | |
|  | "Run 1 XY path"  |  | "Walk vs groom"  |  | "Chan 3 GCaMP"  | |
|  +------------------+  +------------------+  +------------------+ |
|                                                                    |
|  +------------------+                                             |
|  | [heatmap img]    |                                             |
|  |                  |                                             |
|  | arena-heatmap    |                                             |
|  | "Position dens." |                                             |
|  +------------------+                                             |
|                                                                    |
|  Click any plot to view full size with arrow navigation.          |
+------------------------------------------------------------------+
```

### Experiment Card (List View) Mockup

```
+------------------------------------------------------------------+
| [2p]  GCaMP7f x elav optostim batch 3                            |
|                                                                    |
| Mar 1, 2026    Flo    3M / 5F                    [in-progress]    |
|                                                                    |
| Source: elav-Gal4 > UAS-GCaMP7f (cross)  [-> Flomington]         |
|                                                                    |
| [calcium-imaging] [optogenetics] [GCaMP7f]                        |
+------------------------------------------------------------------+
```

### Color Palette for Experiment Types

| Type | Color | Tailwind Class |
|------|-------|---------------|
| optogenetics | Amber | `bg-amber-600/20 text-amber-300 border-amber-600/30` |
| 2p | Violet | `bg-violet-600/20 text-violet-300 border-violet-600/30` |
| 2p+vr | Indigo | `bg-indigo-600/20 text-indigo-300 border-indigo-600/30` |
| behavior | Emerald | `bg-emerald-600/20 text-emerald-300 border-emerald-600/30` |
| flydisco | Rose | `bg-rose-600/20 text-rose-300 border-rose-600/30` |
| vr | Cyan | `bg-cyan-600/20 text-cyan-300 border-cyan-600/30` |
| dissection | Orange | `bg-orange-600/20 text-orange-300 border-orange-600/30` |
| immunostain | Fuchsia | `bg-fuchsia-600/20 text-fuchsia-300 border-fuchsia-600/30` |
| other | Zinc | `bg-zinc-600/20 text-zinc-300 border-zinc-600/30` |

### Status Badge Colors

| Status | Color | Display |
|--------|-------|---------|
| planned | Blue | `bg-blue-600/20 text-blue-300` with clock icon |
| in-progress | Amber | `bg-amber-600/20 text-amber-300` with spinning dot |
| complete | Emerald | `bg-emerald-600/20 text-emerald-300` with checkmark |
| abandoned | Zinc | `bg-zinc-600/20 text-zinc-400` with x-mark |

---

## CDN Script Tags Summary

All external dependencies for the single-file app:

```html
<!-- React 18 -->
<script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
<script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>

<!-- Babel for JSX in browser -->
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

<!-- Tailwind CSS -->
<script src="https://cdn.tailwindcss.com"></script>

<!-- Plotly.js basic bundle (scatter, bar, pie) -- 215 KB gzip -->
<script src="https://cdn.plot.ly/plotly-basic-2.35.2.min.js"></script>

<!-- No other external dependencies needed -->
<!-- Z-stack viewer: custom Canvas component -->
<!-- Lightbox: custom 40-line React component -->
<!-- Calendar heatmap: custom SVG component -->
<!-- Filter chips: custom Tailwind components -->
<!-- Activity feed: custom React component -->
```

---

## DEEP DIVE: Z-Stack Web Viewer Technical Implementation

### Landscape of Existing Web Microscopy Viewers

Before designing a custom component, it is important to understand the full landscape of existing tools and why each is or is not appropriate for Flobratory.

#### OMERO.iviewer

OMERO.iviewer is the reference standard for web-based microscopy viewing. It is built on [OpenLayers](https://openlayers.org/) (a tiled map library) and renders microscopy images as tiled pyramids, fetched from an OMERO server. Key features relevant to Flobratory's design:

- **Z-slider with dual knobs**: A vertical slider allows selecting a single z-plane or a range for maximum intensity projection (MIP). The dual-knob approach lets users select a z-subrange to project.
- **Channel rendering controls**: Each channel has a visibility toggle, a color selector, and min/max intensity sliders. Channels are composited on the server side and returned as RGB tiles.
- **Histogram per channel**: As the user adjusts rendering settings sliders beneath the histogram, the histogram updates to show the channel being manipulated.

**Why not for Flobratory**: OMERO.iviewer requires a running OMERO server for tile serving. It cannot be used standalone in a single-file CDN app. However, its UI patterns (z-slider, channel toggles, intensity sliders) are the gold standard to emulate.

Sources: [OMERO.iviewer documentation](https://omero-guides.readthedocs.io/en/latest/iviewer/docs/iviewer_viewing.html), [OMERO.iviewer GitHub](https://github.com/ome/omero-iviewer)

#### Neuroglancer (Google)

Neuroglancer is a WebGL-based volumetric viewer designed for large-scale connectomics data. It provides four-pane rendering (three orthogonal 2D cross-sections plus a 3D perspective view). Neuroglancer's architecture splits work between a main UI thread ("frontend") for rendering and a separate WebWorker thread ("backend") for data fetching and preprocessing.

**Why not for Flobratory**: Neuroglancer is built for terabyte-scale volumetric datasets and has a massive dependency footprint. It requires chunk-based data served over HTTP in specific formats (Precomputed, N5, Zarr). Completely inappropriate for a lightweight preview.

Sources: [Neuroglancer GitHub](https://github.com/google/neuroglancer), [Neuroglancer docs](https://neuroglancer-docs.web.app)

#### Viv / Vizarr (Harvard DBMI)

Viv is a JavaScript library for rendering OME-TIFF and OME-NGFF (Zarr) data directly in the browser using deck.gl layers. Its `XRLayer` (eXtended Range Layer) enables **multi-channel additive blending of Uint32, Uint16, Uint8 and Float32 data on the GPU**. Vizarr is a minimal viewer built on top of Viv that adds a UI.

Key architectural insights from Viv:
- Rendering happens as custom deck.gl layers where each layer additively blends active channels
- One deck.gl canvas keeps track of its own notion of global viewer state
- Data is requested as chunks from Zarr or OME-TIFF sources via HTTP
- The `MultiscaleImageLayer` handles tiled pyramidal images; `ImageLayer` handles non-tiled images

**Why not for Flobratory**: Viv requires deck.gl (~400 KB) plus its own bundle, and expects data in OME-Zarr or OME-TIFF format. Too heavy for a CDN single-file app. However, Viv's approach to **additive channel blending on GPU** via WebGL is the theoretical ideal. Flobratory's Canvas-based approach is the lightweight equivalent.

Sources: [Viv GitHub](https://github.com/hms-dbmi/viv), [Viv documentation](http://viv.gehlenborglab.org/), [Vizarr GitHub](https://github.com/hms-dbmi/vizarr)

#### OpenSeadragon

OpenSeadragon is a pure-JavaScript deep-zoom image viewer (60 KB minified) that supports tiled image formats. It has been used for microscopy, including High Content Screening multi-channel images and large multiphoton volumes. Users can load multiple images at the same position and toggle their opacity to simulate channel switching.

**Potential for Flobratory**: OpenSeadragon could serve as a high-resolution zoom viewer if Flobratory ever needs to display large confocal images. At 60 KB via CDN (`https://cdn.jsdelivr.net/npm/openseadragon@4/build/openseadragon/openseadragon.min.js`), it is feasible. However, for the current scope (preview thumbnails + z-slider), it is overkill.

Sources: [OpenSeadragon](https://openseadragon.github.io/), [OpenSeadragon HCS use case](https://github.com/imoutsatsos/osdUseCaseHCS), [OpenSeadragon z-stack discussion](https://github.com/openseadragon/openseadragon/issues/1147)

### Recommended Architecture: Pre-Rendered Slice Approach

The z-stack preview in Flobratory is explicitly a **preview**, not a research-grade viewer. The user workflow is:

1. **In ImageJ/Fiji**: Open confocal z-stack. Optionally split channels (`Image > Color > Split Channels`). Export each channel stack as image sequence (`File > Save As > Image Sequence`, format PNG). This produces files like `merge_z001.png` through `merge_z030.png`.
2. **Upload to Supabase Storage**: Upload PNG slices to a public bucket. Supabase CDN serves them at URLs like `https://[project].supabase.co/storage/v1/object/public/zstacks/exp123/merge_z001.png`.
3. **In Flobratory**: Enter a URL pattern (e.g., `https://.../merge_z{n}.png`) or paste individual URLs. The viewer pre-fetches and displays them.

Sources: [Fiji z-stack workflow](https://monashmicroimaging.github.io/gitbook-fiji-basics/part_7_working_with_stacks.html), [ImageJ stack documentation](https://imagej.net/ij/docs/guide/146-8.html), [Supabase Storage CDN](https://supabase.com/docs/guides/storage/cdn/fundamentals)

### URL Pattern System for Z-Slices

To avoid entering 30+ individual URLs, provide a URL pattern field:

```
Pattern: https://xyz.supabase.co/storage/v1/object/public/zstacks/exp123/merge_z{n}.png
Range: 1 to 30
Padding: 3 digits (001, 002, ...)
```

Implementation:

```javascript
function expandUrlPattern(pattern, start, end, pad) {
  const urls = [];
  for (let i = start; i <= end; i++) {
    const n = String(i).padStart(pad, '0');
    urls.push(pattern.replace('{n}', n));
  }
  return urls;
}

// Example:
// expandUrlPattern('https://.../merge_z{n}.png', 1, 30, 3)
// => ['https://.../merge_z001.png', 'https://.../merge_z002.png', ...]
```

### Image Prefetching Strategy

Loading 30 images on demand causes visible lag when scrubbing the z-slider. Solution: prefetch all slices into an in-memory cache when the component mounts.

```jsx
function useImageCache(urls) {
  const [images, setImages] = React.useState({});
  const [loaded, setLoaded] = React.useState(0);
  const total = urls.length;

  React.useEffect(() => {
    const cache = {};
    let count = 0;
    urls.forEach((url, i) => {
      const img = new Image();
      img.crossOrigin = 'anonymous';
      img.onload = () => {
        cache[i] = img;
        count++;
        setLoaded(count);
        if (count === total) setImages({ ...cache });
      };
      img.onerror = () => {
        count++;
        setLoaded(count);
      };
      img.src = url;
    });
  }, [urls.join(',')]);

  return { images, loaded, total, ready: loaded === total };
}
```

This provides a loading progress bar while slices load:

```
Loading z-stack... [===========>        ] 18 / 30 slices
```

### CSS `image-rendering` for Microscopy

Fluorescence microscopy images are typically low-resolution (512x512 or 1024x1024) and displayed at larger sizes in the viewer. Default browser bilinear interpolation blurs the pixels. For microscopy, sharp pixel boundaries are preferred.

```css
.microscopy-image {
  image-rendering: pixelated;           /* Chrome, Edge, Safari */
  image-rendering: -moz-crisp-edges;    /* Firefox */
  -ms-interpolation-mode: nearest-neighbor; /* IE (legacy) */
}
```

The `pixelated` value forces nearest-neighbor scaling so every pixel stays crisp when upscaled. This is essential for microscopy where individual pixel values carry biological meaning.

Sources: [MDN image-rendering](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/image-rendering), [CSS-Tricks pixelated images](https://css-tricks.com/keep-pixelated-images-pixelated-as-they-scale/), [Chrome blog on pixelated](https://developer.chrome.com/blog/pixelated)

---

## DEEP DIVE: Fluorescence Channel Visualization

### How Fluorescence Microscopy Channels Work

In confocal microscopy, each channel captures fluorescence from a different fluorophore (e.g., GFP in green, mCherry in red, DAPI in blue). The raw data per channel is a **grayscale intensity image** -- brighter pixels mean more fluorescence. To visualize:

- **Single channel**: Display the grayscale image tinted with the channel's color (green for GFP, red for mCherry, etc.)
- **Merged view**: Additively blend all channels. Where green and red overlap, you see yellow. Where all three overlap, you see white. This is the standard "composite" view in ImageJ.

The key insight: **fluorescence compositing is additive blending on a black background**. This is the opposite of subtractive blending used in printing (CMYK). In additive RGB, colors combine toward white, not toward black.

### Canvas 2D `globalCompositeOperation: 'lighter'`

The simplest approach for multi-channel compositing in the browser is Canvas 2D's `lighter` composite operation. When `lighter` is set, overlapping pixels have their color values **summed** (clamped to 255). This is exactly additive blending.

```jsx
function AdditiveComposite({ channelImages, activeChannels, width, height }) {
  const canvasRef = React.useRef(null);

  React.useEffect(() => {
    const canvas = canvasRef.current;
    const ctx = canvas.getContext('2d');

    // Clear to black (fluorescence background)
    ctx.fillStyle = '#000';
    ctx.fillRect(0, 0, width, height);

    // Set additive blending
    ctx.globalCompositeOperation = 'lighter';

    // Draw each active channel -- the 'lighter' operation sums pixel values
    Object.entries(channelImages).forEach(([channelName, img]) => {
      if (activeChannels[channelName] && img) {
        ctx.drawImage(img, 0, 0, width, height);
      }
    });

    // Reset composite operation
    ctx.globalCompositeOperation = 'source-over';
  }, [channelImages, activeChannels, width, height]);

  return (
    <canvas
      ref={canvasRef}
      width={width}
      height={height}
      className="rounded bg-black max-w-full"
      style={{ imageRendering: 'pixelated' }}
    />
  );
}
```

**Advantages of `lighter`**:
- Zero pixel-level JavaScript loops -- the browser's native compositing engine handles blending
- Works with pre-colored channel images (e.g., a green-tinted GFP image, a red-tinted mCherry image)
- Extremely fast, no ImageData manipulation needed

**Limitation**: Requires that channel images are already color-tinted (green image for GFP, red for mCherry, etc.). If channels are raw grayscale, you need the pixel-manipulation approach (see below).

Sources: [MDN globalCompositeOperation](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/globalCompositeOperation), [Canvas blend modes CodePen](https://codepen.io/chriscoyier/pen/oNNxby)

### Pixel-Level Channel Compositing (for Raw Grayscale Inputs)

If the user provides raw grayscale channel images (not pre-tinted), the viewer must assign colors. This requires reading pixel data and writing to specific RGB channels.

```jsx
function GrayscaleComposite({ channels, sliceIdx, width, height }) {
  // channels = [
  //   { name: 'GFP',     color: [0, 255, 0],   urls: [...] },
  //   { name: 'mCherry', color: [255, 0, 0],    urls: [...] },
  //   { name: 'DAPI',    color: [0, 100, 255],  urls: [...] },
  // ]
  const canvasRef = React.useRef(null);
  const [active, setActive] = React.useState(
    Object.fromEntries(channels.map(c => [c.name, true]))
  );

  React.useEffect(() => {
    const canvas = canvasRef.current;
    const ctx = canvas.getContext('2d');
    const output = ctx.createImageData(width, height);

    // Initialize all pixels to black, fully opaque
    for (let i = 3; i < output.data.length; i += 4) {
      output.data[i] = 255; // alpha
    }

    async function composite() {
      for (const ch of channels) {
        if (!active[ch.name]) continue;

        // Load the grayscale image for this channel at the current z-slice
        const img = new Image();
        img.crossOrigin = 'anonymous';
        img.src = ch.urls[sliceIdx];
        await new Promise((resolve, reject) => {
          img.onload = resolve;
          img.onerror = reject;
        });

        // Draw to temporary canvas to read pixel data
        const tmp = document.createElement('canvas');
        tmp.width = width;
        tmp.height = height;
        const tctx = tmp.getContext('2d');
        tctx.drawImage(img, 0, 0, width, height);
        const src = tctx.getImageData(0, 0, width, height);

        // For each pixel, read the grayscale intensity (R channel of source)
        // and add it to the output weighted by the channel color
        const [cr, cg, cb] = ch.color;
        for (let i = 0; i < src.data.length; i += 4) {
          const intensity = src.data[i] / 255; // normalize to 0-1
          output.data[i]     = Math.min(255, output.data[i]     + intensity * cr); // R
          output.data[i + 1] = Math.min(255, output.data[i + 1] + intensity * cg); // G
          output.data[i + 2] = Math.min(255, output.data[i + 2] + intensity * cb); // B
        }
      }

      ctx.putImageData(output, 0, 0);
    }

    composite();
  }, [active, sliceIdx, channels]);

  return (
    <div>
      <canvas ref={canvasRef} width={width} height={height}
              className="rounded bg-black max-w-full"
              style={{ imageRendering: 'pixelated' }} />
      <div className="flex gap-2 mt-3 justify-center">
        {channels.map(ch => (
          <button
            key={ch.name}
            onClick={() => setActive(a => ({ ...a, [ch.name]: !a[ch.name] }))}
            className={`px-3 py-1 rounded-full text-xs font-medium border transition-colors ${
              active[ch.name]
                ? 'border-white/30 text-white'
                : 'border-zinc-700 text-zinc-600'
            }`}
            style={{
              backgroundColor: active[ch.name]
                ? `rgba(${ch.color.join(',')}, 0.3)`
                : 'transparent'
            }}
          >
            {ch.name}
          </button>
        ))}
      </div>
    </div>
  );
}
```

### Performance Considerations for Pixel Manipulation

For a 512x512 image: 512 * 512 = 262,144 pixels * 4 channels (RGBA) = 1,048,576 array elements. Iterating this for 3 fluorescence channels = ~3 million operations. On modern hardware, this completes in under 5ms -- fast enough for real-time slider scrubbing.

For a 1024x1024 image with 4 channels: ~16 million operations. Still under 20ms. Beyond 2048x2048, consider downscaling for the preview.

### Common Fluorescence Channel Colors

| Fluorophore | Default Color | RGB Values | Hex |
|-------------|--------------|------------|-----|
| DAPI | Blue | (0, 80, 255) | #0050FF |
| GFP / Alexa 488 | Green | (0, 255, 0) | #00FF00 |
| YFP | Yellow-Green | (200, 255, 0) | #C8FF00 |
| mCherry / Alexa 594 | Red | (255, 0, 0) | #FF0000 |
| Cy5 / Alexa 647 | Far Red | (255, 0, 100) | #FF0064 |
| Alexa 405 | Violet | (100, 0, 255) | #6400FF |
| Transmitted / DIC | White/Gray | (200, 200, 200) | #C8C8C8 |

### Intensity Slider for Brightness/Contrast

OMERO.iviewer provides per-channel intensity sliders. A simplified version for Flobratory -- a single brightness multiplier per channel:

```jsx
function IntensitySlider({ channel, multiplier, onChange }) {
  return (
    <div className="flex items-center gap-2">
      <span className="text-xs text-zinc-400 w-16">{channel.name}</span>
      <input
        type="range"
        min={0}
        max={300}
        value={multiplier * 100}
        onChange={e => onChange(+e.target.value / 100)}
        className="flex-1 h-1"
        style={{
          accentColor: `rgb(${channel.color.join(',')})`
        }}
      />
      <span className="text-xs text-zinc-500 w-8">{Math.round(multiplier * 100)}%</span>
    </div>
  );
}
```

Then in the compositing loop, multiply intensity by the channel multiplier before adding to output.

### Maximum Intensity Projection (MIP)

A MIP collapses the z-stack into a single image by taking the maximum pixel value across all z-slices at each XY position. This is computationally expensive (must read ALL slices) but is the most common "summary" view of a confocal z-stack.

```javascript
async function computeMIP(sliceUrls, width, height) {
  const mip = new Uint8ClampedArray(width * height * 4);
  // Initialize alpha to 255
  for (let i = 3; i < mip.length; i += 4) mip[i] = 255;

  for (const url of sliceUrls) {
    const img = new Image();
    img.crossOrigin = 'anonymous';
    img.src = url;
    await new Promise(r => { img.onload = r; });

    const tmp = document.createElement('canvas');
    tmp.width = width; tmp.height = height;
    const ctx = tmp.getContext('2d');
    ctx.drawImage(img, 0, 0, width, height);
    const data = ctx.getImageData(0, 0, width, height).data;

    for (let i = 0; i < data.length; i += 4) {
      mip[i]     = Math.max(mip[i],     data[i]);     // R
      mip[i + 1] = Math.max(mip[i + 1], data[i + 1]); // G
      mip[i + 2] = Math.max(mip[i + 2], data[i + 2]); // B
    }
  }

  return mip; // Uint8ClampedArray, can be put into ImageData
}
```

Add a "MIP" toggle button alongside the channel buttons. Compute once, cache the result.

### Complete Z-Stack Component Mockup (Expanded)

```
+------------------------------------------------------------------+
|  Z-STACK PREVIEW                    [MIP] [Edit URLs] [Remove]    |
+------------------------------------------------------------------+
|                                                                    |
|  +------------------------------------------------------------+  |
|  |                                                              |  |
|  |        [Canvas: 512x512, black bg, pixelated rendering]      |  |
|  |        Currently showing: merged composite, slice 12         |  |
|  |                                                              |  |
|  +------------------------------------------------------------+  |
|                                                                    |
|  Z Position:                                                      |
|  [<] ================[O]========================== [>]            |
|  Slice 12 / 30                                                    |
|                                                                    |
|  Channels:                                                        |
|  [*Merge*]   [DAPI]   [GFP]   [mCherry]                         |
|                                                                    |
|  Intensity:                                                       |
|  DAPI     [====O======] 100%                                     |
|  GFP      [========O==] 120%                                     |
|  mCherry  [======O====] 100%                                     |
|                                                                    |
|  URL Pattern:                                                     |
|  [https://...supabase.co/.../merge_z{n}.png]  Range: [1]-[30]   |
|  Channels: [merge v]  Padding: [3] digits                        |
|                                                                    |
|  Loading: [================================] 30/30 slices cached  |
+------------------------------------------------------------------+
```

---

## DEEP DIVE: Behavior Data Visualization

### What Drosophila Behavior Researchers Actually Plot

Research into Fly Disco, FlyTracker, Ctrax, JAABA, and EasyFlyTracker reveals a consistent set of plot types used in Drosophila behavior papers. These are the plots Flobratory users will upload as summary images.

Sources: [Fly Disco pipeline](https://github.com/kristinbranson/FlyDiscoAnalysis), [Fly Disco paper](https://www.biorxiv.org/content/10.1101/2024.11.04.621948v1.full), [EasyFlyTracker](https://www.frontiersin.org/journals/behavioral-neuroscience/articles/10.3389/fnbeh.2021.809665/full), [High-throughput Ethomics](https://pmc.ncbi.nlm.nih.gov/articles/PMC2734963/), [Ctrax](https://ctrax.sourceforge.net/)

#### 1. Trajectory Plots

**What they show**: XY walking paths of individual flies in an arena over time. Each fly gets a different-colored trace. The arena boundary (typically a circle) is shown as an outline.

**Typical appearance**:
```
        +---------------------------+
        |        .---.              |
        |   .--./     \             |
        |  /          |  .----.    |
        | |   arena    | /      \   |
        |  \   fly 1--/ | fly 2 |  |
        |   '---'       '------'   |
        |         fly 3 ......     |
        +---------------------------+
```

**Data source**: FlyTracker, Ctrax, or custom tracking output. CSV files with columns: `frame, fly_id, x, y, orientation`.

**If Flobratory were to render these live** (Phase 2+), it would use Canvas or SVG paths:

```javascript
// Plotly.js approach for trajectory overlay
Plotly.newPlot('trajectory', flies.map((fly, i) => ({
  type: 'scatter',
  mode: 'lines',
  x: fly.map(f => f.x),
  y: fly.map(f => f.y),
  name: `Fly ${i + 1}`,
  line: { width: 1 },
  hoverinfo: 'none'
})), {
  xaxis: { scaleanchor: 'y', range: [0, arenaWidth], title: 'X (mm)' },
  yaxis: { range: [0, arenaHeight], title: 'Y (mm)' },
  shapes: [{ type: 'circle', x0: cx-r, y0: cy-r, x1: cx+r, y1: cy+r,
             line: { color: '#666', dash: 'dot' } }],
  paper_bgcolor: 'transparent',
  plot_bgcolor: 'transparent',
  font: { color: '#a1a1aa' },
  showlegend: false,
  margin: { l: 40, r: 10, t: 10, b: 40 }
});
```

#### 2. Ethograms

**What they show**: A per-fly timeline where each time segment is color-coded by the behavior detected (walking, grooming, resting, courtship, etc.). Multiple flies are stacked vertically.

**Typical appearance**:
```
Fly 1: [====walking====][groom][===walking===][rest][walk]
Fly 2: [==rest==][===walking====][====grooming======][walk]
Fly 3: [=walking=][court][=walk=][====resting===========]
        |-------|-------|-------|-------|-------|-------|
        0s     10s     20s     30s     40s     50s     60s
```

Color coding (Fly Disco standard):
- Walking: green
- Grooming: orange
- Resting: gray
- Courtship: pink
- Aggression: red
- Other: blue

**Ethogram implementation with Plotly.js** (using horizontal bars):

```javascript
// Each behavior bout is a horizontal bar segment
const traces = [];
flies.forEach((fly, flyIdx) => {
  fly.bouts.forEach(bout => {
    traces.push({
      type: 'bar',
      orientation: 'h',
      y: [`Fly ${flyIdx + 1}`],
      x: [bout.end - bout.start],
      base: bout.start,
      marker: { color: behaviorColors[bout.behavior] },
      name: bout.behavior,
      showlegend: flyIdx === 0, // only show legend once per behavior
      legendgroup: bout.behavior,
      hovertext: `${bout.behavior}: ${bout.start.toFixed(1)}s - ${bout.end.toFixed(1)}s`,
      hoverinfo: 'text'
    });
  });
});

Plotly.newPlot('ethogram', traces, {
  barmode: 'stack',
  xaxis: { title: 'Time (s)', gridcolor: '#27272a' },
  yaxis: { gridcolor: '#27272a' },
  paper_bgcolor: 'transparent',
  plot_bgcolor: 'transparent',
  font: { color: '#a1a1aa' },
  margin: { l: 60, r: 10, t: 10, b: 40 }
});
```

**Alternative SVG implementation** (lighter, for inline use):

```jsx
function Ethogram({ flies, duration, behaviorColors }) {
  const barHeight = 20;
  const gap = 4;
  const labelWidth = 50;
  const svgHeight = flies.length * (barHeight + gap) + 30;
  const timelineWidth = 500;

  return (
    <svg viewBox={`0 0 ${labelWidth + timelineWidth + 10} ${svgHeight}`} className="w-full">
      {flies.map((fly, i) => {
        const y = i * (barHeight + gap);
        return (
          <g key={i}>
            <text x={0} y={y + barHeight / 2 + 4}
                  fill="#a1a1aa" fontSize="10">Fly {i + 1}</text>
            {fly.bouts.map((bout, j) => {
              const x = labelWidth + (bout.start / duration) * timelineWidth;
              const w = ((bout.end - bout.start) / duration) * timelineWidth;
              return (
                <rect key={j} x={x} y={y} width={w} height={barHeight}
                      fill={behaviorColors[bout.behavior]}
                      rx="2">
                  <title>{bout.behavior}: {bout.start.toFixed(1)}s - {bout.end.toFixed(1)}s</title>
                </rect>
              );
            })}
          </g>
        );
      })}
      {/* Time axis ticks */}
      {[0, 0.25, 0.5, 0.75, 1].map(frac => (
        <text key={frac}
              x={labelWidth + frac * timelineWidth}
              y={svgHeight - 5}
              fill="#71717a" fontSize="9" textAnchor="middle">
          {Math.round(frac * duration)}s
        </text>
      ))}
    </svg>
  );
}
```

#### 3. Arena Heatmaps (Position Density)

**What they show**: A 2D density map of where flies spent time in the arena. Hot spots appear in red/yellow, cold spots in blue/black.

**Data source**: Binned XY position counts from tracking data.

**Plotly.js implementation**:

```javascript
Plotly.newPlot('arena-heatmap', [{
  type: 'heatmap',
  z: densityMatrix,  // 2D array of position counts
  colorscale: 'Viridis',
  showscale: true,
  colorbar: { title: 'Time (s)', titlefont: { color: '#a1a1aa' } }
}], {
  xaxis: { title: 'X (mm)', scaleanchor: 'y', gridcolor: '#27272a' },
  yaxis: { title: 'Y (mm)', gridcolor: '#27272a' },
  paper_bgcolor: 'transparent',
  plot_bgcolor: 'transparent',
  font: { color: '#a1a1aa' },
  margin: { l: 50, r: 20, t: 10, b: 50 }
});
```

Note: Heatmaps require the **Plotly.js cartesian bundle** (not the basic bundle).

#### 4. Stimulus-Triggered Averages

**What they show**: Average behavioral metric (speed, turning, etc.) aligned to stimulus onset. Typically shows mean +/- SEM across flies, with the stimulus period shaded.

The Fly Disco pipeline "automatically creates a variety of summary plots including group and individual averages, time series, stimulus-triggered averages of the behavioral metrics."

```
Speed (mm/s)
  8 |         .---.
  6 |       ./     \.
  4 | ___.-'         '-.___
  2 |
  0 +-----|-----|-----|------> Time (s)
   -2    0     2     4
         ^stim on  ^stim off
         [||||||||||||]  <- shaded stimulus period
```

#### 5. Fly Disco Summary Statistics

**What they show**: Per-genotype bar plots with error bars, comparing behavioral metrics between experimental and control genotypes. The Fly Disco pipeline "produces statistics summarizing the flies' behavior such as mean speed of the flies during the first second of each optogenetic stimulation period."

**Typical layout**: Grouped bar chart with genotype on x-axis, metric on y-axis, error bars (SEM), and significance stars.

### Complete Plot Type Reference for Flobratory

| Plot Type | Experiment Types | Source Tool | Rendering Approach |
|-----------|-----------------|-------------|-------------------|
| `trajectory` | behavior, flydisco, vr | FlyTracker, Ctrax | Image upload (PNG from MATLAB/Python) |
| `ethogram` | behavior, flydisco | JAABA, DeepEthogram | Image upload; optional live SVG/Plotly rendering |
| `arena-heatmap` | behavior, flydisco, vr | Custom scripts | Image upload; optional Plotly heatmap |
| `stim-triggered-avg` | optogenetics, flydisco | Fly Disco pipeline | Image upload |
| `genotype-comparison` | flydisco | Fly Disco pipeline | Image upload |
| `dF/F-trace` | 2p, 2p+vr, optogenetics | Suite2p, CaImAn | Image upload; optional Plotly line |
| `raster-plot` | 2p, optogenetics | Custom | Image upload |
| `tuning-curve` | 2p, 2p+vr | Custom | Image upload |
| `response-curve` | optogenetics | Custom | Image upload |
| `histogram` | any | Various | Image upload; optional Plotly bar |
| `confocal-montage` | immunostain | ImageJ/Fiji | Image upload |
| `cell-count` | immunostain, dissection | ImageJ/CellProfiler | Image upload |
| `other` | any | Any | Image upload |

---

## DEEP DIVE: Calcium Imaging dF/F Trace Visualization

### What is dF/F?

dF/F (delta-F over F, or DF/F0) is the standard metric for calcium imaging. The formula is:

```
dF/F = (F(t) - F0) / F0
```

Where `F(t)` is the raw fluorescence at time t, and `F0` is the baseline fluorescence (typically the mean of the lowest 10% of values, or the mean during a pre-stimulus baseline period). This normalization is necessary because some neurons appear brighter than others due to varying indicator expression levels.

Sources: [How to compute dF/F - Scientifica](https://www.scientifica.uk.com/learning-zone/how-to-compute-%CE%B4f-f-from-calcium-imaging-data), [Calcium imaging presentation - FocalPlane](https://focalplane.biologists.com/2022/09/06/first-steps-for-presentation-and-analysis-of-calcium-imaging-data/), [Analysis pipelines for calcium imaging](https://www.sciencedirect.com/science/article/pii/S0959438818300941)

### Typical dF/F Trace Plots

A standard calcium imaging figure shows multiple ROI (region of interest) traces stacked vertically, with each trace offset by a fixed amount so they don't overlap:

```
ROI 1:  ___/\___/\_/\______/\______    (dF/F)
ROI 2:  ____/\_________/\__________
ROI 3:  _________/\/\______________
ROI 4:  ___/\___________/\/\_______
        |--------|--------|---------|
        0s       30s      60s       90s

        [stim]        [stim]        [stim]    <- stimulus markers
```

If the main point is to show patterns in activity, traces are often normalized (min=0, max=1) so they can be stacked at uniform spacing.

### Live dF/F Trace Rendering with Plotly.js

If Flobratory ever renders live traces (Phase 2, from uploaded CSV data), Plotly.js handles this well:

```javascript
function renderDFFTraces(rois, timepoints, stimPeriods) {
  // rois = [ { name: 'ROI 1', dff: [0.1, 0.2, ...] }, ... ]
  const traces = rois.map((roi, i) => ({
    type: 'scatter',
    mode: 'lines',
    name: roi.name,
    x: timepoints,
    y: roi.dff.map(v => v + i * 1.5),  // offset each trace vertically
    line: { width: 1 },
    hovertemplate: `${roi.name}<br>t=%{x:.1f}s<br>dF/F=%{customdata:.3f}<extra></extra>`,
    customdata: roi.dff  // actual dF/F values for hover
  }));

  // Add shaded stimulus rectangles
  const shapes = stimPeriods.map(s => ({
    type: 'rect',
    xref: 'x', yref: 'paper',
    x0: s.start, x1: s.end,
    y0: 0, y1: 1,
    fillcolor: 'rgba(255, 100, 100, 0.15)',
    line: { width: 0 }
  }));

  Plotly.newPlot('dff-traces', traces, {
    shapes,
    xaxis: { title: 'Time (s)', gridcolor: '#27272a' },
    yaxis: { title: 'dF/F (stacked)', gridcolor: '#27272a', showticklabels: false },
    paper_bgcolor: 'transparent',
    plot_bgcolor: 'transparent',
    font: { color: '#a1a1aa' },
    legend: { font: { color: '#a1a1aa' }, bgcolor: 'transparent' },
    margin: { l: 40, r: 10, t: 10, b: 40 },
    hovermode: 'closest'
  });
}
```

### Raster Plots for Calcium Events

A raster plot shows detected calcium events (spikes) as vertical tick marks, with each row being a different neuron/ROI. This is the calcium imaging analog of an electrophysiology spike raster.

```
ROI 1:  | |    |   || |      |   |        |
ROI 2:     |  |       |    |      |  ||
ROI 3:  |    |   |      |    |         |  |
ROI 4:    ||     |  |     |       |  |    |
        |--------|--------|---------|--------|
        0s       30s      60s       90s     120s
```

**Plotly.js implementation** (using scatter with markers):

```javascript
const rasterTraces = rois.map((roi, i) => ({
  type: 'scatter',
  mode: 'markers',
  name: roi.name,
  x: roi.eventTimes,
  y: roi.eventTimes.map(() => i),
  marker: { symbol: 'line-ns', size: 12, line: { width: 1 } }
}));
```

### NeoViewer: Browser-Based Electrophysiology Visualization

NeoViewer is a web component for viewing neurophysiological recordings directly in the browser. It "consists of a web API deployed as a Docker container and a JavaScript component available for the ReactJS and AngularJS frameworks." While it requires a backend server, its UI patterns for trace visualization (zooming, panning, channel selection) inform Flobratory's design.

Source: [NeoViewer - ResearchGate](https://www.researchgate.net/publication/380254932_NeoViewer_Facilitating_reuse_of_electrophysiology_data_through_browser-based_interactive_visualization)

---

## DEEP DIVE: Chart Library Comparison

### Plotly.js Partial Bundles (Definitive Reference)

Plotly.js offers partial bundles via CDN to reduce load. Each bundle includes different trace types:

| Bundle | CDN URL | Size (gzip) | Trace Types Included |
|--------|---------|-------------|---------------------|
| **basic** | `plotly-basic-2.35.2.min.js` | ~215 KB | scatter, bar, pie |
| **cartesian** | `plotly-cartesian-2.35.2.min.js` | ~400 KB | scatter, bar, box, heatmap, histogram, histogram2d, histogram2dcontour, pie, contour, scatterternary |
| **gl2d** | `plotly-gl2d-2.35.2.min.js` | ~350 KB | parcoords, scatter, scattergl, splom |
| **gl3d** | `plotly-gl3d-2.35.2.min.js` | ~350 KB | cone, isosurface, mesh3d, scatter, scatter3d, streamtube, surface, volume |
| **finance** | `plotly-finance-2.35.2.min.js` | ~250 KB | scatter, bar, pie, histogram, ohlc, candlestick |
| **full** | `plotly-2.35.2.min.js` | ~1 MB | All trace types |

Source: [Plotly.js dist README](https://github.com/plotly/plotly.js/blob/master/dist/README.md)

**Recommendation for Flobratory**: Start with **basic** (scatter, bar, pie covers dashboard needs). Upgrade to **cartesian** if arena heatmaps or box plots are needed. The cartesian bundle at 400 KB gzip is the sweet spot for scientific visualization.

### Head-to-Head: Plotly.js vs Chart.js vs D3.js vs ApexCharts

| Feature | Plotly.js (basic) | Chart.js 4 | D3.js 7 | ApexCharts |
|---------|-------------------|------------|---------|------------|
| **CDN size (gzip)** | 215 KB | 65 KB | 90 KB | 125 KB |
| **API style** | Declarative JSON | Config object | Imperative/Functional | Config object |
| **Learning curve** | Low | Low | Very High | Low |
| **Scientific charts** | Excellent (heatmap, box, contour, scatter) | Basic (bar, line, scatter, pie) | Unlimited (build anything) | Good (heatmap, rangeBar, treemap) |
| **3D support** | Yes (gl3d bundle) | No | Manual | No |
| **Zoom/pan** | Built-in | Plugin needed (chartjs-plugin-zoom) | Manual | Built-in |
| **Hover tooltips** | Built-in, rich | Built-in, basic | Manual | Built-in, customizable |
| **Image export** | Built-in (PNG, SVG) | `toBase64Image()` | Manual | Built-in (PNG, SVG) |
| **Dark theme** | `paper_bgcolor/plot_bgcolor: transparent` | Via config | Via CSS | `theme: { mode: 'dark' }` |
| **Responsive** | Built-in | Built-in | Manual | Built-in |
| **Build step needed** | No | No | No | No |
| **React integration** | Call `Plotly.newPlot` in useEffect | Use `<canvas>` ref | Use `<svg>` ref | Use `<div>` ref |
| **Colorscales** | 20+ built-in (Viridis, Plasma, etc.) | 1 (custom scales possible) | Via d3-scale-chromatic | Limited |
| **Error bars** | Built-in | Plugin needed | Manual | No |
| **Box/violin plots** | Cartesian bundle | No | Manual | Boxplot plugin |
| **Timeline/rangeBar** | No native | No | Manual | Yes, built-in |

### Verdict: Plotly.js Cartesian as Primary, ApexCharts as Timeline Supplement

**Primary: Plotly.js cartesian bundle (400 KB gzip)**

Plotly.js is the clear winner for scientific data because:
1. It was literally built as "matplotlib for the web" -- the same statistical/scientific chart types that researchers use in Python/R/MATLAB
2. Declarative JSON API means chart configs can be stored alongside data
3. Built-in Viridis, Plasma, Inferno colormaps for heatmaps
4. Error bars, box plots, heatmaps, histograms all native
5. Built-in image export (researchers need to save charts for papers)

**Optional supplement: ApexCharts (125 KB gzip)** for the experiment timeline/Gantt view, since ApexCharts has a native `rangeBar` chart type that works as a timeline. However, the CSS Grid Gantt approach described earlier avoids this extra dependency.

### Plotly.js Dark Theme Configuration (Flobratory Standard)

Every Plotly chart in Flobratory should use this base layout:

```javascript
const FLOBRATORY_PLOTLY_LAYOUT = {
  paper_bgcolor: 'rgba(0,0,0,0)',  // transparent, inherits app background
  plot_bgcolor: 'rgba(0,0,0,0)',
  font: { color: '#a1a1aa', family: 'system-ui, sans-serif', size: 12 },
  xaxis: {
    gridcolor: '#27272a',
    zerolinecolor: '#3f3f46',
    tickfont: { color: '#71717a' }
  },
  yaxis: {
    gridcolor: '#27272a',
    zerolinecolor: '#3f3f46',
    tickfont: { color: '#71717a' }
  },
  legend: {
    font: { color: '#a1a1aa' },
    bgcolor: 'rgba(0,0,0,0)'
  },
  margin: { l: 50, r: 20, t: 20, b: 40 },
  hoverlabel: {
    bgcolor: '#18181b',
    bordercolor: '#3f3f46',
    font: { color: '#e4e4e7' }
  }
};

const FLOBRATORY_PLOTLY_CONFIG = {
  displayModeBar: true,
  modeBarButtonsToRemove: ['lasso2d', 'select2d'],
  displaylogo: false,
  responsive: true,
  toImageButtonOptions: {
    format: 'png',
    filename: 'flobratory_chart',
    scale: 2  // 2x resolution for publication
  }
};
```

Sources: [Plotly.js dark theme issue](https://github.com/plotly/plotly.js/issues/2006), [Plotly colorscales](https://plotly.com/javascript/colorscales/), [Plotly heatmaps](https://plotly.com/javascript/heatmaps/)

---

## DEEP DIVE: Color Systems for Scientific Data

### Why Color Choice Matters

Approximately 8% of males and 0.5% of females have some form of color vision deficiency (CVD). In a lab of 5 people, there is a significant chance that at least one member has difficulty distinguishing certain color pairs. Rainbow colormaps (jet) are perceptually non-uniform -- yellow and cyan bands create artificial visual "banding" that does not correspond to the underlying data.

Sources: [Optimizing colormaps for CVD - PLOS One](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0199239), [Viridis intro](https://cran.r-project.org/web/packages/viridis/vignettes/intro-to-viridis.html)

### Recommended Palette: Okabe-Ito for Categorical Data

The Okabe-Ito palette is the gold standard for categorical/qualitative colors in scientific figures. It is explicitly recommended by Nature Methods.

| Index | Name | Hex | RGB | Use in Flobratory |
|-------|------|-----|-----|-------------------|
| 1 | Orange | #E69F00 | (230, 159, 0) | optogenetics type pill |
| 2 | Sky Blue | #56B4E9 | (86, 180, 233) | 2p type pill |
| 3 | Bluish Green | #009E73 | (0, 158, 115) | behavior type pill |
| 4 | Yellow | #F0E442 | (240, 228, 66) | vr type pill |
| 5 | Blue | #0072B2 | (0, 114, 178) | 2p+vr type pill |
| 6 | Vermillion | #D55E00 | (213, 94, 0) | flydisco type pill |
| 7 | Reddish Purple | #CC79A7 | (204, 121, 167) | immunostain type pill |
| 8 | Black | #000000 | (0, 0, 0) | Not used (invisible on dark bg) |

Source: [Okabe-Ito palette - siegal lab](https://siegal.bio.nyu.edu/color-palette/), [Okabe-Ito hex codes - ConceptViz](https://conceptviz.app/blog/okabe-ito-palette-hex-codes-complete-reference), [Color blind friendly palettes - The Node](https://thenode.biologists.com/data-visualization-with-flying-colors/research/)

### Mapping Okabe-Ito to Flobratory Experiment Types

The existing report uses Tailwind color classes for experiment type pills. Here is a revised mapping that uses Okabe-Ito colors for accessibility, with Tailwind custom colors:

```javascript
const EXPERIMENT_TYPE_COLORS = {
  optogenetics: { bg: '#E69F0033', text: '#E69F00', border: '#E69F0050', label: 'Orange' },
  '2p':         { bg: '#56B4E933', text: '#56B4E9', border: '#56B4E950', label: 'Sky Blue' },
  '2p+vr':      { bg: '#0072B233', text: '#0072B2', border: '#0072B250', label: 'Blue' },
  behavior:     { bg: '#009E7333', text: '#009E73', border: '#009E7350', label: 'Bluish Green' },
  flydisco:     { bg: '#D55E0033', text: '#D55E00', border: '#D55E0050', label: 'Vermillion' },
  vr:           { bg: '#F0E44233', text: '#F0E442', border: '#F0E44250', label: 'Yellow' },
  dissection:   { bg: '#CC79A733', text: '#CC79A7', border: '#CC79A750', label: 'Reddish Purple' },
  immunostain:  { bg: '#CC79A733', text: '#CC79A7', border: '#CC79A750', label: 'Reddish Purple' },
  other:        { bg: '#71717a33', text: '#71717a', border: '#71717a50', label: 'Gray' }
};

function TypePill({ type }) {
  const c = EXPERIMENT_TYPE_COLORS[type] || EXPERIMENT_TYPE_COLORS.other;
  return (
    <span
      className="text-xs font-medium px-2 py-0.5 rounded-full border"
      style={{ backgroundColor: c.bg, color: c.text, borderColor: c.border }}
    >
      {type}
    </span>
  );
}
```

Note: `immunostain` and `dissection` share a color because they are both staining-related experiment types. If more distinct colors are needed, a 9th color (#999999 gray) can be used for `other`.

### Recommended Colormap: Viridis for Continuous/Heatmap Data

For any continuous data visualization (arena heatmaps, activity calendars, intensity scales), use the Viridis colormap. Viridis is:
- Perceptually uniform (equal steps in data = equal perceived brightness change)
- Colorblind-safe (distinguishable under deuteranopia, protanopia, and tritanopia)
- Prints well in grayscale

Plotly.js has Viridis as a built-in colorscale: `colorscale: 'Viridis'`.

For custom CSS/SVG use (e.g., the activity heatmap calendar), here are 5 stops sampled from Viridis:

```javascript
const VIRIDIS_5 = ['#440154', '#3b528b', '#21918c', '#5ec962', '#fde725'];
//                  lowest     low        mid        high       highest

// For the activity heatmap calendar
function getActivityColor(count) {
  if (count === 0) return '#18181b';   // zinc-900 (empty)
  if (count === 1) return '#440154';   // viridis dark purple
  if (count === 2) return '#3b528b';   // viridis blue
  if (count === 3) return '#21918c';   // viridis teal
  if (count >= 4)  return '#5ec962';   // viridis green
  // count >= 6:    return '#fde725';  // viridis yellow (very busy)
}
```

Source: [Viridis palette generator](https://waldyrious.net/viridis-palette-generator/), [scale-color-perceptual npm](https://www.npmjs.com/package/scale-color-perceptual), [scale-color-perceptual hex values](https://github.com/politiken-journalism/scale-color-perceptual/blob/master/hex/viridis.json)

### Status Colors (Accessible Alternatives)

The original report uses Tailwind amber/emerald/blue/zinc for status badges. Here is a revision that ensures colorblind safety by combining **color + icon + shape** (redundant encoding):

| Status | Color | Shape/Icon | Badge Style |
|--------|-------|------------|-------------|
| planned | Blue #56B4E9 | Clock icon + dashed border | `border-dashed` |
| in-progress | Orange #E69F00 | Spinning dot + solid border | `border-solid` |
| complete | Green #009E73 | Checkmark + solid border + filled bg | `bg-filled` |
| abandoned | Gray #71717a | X-mark + dotted border | `border-dotted` |

Redundant encoding (color + icon + border style) ensures that even without color perception, each status is distinguishable.

---

## DEEP DIVE: Supabase Storage for Images

### Image Hosting Strategy

Flobratory needs to host images for z-stack slices, summary plots, and attachments. Supabase Storage provides CDN-cached public buckets.

**Bucket structure**:
```
flobratory-images/         (public bucket)
  zstacks/
    {experiment_id}/
      merge/               (merged channel images)
        z001.png
        z002.png
        ...
      green/               (individual channel images)
        z001.png
        ...
      red/
        z001.png
        ...
  plots/
    {experiment_id}/
      trajectory_run1.png
      ethogram_overview.png
      ...
  attachments/
    {experiment_id}/
      protocol_v2.pdf
      ...
```

**Public URL format**:
```
https://{project_id}.supabase.co/storage/v1/object/public/flobratory-images/zstacks/{exp_id}/merge/z001.png
```

**Upload from Flobratory** (using Supabase JS client):
```javascript
async function uploadImage(file, path) {
  const { data, error } = await supabase.storage
    .from('flobratory-images')
    .upload(path, file, { upsert: true });

  if (error) throw error;

  const { data: { publicUrl } } = supabase.storage
    .from('flobratory-images')
    .getPublicUrl(path);

  return publicUrl;
}
```

Source: [Supabase Storage CDN](https://supabase.com/docs/guides/storage/cdn/fundamentals), [Supabase Storage buckets](https://supabase.com/docs/guides/storage/buckets/fundamentals)

### localStorage Fallback for Offline Mode

For localStorage mode (no Supabase), images can be stored as base64 data URLs. Practical limits:
- localStorage quota: ~5-10 MB per origin
- A 512x512 PNG z-slice: ~50-200 KB compressed, ~100-400 KB as base64
- A 30-slice z-stack at 150 KB each = ~4.5 MB as base64 -- fits in localStorage but is tight

Recommendation: In localStorage mode, limit to **5 z-slices maximum** (every 6th slice from a 30-slice stack) and thumbnails at 256x256. Full stacks require Supabase mode.

---

## DEEP DIVE: Benchling Dashboard Architecture

### Block-Based Dashboard System

Benchling Insights uses a **block-based dashboard architecture**. Key design elements:

1. **Blocks are the core work units**: Each block runs a query against Benchling's data warehouse and displays results as a table or visualization.
2. **Block creation methods**:
   - **Block template**: Configure lists of entities from specific schemas and fields
   - **Custom SQL query**: Write queries that join schemas, filter data, and customize display
   - **Duplicate existing block**: Reuse and adapt an existing query or visualization
3. **Visualization types per block**: Raw table, bar chart, line graph, scatter plot, heatmap, or regression model.
4. **Dashboard management**: Users can create, duplicate, rename blocks, and manage layout. Dashboards are curated collections of blocks that serve as a centralized space.

### What Flobratory Can Learn from Benchling

Benchling's approach is too complex for Flobratory (SQL queries, data warehouse, etc.), but the **block metaphor** is useful. Each chart panel on Flobratory's dashboard is conceptually a "block" that computes a visualization from the experiments array:

```jsx
function DashboardBlock({ title, children, className }) {
  return (
    <div className={`bg-zinc-900 border border-zinc-800 rounded-xl overflow-hidden ${className}`}>
      <div className="px-4 py-2 border-b border-zinc-800">
        <h3 className="text-sm font-medium text-zinc-300">{title}</h3>
      </div>
      <div className="p-4">
        {children}
      </div>
    </div>
  );
}
```

Sources: [Benchling Insights overview](https://help.benchling.com/hc/en-us/articles/39950102220301-Use-Benchling-Insights-to-view-experimental-and-operational-data), [Benchling dashboard management](https://help.benchling.com/hc/en-us/articles/9684226720525-Managing-Insights-dashboards-and-queries), [Benchling SQL blocks](https://help.benchling.com/hc/en-us/articles/30901318550157-Create-and-edit-Insights-dashboards-with-SQL-Writer)

---

## DEEP DIVE: Laboratory KPI Dashboard Metrics

### LIMS KPI Patterns Applied to Flobratory

Laboratory Information Management Systems (LIMS) track metrics like sample turnaround time, equipment utilization, error rates, and throughput. Translating these to a Drosophila experiment lab:

| LIMS Metric | Flobratory Equivalent | Computation |
|-------------|----------------------|-------------|
| Sample turnaround time | Experiment duration | Time from `planned` to `complete` status |
| Sample volume | Experiment count | Total experiments per period |
| Equipment utilization | Rig utilization | Experiments per rig/type per week |
| Error rate | Abandonment rate | `abandoned / (completed + abandoned)` |
| Staff productivity | Experiments per person | Count grouped by `owner` |
| QC pass rate | Completion rate | `completed / total` |

Sources: [LIMS KPI Dashboards - LabWare](https://www.labware.com/blog/top-lims-kpis-and-dashboards), [Lab KPIs - Sapio Sciences](https://www.sapiosciences.com/blog/top-kpis-and-performance-measurement-tools-used-in-laboratories/)

### Computed Metrics Implementation

```javascript
function computeMetrics(experiments) {
  const now = new Date();
  const weekAgo = new Date(now - 7 * 24 * 60 * 60 * 1000);
  const twoWeeksAgo = new Date(now - 14 * 24 * 60 * 60 * 1000);

  const total = experiments.length;
  const active = experiments.filter(e => e.status === 'in-progress').length;
  const complete = experiments.filter(e => e.status === 'complete').length;
  const abandoned = experiments.filter(e => e.status === 'abandoned').length;
  const planned = experiments.filter(e => e.status === 'planned').length;

  const thisWeek = experiments.filter(e => new Date(e.date) >= weekAgo).length;
  const lastWeek = experiments.filter(e => {
    const d = new Date(e.date);
    return d >= twoWeeksAgo && d < weekAgo;
  }).length;
  const weekDelta = thisWeek - lastWeek;

  const completionRate = complete + abandoned > 0
    ? Math.round((complete / (complete + abandoned)) * 100) : 0;

  // Type distribution
  const byType = {};
  experiments.forEach(e => { byType[e.type] = (byType[e.type] || 0) + 1; });
  const topType = Object.entries(byType).sort((a, b) => b[1] - a[1])[0];

  // Per-owner counts
  const byOwner = {};
  experiments.forEach(e => { byOwner[e.owner] = (byOwner[e.owner] || 0) + 1; });

  // Weekly time series (last 12 weeks)
  const weeklyData = [];
  for (let w = 11; w >= 0; w--) {
    const start = new Date(now - (w + 1) * 7 * 24 * 60 * 60 * 1000);
    const end = new Date(now - w * 7 * 24 * 60 * 60 * 1000);
    const count = experiments.filter(e => {
      const d = new Date(e.date);
      return d >= start && d < end;
    }).length;
    weeklyData.push({ weekStart: start, count });
  }

  // Average experiments per week
  const avgPerWeek = weeklyData.length > 0
    ? (weeklyData.reduce((s, w) => s + w.count, 0) / weeklyData.length).toFixed(1) : 0;

  // Most common source genotype
  const bySource = {};
  experiments.forEach(e => {
    if (e.sourceName) bySource[e.sourceName] = (bySource[e.sourceName] || 0) + 1;
  });
  const topSource = Object.entries(bySource).sort((a, b) => b[1] - a[1])[0];

  // Most common antibody (for immunostain experiments)
  const abCounts = {};
  experiments.forEach(e => {
    (e.antibodies || []).forEach(ab => {
      abCounts[ab.name] = (abCounts[ab.name] || 0) + 1;
    });
  });
  const topAntibody = Object.entries(abCounts).sort((a, b) => b[1] - a[1])[0];

  // Busiest day of week
  const dayOfWeekCounts = [0, 0, 0, 0, 0, 0, 0];
  experiments.forEach(e => {
    dayOfWeekCounts[new Date(e.date).getDay()]++;
  });
  const dayNames = ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat'];
  const busiestDayIdx = dayOfWeekCounts.indexOf(Math.max(...dayOfWeekCounts));

  return {
    total, active, complete, abandoned, planned,
    thisWeek, weekDelta, completionRate,
    byType, topType, byOwner, weeklyData, avgPerWeek,
    topSource, topAntibody,
    busiestDay: dayNames[busiestDayIdx]
  };
}
```

---

## Research Sources (Expanded)

### Lab Management Tools
- [Benchling Insights - View experimental and operational data](https://help.benchling.com/hc/en-us/articles/39950102220301-Use-Benchling-Insights-to-view-experimental-and-operational-data)
- [Benchling Analysis - Analyze data](https://help.benchling.com/hc/en-us/articles/36096516002317-Analyze-data-with-Benchling-Analysis)
- [Benchling - Applying search filters and saving searches](https://help.benchling.com/hc/en-us/articles/9684226195597-Applying-search-filters-and-saving-searches)
- [Benchling - Visualizing your Insights data](https://help.benchling.com/hc/en-us/articles/9684246271629-Visualizing-your-Insights-data)
- [Benchling - Managing Insights dashboards and queries](https://help.benchling.com/hc/en-us/articles/9684226720525-Managing-Insights-dashboards-and-queries)
- [Benchling - SQL Writer for dashboards](https://help.benchling.com/hc/en-us/articles/30901318550157-Create-and-edit-Insights-dashboards-with-SQL-Writer)
- [Labguru - Data visualisation & insights](https://www.labguru.com/dashboards)
- [Labguru Dashboards Overview](https://help.labguru.com/en/articles/4532645-labguru-dashboards-overview)
- [Labstep - Status Workflows for ELN](https://www.labstep.com/blogs/labstep-introduces-status-workflows-to-electronic-lab-notebook-eln)
- [Quartzy - Lab management](https://www.quartzy.com)
- [LIMS KPI Dashboards - LabWare](https://www.labware.com/blog/top-lims-kpis-and-dashboards)
- [Lab KPIs and Performance Measurement - Sapio Sciences](https://www.sapiosciences.com/blog/top-kpis-and-performance-measurement-tools-used-in-laboratories/)

### Scientific Image Viewers
- [OMERO.iviewer viewing guide](https://omero-guides.readthedocs.io/en/latest/iviewer/docs/iviewer_viewing.html)
- [OMERO.iviewer GitHub](https://github.com/ome/omero-iviewer)
- [Vizarr - Minimal Zarr image viewer](https://github.com/hms-dbmi/vizarr)
- [Viv - Multiscale bioimaging visualization](https://github.com/hms-dbmi/viv)
- [Viv documentation](http://viv.gehlenborglab.org/)
- [Neuroglancer - WebGL-based volumetric viewer](https://github.com/google/neuroglancer)
- [OpenSeadragon - Deep zoom viewer](https://openseadragon.github.io/)
- [OpenSeadragon HCS multi-channel microscopy](https://github.com/imoutsatsos/osdUseCaseHCS)
- [OpenSeadragon z-stack discussion](https://github.com/openseadragon/openseadragon/issues/1147)
- [Canvas pixel manipulation - MDN](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Pixel_manipulation_with_canvas)
- [globalCompositeOperation - MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/globalCompositeOperation)
- [CSS image-rendering - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/image-rendering)
- [Pixelated images - CSS-Tricks](https://css-tricks.com/keep-pixelated-images-pixelated-as-they-scale/)

### Fiji/ImageJ Z-Stack Workflow
- [Fiji Basics - Working with Stacks](https://monashmicroimaging.github.io/gitbook-fiji-basics/part_7_working_with_stacks.html)
- [ImageJ Stacks and Hyperstacks guide](https://imagej.net/ij/docs/guide/146-8.html)
- [ImageJ Saving and Exporting](https://imagej.net/imagej-wiki-static/Saving_and_Exporting)
- [Image.sc forum - Save individual slices in channels](https://forum.image.sc/t/save-individual-slices-in-invidual-channels-with-macro/89984)

### Chart Libraries
- [Plotly.js - JavaScript charting library](https://plotly.com/javascript/)
- [Plotly.js partial bundles README](https://github.com/plotly/plotly.js/blob/master/dist/README.md)
- [Plotly.js colorscales](https://plotly.com/javascript/colorscales/)
- [Plotly.js heatmaps](https://plotly.com/javascript/heatmaps/)
- [Plotly.js dark theme discussion](https://github.com/plotly/plotly.js/issues/2006)
- [Chart.js](https://www.chartjs.org/)
- [ApexCharts](https://apexcharts.com/)
- [ApexCharts timeline charts](https://apexcharts.com/javascript-chart-demos/timeline-charts/)
- [D3.js vs Plotly comparison](https://medium.com/@ebojacky/d3-js-vs-plotly-which-javascript-visualization-library-should-you-choose-dbf8ad67321f)
- [Best JavaScript Chart Libraries 2025 - SciChart](https://www.scichart.com/blog/best-javascript-chart-libraries/)

### Drosophila Behavior Visualization
- [Fly Disco - GitHub (FlyDiscoAnalysis)](https://github.com/kristinbranson/FlyDiscoAnalysis)
- [Fly Disco paper (bioRxiv)](https://www.biorxiv.org/content/10.1101/2024.11.04.621948v1.full)
- [Fly Disco - Janelia Research Campus](https://www.janelia.org/publication/the-fly-disco-hardware-and-software-for-optogenetics-and-fine-grained-fly-behavior)
- [High-throughput Ethomics in Large Groups of Drosophila](https://pmc.ncbi.nlm.nih.gov/articles/PMC2734963/)
- [EasyFlyTracker](https://www.frontiersin.org/journals/behavioral-neuroscience/articles/10.3389/fnbeh.2021.809665/full)
- [Ctrax - Caltech Multiple Walking Fly Tracker](https://ctrax.sourceforge.net/)
- [Drosophila VR experiments](https://www.sciencedirect.com/science/article/pii/S0960982219304312)
- [PiVR - virtual reality for small animals](https://edspace.american.edu/openbehavior/project/pivr/)

### Calcium Imaging
- [How to compute dF/F - Scientifica](https://www.scientifica.uk.com/learning-zone/how-to-compute-%CE%B4f-f-from-calcium-imaging-data)
- [First steps for calcium imaging data - FocalPlane](https://focalplane.biologists.com/2022/09/06/first-steps-for-presentation-and-analysis-of-calcium-imaging-data/)
- [Analysis pipelines for calcium imaging - Current Opinion in Neurobiology](https://www.sciencedirect.com/science/article/pii/S0959438818300941)
- [CaPTure - Calcium Peak Toolbox](https://bmcneurosci.biomedcentral.com/articles/10.1186/s12868-022-00751-7)
- [EZcalcium toolbox](https://www.frontiersin.org/journals/neural-circuits/articles/10.3389/fncir.2020.00025/full)
- [NeoViewer - browser electrophysiology visualization](https://www.researchgate.net/publication/380254932_NeoViewer_Facilitating_reuse_of_electrophysiology_data_through_browser-based_interactive_visualization)
- [Rastermap - neural population visualization](https://www.nature.com/articles/s41593-024-01783-4)

### Color Systems
- [Okabe-Ito palette - siegal lab](https://siegal.bio.nyu.edu/color-palette/)
- [Okabe-Ito hex codes - ConceptViz](https://conceptviz.app/blog/okabe-ito-palette-hex-codes-complete-reference)
- [7 Colorblind-Safe Color Palettes - ConceptViz](https://conceptviz.app/blog/scientific-color-palette-for-research-papers-and-posters)
- [Color blind friendly palettes - The Node (biologists.com)](https://thenode.biologists.com/data-visualization-with-flying-colors/research/)
- [Viridis palette generator](https://waldyrious.net/viridis-palette-generator/)
- [scale-color-perceptual (npm/GitHub)](https://github.com/politiken-journalism/scale-color-perceptual)
- [Viridis intro - R CRAN](https://cran.r-project.org/web/packages/viridis/vignettes/intro-to-viridis.html)
- [Optimizing colormaps for CVD - PLOS One](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0199239)
- [Colorblind Safe Color Schemes - NCEAS](https://www.nceas.ucsb.edu/sites/default/files/2022-06/Colorblind%20Safe%20Color%20Schemes.pdf)

### Dashboard & UI Design
- [PatternFly - Dashboard design guidelines](https://www.patternfly.org/patterns/dashboard/design-guidelines/)
- [Dashboard Design Principles - UXPin](https://www.uxpin.com/studio/blog/dashboard-design-principles/)
- [Effective Dashboard Design - DataCamp](https://www.datacamp.com/tutorial/dashboard-design-tutorial)
- [Designing Chronological Activity Feeds](https://www.aubergine.co/insights/a-guide-to-designing-chronological-activity-feeds)
- [Faceted Search Design Patterns - A List Apart](https://alistapart.com/article/design-patterns-faceted-navigation/)
- [Filter UI Patterns That Work - BricxLabs](https://bricxlabs.com/blogs/universal-search-and-filters-ui)
- [Filters vs. Facets - NN/g](https://www.nngroup.com/articles/filters-vs-facets/)

### Calendar & Timeline
- [react-calendar-heatmap](https://github.com/kevinsqi/react-calendar-heatmap)
- [Cal-Heatmap](https://github.com/wa0x6e/cal-heatmap)
- [CSS Grid Gantt Chart - freeCodeCamp](https://www.freecodecamp.org/news/create-gantt-chart-using-css-grid/)
- [CSS Grid Gantt - Envato Tuts+](https://webdesign.tutsplus.com/solving-problems-with-css-grid-the-gantt-chart--cms-33837t)
- [Interactive Gantt with Vanilla JS - Smashing Magazine](https://www.smashingmagazine.com/2021/08/interactive-gantt-chart-component-vanilla-javascript/)
- [Timelines Chart (SVG) - vasturiano](https://github.com/vasturiano/timelines-chart)

### Supabase Storage
- [Supabase Storage CDN fundamentals](https://supabase.com/docs/guides/storage/cdn/fundamentals)
- [Supabase Storage buckets](https://supabase.com/docs/guides/storage/buckets/fundamentals)
- [Supabase Storage serving assets](https://supabase.com/docs/guides/storage/serving/downloads)

### Lightbox
- [basicLightbox - Zero dependency lightbox](https://basiclightbox.electerious.com/)
- [SimpleLightbox - Lightweight responsive lightbox](https://dbrekalo.github.io/simpleLightbox/)

### Filtering & Multi-Select
- [Faceted Search comprehensive guide](https://www.runhybris.com/2019/01/18/facet-search-the-most-comprehensive-guide-best-practices-design-patterns-hidden-caveats-and-workarounds/)
- [Faceted Navigation - Constructive](https://constructive.co/insight/designing-user-friendly-faceted-navigation/)

### Lab Management Tools
- [Benchling Insights - View experimental and operational data](https://help.benchling.com/hc/en-us/articles/39950102220301-Use-Benchling-Insights-to-view-experimental-and-operational-data)
- [Benchling Analysis - Analyze data](https://help.benchling.com/hc/en-us/articles/36096516002317-Analyze-data-with-Benchling-Analysis)
- [Benchling - Applying search filters and saving searches](https://help.benchling.com/hc/en-us/articles/9684226195597-Applying-search-filters-and-saving-searches)
- [Benchling - Visualizing your Insights data](https://help.benchling.com/hc/en-us/articles/9684246271629-Visualizing-your-Insights-data)
- [Benchling - Plan experiments and collect data in the Notebook](https://help.benchling.com/hc/en-us/articles/39971013709965-Plan-experiments-and-collect-data-in-the-Notebook)
- [Labguru - Data visualisation & insights](https://www.labguru.com/dashboards)
- [Labguru Dashboards Overview](https://help.labguru.com/en/articles/4532645-labguru-dashboards-overview)
- [Labguru - Master Scientific Project Management with Gantt Charts](https://www.labguru.com/blog/how-gantt-charts-help-you-manage-your-research)
- [Labstep - Notebook](https://www.labstep.com/notebook)
- [Labstep - Status Workflows for ELN](https://www.labstep.com/blogs/labstep-introduces-status-workflows-to-electronic-lab-notebook-eln)
- [Quartzy - Lab management](https://www.quartzy.com)

### Scientific Image Viewers
- [OMERO.iviewer](https://www.openmicroscopy.org/omero/iviewer/)
- [Vizarr - Minimal Zarr image viewer](https://github.com/hms-dbmi/vizarr)
- [Viv - Multiscale bioimaging visualization](https://github.com/hms-dbmi/viv)
- [Neuroglancer - WebGL-based volumetric viewer](https://github.com/google/neuroglancer)
- [IMAGE-IN - Interactive web-based 3D visualizer](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0279825)
- [TissueViewer - Multiplexed image viewer](https://academic.oup.com/bioinformatics/article-pdf/41/5/btaf246/63011552/btaf246.pdf)
- [Canvas pixel manipulation - MDN](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Pixel_manipulation_with_canvas)
- [Introduction to Bioimage Analysis - Channels & Colors](https://bioimagebook.github.io/chapters/1-concepts/4-colors/colors.html)

### Chart Libraries
- [Plotly.js - JavaScript charting library](https://plotly.com/javascript/)
- [Plotly.js partial bundles](https://github.com/plotly/plotly.js/blob/master/dist/README.md)
- [Chart.js](https://www.chartjs.org/)
- [ApexCharts](https://apexcharts.com/)
- [Best JavaScript Chart Libraries 2025 - SciChart](https://www.scichart.com/blog/best-javascript-chart-libraries/)
- [Plotly.js vs Chart.js - StackShare](https://stackshare.io/stackups/js-chart-vs-plotly-js)

### Drosophila Behavior Visualization
- [The Fly Disco - Hardware and software for optogenetics](https://www.biorxiv.org/content/10.1101/2024.11.04.621948v1.full)
- [High-throughput Ethomics in Large Groups of Drosophila](https://pmc.ncbi.nlm.nih.gov/articles/PMC2734963/)
- [EasyFlyTracker - Drosophila locomotor analysis](https://www.frontiersin.org/journals/behavioral-neuroscience/articles/10.3389/fnbeh.2021.809665/full)
- [DeepEthogram - ML pipeline for behavior classification](https://elifesciences.org/articles/63377)

### Dashboard & UI Design
- [PatternFly - Dashboard design guidelines](https://www.patternfly.org/patterns/dashboard/design-guidelines/)
- [Dashboard Design Principles - UXPin](https://www.uxpin.com/studio/blog/dashboard-design-principles/)
- [Effective Dashboard Design - DataCamp](https://www.datacamp.com/tutorial/dashboard-design-tutorial)
- [Designing Chronological Activity Feeds](https://www.aubergine.co/insights/a-guide-to-designing-chronological-activity-feeds)
- [Understanding Faceted Search - ACM](https://dl.acm.org/doi/10.1145/3284101)

### Calendar & Timeline
- [react-calendar-heatmap](https://github.com/kevinsqi/react-calendar-heatmap)
- [Cal-Heatmap](https://github.com/wa0x6e/cal-heatmap)
- [Build a Simple Gantt Chart with CSS and JavaScript - Envato Tuts+](https://webdesign.tutsplus.com/build-a-simple-gantt-chart-with-css-and-javascript--cms-33813t)
- [Frappe Gantt - Lightweight open-source Gantt](https://github.com/frappe/gantt)
- [TeamGantt](https://www.teamgantt.com/)

### Lightbox
- [basicLightbox - Zero dependency lightbox](https://basiclightbox.electerious.com/)
- [SimpleLightbox - Lightweight responsive lightbox](https://dbrekalo.github.io/simpleLightbox/)
- [How To Create a Lightbox - W3Schools](https://www.w3schools.com/howto/howto_js_lightbox.asp)

### Filtering & Multi-Select
- [Multi-Select Dropdown with React and Tailwind CSS](https://www.prudkohliad.com/articles/multi-select-dropdown-with-react-and-tailwind-css-2023-10-17)
- [Tailwind CSS Chip - Material Tailwind](https://www.material-tailwind.com/docs/html/chip)
