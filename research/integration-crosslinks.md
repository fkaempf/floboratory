# Flobratory Integration & Cross-linking Design

> Comprehensive research report covering all integration points between Flobratory,
> Flomington, Flocroscope, and external systems. Based on extensive analysis of the
> existing codebase (6164 lines of Flomington, Flocroscope config schemas, PLAN.md)
> and 40+ web research queries into scientific tool ecosystems, FlyBase/BDSC APIs,
> OMERO JSON API, Zenodo/Figshare deposit workflows, deep linking patterns, QR
> labeling standards, data provenance (W3C PROV), offline-first sync strategies,
> Supabase Edge Functions, and more.
>
> Last updated: 2026-03-02

---

## Table of Contents

1. [Complete Integration Map](#1-complete-integration-map)
2. [Deep Linking URL Scheme Specification](#2-deep-linking-url-scheme-specification)
3. [Flomington <-> Flobratory Data Flow](#3-flomington---flobratory-data-flow)
4. [Flocroscope <-> Flobratory Session Linking](#4-flocroscope---flobratory-session-linking)
5. [LMB Server Path Handling](#5-lmb-server-path-handling)
6. [FlyBase Integration](#6-flybase-integration)
7. [BDSC Integration](#7-bdsc-bloomington-drosophila-stock-center-integration)
8. [Other Drosophila Stock Centers (VDRC, Kyoto, Janelia)](#8-other-drosophila-stock-centers-vdrc-kyoto-janelia)
9. [QR Code / Barcode Patterns](#9-qr-code--barcode-patterns-for-experiment-tracking)
10. [Data Export to Repositories](#10-data-export-to-repositories)
11. [OMERO Integration](#11-omero-integration-future)
12. [Cross-App Notifications & Realtime](#12-cross-app-notifications--realtime)
13. [Data Provenance & Lineage](#13-data-provenance--lineage)
14. [Shared Supabase Architecture](#14-shared-supabase-architecture)
15. [Offline-First & Sync Strategy](#15-offline-first--sync-strategy)
16. [Supabase Edge Functions (CORS Proxy)](#16-supabase-edge-functions-cors-proxy)
17. [Supabase Storage for Attachments](#17-supabase-storage-for-attachments)
18. [Open Graph & Link Previews](#18-open-graph--link-previews)
19. [ISA-Tab & FAIR Data Export](#19-isa-tab--fair-data-export)
20. [Persistent Identifiers (DOI, ARK)](#20-persistent-identifiers-doi-ark)
21. [Benchling & Other ELN Comparisons](#21-benchling--other-eln-comparisons)
22. [Galaxy Bioinformatics Integration](#22-galaxy-bioinformatics-integration)
23. [NexusLIMS-Inspired Session Architecture](#23-nexuslims-inspired-session-architecture)
24. [Experiment-Type-Specific Metadata](#24-experiment-type-specific-metadata)
25. [API Design for Extensibility](#25-api-design-for-future-extensibility)
26. [Error Handling for Every Integration Point](#26-error-handling-for-every-integration-point)
27. [Research Sources](#27-research-sources)
28. [Implementation Priority](#28-implementation-priority)

---

## 1. Complete Integration Map

### 1.1 System Architecture Diagram

```
                              EXTERNAL SERVICES
    +-----------------------------------------------------------------+
    |                                                                 |
    |  FlyBase API ---- BDSC ---- VDRC ---- Kyoto ---- Janelia       |
    |  flybase.org      bdsc.     stockcenter.  kyotofly.  splitgal4. |
    |  /api/...         indiana.  vdrc.at       kit.jp     janelia.org|
    |                   edu                                           |
    |  Zenodo --------- Figshare ---------- OMERO (future)           |
    |  zenodo.org/api/  api.figshare.com   omero-server/api/         |
    |                                                                 |
    |  Galaxy --------- NeuronBridge ------ Slack/Teams (webhook)    |
    |  usegalaxy.org    neuronbridge.       hooks.slack.com          |
    |  /api/            janelia.org                                   |
    +---------------------------------+-------------------------------+
                                      |
                                      | HTTP / REST
                                      |
    +---------------------------------+-------------------------------+
    |                   SUPABASE BACKEND                              |
    |            rawkyzzqyvizrglanyzi.supabase.co                      |
    |                                                                 |
    |   +-----------------------------------------------------------+ |
    |   |                    SUPABASE SERVICES                      | |
    |   |                                                           | |
    |   |  PostgREST ---- Realtime ---- Edge Functions ---- Storage | |
    |   |  /rest/v1/      WebSocket     /functions/v1/      /storage| |
    |   |                 postgres_     Deno/TypeScript     /v1/    | |
    |   |                 changes +                         Buckets | |
    |   |                 presence                                  | |
    |   +-----------------------------------------------------------+ |
    |                                                                 |
    |   Flomington-owned          Flobratory-owned                    |
    |   +--------------+          +------------------+                |
    |   |   stocks     |          |   experiments    |                |
    |   |   ------     |          |   -----------    |                |
    |   | id           |<-------->| source_id        |                |
    |   | name         |          | source_type      |                |
    |   | genotype     |          | source_name      |                |
    |   | source       |          | title            |                |
    |   | source_id    |          | type             |                |
    |   | flybase_id   |          | status           |                |
    |   | janelia_line |          | raw_data_path    |                |
    |   | maintainer   |          | flocroscope_ref  |                |
    |   | ...          |          | ...              |                |
    |   +--------------+          +------------------+                |
    |   |   crosses    |          |     tags         |                |
    |   |   -------    |          |     ----         |                |
    |   | id           |<-------->| id               |                |
    |   | parent_a     |          | name             |                |
    |   | parent_b     |          | category         |                |
    |   | owner        |          | color            |                |
    |   | experiment_  |          | metadata         |                |
    |   |   type       |          | usage_count      |                |
    |   | ...          |          | ...              |                |
    |   +--------------+          +------------------+                |
    |   |    pins      |          | flocroscope_     |                |
    |   +--------------+          |   sessions       |                |
    |                             | (Phase 2)        |                |
    |                             +------------------+                |
    |                             | experiment_      |                |
    |                             |   attachments    |                |
    |                             | (Storage bucket) |                |
    |                             +------------------+                |
    +------+---------------------+------------------+-----------------+
           |                     |                  |
           | JS Client           | JS Client        | Python Client
           | (supabase-js)       | (supabase-js)    | (supabase-py)
           |                     |                  |
    +------+------+       +------+-------+   +-----+------------+
    | FLOMINGTON  |       |  FLOBRATORY  |   |   FLOCROSCOPE    |
    |             |       |              |   |                  |
    | Stock &     |       | Experiment   |   | Rig / Stimulus   |
    | Cross Mgmt  |       | Lifecycle    |   | Control          |
    |             |       | Management   |   |                  |
    | React SPA   |       | React SPA    |   | Python Desktop   |
    | GH Pages    |       | GH Pages     |   | App (pygame +    |
    |             |       |              |   |  OpenGL + ImGui) |
    | fkaempf.    |       | fkaempf.     |   |                  |
    | github.io/  |       | github.io/   |   | Local machine    |
    | flomington  |       | flobratory   |   | (rig computer)   |
    +-------------+       +------+-------+   +------------------+
                                 |
                                 | Copy-to-clipboard
                                 | (network path reference)
                                 |
                          +------+-------+
                          | LMB FILE     |
                          | SERVER       |
                          | //lmb-server |
                          | /data/...    |
                          | Network      |
                          | drive (SMB)  |
                          +--------------+
```

### 1.2 Connection Summary Table

| # | From | To | Mechanism | Direction | Data Exchanged | Phase |
|---|---|---|---|---|---|---|
| 1 | Flobratory | Flomington | Deep link `?stock=<id>` | Navigate | Stock ID | 1 |
| 2 | Flobratory | Flomington | Deep link `?cross=<id>` | Navigate | Cross ID | 1 |
| 3 | Flobratory | Supabase `stocks` | Select query | Read | Stock name, genotype, source, flybaseId | 1 |
| 4 | Flobratory | Supabase `crosses` | Select query | Read | Cross parents, owner, status | 1 |
| 5 | Flomington | Flobratory | Deep link `?source=<id>` | Navigate | Stock/cross ID | 2 |
| 6 | Flomington | Supabase `experiments` | Select query | Read | Experiment count per source | 2 |
| 7 | Flobratory | Flocroscope | `flocroscopeRef` text | Reference | Session ID string | 1 |
| 8 | Flocroscope | Supabase `flocroscope_sessions` | Insert/update | Write | Session metadata | 2 |
| 9 | Flobratory | Supabase `flocroscope_sessions` | Select/update | Read+Write | Link experiment to session | 2 |
| 10 | Flobratory | LMB server | `rawDataPath` text + copy | Reference | Network path string | 1 |
| 11 | Flobratory | FlyBase | HTTP GET via proxy | Read | Gene snapshots, stock info | 2 |
| 12 | Flobratory | BDSC | HTTP GET via proxy | Read | Genotype, Janelia line | 1 |
| 13 | Flobratory | VDRC | URL generation (no API) | Navigate | Product URL | 1 |
| 14 | Flobratory | Kyoto | URL generation (no API) | Navigate | Stock URL | 1 |
| 15 | Flobratory | Janelia | URL generation + data link | Navigate | Split-GAL4 imagery URL | 1 |
| 16 | Flobratory | Zenodo | HTTP POST with auth | Write | Experiment metadata + files | 3 |
| 17 | Flobratory | Figshare | HTTP POST with auth | Write | Experiment metadata + files | 3 |
| 18 | Flobratory | OMERO | HTTP GET (JSON API) | Read | Image thumbnails, metadata | 3 |
| 19 | Supabase | External (Slack) | Database webhook | Push | Experiment completion events | 3 |
| 20 | Flobratory | Supabase Storage | Upload/download | Read+Write | Attachment files, thumbnails | 2 |
| 21 | Flobratory | Galaxy | HTTP POST (via BioBlend) | Write | Workflow invocation | 3 |
| 22 | Supabase | Supabase Edge Fn | HTTP POST trigger | Proxy | FlyBase/BDSC data enrichment | 2 |

### 1.3 Data Flow Per Experiment Lifecycle

```
1. PLAN EXPERIMENT
   User in Flobratory creates experiment record
   -> Flobratory writes to Supabase `experiments` table
   -> Source picker queries Supabase `stocks` / `crosses`
   -> Denormalized sourceName stored on experiment
   -> (Optional) FlyBase/BDSC lookup enriches source info
   -> Status: 'planned'
   -> Supabase Realtime broadcasts INSERT to other open tabs

2. PREPARE FLIES
   User manages stocks/crosses in Flomington
   -> Flomington shows experiment badge (Phase 2)
   -> Cross card links to Flobratory via `?source=<id>`
   -> Experiment type on cross (e.g., 'optogenetics') set in Flomington
   -> Retinal feeding schedule tracked on cross if CsChrimson

3. RUN EXPERIMENT
   User starts rig session in Flocroscope
   -> (Phase 1) User manually types session ref in Flobratory
   -> (Phase 2) Flocroscope writes to `flocroscope_sessions`
   -> (Phase 2) Flobratory shows live session status via Realtime
   -> Status changes: 'planned' -> 'in-progress'
   -> Supabase Realtime broadcasts session status to Flobratory

4. COLLECT DATA
   Rig writes data to LMB server
   -> User enters path in Flobratory `rawDataPath`
   -> Flobratory validates format, suggests path template
   -> (Phase 2) Flocroscope writes data_path to session record
   -> (Phase 2) Flocroscope validates path exists & reports file count
   -> Path convention: //lmb-server/<imaging-type>/<user>/<date>/

5. ANALYZE & ANNOTATE
   User adds notes, summary plots, z-stack previews
   -> All stored on experiment record in Supabase
   -> Tags and antibodies reference shared `tags` table
   -> Summary plots uploaded to Supabase Storage (Phase 2)
   -> Edit history tracks every field change with user + timestamp
   -> Status: 'in-progress' (analysis ongoing)

6. REVIEW & COMPLETE
   User marks experiment as complete
   -> Status: 'complete'
   -> (Phase 3) Supabase trigger fires webhook notification
   -> (Phase 3) Slack message: "Flo completed GCaMP7f opto batch 3"
   -> Edit history records status change

7. SHARE & ARCHIVE
   User copies experiment link (QR code or URL)
   -> Deep link `?exp=<id>` or `?e=<short-id>`
   -> QR label printed on Avery L7161 sheet
   -> (Phase 3) Deposit to Zenodo, get DOI
   -> (Phase 3) Export as ISA-Tab for FAIR compliance
   -> Export as JSON/CSV for local analysis scripts
```

### 1.4 Integration Dependency Graph

```
                     Phase 1 (Ship with v1)
                     ----------------------
                           |
          +----------------+----------------+
          |                |                |
    Deep Links        Source Picker     Raw Data Path
    (URL params)     (Supabase query   (UNC validation
     ?exp, ?e,        + localStorage    + copy button
     ?source)         fallback)          + suggestion)
          |                |                |
          |     +----------+----------+     |
          |     |                     |     |
    QR Labels   External Link     Flocroscope
    (Avery L7161 Badges (BDSC,    Manual Ref
     8-char ID)  FlyBase, Janelia  (text field)
                 URL generation)
                       |
                       |
                     Phase 2 (After v1)
                     -------------------
                           |
          +----------------+----------------+
          |                |                |
    Flomington        Flocroscope       Supabase
    Backlinks         SessionTracker    Realtime
    (badge counts,   (Python class,    (postgres_changes
     "View in         session table,    live sync,
     Flobratory")     start/end/abort)  presence)
          |                |                |
          |     +----------+----------+     |
          |     |                     |     |
    RPC Functions  FlyBase API       Edge Functions
    (cross-table   Enrichment        (CORS proxy for
     queries)      (gene_snapshot,    FlyBase/BDSC)
                    rate-limited)
          |                |                |
    Supabase         Source Staleness   Storage Bucket
    Storage          Detection          (attachments,
    (file upload)    (re-validate       thumbnails)
                      sourceName)
                           |
                     Phase 3 (Future)
                     ----------------
                           |
          +----------------+----------------+
          |                |                |
    Zenodo/Figshare   OMERO            Slack/Teams
    DOI Deposit       Integration      Webhooks
    (REST API,        (JSON API,       (experiment
     metadata,         thumbnails,      complete
     file upload)      iViewer URLs)    notification)
          |                |                |
    ISA-Tab Export    Galaxy            Provenance
    (FAIR compliance, Workflow          Graph
     structured       Invocation        Visualization
     metadata)        (BioBlend)
```

---

## 2. Deep Linking URL Scheme Specification

### 2.1 GitHub Pages SPA Routing Constraints

Both Flomington and Flobratory are single-file React SPAs served from GitHub Pages.
GitHub Pages does not support server-side routing -- it serves `index.html` for the
root path only. Any path like `/flobratory/experiments/abc123` would return a 404.

The community workaround (documented at https://github.com/rafgraph/spa-github-pages)
involves a 404.html that redirects to `/?/path/here`, but this adds complexity and
a visible redirect. Flomington uses the simpler approach: **query parameters only**.

This means all deep links use the format `?param=value` appended to the base URL.
This is reliable, requires no 404.html workaround, and works with QR codes.

Source: https://github.com/rafgraph/spa-github-pages
Source: https://github.com/orgs/community/discussions/64096

### 2.2 Base URLs

```
Flomington: https://fkaempf.github.io/flomington
Flobratory: https://fkaempf.github.io/flobratory
```

Both apps strip `https://` in QR codes to reduce payload, since the browser
auto-upgrades `http://` to `https://` for `github.io` domains (HSTS).

### 2.3 Flomington Existing Deep Link Parameters

These are already implemented in Flomington (line 5865-5900 of `flomington/src/index.html`):

| Parameter | Alias | Purpose | Example |
|---|---|---|---|
| `stock` | `s` | Open stock modal by ID | `?stock=abc123-def4-...` |
| `cross` | `c` | Open cross card by ID | `?cross=xyz789-...` |

The short aliases (`s`, `c`) are used for QR codes to minimize QR data payload.
Flomington supports **prefix matching**: an 8-character prefix of the UUID is sufficient.
This is critical for QR codes where every character increases the QR version/size.

After reading the parameter, Flomington calls `history.replaceState()` to clean the URL
bar (removing the query string) so the browser history stays clean and users don't
accidentally share URLs with stale deep link params.

Implementation from Flomington (line 5865):
```javascript
const [deepLinkStock, setDeepLinkStock] = useState(() => {
  const params = new URLSearchParams(window.location.search);
  const stockId = params.get('stock') || params.get('s');
  if (stockId) { history.replaceState(null, '', window.location.pathname); return stockId; }
  return null;
});
```

Prefix matching (line ~5875):
```javascript
const stock = stocks.find(s => s.id === stockId || s.id.startsWith(stockId));
```

### 2.4 Flobratory Deep Link Parameter Specification

| Parameter | Alias | Purpose | Value | Example URL |
|---|---|---|---|---|
| `exp` | `e` | Open experiment detail | UUID or 8-char prefix | `?exp=abc12345-...` or `?e=abc12345` |
| `source` | `src` | Filter list by source | Stock or cross UUID | `?source=def67890-...` |
| `type` | (none) | Filter list by exp type | Experiment type string | `?type=optogenetics` |
| `status` | (none) | Filter list by status | Status string | `?status=in-progress` |
| `new` | (none) | Open new experiment form | Flag (no value) | `?new` |
| `stock` | (none) | Pre-fill source (with `new`) | Stock UUID | `?new&stock=abc123` |
| `cross` | (none) | Pre-fill source (with `new`) | Cross UUID | `?new&cross=xyz789` |
| `session` | (none) | Find experiment by session | Session UUID | `?session=sess123` |
| `tag` | (none) | Filter list by tag | Tag name | `?tag=GCaMP` |
| `owner` | (none) | Filter list by owner | User name | `?owner=Flo` |
| `date` | (none) | Filter list by date | ISO date | `?date=2026-03-01` |

### 2.5 Complete Deep Link Handler

```javascript
// Flobratory deep link handler -- runs once on mount
// Mirrors the pattern from Flomington but with more parameters
const [deepLink] = useState(() => {
  const params = new URLSearchParams(window.location.search);
  const result = {};

  // 1. Experiment deep link (open detail view)
  //    Supports both full UUID and 8-char prefix for QR codes
  const expId = params.get('exp') || params.get('e');
  if (expId) result.experiment = expId;

  // 2. Source filter (from Flomington backlink)
  //    Used when clicking "View experiments" on a stock/cross in Flomington
  const sourceId = params.get('source') || params.get('src');
  if (sourceId) result.sourceFilter = sourceId;

  // 3. Type filter
  //    Used for bookmarking filtered views, e.g., "all optogenetics experiments"
  const type = params.get('type');
  if (type) result.typeFilter = type;

  // 4. Status filter
  const status = params.get('status');
  if (status) result.statusFilter = status;

  // 5. Tag filter
  //    Used for sharing filtered views by tag
  const tag = params.get('tag');
  if (tag) result.tagFilter = tag;

  // 6. Owner filter
  const owner = params.get('owner');
  if (owner) result.ownerFilter = owner;

  // 7. Date filter
  const date = params.get('date');
  if (date) result.dateFilter = date;

  // 8. New experiment with pre-filled source
  //    Used when clicking "New experiment" from a stock/cross in Flomington
  //    Example: ?new&stock=abc123 -> opens editor with stock pre-selected
  if (params.has('new')) {
    result.createNew = true;
    const stockId = params.get('stock');
    const crossId = params.get('cross');
    if (stockId) { result.newSourceId = stockId; result.newSourceType = 'stock'; }
    else if (crossId) { result.newSourceId = crossId; result.newSourceType = 'cross'; }
    // Also support generic 'source' param with 'new'
    const srcId = params.get('source') || params.get('src');
    if (srcId && !result.newSourceId) { result.newSourceId = srcId; }
  }

  // 9. Session lookup (from Flocroscope or QR code)
  //    Finds experiment linked to a specific Flocroscope session
  const sessionId = params.get('session');
  if (sessionId) result.sessionLookup = sessionId;

  // Clean URL after reading params (same pattern as Flomington)
  // This prevents the deep link from being re-processed on refresh
  // and keeps the URL bar clean for sharing
  if (Object.keys(result).length > 0) {
    history.replaceState(null, '', window.location.pathname);
  }

  return Object.keys(result).length > 0 ? result : null;
});
```

### 2.6 Deep Link Application Logic

```javascript
// Apply deep link effects after data is loaded
// This runs once when experiments are first loaded from Supabase/localStorage
useEffect(() => {
  if (!deepLink || experiments.length === 0) return;

  // --- Experiment Detail ---
  if (deepLink.experiment) {
    // Support both full UUID and prefix matching (for QR codes)
    const exp = experiments.find(
      e => e.id === deepLink.experiment || e.id.startsWith(deepLink.experiment)
    );
    if (exp) {
      setSelectedExperiment(exp.id);
      setView('detail');
    } else {
      toast.add('Experiment not found', 'error');
    }
  }

  // --- Source Filter (from Flomington backlink) ---
  if (deepLink.sourceFilter) {
    setFilters(f => ({ ...f, sourceId: deepLink.sourceFilter }));
  }

  // --- Type Filter ---
  if (deepLink.typeFilter) {
    const validTypes = [
      'optogenetics', '2p', '2p+vr', 'behavior', 'flydisco', 'vr',
      'dissection', 'immunostain', 'other'
    ];
    if (validTypes.includes(deepLink.typeFilter)) {
      setFilters(f => ({ ...f, type: deepLink.typeFilter }));
    } else {
      toast.add(`Unknown experiment type: ${deepLink.typeFilter}`, 'warn');
    }
  }

  // --- Status Filter ---
  if (deepLink.statusFilter) {
    const validStatuses = ['planned', 'in-progress', 'complete', 'abandoned'];
    if (validStatuses.includes(deepLink.statusFilter)) {
      setFilters(f => ({ ...f, status: deepLink.statusFilter }));
    }
  }

  // --- Tag Filter ---
  if (deepLink.tagFilter) {
    setFilters(f => ({ ...f, tags: [deepLink.tagFilter] }));
  }

  // --- Owner Filter ---
  if (deepLink.ownerFilter) {
    setFilters(f => ({ ...f, owner: deepLink.ownerFilter }));
  }

  // --- Date Filter ---
  if (deepLink.dateFilter) {
    setFilters(f => ({ ...f, date: deepLink.dateFilter }));
  }

  // --- Create New Experiment ---
  if (deepLink.createNew) {
    openNewExperiment({
      sourceId: deepLink.newSourceId,
      sourceType: deepLink.newSourceType,
    });
  }

  // --- Session Lookup ---
  if (deepLink.sessionLookup) {
    const exp = experiments.find(e => e.flocroscopeRef === deepLink.sessionLookup);
    if (exp) {
      setSelectedExperiment(exp.id);
      setView('detail');
    } else {
      toast.add('No experiment found for this session', 'warn');
    }
  }
}, [deepLink, experiments]);
```

### 2.7 Link Generation Functions

```javascript
// ============================================================
// Flobratory -> Flomington links
// ============================================================

// Open a specific stock modal in Flomington
function flomingtonStockLink(stockId) {
  return `https://fkaempf.github.io/flomington?stock=${stockId}`;
}

// Open a specific cross card in Flomington
function flomingtonCrossLink(crossId) {
  return `https://fkaempf.github.io/flomington?cross=${crossId}`;
}

// Generic source link (dispatches to stock or cross based on type)
function flomingtonSourceLink(sourceType, sourceId) {
  if (sourceType === 'stock') return flomingtonStockLink(sourceId);
  if (sourceType === 'cross') return flomingtonCrossLink(sourceId);
  return null;
}

// ============================================================
// Flobratory self-links (for sharing / QR)
// ============================================================

// Full experiment link for sharing via chat/email
function experimentLink(experimentId, { short = false } = {}) {
  const id = short ? experimentId.slice(0, 8) : experimentId;
  const param = short ? 'e' : 'exp';
  return `https://fkaempf.github.io/flobratory?${param}=${id}`;
}

// Compact link for QR codes (no https://, 8-char prefix)
function experimentLinkForQR(experimentId) {
  // Strip https:// to reduce QR data payload
  // QR scanner browsers will auto-upgrade to https:// for github.io (HSTS)
  return `fkaempf.github.io/flobratory?e=${experimentId.slice(0, 8)}`;
}

// Filtered view links (for bookmarking/sharing filtered lists)
function experimentTypeLink(type) {
  return `https://fkaempf.github.io/flobratory?type=${type}`;
}
function experimentOwnerLink(owner) {
  return `https://fkaempf.github.io/flobratory?owner=${encodeURIComponent(owner)}`;
}

// ============================================================
// Flomington -> Flobratory links (for Flomington to implement)
// ============================================================

// Show all experiments for a given stock/cross
function flobratorySourceLink(sourceId) {
  return `https://fkaempf.github.io/flobratory?source=${sourceId}`;
}

// Open new experiment form pre-filled with a source
function flobratoryNewExpLink(sourceId, sourceType) {
  return `https://fkaempf.github.io/flobratory?new&${sourceType}=${sourceId}`;
}

// ============================================================
// External links (reused from Flomington -- same functions)
// ============================================================

// Stock center URLs (Flomington lines 636-654)
function stockCenterUrl(source, stockId) {
  if (!source || !stockId) return null;
  const id = stockId.replace(/\D/g, '');
  if (!id) return null;
  if (source === 'Bloomington')
    return `https://bdsc.indiana.edu/stocks/${id}`;
  if (source === 'VDRC')
    return `https://stockcenter.vdrc.at/control/product/~VIEW_INDEX=0/~VIEW_SIZE=100/~product_id=${id}`;
  if (source === 'Kyoto')
    return `https://kyotofly.kit.jp/cgi-bin/stocks/search_res_det.cgi?DB_NUM=1&DG_NUM=${id}`;
  return null;
}

// FlyBase report URL (Flomington lines 670-673)
function flybaseUrl(fbId) {
  if (!fbId) return null;
  const id = parseFlyBase(fbId);
  return id ? `https://flybase.org/reports/${id}` : null;
}

// FlyBase ID parser (Flomington lines 660-668)
// Extracts FBgn/FBal/FBst/FBtp/FBti identifiers from free text
function parseFlyBase(input) {
  if (!input) return null;
  const s = String(input).trim();
  const m = s.match(/\b(FB(?:gn|al|st|tp|ti|ab|ba|cl|rf|ms|ig|lc))\d{7,10}\b/i);
  return m ? m[0] : null;
}

// Janelia Split-GAL4 imagery URL (Flomington line 675)
function janeliaUrl(lineId) {
  if (!lineId) return null;
  return `https://splitgal4.janelia.org/cgi-bin/view_splitgal4_imagery.cgi?line=${lineId}`;
}

// NeuronBridge URL (for searching by line name)
function neuronBridgeUrl(lineId) {
  if (!lineId) return null;
  return `https://neuronbridge.janelia.org/search?q=${lineId}`;
}
```

### 2.8 Bidirectional Link Diagram

```
         Flomington                              Flobratory
    +------------------+                    +------------------+
    |                  |                    |                  |
    |  Stock Modal     |   ?stock=<id>      |  Source Chip     |
    |  +-----------+   |<-------------------|  [Oregon-R ->]   |
    |  | Oregon-R  |   |                    |                  |
    |  |           |   |                    |                  |
    |  | Exp badge |   |   ?source=<id>     |  Experiment List |
    |  | [3] Flobr.|---|------------------->|  (filtered by    |
    |  +-----------+   |                    |   sourceId)      |
    |                  |                    |                  |
    |  Cross Card      |   ?cross=<id>      |  Source Chip     |
    |  +-----------+   |<-------------------|  [OR x Cs ->]    |
    |  | OR x Cs   |   |                    |                  |
    |  |           |   |                    |                  |
    |  | New Exp   |   |   ?new&cross=<id>  |  New Experiment  |
    |  | -> Flobr. |---|------------------->|  (pre-filled     |
    |  +-----------+   |                    |   source)        |
    +------------------+                    +------------------+

         Flobratory                              Flocroscope
    +------------------+                    +------------------+
    |  Experiment      |   Copy exp ID      |  Session Start   |
    |  +-----------+   |--(clipboard)------>|  +-----------+   |
    |  | Session:  |   |                    |  | Exp ID:   |   |
    |  | [running] |   |  Realtime WS       |  | [paste]   |   |
    |  |           |<--|-----(status)--------|  |           |   |
    |  | Data path:|   |  Realtime WS       |  | End sess  |   |
    |  | [auto-fill|<--|----(data_path)------|  | [click]   |   |
    |  +-----------+   |                    |  +-----------+   |
    +------------------+                    +------------------+
```

### 2.9 URL Parameter Collision Prevention

Since both Flomington and Flobratory are on the same origin (`fkaempf.github.io`),
we need to ensure parameter names don't collide if a user accidentally pastes
a Flobratory URL into the Flomington tab or vice versa.

**Collision analysis:**

| Parameter | Flomington | Flobratory | Collision? |
|---|---|---|---|
| `stock` / `s` | Opens stock modal | Pre-fills new exp source | No collision -- different apps at different paths |
| `cross` / `c` | Opens cross card | Pre-fills new exp source | No collision -- different path |
| `exp` / `e` | Not used | Opens experiment | Safe |
| `source` / `src` | Not used | Filters by source | Safe |
| `type` | Not used | Filters by type | Safe |
| `new` | Not used | Opens new exp form | Safe |
| `session` | Not used | Finds exp by session | Safe |
| `tag` | Not used | Filters by tag | Safe |

Since each app is at a different path (`/flomington` vs `/flobratory`), GitHub Pages
routes to the correct `index.html`. The query parameters are only read by the app
that owns them. No collision is possible.

---

## 3. Flomington <-> Flobratory Data Flow

### 3.1 Shared Supabase Table Access

Both apps use the same Supabase project with identical credentials:

```javascript
// Hardcoded defaults (same in both apps)
// From Flomington line 454-455
const SUPABASE_URL = 'https://rawkyzzqyvizrglanyzi.supabase.co';
const SUPABASE_KEY = 'sb_publishable_yfVKfIlgBL9OsTW3uDgx8A_zBkjFyys';
```

Both apps also check `localStorage` for user overrides (`flo-sb-url`, `flo-sb-key`).
Since both apps are on the same GitHub Pages origin (`fkaempf.github.io`), they
share `localStorage`. A user who overrides the Supabase config in Flomington automatically
gets the same config in Flobratory.

**Important localStorage keys shared between apps:**

| Key | Set by | Used by | Content |
|---|---|---|---|
| `flo-sb-url` | Flomington Settings | Both apps | Supabase URL override |
| `flo-sb-key` | Flomington Settings | Both apps | Supabase anon key override |
| `flo-stocks` | Flomington sync | Flobratory (fallback) | JSON array of all stocks |
| `flo-crosses` | Flomington sync | Flobratory (fallback) | JSON array of all crosses |
| `flo-user` | Flomington header | Flobratory | Current user name |
| `flo-pin` | Flomington admin | Flobratory | Admin PIN hash |
| `flobratory-experiments` | Flobratory sync | Flobratory | JSON array of experiments |
| `flobratory-tags` | Flobratory sync | Flobratory | JSON array of tags |

**Table ownership** (who writes, who reads):

| Table | Owner (write) | Reader(s) | RLS Policy |
|---|---|---|---|
| `stocks` | Flomington | Flobratory (source picker, enrichment) | Allow all |
| `crosses` | Flomington | Flobratory (source picker, enrichment) | Allow all |
| `pins` | Flomington | (none) | Allow all |
| `experiments` | Flobratory | Flomington (Phase 2: badge counts) | Allow all |
| `tags` | Flobratory | (shared within Flobratory) | Allow all |
| `flocroscope_sessions` | Flocroscope (write), Flobratory (link) | Both | Allow all |

### 3.2 Flomington Field Maps (Existing Code)

These field maps define the camelCase (JS) to snake_case (Supabase) conversion.
Both apps must use compatible field maps. Flobratory needs to understand Flomington's
stock/cross field names to build the source picker.

From `flomington/src/index.html` lines 414-443:

```javascript
const STOCK_FIELD_MAP = {
  id: 'id',
  name: 'name',
  genotype: 'genotype',
  variant: 'variant',
  category: 'category',
  location: 'location',
  source: 'source',             // 'Bloomington' | 'VDRC' | 'Kyoto' | 'Other'
  sourceId: 'source_id',        // Stock center stock number (e.g., '25211')
  flybaseId: 'flybase_id',      // FBgn/FBal/FBst ID
  janeliaLine: 'janelia_line',  // SS/MB line ID (e.g., 'SS01234')
  maintainer: 'maintainer',     // Who maintains this stock
  notes: 'notes',
  isGift: 'is_gift',
  giftFrom: 'gift_from',
  createdAt: 'created_at',
  lastFlipped: 'last_flipped',
  copies: 'copies',             // Number of vials/bottles
  vcs: 'vcs',                   // Version counter for sync
};

const CROSS_FIELD_MAP = {
  id: 'id',
  parentA: 'parent_a',          // Parent A stock name (text, not FK)
  parentB: 'parent_b',          // Parent B stock name (text, not FK)
  temperature: 'temperature',   // Incubation temperature
  setupDate: 'setup_date',
  status: 'status',             // 'setup' | 'collecting' | 'done' | ...
  owner: 'owner',               // User name
  notes: 'notes',
  targetCount: 'target_count',
  collected: 'collected',
  vials: 'vials',
  virginsCollected: 'virgins_collected',
  manualFlipDate: 'manual_flip_date',
  manualEcloseDate: 'manual_eclose_date',
  manualVirginDate: 'manual_virgin_date',
  crossType: 'cross_type',
  parentCrossId: 'parent_cross_id',
  experimentType: 'experiment_type',    // 'optogenetics' | '2p' | 'behavior' | ...
  experimentDate: 'experiment_date',    // When this cross is scheduled for experiment
  retinalStartDate: 'retinal_start_date',  // CsChrimson retinal feeding start
  waitStartDate: 'wait_start_date',
  ripeningStartDate: 'ripening_start_date',
};
```

### 3.3 Flobratory Experiment Field Map

```javascript
const EXPERIMENT_FIELD_MAP = {
  // Core identity
  id: 'id',
  title: 'title',
  type: 'type',             // 'optogenetics' | '2p' | '2p+vr' | 'behavior' |
                             // 'flydisco' | 'vr' | 'dissection' | 'immunostain' | 'other'
  status: 'status',         // 'planned' | 'in-progress' | 'complete' | 'abandoned'
  date: 'date',
  owner: 'owner',           // User name (same list: Flo, Bella, Seba, Catherine, Tomke, Shahar, Myrto)
  createdAt: 'created_at',

  // Source link (to Flomington)
  sourceType: 'source_type',   // 'stock' | 'cross'
  sourceId: 'source_id',       // UUID from Flomington
  sourceName: 'source_name',   // Denormalized display name

  // Fly counts
  maleCount: 'male_count',
  femaleCount: 'female_count',

  // Protocol & Notes
  protocol: 'protocol',
  notes: 'notes',

  // Immunostain-specific
  antibodies: 'antibodies',          // JSONB: [{name, host, dilution, target}]
  stainProtocol: 'stain_protocol',

  // Data references
  rawDataPath: 'raw_data_path',
  flocroscopeRef: 'flocroscope_ref',

  // Attachments
  zStackPreview: 'z_stack_preview',  // JSONB: {url, slices, channels}
  summaryPlots: 'summary_plots',     // JSONB: [{url, caption, plotType}]
  attachments: 'attachments',         // JSONB: [{name, url, type}]

  // Metadata
  tags: 'tags',                       // JSONB: ['tag1', 'tag2']
  editHistory: 'edit_history',        // JSONB: [{user, field, old, new, timestamp}]
  updatedAt: 'updated_at',
  updatedBy: 'updated_by',
};
```

### 3.4 Field Map Conversion Utilities

```javascript
// Generic snake_case <-> camelCase conversion using a field map
// Same pattern used in Flomington (lines 435-450)

function toSnake(obj, fieldMap) {
  const result = {};
  for (const [camel, snake] of Object.entries(fieldMap)) {
    if (obj[camel] !== undefined) result[snake] = obj[camel];
  }
  return result;
}

function toCamel(obj, fieldMap) {
  const result = {};
  for (const [camel, snake] of Object.entries(fieldMap)) {
    if (obj[snake] !== undefined) result[camel] = obj[snake];
  }
  return result;
}

// Convert a Supabase stock row to JS object
function stockFromDb(row) { return toCamel(row, STOCK_FIELD_MAP); }

// Convert a Supabase cross row to JS object
function crossFromDb(row) { return toCamel(row, CROSS_FIELD_MAP); }

// Convert a JS experiment to Supabase row
function experimentToDb(exp) { return toSnake(exp, EXPERIMENT_FIELD_MAP); }

// Convert a Supabase experiment row to JS object
function experimentFromDb(row) { return toCamel(row, EXPERIMENT_FIELD_MAP); }
```

### 3.5 Source Picker Implementation

The source picker is one of the most important integration points. It searches across
both `stocks` and `crosses` tables in Supabase, with a localStorage fallback for
offline use.

**Design decisions:**
1. **Supabase-first**: Direct query gives fresh data and supports `ilike` for fuzzy search
2. **localStorage fallback**: If Supabase is down, read Flomington's cached data
3. **Unified results**: Stocks and crosses are merged into a single result list
4. **Prefix matching**: Source IDs support 8-char prefix matching for QR code flow

```javascript
// Search for stocks and crosses to link to an experiment
// Strategy: Supabase first, localStorage fallback
async function searchSources(query) {
  const q = (query || '').trim().toLowerCase();
  if (q.length < 2) return [];

  // Strategy 1: Supabase direct query (fresh data)
  const sb = getSb();
  if (sb) {
    try {
      const [stocksRes, crossesRes] = await Promise.all([
        sb.from('stocks')
          .select('id, name, genotype, source, source_id, flybase_id, janelia_line, maintainer')
          .or(`name.ilike.%${q}%,genotype.ilike.%${q}%,source_id.ilike.%${q}%`)
          .limit(10),
        sb.from('crosses')
          .select('id, parent_a, parent_b, owner, status, experiment_type, temperature')
          .or(`parent_a.ilike.%${q}%,parent_b.ilike.%${q}%,owner.ilike.%${q}%`)
          .limit(10),
      ]);

      if (stocksRes.error) throw stocksRes.error;
      if (crossesRes.error) throw crossesRes.error;

      const results = [];

      // Map stock rows to unified result format
      (stocksRes.data || []).forEach(s => {
        results.push({
          type: 'stock',
          id: s.id,
          name: s.name,
          genotype: s.genotype || '',
          subtitle: [s.source, s.source_id ? `#${s.source_id}` : ''].filter(Boolean).join(' '),
          flybaseId: s.flybase_id,
          janeliaLine: s.janelia_line,
          stockSource: s.source,
          stockSourceId: s.source_id,
          maintainer: s.maintainer,
        });
      });

      // Map cross rows to unified result format
      (crossesRes.data || []).forEach(c => {
        results.push({
          type: 'cross',
          id: c.id,
          name: `${c.parent_a} x ${c.parent_b}`,
          genotype: '',
          subtitle: [
            c.owner || '',
            c.status || '',
            c.experiment_type || '',
            c.temperature ? `${c.temperature} C` : '',
          ].filter(Boolean).join(' | '),
          experimentType: c.experiment_type,
        });
      });

      return results;
    } catch (err) {
      console.warn('Supabase source search failed, falling back to localStorage:', err);
    }
  }

  // Strategy 2: localStorage fallback (reads Flomington's cached data)
  return searchLocalSources(q);
}

// Search localStorage for Flomington data
// This works even when Supabase is offline because Flomington
// caches all stocks/crosses to localStorage on every sync
function searchLocalSources(query) {
  const q = query.toLowerCase();

  // Read Flomington's localStorage cache
  // Keys are set by Flomington's supabasePull function (line ~480)
  const stocks = JSON.parse(localStorage.getItem('flo-stocks') || '[]');
  const crosses = JSON.parse(localStorage.getItem('flo-crosses') || '[]');

  return [
    ...stocks
      .filter(s =>
        (s.name || '').toLowerCase().includes(q) ||
        (s.genotype || '').toLowerCase().includes(q) ||
        (s.sourceId || '').toLowerCase().includes(q))
      .slice(0, 10)
      .map(s => ({
        type: 'stock',
        id: s.id,
        name: s.name,
        genotype: s.genotype || '',
        subtitle: [s.source, s.sourceId ? `#${s.sourceId}` : ''].filter(Boolean).join(' '),
        flybaseId: s.flybaseId,
        janeliaLine: s.janeliaLine,
        stockSource: s.source,
        stockSourceId: s.sourceId,
        maintainer: s.maintainer,
      })),
    ...crosses
      .filter(c =>
        (c.parentA || '').toLowerCase().includes(q) ||
        (c.parentB || '').toLowerCase().includes(q) ||
        (c.owner || '').toLowerCase().includes(q))
      .slice(0, 10)
      .map(c => ({
        type: 'cross',
        id: c.id,
        name: `${c.parentA} x ${c.parentB}`,
        genotype: '',
        subtitle: [c.owner, c.status, c.experimentType].filter(Boolean).join(' | '),
        experimentType: c.experimentType,
      })),
  ];
}
```

### 3.6 Source Picker by ID (for Deep Links and QR Codes)

```javascript
// Find a specific source by ID (full or prefix)
// Used by deep link handler and QR code scanner
async function findSourceById(sourceId) {
  if (!sourceId) return null;

  const sb = getSb();
  if (sb) {
    try {
      // Try exact match first (most common case)
      let { data: stock } = await sb.from('stocks')
        .select('*').eq('id', sourceId).single();
      if (stock) return { type: 'stock', ...stockFromDb(stock) };

      let { data: cross } = await sb.from('crosses')
        .select('*').eq('id', sourceId).single();
      if (cross) return { type: 'cross', ...crossFromDb(cross) };

      // If not found, try prefix match (for 8-char QR code IDs)
      if (sourceId.length < 36) {
        const { data: stocks } = await sb.from('stocks')
          .select('*').like('id', `${sourceId}%`).limit(1);
        if (stocks?.length) return { type: 'stock', ...stockFromDb(stocks[0]) };

        const { data: crosses } = await sb.from('crosses')
          .select('*').like('id', `${sourceId}%`).limit(1);
        if (crosses?.length) return { type: 'cross', ...crossFromDb(crosses[0]) };
      }
    } catch (err) {
      console.warn('Supabase source lookup failed:', err);
    }
  }

  // localStorage fallback
  const stocks = JSON.parse(localStorage.getItem('flo-stocks') || '[]');
  const crosses = JSON.parse(localStorage.getItem('flo-crosses') || '[]');

  const stock = stocks.find(s => s.id === sourceId || s.id.startsWith(sourceId));
  if (stock) return { type: 'stock', ...stock };

  const cross = crosses.find(c => c.id === sourceId || c.id.startsWith(sourceId));
  if (cross) return { type: 'cross', ...cross };

  return null;
}
```

### 3.7 Denormalization Strategy

When linking an experiment to a source, Flobratory copies key display fields so
experiments remain readable even if the source is renamed/deleted in Flomington
or Supabase is offline:

```javascript
// Link an experiment to a Flomington source
// Denormalizes the source name for offline display
function linkExperimentToSource(experiment, source) {
  return {
    ...experiment,
    sourceType: source.type,     // 'stock' or 'cross'
    sourceId: source.id,         // Flomington UUID
    sourceName: source.name,     // Denormalized: "Oregon-R" or "Oregon-R x CsChrimson"
  };
}
```

**Why denormalize?**

1. **Offline resilience**: If Supabase is down, the experiment card still shows
   "Oregon-R" instead of just a UUID
2. **Deletion safety**: If a stock is deleted from Flomington, the experiment
   record still shows what stock was used
3. **Performance**: No JOIN query needed to display experiment cards
4. **Rename awareness**: If a stock is renamed, the experiment shows the name
   at the time of linking (historical accuracy)

**Staleness detection** (Phase 2):

```javascript
// Check if denormalized source name is stale
// Runs periodically or on experiment detail view
async function checkSourceStaleness(experiment) {
  if (!experiment.sourceId || !experiment.sourceType) return null;
  const source = await findSourceById(experiment.sourceId);
  if (!source) return { status: 'deleted', message: 'Source no longer exists in Flomington' };
  if (source.name !== experiment.sourceName) {
    return {
      status: 'renamed',
      message: `Source renamed: "${experiment.sourceName}" -> "${source.name}"`,
      newName: source.name,
    };
  }
  return { status: 'current' };
}
```

### 3.8 Flomington Backlinks (Phase 2)

When Flobratory is live, Flomington should show experiment badges on stocks and
crosses that have been used in experiments.

```javascript
// ============================================================
// Code to add to FLOMINGTON (Phase 2)
// ============================================================

// Fetch experiment counts per source ID from Supabase
// Called once on Flomington load (after stock/cross data is loaded)
async function fetchExperimentBadges() {
  const sb = getSb();
  if (!sb) return {};

  try {
    // Option A: Direct query (works but returns all experiment rows)
    const { data, error } = await sb
      .from('experiments')
      .select('source_id, source_type, id, status');
    if (error || !data) return {};

    const counts = {};
    data.forEach(e => {
      if (e.source_id) {
        if (!counts[e.source_id]) counts[e.source_id] = { total: 0, complete: 0, inProgress: 0 };
        counts[e.source_id].total++;
        if (e.status === 'complete') counts[e.source_id].complete++;
        if (e.status === 'in-progress') counts[e.source_id].inProgress++;
      }
    });
    return counts;
  } catch {
    return {};
  }
}

// Option B: Use RPC function (more efficient, Phase 2)
async function fetchExperimentBadgesRPC() {
  const sb = getSb();
  if (!sb) return {};
  try {
    const { data, error } = await sb.rpc('get_experiment_counts');
    if (error) throw error;
    const counts = {};
    (data || []).forEach(row => {
      counts[row.source_id] = { total: row.experiment_count };
    });
    return counts;
  } catch {
    return {};
  }
}

// Render badge on stock card / cross card
// Shows: [3 experiments] with link to Flobratory
function ExperimentBadge({ sourceId, counts }) {
  const count = counts[sourceId];
  if (!count || count.total === 0) return null;

  const url = flobratorySourceLink(sourceId);
  const label = count.total === 1 ? '1 experiment' : `${count.total} experiments`;

  return React.createElement('a', {
    href: url,
    target: '_blank',
    rel: 'noopener',
    className: 'text-xs bg-violet-100 text-violet-700 px-2 py-0.5 rounded-full hover:bg-violet-200',
    title: `View in Flobratory`,
  }, label);
}
```

### 3.9 Supabase RPC Functions for Cross-Table Queries

These PostgreSQL functions enable efficient cross-table queries that would be
cumbersome to do from the client side with multiple requests.

```sql
-- ============================================================
-- RPC: Get experiment with full source details in a single query
-- Called from Flobratory experiment detail view
-- ============================================================
CREATE OR REPLACE FUNCTION get_experiment_with_source(exp_id TEXT)
RETURNS TABLE (experiment JSONB, source JSONB) AS $$
BEGIN
  RETURN QUERY
  SELECT
    to_jsonb(e.*) AS experiment,
    CASE
      WHEN e.source_type = 'stock' THEN
        (SELECT to_jsonb(s.*) FROM stocks s WHERE s.id = e.source_id)
      WHEN e.source_type = 'cross' THEN
        (SELECT to_jsonb(c.*) FROM crosses c WHERE c.id = e.source_id)
      ELSE NULL
    END AS source
  FROM experiments e WHERE e.id = exp_id;
END;
$$ LANGUAGE plpgsql STABLE;

-- Usage from JavaScript:
-- const { data } = await sb.rpc('get_experiment_with_source', { exp_id: 'abc123...' });
-- data[0].experiment -> experiment JSON
-- data[0].source -> stock or cross JSON

-- ============================================================
-- RPC: Get all experiments for a stock (including via crosses)
-- A stock can be used directly OR as a parent in a cross.
-- This function finds both cases.
-- ============================================================
CREATE OR REPLACE FUNCTION get_experiments_for_stock(stock_id TEXT)
RETURNS SETOF experiments AS $$
BEGIN
  RETURN QUERY
  -- Direct usage: experiment links to this stock
  SELECT e.* FROM experiments e
  WHERE e.source_id = stock_id AND e.source_type = 'stock'

  UNION ALL

  -- Indirect usage: experiment links to a cross that uses this stock
  SELECT e.* FROM experiments e
  JOIN crosses c ON e.source_id = c.id AND e.source_type = 'cross'
  WHERE c.parent_a = (SELECT name FROM stocks WHERE id = stock_id)
     OR c.parent_b = (SELECT name FROM stocks WHERE id = stock_id)

  ORDER BY date DESC;
END;
$$ LANGUAGE plpgsql STABLE;

-- Usage from JavaScript:
-- const { data } = await sb.rpc('get_experiments_for_stock', { stock_id: 'abc123...' });

-- ============================================================
-- RPC: Get experiment counts per source (for Flomington badges)
-- Returns a table of source_id -> count pairs
-- ============================================================
CREATE OR REPLACE FUNCTION get_experiment_counts()
RETURNS TABLE (source_id TEXT, experiment_count BIGINT) AS $$
BEGIN
  RETURN QUERY
  SELECT e.source_id, COUNT(*) AS experiment_count
  FROM experiments e
  WHERE e.source_id IS NOT NULL
  GROUP BY e.source_id;
END;
$$ LANGUAGE plpgsql STABLE;

-- Usage from JavaScript:
-- const { data } = await sb.rpc('get_experiment_counts');
-- data -> [{source_id: 'abc...', experiment_count: 3}, ...]

-- ============================================================
-- RPC: Search experiments with full-text across multiple fields
-- More efficient than multiple ilike queries from the client
-- ============================================================
CREATE OR REPLACE FUNCTION search_experiments(query TEXT, max_results INT DEFAULT 20)
RETURNS SETOF experiments AS $$
BEGIN
  RETURN QUERY
  SELECT * FROM experiments
  WHERE
    title ILIKE '%' || query || '%'
    OR source_name ILIKE '%' || query || '%'
    OR protocol ILIKE '%' || query || '%'
    OR notes ILIKE '%' || query || '%'
    OR owner ILIKE '%' || query || '%'
    OR type ILIKE '%' || query || '%'
  ORDER BY date DESC
  LIMIT max_results;
END;
$$ LANGUAGE plpgsql STABLE;

-- Usage from JavaScript:
-- const { data } = await sb.rpc('search_experiments', { query: 'GCaMP', max_results: 20 });

-- ============================================================
-- RPC: Get experiments with linked session info
-- Joins experiments to flocroscope_sessions for the detail view
-- ============================================================
CREATE OR REPLACE FUNCTION get_experiment_with_sessions(exp_id TEXT)
RETURNS TABLE (experiment JSONB, sessions JSONB) AS $$
BEGIN
  RETURN QUERY
  SELECT
    to_jsonb(e.*) AS experiment,
    COALESCE(
      (SELECT jsonb_agg(to_jsonb(s.*) ORDER BY s.started_at DESC)
       FROM flocroscope_sessions s
       WHERE s.experiment_id = e.id),
      '[]'::jsonb
    ) AS sessions
  FROM experiments e
  WHERE e.id = exp_id;
END;
$$ LANGUAGE plpgsql STABLE;
```

### 3.10 Supabase Push/Pull Sync Pattern

Flobratory uses the same sync pattern as Flomington: debounced push on changes,
periodic pull for freshness.

```javascript
// ============================================================
// Sync Pattern (mirrors Flomington lines 454-530)
// ============================================================

// Pull experiments from Supabase
async function supabasePull() {
  const sb = getSb();
  if (!sb) return null;
  try {
    const { data, error } = await sb
      .from('experiments')
      .select('*')
      .order('date', { ascending: false });
    if (error) throw error;
    return (data || []).map(experimentFromDb);
  } catch (err) {
    console.warn('Supabase pull failed:', err);
    return null;
  }
}

// Push single experiment to Supabase (upsert)
async function supabasePush(experiment) {
  const sb = getSb();
  if (!sb) return false;
  try {
    const row = experimentToDb(experiment);
    const { error } = await sb
      .from('experiments')
      .upsert(row, { onConflict: 'id' });
    if (error) throw error;
    return true;
  } catch (err) {
    console.warn('Supabase push failed:', err);
    return false;
  }
}

// Delete experiment from Supabase
async function supabaseDelete(experimentId) {
  const sb = getSb();
  if (!sb) return false;
  try {
    const { error } = await sb
      .from('experiments')
      .delete()
      .eq('id', experimentId);
    if (error) throw error;
    return true;
  } catch (err) {
    console.warn('Supabase delete failed:', err);
    return false;
  }
}

// Debounced push (same as Flomington)
// Saves to localStorage immediately, debounces Supabase push by 2 seconds
const PUSH_DEBOUNCE_MS = 2000;
let pushTimer = null;

function saveExperiment(experiment, allExperiments, setExperiments) {
  // 1. Update localStorage immediately (for offline resilience)
  const updated = allExperiments.map(e => e.id === experiment.id ? experiment : e);
  if (!updated.find(e => e.id === experiment.id)) updated.push(experiment);
  setExperiments(updated);
  localStorage.setItem('flobratory-experiments', JSON.stringify(updated));

  // 2. Debounce Supabase push
  clearTimeout(pushTimer);
  pushTimer = setTimeout(() => supabasePush(experiment), PUSH_DEBOUNCE_MS);
}
```

---

## 4. Flocroscope <-> Flobratory Session Linking

### 4.1 Current State of Flocroscope

Flocroscope (`/Users/fkampf/Documents/flocroscope/`) is a modular Python package
for rendering virtual fly stimuli and calibrating projector-camera systems. Key facts:

- **No session tracking**: No concept of experiment sessions or database integration
- **No Supabase integration**: Pure desktop app, all config via YAML files
- **Config dataclass**: `VirtualRealityConfig` with nested sub-configs for arena,
  fly_model, camera, movement, autonomous, lighting, minimap, warp, display, scaling,
  calibration
- **CLI entry points**: `vr-fly3d`, `vr-fly2d`, `vr-warp-test`, `vr-calibrate`, `vr-gui`
- **Dependencies**: numpy, opencv-python, pygame, PyOpenGL, pygltflib, PyYAML

The `VirtualRealityConfig` dataclass (from `schema.py`) contains 11 nested configs:

```python
@dataclass
class VirtualRealityConfig:
    arena: ArenaConfig            # radius_mm=40.0
    fly_model: FlyModelConfig     # model_path, phys_length_mm=3.0, base_scale, yaw_offset_deg
    camera: CameraConfig          # x/y/height_mm, fov_x/y_deg, projection type
    movement: MovementConfig      # speed_mm_s, turn_deg_s, noise params, start position
    autonomous: AutonomousConfig  # enabled, mean_run/pause_dur, turn_std_deg
    lighting: LightingConfig      # ambient, intensities (N/E/S/W), elevation_deg
    minimap: MinimapConfig        # enabled, width/height, trail params
    warp: WarpConfig              # mapx_path, mapy_path (warp map .npy files)
    display: DisplayConfig        # bg_color, target_fps, borderless, monitor
    scaling: ScalingConfig        # screen_distance_mm, apparent_distance_mm
    calibration: CalibrationConfig  # camera_type, proj resolution, capture mode
```

### 4.2 Phase 1: Manual Session Reference

In Phase 1, the `flocroscopeRef` field in Flobratory is a simple free-text input
with a format hint and convention guidance:

```javascript
// Phase 1: Manual flocroscope session reference
function FlocroscopeRefInput({ value, onChange }) {
  return React.createElement('div', { className: 'space-y-1' }, [
    React.createElement('label', {
      className: 'text-sm font-medium text-gray-300',
    }, 'Flocroscope Session'),
    React.createElement('input', {
      type: 'text',
      value: value || '',
      onChange: e => onChange(e.target.value),
      placeholder: '2026-03-01_optogenetics_batch3_rig1',
      className: 'w-full px-3 py-2 bg-zinc-800 border border-zinc-700 rounded text-white font-mono text-sm',
    }),
    React.createElement('p', {
      className: 'text-xs text-gray-500',
    }, 'Convention: YYYY-MM-DD_type_batch_rig (or paste session UUID from Phase 2)'),
  ]);
}
```

### 4.3 Phase 2: Supabase Session Table

In Phase 2, Flocroscope will write session records to Supabase directly. This enables:
- Live session status in Flobratory
- Automatic data path population
- Session history and browsing
- Config snapshots for reproducibility

```sql
-- ============================================================
-- Flocroscope Sessions Table
-- Owned by Flocroscope (write), read by Flobratory
-- ============================================================
CREATE TABLE flocroscope_sessions (
  -- Identity
  id              TEXT PRIMARY KEY DEFAULT gen_random_uuid()::text,
  rig_name        TEXT NOT NULL,           -- e.g., 'rig1', 'rig2'
  session_type    TEXT,                    -- e.g., 'vr', '2p', 'optogenetics'

  -- Timing
  started_at      TIMESTAMPTZ DEFAULT now(),
  ended_at        TIMESTAMPTZ,
  duration_secs   REAL,                    -- computed on end

  -- Status
  status          TEXT DEFAULT 'running',  -- 'running' | 'completed' | 'error' | 'aborted'

  -- Config snapshot (for reproducibility)
  config_yaml     TEXT,                    -- Full YAML dump of VirtualRealityConfig
  config_hash     TEXT,                    -- SHA-256 prefix for quick comparison

  -- Links
  experiment_id   TEXT REFERENCES experiments(id),  -- Link to Flobratory experiment
  operator        TEXT,                    -- User who ran the session

  -- Session data
  notes           TEXT,
  data_path       TEXT,                    -- LMB server path where data was saved
  frame_count     INTEGER,                 -- Total frames rendered
  metadata        JSONB,                   -- Flexible: {error, stimuli, trial_count, ...}

  -- Timestamps
  created_at      TIMESTAMPTZ DEFAULT now(),
  updated_at      TIMESTAMPTZ DEFAULT now()
);

-- Indexes for common queries
CREATE INDEX idx_sessions_experiment ON flocroscope_sessions(experiment_id);
CREATE INDEX idx_sessions_started ON flocroscope_sessions(started_at DESC);
CREATE INDEX idx_sessions_status ON flocroscope_sessions(status);
CREATE INDEX idx_sessions_rig ON flocroscope_sessions(rig_name);

-- RLS (same open policy as all other tables)
ALTER TABLE flocroscope_sessions ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Allow all" ON flocroscope_sessions FOR ALL USING (true);

-- Add to Realtime publication (for live status updates in Flobratory)
ALTER PUBLICATION supabase_realtime ADD TABLE flocroscope_sessions;
```

### 4.4 Python SessionTracker Class

This class is designed to be added to Flocroscope with minimal changes to the
existing codebase. It wraps `supabase-py` and handles all session lifecycle events.

**Installation**: `pip install supabase` (adds supabase-py to Flocroscope's dependencies)

**Design principles:**
- **Optional dependency**: If `supabase` is not installed, SessionTracker is a no-op
- **Never crashes the rig**: All Supabase operations are wrapped in try/except
- **Offline-safe**: If Supabase is unreachable, sessions still run locally
- **Thread-safe**: Can be called from the main stimulus loop without blocking

```python
"""Session tracking for Flocroscope.

Usage:
    from virtual_reality.session import SessionTracker

    tracker = SessionTracker()
    session_id = tracker.start_session(
        rig_name='rig1',
        session_type='vr',
        operator='Flo',
        experiment_id='abc123-...',  # Optional: from Flobratory
        config=vr_config,            # Optional: VirtualRealityConfig instance
    )

    # ... run experiment ...

    tracker.end_session(
        data_path='//lmb-server/imaging/2p/flo/2026-03-01/',
        frame_count=18000,
        metadata={'stimuli': ['looming', 'grating'], 'trial_count': 30},
    )

Requires: pip install supabase
"""

from __future__ import annotations

import hashlib
import json
import logging
import uuid
import threading
from datetime import datetime, timezone
from dataclasses import asdict
from pathlib import Path
from typing import Any

logger = logging.getLogger(__name__)

try:
    import yaml
    HAS_YAML = True
except ImportError:
    HAS_YAML = False

try:
    from supabase import create_client, Client
    HAS_SUPABASE = True
except ImportError:
    HAS_SUPABASE = False
    logger.info("supabase-py not installed. Session tracking disabled.")

# Same credentials as Flomington and Flobratory
DEFAULT_SUPABASE_URL = "https://rawkyzzqyvizrglanyzi.supabase.co"
DEFAULT_SUPABASE_KEY = "sb_publishable_yfVKfIlgBL9OsTW3uDgx8A_zBkjFyys"


class SessionTracker:
    """Tracks Flocroscope sessions in the shared Supabase database.

    All methods are safe to call even if supabase-py is not installed
    or the database is unreachable. The rig session will continue
    regardless of tracking status.
    """

    def __init__(
        self,
        supabase_url: str | None = None,
        supabase_key: str | None = None,
    ):
        self._sb: Client | None = None
        self._session_id: str | None = None
        self._start_time: datetime | None = None
        self._rig_name: str | None = None
        self._lock = threading.Lock()

        if not HAS_SUPABASE:
            return

        try:
            self._sb = create_client(
                supabase_url or DEFAULT_SUPABASE_URL,
                supabase_key or DEFAULT_SUPABASE_KEY,
            )
            logger.info("SessionTracker: Supabase client initialized")
        except Exception as e:
            logger.warning(f"SessionTracker: Supabase init failed: {e}")
            self._sb = None

    @property
    def session_id(self) -> str | None:
        """Current session ID, or None if no session is active."""
        return self._session_id

    @property
    def is_connected(self) -> bool:
        """Whether the Supabase client is available."""
        return self._sb is not None

    def start_session(
        self,
        rig_name: str,
        session_type: str | None = None,
        operator: str | None = None,
        experiment_id: str | None = None,
        config: Any | None = None,
        notes: str | None = None,
    ) -> str | None:
        """Start a new session. Returns the session UUID.

        Args:
            rig_name: Name of the rig (e.g., 'rig1', 'rig2')
            session_type: Type of session (e.g., 'vr', '2p', 'optogenetics')
            operator: Name of the user running the session
            experiment_id: Flobratory experiment UUID (if pre-linked)
            config: VirtualRealityConfig instance to snapshot
            notes: Free-text notes about the session

        Returns:
            Session UUID string, or None if creation failed
        """
        with self._lock:
            self._session_id = str(uuid.uuid4())
            self._start_time = datetime.now(timezone.utc)
            self._rig_name = rig_name

        if not self._sb:
            logger.info(f"SessionTracker: Session {self._session_id} (offline mode)")
            return self._session_id

        # Serialize config to YAML for reproducibility snapshot
        config_yaml = None
        config_hash = None
        if config is not None:
            try:
                config_dict = (
                    asdict(config)
                    if hasattr(config, '__dataclass_fields__')
                    else config
                )
                if HAS_YAML:
                    config_yaml = yaml.dump(config_dict, default_flow_style=False)
                else:
                    config_yaml = json.dumps(config_dict, indent=2, default=str)
                config_hash = hashlib.sha256(config_yaml.encode()).hexdigest()[:16]
            except Exception as e:
                logger.warning(f"SessionTracker: Config serialization failed: {e}")

        try:
            self._sb.table("flocroscope_sessions").insert({
                "id": self._session_id,
                "rig_name": rig_name,
                "session_type": session_type,
                "operator": operator,
                "experiment_id": experiment_id,
                "config_yaml": config_yaml,
                "config_hash": config_hash,
                "notes": notes,
                "status": "running",
                "started_at": self._start_time.isoformat(),
            }).execute()
            logger.info(f"SessionTracker: Session {self._session_id} started (Supabase)")
        except Exception as e:
            logger.warning(f"SessionTracker: Failed to write session start: {e}")

        return self._session_id

    def end_session(
        self,
        data_path: str | None = None,
        metadata: dict | None = None,
        status: str = "completed",
        frame_count: int | None = None,
        notes: str | None = None,
    ) -> None:
        """End the current session.

        Args:
            data_path: LMB server path where data was saved
            metadata: Flexible metadata dict (stimuli, trial_count, errors, etc.)
            status: Final status ('completed', 'error', 'aborted')
            frame_count: Total frames rendered during the session
            notes: Additional end-of-session notes (appended to start notes)
        """
        with self._lock:
            if not self._session_id:
                logger.warning("SessionTracker: No active session to end")
                return

            end_time = datetime.now(timezone.utc)
            duration = None
            if self._start_time:
                duration = (end_time - self._start_time).total_seconds()

            session_id = self._session_id
            self._session_id = None

        if not self._sb:
            logger.info(f"SessionTracker: Session {session_id} ended (offline mode)")
            return

        update = {
            "ended_at": end_time.isoformat(),
            "status": status,
            "duration_secs": duration,
            "updated_at": end_time.isoformat(),
        }
        if data_path:
            update["data_path"] = data_path
        if metadata:
            update["metadata"] = json.dumps(metadata)
        if frame_count is not None:
            update["frame_count"] = frame_count
        if notes:
            update["notes"] = notes

        try:
            self._sb.table("flocroscope_sessions") \
                .update(update) \
                .eq("id", session_id) \
                .execute()
            logger.info(f"SessionTracker: Session {session_id} ended ({status})")
        except Exception as e:
            logger.warning(f"SessionTracker: Failed to write session end: {e}")

    def abort_session(self, error_message: str | None = None) -> None:
        """Abort the current session with an error.

        Args:
            error_message: Description of the error that caused the abort
        """
        self.end_session(
            status="error",
            metadata={"error": error_message} if error_message else None,
        )

    def link_experiment(self, experiment_id: str) -> None:
        """Link the active session to a Flobratory experiment.

        Can be called after start_session if the experiment ID wasn't
        known at session start time.

        Args:
            experiment_id: Flobratory experiment UUID
        """
        if not self._session_id:
            logger.warning("SessionTracker: No active session to link")
            return
        if not self._sb:
            logger.info(f"SessionTracker: Linked {self._session_id} -> {experiment_id} (offline)")
            return

        try:
            self._sb.table("flocroscope_sessions").update({
                "experiment_id": experiment_id,
                "updated_at": datetime.now(timezone.utc).isoformat(),
            }).eq("id", self._session_id).execute()
            logger.info(f"SessionTracker: Linked {self._session_id} -> {experiment_id}")
        except Exception as e:
            logger.warning(f"SessionTracker: Failed to link experiment: {e}")

    def update_frame_count(self, frame_count: int) -> None:
        """Update the frame count during a running session.

        Call periodically (e.g., every 1000 frames) for progress tracking.

        Args:
            frame_count: Current total frame count
        """
        if not self._session_id or not self._sb:
            return

        try:
            self._sb.table("flocroscope_sessions").update({
                "frame_count": frame_count,
                "updated_at": datetime.now(timezone.utc).isoformat(),
            }).eq("id", self._session_id).execute()
        except Exception:
            pass  # Silent fail for progress updates

    def validate_data_path(self, path: str) -> dict:
        """Validate that a data path exists and report statistics.

        Unlike the browser (which cannot access network paths), Flocroscope
        runs on the rig computer and CAN access the LMB server directly.

        Args:
            path: UNC or local path to validate

        Returns:
            Dict with exists, file_count, total_size_bytes, validated_at
        """
        p = Path(path)
        result = {
            "exists": False,
            "file_count": 0,
            "total_size_bytes": 0,
            "validated_at": datetime.now(timezone.utc).isoformat(),
        }

        try:
            result["exists"] = p.is_dir()
            if result["exists"]:
                entries = list(p.iterdir())
                files = [e for e in entries if e.is_file()]
                result["file_count"] = len(files)
                result["total_size_bytes"] = sum(e.stat().st_size for e in files)
                # Report common file types
                extensions = {}
                for f in files:
                    ext = f.suffix.lower()
                    extensions[ext] = extensions.get(ext, 0) + 1
                result["file_types"] = extensions
        except PermissionError:
            result["error"] = "Permission denied"
        except OSError as e:
            result["error"] = str(e)

        return result


# ============================================================
# Integration with Flocroscope entry points
# ============================================================

# Example: Integrating SessionTracker into the vr-fly3d entry point
#
# In src/virtual_reality/stimulus/fly_3d.py (or the CLI entry point):
#
#   from virtual_reality.session import SessionTracker
#
#   def main():
#       config = load_config('config.yaml')
#       tracker = SessionTracker()
#
#       session_id = tracker.start_session(
#           rig_name='rig1',
#           session_type='vr',
#           operator='Flo',
#           config=config,
#       )
#
#       try:
#           run_stimulus(config)  # Main stimulus loop
#           tracker.end_session(
#               data_path='//lmb-server/imaging/vr/flo/2026-03-01/',
#               frame_count=stimulus.total_frames,
#               metadata={'stimulus': 'fly3d', 'duration_min': 30},
#           )
#       except Exception as e:
#           tracker.abort_session(error_message=str(e))
#           raise
```

### 4.5 Async Realtime Listener (Python)

For future use: Flocroscope could listen for experiment updates in real-time
to auto-link sessions or receive configuration changes.

```python
"""Async realtime listener for Flocroscope.

Requires: pip install supabase  (async client via acreate_client)

Note: Supabase Realtime in Python ONLY works with the async client.
The synchronous client does NOT support realtime subscriptions.

Source: https://supabase.com/docs/reference/python/realtime-api
Source: https://github.com/supabase/realtime-py
"""

import asyncio
from supabase import acreate_client

async def listen_for_experiment_updates(
    url: str = DEFAULT_SUPABASE_URL,
    key: str = DEFAULT_SUPABASE_KEY,
    callback = None,
):
    """Listen for experiment changes via Supabase Realtime.

    This enables scenarios like:
    - Auto-linking: when an experiment's flocroscope_ref is updated to match
      the current session, auto-link the session
    - Status sync: show experiment status in the Flocroscope GUI
    """
    sb = await acreate_client(url, key)

    channel = sb.channel("flocroscope-listener")

    # Listen for changes to experiments table
    channel.on_postgres_changes(
        "UPDATE",
        schema="public",
        table="experiments",
        callback=lambda payload: _handle_experiment_update(payload, callback),
    )

    # Listen for changes to sessions table (e.g., experiment linking)
    channel.on_postgres_changes(
        "*",
        schema="public",
        table="flocroscope_sessions",
        callback=lambda payload: _handle_session_update(payload, callback),
    )

    await channel.subscribe()
    print("[Realtime] Subscribed to experiment and session updates")

    # Keep listening until cancelled
    try:
        while True:
            await asyncio.sleep(1)
    except asyncio.CancelledError:
        await sb.remove_channel(channel)
        print("[Realtime] Unsubscribed")


def _handle_experiment_update(payload, callback):
    """Process an experiment update from Realtime."""
    new = payload.get("new", {})
    old = payload.get("old", {})
    print(f"[Realtime] Experiment updated: {new.get('title', '?')}")
    if callback:
        callback("experiment_update", new, old)


def _handle_session_update(payload, callback):
    """Process a session update from Realtime."""
    event = payload.get("eventType", "?")
    new = payload.get("new", {})
    print(f"[Realtime] Session {event}: {new.get('id', '?')}")
    if callback:
        callback(f"session_{event.lower()}", new, {})
```

### 4.6 Session Handoff Flow Diagram

```
  USER              FLOBRATORY          FLOCROSCOPE         SUPABASE
   |                   |                    |                   |
   |                   |                    |                   |
   |== Phase 1 (Manual) ==========================================|
   |                   |                    |                   |
   |-- create exp ---> |                    |                   |
   |                   |-- INSERT experiments ----------------->|
   |<-- exp created -- |                    |                   |
   |                   |                    |                   |
   |-- type session -> |                    |                   |
   |   ref manually    |                    |                   |
   |   "2026-03-01_    |                    |                   |
   |    opto_b3_rig1"  |                    |                   |
   |                   |-- UPDATE experiment.flocroscope_ref -->|
   |                   |                    |                   |
   |                   |                    |                   |
   |== Phase 2 (Automated) ========================================|
   |                   |                    |                   |
   |-- create exp ---> |                    |                   |
   |                   |-- INSERT experiments ----------------->|
   |<-- exp ID / QR -- |                    |                   |
   |                   |                    |                   |
   |-- start session --+--(paste exp ID)--->|                   |
   |   (on rig PC)     |                    |-- INSERT sessions>|
   |                   |                    |   (status=running |
   |                   |                    |    experiment_id=  |
   |                   |                    |    config_yaml=..)|
   |                   |                    |                   |
   |                   |<-- Realtime -------|                   |
   |                   | (postgres_changes: |                   |
   |                   |  sessions INSERT)  |                   |
   |                   | shows "Running..." |                   |
   |                   | on experiment card |                   |
   |                   |                    |                   |
   |   ... experiment runs ...              |                   |
   |                   |                    |                   |
   |                   |                    |-- UPDATE sessions>|
   |                   |                    | (status=completed |
   |                   |                    |  ended_at=...     |
   |                   |                    |  data_path=       |
   |                   |                    |  //lmb-server/... |
   |                   |                    |  frame_count=     |
   |                   |                    |  18000)           |
   |                   |                    |                   |
   |                   |<-- Realtime -------|                   |
   |                   | (sessions UPDATE)  |                   |
   |                   | shows "Completed"  |                   |
   |                   | auto-fills         |                   |
   |                   | rawDataPath from   |                   |
   |                   | session.data_path  |                   |
   |                   |                    |                   |
   |<-- data path ---- |                    |                   |
   |   auto-filled     |                    |                   |
```

### 4.7 Flobratory Session Status Indicator

```javascript
// Live session status indicator for the experiment detail view
// Uses Supabase Realtime to track session status changes

function SessionStatusIndicator({ experimentId, sb }) {
  const [sessions, setSessions] = React.useState([]);

  React.useEffect(() => {
    if (!sb || !experimentId) return;

    // Initial fetch
    sb.from('flocroscope_sessions')
      .select('*')
      .eq('experiment_id', experimentId)
      .order('started_at', { ascending: false })
      .then(({ data }) => { if (data) setSessions(data); });

    // Subscribe to realtime changes
    const channel = sb.channel(`session-${experimentId}`)
      .on('postgres_changes', {
        event: '*',
        schema: 'public',
        table: 'flocroscope_sessions',
        filter: `experiment_id=eq.${experimentId}`,
      }, payload => {
        setSessions(prev => {
          const idx = prev.findIndex(s => s.id === payload.new.id);
          if (payload.eventType === 'DELETE') return prev.filter(s => s.id !== payload.old.id);
          if (idx >= 0) return prev.map(s => s.id === payload.new.id ? payload.new : s);
          return [payload.new, ...prev];
        });
      })
      .subscribe();

    return () => { sb.removeChannel(channel); };
  }, [experimentId, sb]);

  if (sessions.length === 0) return null;

  const latest = sessions[0];
  const statusColors = {
    running: 'bg-green-500 animate-pulse',
    completed: 'bg-blue-500',
    error: 'bg-red-500',
    aborted: 'bg-yellow-500',
  };

  return React.createElement('div', { className: 'space-y-2' }, [
    React.createElement('h4', { className: 'text-sm font-medium text-gray-300' },
      `Flocroscope Sessions (${sessions.length})`),
    ...sessions.map(s => React.createElement('div', {
      key: s.id,
      className: 'flex items-center gap-2 text-xs text-gray-400',
    }, [
      React.createElement('span', {
        className: `w-2 h-2 rounded-full ${statusColors[s.status] || 'bg-gray-500'}`,
      }),
      React.createElement('span', null, s.rig_name),
      React.createElement('span', null, s.status),
      s.duration_secs && React.createElement('span', null,
        `${Math.round(s.duration_secs / 60)}min`),
      s.frame_count && React.createElement('span', null,
        `${s.frame_count.toLocaleString()} frames`),
    ])),
  ]);
}
```

---

## 5. LMB Server Path Handling

### 5.1 Path Format and Constraints

LMB server paths use UNC format (`//lmb-server/data/...`). This is a network file
share accessed via SMB on lab computers. Key constraints:

1. **Browsers cannot open UNC paths**: Modern browsers prohibit navigating to `file://`
   or UNC paths for security reasons. There is no way to make a clickable link that
   opens a network folder from a web app.
   Source: https://learn.microsoft.com/en-us/answers/questions/1233970/
2. **Browsers cannot validate UNC paths**: There is no filesystem API in the browser
   that can check whether a network path exists or list its contents.
3. **Clipboard API requires HTTPS**: The `navigator.clipboard.writeText()` API only
   works on pages served over HTTPS. GitHub Pages serves over HTTPS, so this works.
   Source: https://developer.mozilla.org/en-US/docs/Web/API/Clipboard
4. **Flocroscope CAN validate paths**: Since Flocroscope runs as a desktop Python app
   on the rig computer, it has direct filesystem access and can verify that data was
   written to the expected location.

### 5.2 Path Convention by Experiment Type

| Experiment Type | Path Template | Example |
|---|---|---|
| `2p` | `//lmb-server/imaging/2p/<user>/<date>/` | `//lmb-server/imaging/2p/flo/2026-03-01/` |
| `2p+vr` | `//lmb-server/imaging/2p/<user>/<date>/` | `//lmb-server/imaging/2p/flo/2026-03-01/` |
| `optogenetics` | `//lmb-server/data/<user>/<date>/<slug>/` | `//lmb-server/data/flo/2026-03-01/csChrimson_opto_b3/` |
| `immunostain` | `//lmb-server/imaging/confocal/<user>/<date>/` | `//lmb-server/imaging/confocal/bella/2026-03-01/` |
| `dissection` | `//lmb-server/imaging/confocal/<user>/<date>/` | `//lmb-server/imaging/confocal/bella/2026-03-01/` |
| `flydisco` | `//lmb-server/flydisco/<date>/<slug>/` | `//lmb-server/flydisco/2026-03-01/GCaMP7f_arena1/` |
| `behavior` | `//lmb-server/data/<user>/<date>/<slug>/` | `//lmb-server/data/seba/2026-03-01/walking_assay/` |
| `vr` | `//lmb-server/data/<user>/<date>/<slug>/` | `//lmb-server/data/flo/2026-03-01/vr_looming/` |
| `other` | `//lmb-server/data/<user>/<date>/<slug>/` | `//lmb-server/data/flo/2026-03-01/misc/` |

### 5.3 Client-Side Path Validation

```javascript
// Validate UNC path format in the browser
// Cannot check if path actually exists -- only format validation
function validateServerPath(path) {
  const errors = [];
  const warnings = [];

  if (!path || !path.trim()) {
    return { valid: false, errors: ['Path is empty'], warnings: [] };
  }

  const p = path.trim().replace(/\\/g, '/');  // Normalize backslashes

  // Must start with // (UNC format)
  if (!/^\/\//.test(p)) {
    errors.push('Path must start with // (UNC format)');
  }

  // Must have at least server/share/folder
  const parts = p.split('/').filter(Boolean);
  if (parts.length < 3) {
    errors.push('Path too short -- expected //server/share/folder/...');
  }

  // Should reference lmb-server
  if (!p.toLowerCase().includes('lmb-server')) {
    warnings.push('Path does not reference lmb-server -- are you sure?');
  }

  // Should not contain spaces (convention)
  if (p.includes(' ')) {
    warnings.push('Path contains spaces -- consider using underscores');
  }

  // Should end with / (directory, not file)
  if (/\.\w{1,5}$/.test(p)) {
    warnings.push('Path appears to reference a file, not a directory');
  }

  // Should not contain special characters
  if (/[<>"|?*]/.test(p)) {
    errors.push('Path contains invalid characters: < > " | ? *');
  }

  return { valid: errors.length === 0, errors, warnings };
}
```

### 5.4 Path Convention Checker

```javascript
// Check if path follows the lab's naming convention
function checkPathConvention(path, experiment) {
  const warnings = [];
  const p = (path || '').replace(/\\/g, '/').toLowerCase();

  // Date should be in path
  if (experiment.date && !p.includes(experiment.date)) {
    warnings.push(`Path does not contain experiment date (${experiment.date})`);
  }

  // Owner name should be in path
  if (experiment.owner && !p.includes(experiment.owner.toLowerCase())) {
    warnings.push(`Path does not contain owner name (${experiment.owner})`);
  }

  // Type-specific checks
  if (['2p', '2p+vr'].includes(experiment.type) && !p.includes('/imaging/')) {
    warnings.push('2-photon data usually lives under //lmb-server/imaging/');
  }
  if (['immunostain', 'dissection'].includes(experiment.type) && !p.includes('/confocal/')) {
    warnings.push('Confocal data usually lives under //lmb-server/imaging/confocal/');
  }
  if (experiment.type === 'flydisco' && !p.includes('/flydisco/')) {
    warnings.push('FlyDisco data usually lives under //lmb-server/flydisco/');
  }

  return warnings;
}
```

### 5.5 Path Suggestion Generator

```javascript
// Suggest a data path based on experiment metadata
function suggestDataPath(experiment) {
  const user = (experiment.owner || 'unknown').toLowerCase();
  const date = experiment.date || new Date().toISOString().slice(0, 10);
  const slug = (experiment.title || 'untitled')
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, '_')
    .replace(/^_|_$/g, '')
    .slice(0, 40);

  const bases = {
    '2p':          `//lmb-server/imaging/2p/${user}/${date}/`,
    '2p+vr':       `//lmb-server/imaging/2p/${user}/${date}/`,
    'immunostain': `//lmb-server/imaging/confocal/${user}/${date}/`,
    'dissection':  `//lmb-server/imaging/confocal/${user}/${date}/`,
    'flydisco':    `//lmb-server/flydisco/${date}/${slug}/`,
  };

  return bases[experiment.type] || `//lmb-server/data/${user}/${date}/${slug}/`;
}
```

### 5.6 Copy-to-Clipboard with Feedback

```javascript
// Copy path to clipboard with user feedback
// Clipboard API requires HTTPS (GitHub Pages provides this)
async function copyPathToClipboard(path) {
  if (!path) return false;

  try {
    // Modern Clipboard API (async, requires HTTPS and active tab)
    await navigator.clipboard.writeText(path);
    return true;
  } catch (err) {
    // Fallback: textarea + execCommand (deprecated but widely supported)
    try {
      const textarea = document.createElement('textarea');
      textarea.value = path;
      textarea.style.position = 'fixed';
      textarea.style.left = '-9999px';
      document.body.appendChild(textarea);
      textarea.select();
      document.execCommand('copy');
      document.body.removeChild(textarea);
      return true;
    } catch {
      console.warn('Copy to clipboard failed:', err);
      return false;
    }
  }
}
```

### 5.7 Path Validation from Flocroscope (Python, Phase 2)

Unlike the browser, Flocroscope runs on the rig computer and can validate paths directly:

```python
# In SessionTracker (see Section 4.4)
def validate_data_path(self, path: str) -> dict:
    """Validate that a data path exists and report statistics.

    This runs on the rig computer which has SMB access to //lmb-server.
    The result is stored in the session metadata for Flobratory to read.
    """
    from pathlib import Path
    p = Path(path)
    result = {
        "exists": False,
        "file_count": 0,
        "total_size_bytes": 0,
        "total_size_human": "0 B",
        "validated_at": datetime.now(timezone.utc).isoformat(),
    }

    try:
        result["exists"] = p.is_dir()
        if result["exists"]:
            files = [e for e in p.iterdir() if e.is_file()]
            result["file_count"] = len(files)
            total = sum(e.stat().st_size for e in files)
            result["total_size_bytes"] = total
            # Human-readable size
            for unit in ['B', 'KB', 'MB', 'GB', 'TB']:
                if total < 1024:
                    result["total_size_human"] = f"{total:.1f} {unit}"
                    break
                total /= 1024
            # File type breakdown
            exts = {}
            for f in files:
                ext = f.suffix.lower() or '(no ext)'
                exts[ext] = exts.get(ext, 0) + 1
            result["file_types"] = exts
            # Check for common imaging files
            imaging_exts = {'.tif', '.tiff', '.nd2', '.czi', '.lsm', '.ome.tiff', '.nii'}
            result["has_imaging_data"] = any(
                f.suffix.lower() in imaging_exts for f in files
            )
    except PermissionError:
        result["error"] = "Permission denied"
    except OSError as e:
        result["error"] = str(e)

    return result
```

---

## 6. FlyBase Integration

### 6.1 FlyBase Identifier Types

FlyBase uses a systematic naming scheme. All identifiers follow the pattern `FB<type><digits>`:

| Prefix | Entity | Example | Report URL | Description |
|---|---|---|---|---|
| FBgn | Gene | FBgn0000490 | `flybase.org/reports/FBgn0000490` | Drosophila gene record |
| FBal | Allele | FBal0000001 | `flybase.org/reports/FBal0000001` | Allele (mutation/insertion) |
| FBst | Stock | FBst0025211 | `flybase.org/reports/FBst0025211` | Stock center stock |
| FBtp | Transgenic construct | FBtp0012345 | `flybase.org/reports/FBtp0012345` | Engineered construct |
| FBti | Transposon insertion | FBti0012345 | `flybase.org/reports/FBti0012345` | Specific insertion site |
| FBab | Aberration | FBab0000001 | `flybase.org/reports/FBab0000001` | Chromosomal aberration |
| FBba | Balancer | FBba0000001 | `flybase.org/reports/FBba0000001` | Balancer chromosome |
| FBcl | Clone | FBcl0000001 | `flybase.org/reports/FBcl0000001` | DNA/cDNA clone |
| FBrf | Reference | FBrf0000001 | `flybase.org/reports/FBrf0000001` | Publication reference |
| FBto | Experimental tool | FBto0000558 | `flybase.org/reports/FBto0000558` | Tool (e.g., CsChrimson) |

Source: https://wiki.flybase.org/wiki/FlyBase:Overview

### 6.2 FlyBase API Endpoints

The FlyBase REST API is documented at https://flybase.github.io/docs/api/ with
a Swagger UI at https://flybase.github.io/api/swagger-ui/.

**Rate limit**: 3 requests/second maximum. Exceeding this results in throttling
or a ban. Source: https://flybase.org/commentaries/2024_08/ecitizenry.html

**Response format**: JSON for API endpoints; HTML for report pages.

**CORS**: FlyBase API does NOT include CORS headers, so browser-based JavaScript
cannot call the API directly. A CORS proxy is required.

Key endpoints:

```
# Gene endpoints
GET https://flybase.org/api/gene/{FBgn_id}
  -> Full gene report as JSON
  -> Fields: name, symbol, organism, gene_snapshots, synonyms, ...

GET https://flybase.org/api/gene/{FBgn_id}/gene_snapshot
  -> Brief text summary of gene function
  -> Used by Flobratory for enrichment tooltip

GET https://flybase.org/api/gene/{FBgn_id}/alleles
  -> List of alleles for this gene
  -> Each allele has: id, symbol, is_construct, stock_count

# Search endpoint
GET https://flybase.org/api/search/{query}
  -> Full-text search across genes, alleles, insertions, etc.
  -> Returns ranked list of matches with IDs and types

# Report page (HTML, not API)
GET https://flybase.org/reports/{FB_id}
  -> Human-readable HTML report page
  -> Can be parsed for structured data if JSON API lacks the field
```

### 6.3 Example: Gene Snapshot Response

When calling `GET https://flybase.org/api/gene/FBgn0000490/gene_snapshot`, the
expected response structure is:

```json
{
  "resultset": {
    "result": [
      {
        "id": "FBgn0000490",
        "name": "Enhancer of split m8, helix-loop-helix",
        "symbol": "E(spl)m8-HLH",
        "gene_snapshot_text": "E(spl)m8-HLH encodes a basic helix-loop-helix transcription factor that acts as a transcriptional repressor in the Notch signaling pathway...",
        "date_updated": "2024-06-15"
      }
    ],
    "api_version": "1.0",
    "query_time": "0.045s"
  }
}
```

Note: The exact response shape may vary between FlyBase releases. Always
check the Swagger UI for the current schema.

### 6.4 FlyBase Lookup with CORS Proxy

Since FlyBase does not send CORS headers, browser JavaScript cannot call the API
directly. Two strategies:

**Strategy A: Public CORS proxy (Phase 1)**

Flomington already uses `api.allorigins.win/raw?url=...` for BDSC lookups.
The same proxy works for FlyBase.

```javascript
const FLYBASE_CACHE = {};
const FLYBASE_RATE_LIMIT_MS = 350;  // 3 req/sec = 333ms minimum spacing
let lastFlyBaseRequest = 0;

async function flybaseLookup(fbId) {
  if (!fbId) return null;
  if (FLYBASE_CACHE[fbId]) return FLYBASE_CACHE[fbId];

  // Rate limiting: wait if needed
  const now = Date.now();
  const wait = FLYBASE_RATE_LIMIT_MS - (now - lastFlyBaseRequest);
  if (wait > 0) await new Promise(r => setTimeout(r, wait));
  lastFlyBaseRequest = Date.now();

  // Determine the best endpoint based on ID type
  let endpoint;
  if (fbId.startsWith('FBgn')) {
    endpoint = `https://flybase.org/api/gene/${fbId}/gene_snapshot`;
  } else if (fbId.startsWith('FBal')) {
    endpoint = `https://flybase.org/api/allele/${fbId}`;
  } else {
    endpoint = `https://flybase.org/reports/${fbId}`;
  }

  try {
    let resp;
    // Try direct fetch first (in case FlyBase adds CORS support)
    try {
      resp = await fetch(endpoint, {
        signal: AbortSignal.timeout(5000),
        headers: { 'Accept': 'application/json' },
      });
    } catch {
      // Fall back to CORS proxy
      resp = await fetch(
        `https://api.allorigins.win/raw?url=${encodeURIComponent(endpoint)}`,
        { signal: AbortSignal.timeout(8000) }
      );
    }

    if (!resp.ok) return null;

    const ct = resp.headers.get('content-type') || '';
    let data;
    if (ct.includes('json')) {
      data = await resp.json();
      // Normalize the response
      if (data.resultset?.result?.[0]) {
        data = data.resultset.result[0];
      }
    } else {
      // HTML response -- extract basic info with regex
      data = parseFlyBaseHtml(await resp.text(), fbId);
    }

    FLYBASE_CACHE[fbId] = data;
    return data;
  } catch (err) {
    console.warn(`FlyBase lookup failed for ${fbId}:`, err);
    return null;
  }
}

function parseFlyBaseHtml(html, fbId) {
  const result = { id: fbId };
  // Extract title
  const titleMatch = html.match(/<title>([^<]+)<\/title>/i);
  if (titleMatch) result.title = titleMatch[1].trim();
  // Extract symbol from page heading
  const symbolMatch = html.match(/symbol[:\s]*<[^>]*>([^<]+)/i);
  if (symbolMatch) result.symbol = symbolMatch[1].trim();
  return result;
}
```

**Strategy B: Supabase Edge Function proxy (Phase 2)**

Replace the public CORS proxy with a self-hosted Supabase Edge Function:

```typescript
// supabase/functions/flybase-proxy/index.ts
// Deploy: supabase functions deploy flybase-proxy
import { corsHeaders } from "npm:@supabase/supabase-js/cors";

Deno.serve(async (req) => {
  // Handle CORS preflight
  if (req.method === "OPTIONS") {
    return new Response("ok", { headers: corsHeaders });
  }

  const url = new URL(req.url);
  const fbId = url.searchParams.get("id");

  if (!fbId || !/^FB\w{2}\d{7,10}$/.test(fbId)) {
    return new Response(JSON.stringify({ error: "Invalid FlyBase ID" }), {
      status: 400,
      headers: { ...corsHeaders, "Content-Type": "application/json" },
    });
  }

  // Determine endpoint
  let endpoint: string;
  if (fbId.startsWith("FBgn")) {
    endpoint = `https://flybase.org/api/gene/${fbId}/gene_snapshot`;
  } else {
    endpoint = `https://flybase.org/reports/${fbId}`;
  }

  try {
    const resp = await fetch(endpoint, {
      headers: { Accept: "application/json" },
      signal: AbortSignal.timeout(10000),
    });

    const body = await resp.text();
    return new Response(body, {
      status: resp.status,
      headers: {
        ...corsHeaders,
        "Content-Type": resp.headers.get("content-type") || "text/plain",
        "Cache-Control": "public, max-age=86400",  // Cache 24h
      },
    });
  } catch (err) {
    return new Response(JSON.stringify({ error: String(err) }), {
      status: 502,
      headers: { ...corsHeaders, "Content-Type": "application/json" },
    });
  }
});
```

### 6.5 FlyBase Enrichment in Source Picker

When a user selects a source stock that has a `flybaseId`, Flobratory can
enrich the display with gene function information:

```javascript
// Enrich source display with FlyBase gene snapshot
async function enrichSourceWithFlyBase(source) {
  if (!source.flybaseId) return source;

  const fbData = await flybaseLookup(source.flybaseId);
  if (!fbData) return source;

  return {
    ...source,
    flybaseSymbol: fbData.symbol || fbData.name,
    flybaseSnapshot: fbData.gene_snapshot_text || fbData.title,
    flybaseUrl: `https://flybase.org/reports/${source.flybaseId}`,
  };
}
```

---

## 7. BDSC (Bloomington Drosophila Stock Center) Integration

### 7.1 Data Access Methods

BDSC has **no public API**. Data access is via:

1. **Stock page URL**: `https://bdsc.indiana.edu/stocks/<number>` -- individual stock pages
2. **CSV bulk downloads** from `bdsc.indiana.edu/stocks/stockdata.html`:
   - `bloomington.csv` -- all stocks with genotypes (~91,000 stocks)
   - `stockgenes.csv` -- 328,000+ records mapping stocks to genes
   - `stockcomps_map_comments.csv` -- component mapping and comments

Source: https://bdsc.indiana.edu/stocks/stockdata.html

### 7.2 BDSC Stock Page Scraping (Existing Pattern)

Flomington already scrapes BDSC pages via the allorigins CORS proxy (line 662 of
`flomington/src/index.html`). Flobratory reuses this exact function:

```javascript
// Fetch genotype and Janelia line from BDSC stock page
// Uses allorigins.win CORS proxy since BDSC has no API or CORS headers
async function fetchBDSCInfo(stockNum) {
  const id = String(stockNum).replace(/\D/g, '');
  if (!id) return null;

  try {
    const resp = await fetch(
      `https://api.allorigins.win/raw?url=${encodeURIComponent(
        `https://bdsc.indiana.edu/stocks/${id}`
      )}`,
      { signal: AbortSignal.timeout(10000) }
    );
    if (!resp.ok) return null;
    const html = await resp.text();

    // Extract Janelia Split-GAL4 line ID (e.g., SS01234, MB01234)
    const janelia = parseJaneliaLine(html);

    // Extract genotype from page
    const genoMatch = html.match(/Genotype[^<]*<[^>]*>([^<]+)/i);

    // Extract stock description
    const descMatch = html.match(/Description[^<]*<[^>]*>([^<]+)/i);

    return {
      janeliaLine: janelia,
      genotype: genoMatch ? genoMatch[1].trim() : null,
      description: descMatch ? descMatch[1].trim() : null,
      bdscUrl: `https://bdsc.indiana.edu/stocks/${id}`,
    };
  } catch (err) {
    console.warn(`BDSC lookup failed for ${id}:`, err);
    return null;
  }
}

function parseJaneliaLine(text) {
  if (!text) return null;
  const m = text.match(/\b(SS|MB|JRC_SS|JRC_MB)\s*(\d{4,6})\b/i);
  if (m) return m[1].replace('JRC_', '').toUpperCase() + m[2];
  return null;
}
```

### 7.3 BDSC CSV Offline Cache (Phase 2)

For faster lookups and offline capability, Flobratory could download and cache
the BDSC CSV files in Supabase Storage:

```javascript
// Download and parse BDSC CSV for offline/fast lookups
// CSV has columns: stock_number, genotype, species, category, ...
async function loadBDSCCache() {
  const cached = localStorage.getItem('bdsc-cache-date');
  const today = new Date().toISOString().slice(0, 10);
  if (cached === today) {
    return JSON.parse(localStorage.getItem('bdsc-cache') || '{}');
  }

  try {
    // Try Supabase Storage first (self-hosted mirror)
    const sb = getSb();
    if (sb) {
      const { data } = await sb.storage
        .from('bdsc-data')
        .download('bloomington.csv');
      if (data) {
        const text = await data.text();
        const cache = parseBDSCCsv(text);
        localStorage.setItem('bdsc-cache', JSON.stringify(cache));
        localStorage.setItem('bdsc-cache-date', today);
        return cache;
      }
    }
  } catch { /* fall through */ }

  return {};
}

function parseBDSCCsv(text) {
  const lines = text.split('\n');
  const cache = {};
  for (let i = 1; i < lines.length; i++) {
    const cols = lines[i].split(',');
    if (cols[0]) {
      cache[cols[0].trim()] = {
        genotype: cols[1]?.trim() || '',
        species: cols[2]?.trim() || '',
        category: cols[3]?.trim() || '',
      };
    }
  }
  return cache;
}
```

---

## 8. Other Drosophila Stock Centers (VDRC, Kyoto, Janelia)

### 8.1 VDRC (Vienna Drosophila Resource Center)

URL pattern: `https://stockcenter.vdrc.at/control/product/~VIEW_INDEX=0/~VIEW_SIZE=100/~product_id=<id>`

VDRC has no public API. The web store at `shop.vbc.ac.at/vdrc_store/` supports
search by CG number, synonym, or Transformant ID. No CORS proxy scraping is
attempted -- Flobratory only generates clickable links.

Source: https://www.viennabiocenter.org/vbcf/vienna-drosophila-resource-center/

### 8.2 Kyoto DGGR (Drosophila Genetic Resource Center)

URL pattern: `https://kyotofly.kit.jp/cgi-bin/stocks/search_res_det.cgi?DB_NUM=1&DG_NUM=<id>`

No public API. Links only.

### 8.3 Janelia Split-GAL4

URL pattern: `https://splitgal4.janelia.org/cgi-bin/view_splitgal4_imagery.cgi?line=<lineId>`
NeuronBridge: `https://neuronbridge.janelia.org/search?q=<lineId>`

Janelia provides imagery for split-GAL4 driver lines. When a stock has a
`janeliaLine` field (parsed from BDSC), Flobratory shows a direct link to
the imagery page plus a NeuronBridge link for cross-referencing.

### 8.4 Unified External Link Badge Component

```javascript
// Render external database badges for a source
function ExternalLinkBadges({ source }) {
  const badges = [];

  // BDSC link
  if (source.stockSource === 'Bloomington' && source.stockSourceId) {
    badges.push({
      label: `BDSC #${source.stockSourceId}`,
      url: `https://bdsc.indiana.edu/stocks/${source.stockSourceId}`,
      color: 'bg-blue-100 text-blue-700',
    });
  }

  // VDRC link
  if (source.stockSource === 'VDRC' && source.stockSourceId) {
    badges.push({
      label: `VDRC #${source.stockSourceId}`,
      url: stockCenterUrl('VDRC', source.stockSourceId),
      color: 'bg-green-100 text-green-700',
    });
  }

  // Kyoto link
  if (source.stockSource === 'Kyoto' && source.stockSourceId) {
    badges.push({
      label: `Kyoto #${source.stockSourceId}`,
      url: stockCenterUrl('Kyoto', source.stockSourceId),
      color: 'bg-orange-100 text-orange-700',
    });
  }

  // FlyBase link
  if (source.flybaseId) {
    badges.push({
      label: source.flybaseId,
      url: flybaseUrl(source.flybaseId),
      color: 'bg-purple-100 text-purple-700',
    });
  }

  // Janelia Split-GAL4 link
  if (source.janeliaLine) {
    badges.push({
      label: source.janeliaLine,
      url: janeliaUrl(source.janeliaLine),
      color: 'bg-yellow-100 text-yellow-800',
    });
    badges.push({
      label: 'NeuronBridge',
      url: neuronBridgeUrl(source.janeliaLine),
      color: 'bg-cyan-100 text-cyan-700',
    });
  }

  if (badges.length === 0) return null;

  return React.createElement('div', {
    className: 'flex flex-wrap gap-1',
  }, badges.map(b => React.createElement('a', {
    key: b.label,
    href: b.url,
    target: '_blank',
    rel: 'noopener',
    className: `text-xs px-2 py-0.5 rounded-full ${b.color} hover:opacity-80`,
  }, b.label)));
}
```

---

## 9. QR Code / Barcode Patterns for Experiment Tracking

### 9.1 QR Codes in Academic Labs

QR codes are increasingly used for sample tracking in research labs. Key findings:

- A 2023 PLOS ONE paper describes QR-based multi-campus sample tracking
- Labs use QR codes on vials, fly bottles, slides, and experiment folders
- Error correction level H (30%) is preferred for lab environments where labels
  may be damaged by humidity, chemicals, or handling

Sources:
- https://pmc.ncbi.nlm.nih.gov/articles/PMC10079063/
- https://computype.com/blog/laboratory-barcodes-guide/

### 9.2 QR Capacity Analysis

| QR Version | Modules | Alphanumeric Capacity (Level H) | Our Content Length |
|---|---|---|---|
| 2 | 25x25 | 34 chars | -- |
| 3 | 29x29 | 58 chars | **40 chars fits** |
| 4 | 33x33 | 78 chars | -- |

Our QR content: `fkaempf.github.io/flobratory?e=abc12345` = ~40 alphanumeric characters.
This fits comfortably in QR Version 3 at Level H error correction.

Source: https://www.qrcode.com/en/about/version.html

### 9.3 Flomington QR System (Existing)

Flomington uses `qrcode-generator@1.4.4` with error correction level H.
QR content: `fkaempf.github.io/flomington?s=<8-char-prefix>` (stripped `https://`).
Label format: Avery L7161 (21 labels per A4 page, 63.5mm x 46.6mm per label).

### 9.4 Flobratory QR Label Content

```
QR data:     fkaempf.github.io/flobratory?e=<8-char-prefix>
Label text:  <experiment title>
             <date> | <owner>
             <source name>
             <type> | M<maleCount> F<femaleCount>
```

8 hex chars = 4.3 billion unique values. UUID collision probability is negligible
for a lab with fewer than 100,000 experiments.

### 9.5 Label Layout (Avery L7161)

```
+----------------------------------------------+
| [QR]   GCaMP7f opto batch 3                 |
|         2026-03-01 | Flo                     |
|         Oregon-R x UAS-CsChrimson            |
|         optogenetics | M5 F10               |
+----------------------------------------------+
```

### 9.6 QR Generation Code

```javascript
// Generate QR code for experiment label
// Uses qrcode-generator library (same as Flomington)
function generateExperimentQR(experimentId) {
  const content = experimentLinkForQR(experimentId);
  const qr = qrcode(0, 'H');  // Type 0 = auto-detect version; Level H
  qr.addData(content);
  qr.make();
  return qr;
}

// Generate printable label sheet (Avery L7161: 21 labels, 3x7 grid)
function generateLabelSheet(experiments) {
  const COLS = 3;
  const ROWS = 7;
  const LABELS_PER_PAGE = COLS * ROWS;

  const pages = [];
  for (let i = 0; i < experiments.length; i += LABELS_PER_PAGE) {
    pages.push(experiments.slice(i, i + LABELS_PER_PAGE));
  }

  return pages.map(page => ({
    labels: page.map(exp => ({
      qrData: experimentLinkForQR(exp.id),
      title: (exp.title || 'Untitled').slice(0, 35),
      line2: `${exp.date || '?'} | ${exp.owner || '?'}`,
      line3: exp.sourceName || '',
      line4: [
        exp.type || '',
        exp.maleCount != null ? `M${exp.maleCount}` : '',
        exp.femaleCount != null ? `F${exp.femaleCount}` : '',
      ].filter(Boolean).join(' | '),
    })),
  }));
}
```

---

## 10. Data Export to Repositories

### 10.1 Zenodo API (Phase 3)

Base URL: `https://zenodo.org/api/` (sandbox: `https://sandbox.zenodo.org/api/`)
Auth: Bearer token (personal access token from Zenodo settings)
DOI: Minted automatically on publish (DataCite registration)

Source: https://developers.zenodo.org/

**Complete deposit workflow:**

```javascript
// Full Zenodo deposit workflow: create -> upload -> publish
async function depositToZenodo(experiment, attachmentBlobs, token, sandbox = false) {
  const baseUrl = sandbox
    ? 'https://sandbox.zenodo.org/api'
    : 'https://zenodo.org/api';
  const headers = {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json',
  };

  // Step 1: Create empty deposition
  const createResp = await fetch(`${baseUrl}/deposit/depositions`, {
    method: 'POST',
    headers,
    body: JSON.stringify({
      metadata: {
        title: `Experiment: ${experiment.title}`,
        upload_type: 'dataset',
        description: buildZenodoDescription(experiment),
        creators: [{ name: experiment.owner || 'Unknown' }],
        keywords: ['drosophila', experiment.type, ...(experiment.tags || [])],
        access_right: 'open',
        license: 'cc-by-4.0',
        notes: experiment.notes || '',
        related_identifiers: buildRelatedIdentifiers(experiment),
      },
    }),
  });

  if (!createResp.ok) {
    throw new Error(`Zenodo create failed: ${createResp.status} ${await createResp.text()}`);
  }
  const deposition = await createResp.json();

  // Step 2: Upload experiment metadata as JSON
  const metadataBlob = new Blob(
    [JSON.stringify(experiment, null, 2)],
    { type: 'application/json' }
  );
  await fetch(`${deposition.links.bucket}/experiment.json`, {
    method: 'PUT',
    headers: { 'Authorization': `Bearer ${token}` },
    body: metadataBlob,
  });

  // Step 3: Upload any attachment files
  for (const { name, blob } of (attachmentBlobs || [])) {
    await fetch(`${deposition.links.bucket}/${name}`, {
      method: 'PUT',
      headers: { 'Authorization': `Bearer ${token}` },
      body: blob,
    });
  }

  // Step 4: Publish (mints DOI -- IRREVERSIBLE)
  const pubResp = await fetch(
    `${baseUrl}/deposit/depositions/${deposition.id}/actions/publish`,
    { method: 'POST', headers: { 'Authorization': `Bearer ${token}` } }
  );

  if (!pubResp.ok) {
    throw new Error(`Zenodo publish failed: ${pubResp.status}`);
  }

  const published = await pubResp.json();
  return {
    doi: published.doi,
    doiUrl: published.doi_url || `https://doi.org/${published.doi}`,
    zenodoUrl: published.links?.html,
    depositionId: published.id,
  };
}

function buildZenodoDescription(experiment) {
  const parts = [
    `**Type**: ${experiment.type}`,
    `**Date**: ${experiment.date}`,
    `**Status**: ${experiment.status}`,
    experiment.sourceName ? `**Source**: ${experiment.sourceName}` : '',
    experiment.maleCount != null ? `**Males**: ${experiment.maleCount}` : '',
    experiment.femaleCount != null ? `**Females**: ${experiment.femaleCount}` : '',
    experiment.protocol ? `\n**Protocol**:\n${experiment.protocol}` : '',
  ];
  return parts.filter(Boolean).join('\n');
}

function buildRelatedIdentifiers(experiment) {
  const ids = [];
  if (experiment.sourceId) {
    ids.push({
      identifier: experimentLink(experiment.id),
      relation: 'isIdenticalTo',
      resource_type: 'dataset',
    });
  }
  return ids;
}
```

### 10.2 Figshare API (Phase 3)

Base URL: `https://api.figshare.com/v2`
Auth: Personal token from `figshare.com/account/applications`

Source: https://docs.figshare.com/

```javascript
// Figshare deposit workflow (similar structure to Zenodo)
async function depositToFigshare(experiment, token) {
  const headers = {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json',
  };

  // Step 1: Create article
  const createResp = await fetch('https://api.figshare.com/v2/account/articles', {
    method: 'POST',
    headers,
    body: JSON.stringify({
      title: `Experiment: ${experiment.title}`,
      description: buildZenodoDescription(experiment),  // Reuse the same builder
      keywords: ['drosophila', experiment.type],
      categories: [69],  // 69 = Neuroscience (Figshare category ID)
      defined_type: 'dataset',
      license: 1,  // CC-BY 4.0
    }),
  });
  const { location } = await createResp.json();

  // Step 2: Upload file (multi-step: initiate, get parts, upload, complete)
  // ... (Figshare uses chunked upload protocol)

  // Step 3: Publish
  await fetch(`${location}/publish`, { method: 'POST', headers });
}
```

### 10.3 JSON and CSV Export (Phase 1)

```javascript
// Export single experiment as JSON
function exportExperimentJSON(experiment) {
  const blob = new Blob(
    [JSON.stringify(experiment, null, 2)],
    { type: 'application/json' }
  );
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `experiment_${experiment.id.slice(0, 8)}.json`;
  a.click();
  URL.revokeObjectURL(url);
}

// Export filtered experiments as CSV
function exportExperimentsCSV(experiments) {
  const headers = ['id','title','type','status','date','owner','sourceName',
    'sourceType','sourceId','maleCount','femaleCount','rawDataPath',
    'flocroscopeRef','tags','createdAt'];
  const rows = experiments.map(e =>
    headers.map(h => {
      const v = e[h];
      if (Array.isArray(v)) return `"${v.join('; ')}"`;
      if (typeof v === 'string' && v.includes(',')) return `"${v}"`;
      return v ?? '';
    }).join(',')
  );
  const csv = [headers.join(','), ...rows].join('\n');
  const blob = new Blob([csv], { type: 'text/csv' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `experiments_${new Date().toISOString().slice(0, 10)}.csv`;
  a.click();
  URL.revokeObjectURL(url);
}
```

---

## 11. OMERO Integration (Future)

### 11.1 OMERO JSON API

OMERO is an open-source platform for managing microscopy images. If the lab adds
an OMERO server, Flobratory can link z-stack previews to OMERO image IDs.

API docs: https://omero.readthedocs.io/en/stable/developers/json-api.html

### 11.2 Key OMERO Endpoints

```
# Authentication
POST https://<server>/api/v0/login/
  Body: { username, password, server: 1 }
  Returns: session cookie

# Projects / Datasets / Images hierarchy
GET https://<server>/api/v0/m/projects/
GET https://<server>/api/v0/m/projects/{id}/datasets/
GET https://<server>/api/v0/m/datasets/{id}/images/
GET https://<server>/api/v0/m/images/{id}/

# Rendering
GET https://<server>/webclient/render_thumbnail/{id}/
GET https://<server>/webclient/render_image/{id}/
GET https://<server>/webclient/img_detail/{id}/
GET https://<server>/iviewer/?images={id}
```

### 11.3 OMERO URL Generation for Flobratory

```javascript
// OMERO URL helpers (configured per-lab in Settings)
function omeroConfig() {
  return {
    server: localStorage.getItem('flobratory-omero-server') || '',
    // OMERO typically requires authentication; session tokens are not stored
  };
}

function omeroThumbnailUrl(imageId) {
  const { server } = omeroConfig();
  if (!server || !imageId) return null;
  return `${server}/webclient/render_thumbnail/${imageId}/`;
}

function omeroViewerUrl(imageId) {
  const { server } = omeroConfig();
  if (!server || !imageId) return null;
  return `${server}/iviewer/?images=${imageId}`;
}

function omeroDetailUrl(imageId) {
  const { server } = omeroConfig();
  if (!server || !imageId) return null;
  return `${server}/webclient/img_detail/${imageId}/`;
}
```

---

## 12. Cross-App Notifications & Realtime

### 12.1 Supabase Realtime: postgres_changes

Supabase Realtime uses WebSockets to push database changes to connected clients.
Any INSERT, UPDATE, or DELETE on a table in the `supabase_realtime` publication
is broadcast to subscribers.

Source: https://supabase.com/docs/guides/realtime/postgres-changes

**Important limitations:**
- DELETE events cannot be filtered by column value
- Filters support: `eq`, `neq`, `lt`, `lte`, `gt`, `gte`, `in`
- Channel name can be any string except `'realtime'`

### 12.2 Flobratory Realtime Sync Setup

```javascript
// Set up Realtime listeners for cross-app sync
// Called once when Flobratory initializes with a valid Supabase client
function setupRealtimeSync(sb, callbacks) {
  const channel = sb.channel('flobratory-sync');

  // Listen for experiment changes (from other tabs or devices)
  channel.on('postgres_changes', {
    event: '*',
    schema: 'public',
    table: 'experiments',
  }, payload => {
    console.log('[Realtime] Experiment change:', payload.eventType);
    callbacks.onExperimentChange?.(payload);
  });

  // Listen for tag changes
  channel.on('postgres_changes', {
    event: '*',
    schema: 'public',
    table: 'tags',
  }, payload => {
    callbacks.onTagChange?.(payload);
  });

  // Listen for stock changes (from Flomington)
  // Useful for updating denormalized sourceName when a stock is renamed
  channel.on('postgres_changes', {
    event: 'UPDATE',
    schema: 'public',
    table: 'stocks',
  }, payload => {
    callbacks.onStockChange?.(payload);
  });

  // Listen for cross changes (from Flomington)
  channel.on('postgres_changes', {
    event: 'UPDATE',
    schema: 'public',
    table: 'crosses',
  }, payload => {
    callbacks.onCrossChange?.(payload);
  });

  // Listen for Flocroscope session changes
  channel.on('postgres_changes', {
    event: '*',
    schema: 'public',
    table: 'flocroscope_sessions',
  }, payload => {
    callbacks.onSessionChange?.(payload);
  });

  channel.subscribe((status) => {
    console.log('[Realtime] Subscription status:', status);
  });

  return channel;
}

// Apply Realtime payloads to local state
function handleRealtimeExperimentChange(payload, experiments, setExperiments) {
  const { eventType } = payload;

  if (eventType === 'INSERT') {
    const exp = experimentFromDb(payload.new);
    setExperiments(prev => {
      if (prev.find(e => e.id === exp.id)) return prev;  // Already exists
      return [exp, ...prev];
    });
  }

  if (eventType === 'UPDATE') {
    const exp = experimentFromDb(payload.new);
    setExperiments(prev => prev.map(e => e.id === exp.id ? exp : e));
  }

  if (eventType === 'DELETE') {
    const id = payload.old?.id;
    if (id) setExperiments(prev => prev.filter(e => e.id !== id));
  }
}
```

### 12.3 Supabase Database Webhooks

Database webhooks use the `pg_net` extension for asynchronous HTTP POST
requests triggered by database events. Unlike Realtime (which pushes to
connected WebSocket clients), webhooks push to external HTTP endpoints.

Source: https://supabase.com/docs/guides/database/webhooks
Source: https://github.com/supabase/pg_net

### 12.4 Experiment Completion Webhook (Slack Notification)

```sql
-- ============================================================
-- Phase 3: Notify Slack when an experiment is marked complete
-- Uses pg_net extension for async HTTP POST
-- ============================================================

-- Enable pg_net if not already enabled
CREATE EXTENSION IF NOT EXISTS pg_net WITH SCHEMA extensions;

-- Trigger function
CREATE OR REPLACE FUNCTION notify_experiment_complete()
RETURNS TRIGGER AS $$
DECLARE
  slack_url TEXT := 'https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXX';
  message TEXT;
BEGIN
  -- Only fire when status changes TO 'complete'
  IF NEW.status = 'complete' AND (OLD.status IS NULL OR OLD.status != 'complete') THEN
    message := format(
      ':white_check_mark: *%s* completed experiment *%s* (%s) on %s',
      COALESCE(NEW.updated_by, 'Someone'),
      NEW.title,
      NEW.type,
      NEW.date
    );

    PERFORM net.http_post(
      url := slack_url,
      headers := jsonb_build_object(
        'Content-Type', 'application/json'
      ),
      body := jsonb_build_object(
        'text', message,
        'unfurl_links', false
      )
    );
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Attach trigger
CREATE TRIGGER on_experiment_complete
  AFTER UPDATE ON experiments
  FOR EACH ROW
  EXECUTE FUNCTION notify_experiment_complete();
```

### 12.5 Edge Function Webhook Handler

For more complex notifications (formatted Slack blocks, Teams adaptive cards):

```sql
-- Alternative: route through a Supabase Edge Function for richer formatting
CREATE OR REPLACE FUNCTION notify_experiment_via_edge()
RETURNS TRIGGER AS $$
BEGIN
  IF NEW.status = 'complete' AND (OLD.status IS NULL OR OLD.status != 'complete') THEN
    PERFORM net.http_post(
      url := 'https://rawkyzzqyvizrglanyzi.supabase.co/functions/v1/notify-experiment',
      headers := jsonb_build_object(
        'Content-Type', 'application/json',
        'Authorization', 'Bearer ' || current_setting('app.settings.service_role_key', true)
      ),
      body := jsonb_build_object(
        'title', NEW.title,
        'type', NEW.type,
        'owner', NEW.updated_by,
        'date', NEW.date,
        'experiment_id', NEW.id,
        'source_name', NEW.source_name,
        'experiment_url', 'https://fkaempf.github.io/flobratory?exp=' || NEW.id
      )
    );
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

---

## 13. Data Provenance & Lineage

### 13.1 W3C PROV Model

The W3C PROV standard defines three core types:
- **Entity**: A thing that is described (physical, digital, conceptual)
- **Activity**: Something that occurs over a period of time and acts upon entities
- **Agent**: Something that bears responsibility for an activity

And key relations:
- `wasGeneratedBy`: Entity -> Activity (this entity was produced by this activity)
- `wasDerivedFrom`: Entity -> Entity (this entity came from that entity)
- `wasAttributedTo`: Entity -> Agent (this entity is attributed to this agent)
- `used`: Activity -> Entity (this activity used that entity)

Source: https://www.w3.org/submissions/prov-json/

### 13.2 Mapping PROV to Flobratory

| PROV Concept | Flobratory Implementation | Example |
|---|---|---|
| **Entity** | `experiments` row | "GCaMP7f optogenetics batch 3" |
| **Entity** | `stocks` / `crosses` row (in Flomington) | "Oregon-R" stock |
| **Entity** | Raw data files (on LMB server) | `//lmb-server/imaging/2p/flo/2026-03-01/` |
| **Activity** | Experiment execution | Status transition: planned -> in-progress -> complete |
| **Activity** | `editHistory` entries | "Flo changed status to complete at 2026-03-01T15:30:00Z" |
| **Activity** | Flocroscope session | Session ID `abc123`, 30 min, 18000 frames |
| **Agent** | `owner` field | "Flo" |
| **Agent** | `updatedBy` field | "Bella" (if someone else edits) |
| **wasGeneratedBy** | Experiment -> Flocroscope session | This data was generated by this rig session |
| **wasDerivedFrom** | Experiment -> Stock/Cross | This experiment's flies came from this stock |
| **wasAttributedTo** | Experiment -> Owner | This experiment is attributed to Flo |
| **used** | Experiment -> Raw data path | This experiment used data at this path |

### 13.3 Lineage Chain Diagram

```
Flomington                      Flobratory                      LMB Server
+------------------+           +------------------+           +------------------+
| Stock: Oregon-R  |           | Experiment:      |           | Raw Data:        |
| (FBst0025211)    |           | GCaMP7f opto b3  |           | //lmb-server/    |
|                  |           |                  |           | imaging/2p/flo/  |
| wasDerivedFrom   |           | wasGeneratedBy   |           | 2026-03-01/      |
| <=================           | <=================           | <=================
|                  |           |                  |           |                  |
+------------------+           +------------------+           +------------------+
                                       |
                                       | wasAttributedTo
                                       v
                               +------------------+
                               | Agent: Flo       |
                               | (lab member)     |
                               +------------------+
                                       |
                                       | used (rig session)
                                       v
                               +------------------+
                               | Flocroscope Sess |
                               | rig1, 30min      |
                               | config_hash: a1b2|
                               +------------------+
```

### 13.4 PROV-JSON Export

For FAIR compliance and interoperability, experiments can be exported as PROV-JSON:

```javascript
// Export experiment provenance as W3C PROV-JSON
function experimentToProvJSON(experiment, source, sessions) {
  const expUri = `flobratory:experiment/${experiment.id}`;
  const sourceUri = experiment.sourceId
    ? `flomington:${experiment.sourceType}/${experiment.sourceId}`
    : null;

  const prov = {
    prefix: {
      flobratory: 'https://fkaempf.github.io/flobratory#',
      flomington: 'https://fkaempf.github.io/flomington#',
      flocroscope: 'urn:flocroscope:session:',
      prov: 'http://www.w3.org/ns/prov#',
    },
    entity: {
      [expUri]: {
        'prov:type': 'flobratory:Experiment',
        'flobratory:title': experiment.title,
        'flobratory:type': experiment.type,
        'flobratory:date': experiment.date,
        'flobratory:status': experiment.status,
      },
    },
    agent: {},
    activity: {},
    wasAttributedTo: {},
    wasDerivedFrom: {},
    wasGeneratedBy: {},
    used: {},
  };

  // Add source entity
  if (sourceUri && source) {
    prov.entity[sourceUri] = {
      'prov:type': `flomington:${experiment.sourceType}`,
      'flomington:name': source.name,
    };
    prov.wasDerivedFrom[`_:wDF_${experiment.id.slice(0,8)}`] = {
      'prov:generatedEntity': expUri,
      'prov:usedEntity': sourceUri,
    };
  }

  // Add owner as agent
  if (experiment.owner) {
    const agentUri = `flobratory:agent/${experiment.owner}`;
    prov.agent[agentUri] = {
      'prov:type': 'prov:Person',
      'prov:label': experiment.owner,
    };
    prov.wasAttributedTo[`_:wAT_${experiment.id.slice(0,8)}`] = {
      'prov:entity': expUri,
      'prov:agent': agentUri,
    };
  }

  // Add sessions as activities
  (sessions || []).forEach((s, i) => {
    const sessUri = `flocroscope:${s.id}`;
    prov.activity[sessUri] = {
      'prov:type': 'flocroscope:Session',
      'prov:startedAtTime': s.started_at,
      'prov:endedAtTime': s.ended_at,
      'flocroscope:rig': s.rig_name,
    };
    prov.wasGeneratedBy[`_:wGB_${i}`] = {
      'prov:entity': expUri,
      'prov:activity': sessUri,
    };
  });

  return prov;
}
```

---

## 14. Shared Supabase Architecture

### 14.1 Why Sharing One Supabase Project Works

Multiple frontends sharing one Supabase project is a supported pattern. The lab
has a small team (7 users: Flo, Bella, Seba, Catherine, Tomke, Shahar, Myrto),
low write volume, and no conflicting writes (each app owns its tables).

Source: https://github.com/orgs/supabase/discussions/38048

### 14.2 Complete Schema Diagram

```
public schema (shared Supabase project)
  +------+---------------------------------------------+
  |      |  Flomington-owned tables                     |
  |      |  +-----------+  +-----------+  +-----------+ |
  |      |  | stocks    |  | crosses   |  | pins      | |
  |      |  | PK: id    |  | PK: id    |  | PK: id    | |
  |      |  +-----------+  +-----------+  +-----------+ |
  +------+---------------------------------------------+
  |      |  Flobratory-owned tables                     |
  |      |  +-------------+  +-----------+              |
  |      |  | experiments |  | tags      |              |
  |      |  | PK: id      |  | PK: id    |              |
  |      |  | FK: source_ |  +-----------+              |
  |      |  |     id (soft)|                            |
  |      |  +-------------+                             |
  +------+---------------------------------------------+
  |      |  Shared / Flocroscope-owned tables           |
  |      |  +---------------------+                     |
  |      |  | flocroscope_sessions|                     |
  |      |  | PK: id              |                     |
  |      |  | FK: experiment_id   |                     |
  |      |  +---------------------+                     |
  +------+---------------------------------------------+
  |      |  Supabase Storage buckets                    |
  |      |  +---------------------+                     |
  |      |  | experiment-         |                     |
  |      |  |   attachments       |                     |
  |      |  | (public bucket)     |                     |
  |      |  +---------------------+                     |
  +------+---------------------------------------------+
```

### 14.3 RLS Policies

All tables use the same permissive RLS policy. Security is enforced at the
application layer (StatiCrypt password + publishable anon key):

```sql
ALTER TABLE stocks ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Allow all" ON stocks FOR ALL USING (true);

ALTER TABLE crosses ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Allow all" ON crosses FOR ALL USING (true);

ALTER TABLE experiments ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Allow all" ON experiments FOR ALL USING (true);

ALTER TABLE tags ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Allow all" ON tags FOR ALL USING (true);

ALTER TABLE flocroscope_sessions ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Allow all" ON flocroscope_sessions FOR ALL USING (true);
```

### 14.4 Supabase Client Initialization (Shared Pattern)

```javascript
// Same in both Flomington and Flobratory
function getSb() {
  const url = localStorage.getItem('flo-sb-url') || SUPABASE_URL;
  const key = localStorage.getItem('flo-sb-key') || SUPABASE_KEY;
  if (!url || !key) return null;
  try {
    return supabase.createClient(url, key);
  } catch {
    return null;
  }
}
```

---

## 15. Offline-First & Sync Strategy

### 15.1 Design Philosophy

The lab tool suite uses a **localStorage-first** strategy (not a full offline-first
framework). This is simpler than IndexedDB or service workers but sufficient for
the lab's needs:

- Write to localStorage immediately (instant UI update)
- Debounce push to Supabase (2-second delay)
- Pull from Supabase on app load and periodically
- If Supabase is unreachable, app works fully from localStorage

### 15.2 Conflict Resolution

Conflict strategy: **Last-Write-Wins (LWW)** by `updatedAt` timestamp.

This is acceptable because:
- The lab has 7 users, and experiments are typically owned by one person
- Concurrent edits to the same experiment are extremely rare
- The `editHistory` field provides an audit trail if conflicts occur

```javascript
// Merge Supabase data with localStorage data
// LWW: whichever has the more recent updatedAt wins
function mergeExperiments(local, remote) {
  const merged = new Map();

  // Add all local experiments
  local.forEach(e => merged.set(e.id, e));

  // Merge remote experiments (overwrite if newer)
  remote.forEach(r => {
    const l = merged.get(r.id);
    if (!l) {
      merged.set(r.id, r);
    } else {
      const rTime = new Date(r.updatedAt || r.createdAt || 0).getTime();
      const lTime = new Date(l.updatedAt || l.createdAt || 0).getTime();
      if (rTime >= lTime) {
        merged.set(r.id, r);
      }
    }
  });

  return Array.from(merged.values());
}
```

### 15.3 Graceful Degradation Hierarchy

```
Level 1: Full connectivity (Supabase + external APIs)
  All features work: sync, source picker, FlyBase enrichment, realtime,
  session tracking, webhook notifications

Level 2: Supabase only (no external APIs / CORS proxies down)
  Core features work. FlyBase/BDSC badges show as links only (no enrichment).
  Source picker works. Realtime sync works.

Level 3: Offline (localStorage only)
  Read/write experiments locally. Source picker uses Flomington's
  localStorage cache (flo-stocks, flo-crosses). No realtime sync.
  Changes queued for push when connectivity returns.

Level 4: Fully offline (no prior localStorage data)
  Create experiments with manually typed source names.
  No source picker. No badges. Export to JSON only.
```

---

## 16. Supabase Edge Functions (CORS Proxy)

### 16.1 Why Edge Functions

The public CORS proxy (`api.allorigins.win`) is convenient but unreliable:
- It may go down without notice
- It introduces a third-party dependency for data fetching
- It does not support caching or rate limiting

A Supabase Edge Function replaces this with a self-hosted proxy.

Source: https://supabase.com/docs/guides/functions
Source: https://supabase.com/docs/guides/functions/cors

### 16.2 FlyBase Proxy Edge Function

```typescript
// supabase/functions/flybase-proxy/index.ts
import { corsHeaders } from "npm:@supabase/supabase-js/cors";

const FLYBASE_RATE_LIMIT_MS = 350;
let lastRequest = 0;

Deno.serve(async (req) => {
  if (req.method === "OPTIONS") {
    return new Response("ok", { headers: corsHeaders });
  }

  const url = new URL(req.url);
  const fbId = url.searchParams.get("id");

  if (!fbId || !/^FB\w{2}\d{7,10}$/.test(fbId)) {
    return new Response(
      JSON.stringify({ error: "Invalid FlyBase ID format" }),
      { status: 400, headers: { ...corsHeaders, "Content-Type": "application/json" } }
    );
  }

  // Rate limit
  const now = Date.now();
  const wait = FLYBASE_RATE_LIMIT_MS - (now - lastRequest);
  if (wait > 0) {
    await new Promise(r => setTimeout(r, wait));
  }
  lastRequest = Date.now();

  let endpoint: string;
  if (fbId.startsWith("FBgn")) {
    endpoint = `https://flybase.org/api/gene/${fbId}/gene_snapshot`;
  } else {
    endpoint = `https://flybase.org/reports/${fbId}`;
  }

  try {
    const resp = await fetch(endpoint, {
      headers: { Accept: "application/json" },
      signal: AbortSignal.timeout(10000),
    });
    const body = await resp.text();
    return new Response(body, {
      status: resp.status,
      headers: {
        ...corsHeaders,
        "Content-Type": resp.headers.get("content-type") || "text/plain",
        "Cache-Control": "public, max-age=86400",
      },
    });
  } catch (err) {
    return new Response(
      JSON.stringify({ error: String(err) }),
      { status: 502, headers: { ...corsHeaders, "Content-Type": "application/json" } }
    );
  }
});
```

---

## 17. Supabase Storage for Attachments

### 17.1 Bucket Setup

```sql
-- Create a public bucket for experiment attachments
INSERT INTO storage.buckets (id, name, public)
VALUES ('experiment-attachments', 'experiment-attachments', true);

-- Allow uploads from anon key
CREATE POLICY "Allow upload" ON storage.objects
  FOR INSERT TO anon
  WITH CHECK (bucket_id = 'experiment-attachments');

CREATE POLICY "Allow public read" ON storage.objects
  FOR SELECT TO anon
  USING (bucket_id = 'experiment-attachments');
```

### 17.2 Upload from Browser

```javascript
// Upload a file to Supabase Storage
async function uploadAttachment(experimentId, file) {
  const sb = getSb();
  if (!sb) throw new Error('Supabase not available');

  const ext = file.name.split('.').pop() || 'bin';
  const path = `${experimentId}/${Date.now()}_${file.name}`;

  const { data, error } = await sb.storage
    .from('experiment-attachments')
    .upload(path, file, { contentType: file.type });

  if (error) throw error;

  const { data: urlData } = sb.storage
    .from('experiment-attachments')
    .getPublicUrl(path);

  return {
    name: file.name,
    url: urlData.publicUrl,
    type: file.type,
    size: file.size,
    path: path,
  };
}
```

---

## 18. Open Graph & Link Previews

### 18.1 The SPA Challenge

GitHub Pages SPAs cannot generate dynamic Open Graph tags because social media
crawlers do not execute JavaScript. Static OG tags in the HTML `<head>` apply
to all pages uniformly.

Source: https://web.dev/articles/social-discovery

### 18.2 Static OG Tags (Phase 1)

```html
<meta property="og:title" content="Flobratory - Experiment Manager" />
<meta property="og:description" content="Drosophila experiment lifecycle management for the lab" />
<meta property="og:type" content="website" />
<meta property="og:url" content="https://fkaempf.github.io/flobratory" />
<meta property="og:image" content="https://fkaempf.github.io/flobratory/og-image.png" />
```

---

## 19. ISA-Tab & FAIR Data Export

### 19.1 ISA-Tab Overview

The Investigation/Study/Assay (ISA) framework provides structured metadata for
scientific experiments. It maps directly to the Flobratory data model:

| ISA Concept | Flobratory Equivalent |
|---|---|
| Investigation | Group of experiments (e.g., all experiments for a project) |
| Study | Single experiment record |
| Assay | Flocroscope session or specific measurement |
| Source | Stock/Cross from Flomington |
| Sample | The prepared flies (maleCount + femaleCount) |
| Protocol | `protocol` and `stainProtocol` fields |
| Data File | `rawDataPath` reference |

Source: https://isa-specs.readthedocs.io/en/latest/isatab.html

### 19.2 ISA-Tab Export Functions

```javascript
// Export experiment as ISA-Tab files (i_*.txt, s_*.txt, a_*.txt)
function exportISATab(experiments, investigationTitle) {
  // i_investigation.txt
  const iFile = [
    'ONTOLOGY SOURCE REFERENCE',
    'Term Source Name\tOBI',
    'Term Source File\thttp://purl.obolibrary.org/obo/obi.owl',
    '',
    'INVESTIGATION',
    `Investigation Identifier\t${investigationTitle.replace(/\s/g, '_')}`,
    `Investigation Title\t${investigationTitle}`,
    `Investigation Description\tExported from Flobratory`,
    '',
  ].join('\n');

  // s_study.txt (one row per experiment)
  const sHeaders = [
    'Source Name', 'Characteristics[organism]', 'Characteristics[genotype]',
    'Protocol REF', 'Sample Name', 'Factor Value[experiment type]',
  ];
  const sRows = experiments.map(e => [
    e.sourceName || 'unknown',
    'Drosophila melanogaster',
    e.sourceName || '',
    e.protocol ? 'custom protocol' : '',
    `${e.id.slice(0,8)}_sample`,
    e.type,
  ].join('\t'));

  const sFile = [sHeaders.join('\t'), ...sRows].join('\n');

  return {
    'i_investigation.txt': iFile,
    's_study.txt': sFile,
  };
}
```

---

## 20. Persistent Identifiers (DOI, ARK)

### 20.1 Identifier Hierarchy

| Level | Identifier | Persistence | Cost |
|---|---|---|---|
| Internal | UUID (`experiments.id`) | App lifetime | Free |
| Short link | `?e=<8-char>` | App lifetime | Free |
| DOI (Zenodo) | `10.5281/zenodo.XXXXXXX` | Permanent | Free (via Zenodo) |
| ARK | `ark:/NNNNN/...` | Permanent | Free |

DOIs are minted when depositing to Zenodo (Phase 3). They resolve via `doi.org`
and are registered in DataCite.

Source: https://developers.zenodo.org/

---

## 21. Benchling & Other ELN Comparisons

### 21.1 What Benchling Does Differently

Benchling is a commercial ELN platform used by biotech companies. Key differences
from Flobratory:

| Feature | Benchling | Flobratory |
|---|---|---|
| **Hosting** | Cloud SaaS | GitHub Pages (free) |
| **Cost** | $$$$ (enterprise) | Free (open source) |
| **Registry** | Full entity registry (DNA, proteins, etc.) | Links to Flomington stocks/crosses |
| **Notebook** | Rich text entries with entity linking | Structured experiment records |
| **Schemas** | Configurable schemas per entity type | Fixed schema from PLAN.md |
| **API** | REST + Python SDK | Supabase PostgREST |
| **Compliance** | 21 CFR Part 11, GxP | None (research-only) |

Source: https://www.benchling.com/notebook
Source: https://docs.benchling.com/docs/registering-entities

### 21.2 What Flobratory Borrows

Flobratory borrows several patterns from Benchling:
- **Entity linking**: Inline chips that link to stocks/crosses (like Benchling's
  entity references in notebook entries)
- **Structured data**: Type-specific fields (antibodies for immunostain, etc.)
  rather than free-text-only entries
- **Tags/categories**: Reusable tag library with autocomplete

---

## 22. Galaxy Bioinformatics Integration

### 22.1 Galaxy Workflow API

Galaxy is an open-source bioinformatics platform. If the lab uses Galaxy for
analysis pipelines, Flobratory could invoke workflows via the REST API or
BioBlend Python library.

Source: https://bioblend.readthedocs.io/en/latest/api_docs/galaxy/docs.html

### 22.2 BioBlend Workflow Invocation

```python
# Example: Invoke a Galaxy workflow from a Flobratory-linked analysis script
from bioblend.galaxy import GalaxyInstance

gi = GalaxyInstance(url='https://usegalaxy.org', key='YOUR_API_KEY')

# Upload dataset
history = gi.histories.create_history(name='Flobratory experiment abc12345')
dataset = gi.tools.upload_file(
    'experiment_abc12345.json',
    history['id'],
    file_type='json',
)

# Invoke workflow
workflow_id = 'abc123...'
gi.workflows.invoke_workflow(
    workflow_id,
    inputs={'0': {'id': dataset['outputs'][0]['id'], 'src': 'hda'}},
    history_id=history['id'],
)
```

---

## 23. NexusLIMS-Inspired Session Architecture

### 23.1 NexusLIMS Pattern

NexusLIMS (NIST) automates metadata capture for shared-use electron microscopy.
Key design principles applicable to Flocroscope:

1. **Minimal user input**: Only "Start session" and "End session" buttons
2. **Automatic metadata harvest**: Config files, timestamps, file counts
3. **Session record construction**: Combines scheduling, config, and data info
4. **XML/JSON output**: Structured record for search and retrieval

Source: https://pmc.ncbi.nlm.nih.gov/articles/PMC8551308/
Source: https://github.com/usnistgov/NexusLIMS

### 23.2 Adaptation for Flocroscope

```
NexusLIMS Pattern           Flocroscope Adaptation
-------------------         ----------------------
Calendar reservation  -->   Flobratory experiment record (status: planned)
Start session button  -->   SessionTracker.start_session()
Instrument config     -->   VirtualRealityConfig YAML snapshot
Data collection       -->   Stimulus rendering loop (frame count, duration)
End session button    -->   SessionTracker.end_session()
XML record build      -->   Supabase session row + experiment link
Search/browse UI      -->   Flobratory session list on experiment detail
```

---

## 24. Experiment-Type-Specific Metadata

### 24.1 Optogenetics Metadata Fields

When `type = 'optogenetics'`, relevant metadata includes:

| Field | Description | Example |
|---|---|---|
| Activator | Optogenetic tool used | CsChrimson, Chrimson, ChR2 |
| Wavelength | LED/laser wavelength | 590 nm, 627 nm |
| Intensity | Light power | 50 mW/mm^2 |
| Pulse pattern | Stimulation protocol | 2ms pulses at 30Hz for 20s |
| Retinal | All-trans-retinal feeding | 0.5 mM ATR, 3 days on food |
| Driver line | GAL4/LexA driver | R57C10-GAL4, elav-GAL4 |

Source: https://pmc.ncbi.nlm.nih.gov/articles/PMC5887132/

### 24.2 Two-Photon Imaging Metadata Fields

When `type = '2p'` or `type = '2p+vr'`:

| Field | Description | Example |
|---|---|---|
| Indicator | Calcium indicator | GCaMP7f, GCaMP8m, jGCaMP8 |
| Excitation | Laser wavelength | 920 nm, 940 nm |
| Emission filter | Band-pass filter | 520/35 nm |
| Region | Brain region imaged | lobula plate, mushroom body |
| Frame rate | Imaging frame rate | 15 Hz, 30 Hz |
| Resolution | Pixel dimensions | 512x512, 256x256 |
| Z-planes | Number of optical slices | 10 planes, 2 um spacing |
| Objective | Microscope objective | 40x/0.8 NA water immersion |

Source: https://www.nature.com/articles/nmeth.1468

### 24.3 Immunostain Metadata Fields

When `type = 'immunostain'`:

| Field | Description | Example |
|---|---|---|
| Primary antibodies | Array of {name, host, dilution, target} | [{name: "nc82", host: "mouse", dilution: "1:20", target: "Bruchpilot"}] |
| Secondary antibodies | Fluorescent secondaries | [{name: "Alexa 488 anti-mouse", dilution: "1:500"}] |
| Fixation | Fixation protocol | 4% PFA, 20 min at RT |
| Mounting | Mounting medium | Vectashield, DPX |
| Microscope | Confocal system | Zeiss LSM 880, Leica SP8 |

These fields map to the existing `antibodies` JSONB field and `stainProtocol`
text field in the experiment schema.

---

## 25. API Design for Future Extensibility

### 25.1 PostgREST as API

Any tool can query Flobratory data via Supabase's PostgREST interface:

```
# List all complete optogenetics experiments
GET https://rawkyzzqyvizrglanyzi.supabase.co/rest/v1/experiments
  ?select=id,title,type,status,date,source_id,source_name,raw_data_path
  &status=eq.complete
  &type=eq.optogenetics
  &order=date.desc
  &apikey=sb_publishable_yfVKfIlgBL9OsTW3uDgx8A_zBkjFyys

# Get experiments for a specific source
GET .../rest/v1/experiments
  ?source_id=eq.abc123-def456-...
  &order=date.desc
  &apikey=...

# Full-text search via RPC
POST .../rest/v1/rpc/search_experiments
  Body: { "query": "GCaMP", "max_results": 20 }
  Headers: { apikey: ... }
```

### 25.2 Python Analysis Script Integration

```python
# analysis_pipeline.py
# Example: batch-fetch all completed 2p experiments and process their data

from supabase import create_client
from pathlib import Path

SUPABASE_URL = "https://rawkyzzqyvizrglanyzi.supabase.co"
SUPABASE_KEY = "sb_publishable_yfVKfIlgBL9OsTW3uDgx8A_zBkjFyys"

sb = create_client(SUPABASE_URL, SUPABASE_KEY)

# Fetch all complete 2-photon experiments
result = sb.table("experiments") \
    .select("id, title, raw_data_path, source_name, date, owner") \
    .eq("status", "complete") \
    .eq("type", "2p") \
    .gte("date", "2026-01-01") \
    .order("date", desc=True) \
    .execute()

for exp in result.data:
    path = Path(exp["raw_data_path"])
    if path.exists():
        tif_files = list(path.glob("*.tif"))
        print(f"Processing: {exp['title']} ({len(tif_files)} TIF files)")
        # ... run analysis pipeline ...
    else:
        print(f"WARNING: Path not found for {exp['title']}: {exp['raw_data_path']}")

# Update experiment with analysis results
sb.table("experiments").update({
    "notes": "Analysis complete. DF/F traces extracted.",
    "updated_at": "now()",
    "updated_by": "analysis_script",
}).eq("id", result.data[0]["id"]).execute()
```

---

## 26. Error Handling for Every Integration Point

### 26.1 Complete Error Matrix

| # | Integration | Error Scenario | Detection | User-Facing Response | Recovery Strategy |
|---|---|---|---|---|---|
| 1 | Supabase (all) | Network offline | `fetch` throws `TypeError` | "Working offline -- changes saved locally" | localStorage fallback; queue for sync |
| 2 | Supabase (all) | Invalid credentials | HTTP 401 | "Supabase auth failed -- check Settings" | Prompt re-entry in Settings |
| 3 | Supabase (all) | Table doesn't exist | HTTP 404 or `relation does not exist` | "Database table missing. Run setup." | Show SQL setup instructions |
| 4 | Supabase (all) | Rate limited | HTTP 429 | "Too many requests. Retrying..." | Exponential backoff: 1s, 2s, 4s, 8s |
| 5 | Supabase (all) | Server error | HTTP 500 | "Server error. Retrying..." | Retry 3x then fall back to localStorage |
| 6 | Source picker | No stocks in DB | Empty result set | "No stocks found. Add stocks in Flomington first." | Show link to Flomington |
| 7 | Source picker | Supabase + localStorage both empty | Both return `[]` | "Cannot load sources. Enter source name manually." | Enable manual text input |
| 8 | Source picker | Supabase timeout | `AbortSignal.timeout` | "Loading sources..." with spinner, then fallback | Fall back to localStorage after 5s |
| 9 | FlyBase lookup | API down / timeout | `fetch` fails or timeout | "FlyBase unavailable" | Show manual FlyBase link instead |
| 10 | FlyBase lookup | Rate limited (>3/sec) | HTTP 429 or ban | "FlyBase rate limit -- waiting..." | Queue with 350ms spacing |
| 11 | FlyBase lookup | CORS proxy down | Proxy returns error | "Cannot reach FlyBase through proxy" | Try direct fetch; if fails, show link |
| 12 | FlyBase lookup | Invalid FBgn ID | HTTP 404 | "Gene not found in FlyBase" | Clear enrichment, keep link |
| 13 | BDSC lookup | Page scraping fails | Regex returns null | "Could not parse BDSC page" | Show direct BDSC link |
| 14 | BDSC lookup | CORS proxy down | `fetch` fails | "BDSC lookup unavailable" | Show direct BDSC link |
| 15 | BDSC lookup | Stock not found | HTTP 404 | "BDSC stock not found" | Clear enrichment badge |
| 16 | LMB path | Invalid UNC format | Validation function | Inline error: "Path must start with //" | Show format hint |
| 17 | LMB path | No date in path | Convention checker | Warning: "Path missing date" | Suggestion button |
| 18 | LMB path | Cannot verify existence | Browser limitation | Info: "Path cannot be verified from browser" | Soft warning only |
| 19 | Flocroscope session | Table missing | HTTP 404 | "Session tracking not set up yet" | Fall back to text field |
| 20 | Flocroscope Python | supabase-py not installed | `ImportError` caught | Console: "supabase-py not installed" | Session runs; no tracking |
| 21 | Flocroscope Python | Supabase unreachable | `ConnectionError` | Console warning | Session runs normally; data lost |
| 22 | Flocroscope Python | Insert fails | `APIError` | Console warning | Session continues; retry on end |
| 23 | Realtime | WebSocket disconnect | `subscribe` status `CLOSED` | "Reconnecting..." indicator | Auto-reconnect (built-in) |
| 24 | Realtime | Channel error | `subscribe` status `CHANNEL_ERROR` | "Sync error. Refresh to retry." | Manual page refresh |
| 25 | Deep link | Experiment not found | `find()` returns null | "Experiment not found" toast | Stay on list view |
| 26 | Deep link | Prefix matches 0 | `startsWith()` returns no match | "No experiment matches this ID" | Stay on list view |
| 27 | Deep link | Invalid type filter | Not in valid types array | "Unknown experiment type: X" toast | Ignore filter |
| 28 | QR scan | QR data malformed | URL parsing fails | "Invalid QR code" | Show manual entry |
| 29 | QR scan | Prefix matches multiple | Multiple `startsWith` matches | Use first match (by createdAt) | Show disambiguation if >1 |
| 30 | Zenodo deposit | Auth token invalid | HTTP 401 | "Zenodo token invalid or expired" | Prompt for new token |
| 31 | Zenodo deposit | Upload fails | HTTP 400/500 | "Upload failed. Try again." | Retry; don't publish partial |
| 32 | Zenodo deposit | Publish fails | HTTP error on publish | "Publish failed. Draft saved." | Manual publish via Zenodo UI |
| 33 | Storage upload | File too large | HTTP 413 | "File too large (max 50MB)" | Suggest compression |
| 34 | Storage upload | Bucket missing | HTTP 404 | "Storage not configured" | Show setup instructions |
| 35 | Edit history | Array exceeds 50 entries | Length check | Silently trim oldest entries | Append-only, cap at 50 |

### 26.2 Error Handling Utilities

```javascript
// Retry with exponential backoff
async function withRetry(fn, { maxRetries = 3, baseDelay = 1000 } = {}) {
  let lastError;
  for (let i = 0; i <= maxRetries; i++) {
    try {
      return await fn();
    } catch (err) {
      lastError = err;
      if (i < maxRetries) {
        const delay = baseDelay * Math.pow(2, i);
        await new Promise(r => setTimeout(r, delay));
      }
    }
  }
  throw lastError;
}

// Timeout wrapper
function withTimeout(promise, ms = 5000) {
  return Promise.race([
    promise,
    new Promise((_, reject) =>
      setTimeout(() => reject(new Error(`Timeout after ${ms}ms`)), ms)
    ),
  ]);
}

// Supabase operation with error classification
async function safeSupabaseOp(operation, fallback = null) {
  try {
    const result = await withTimeout(operation(), 10000);
    if (result.error) {
      console.warn('Supabase error:', result.error.message);
      return fallback;
    }
    return result.data;
  } catch (err) {
    if (err.message?.includes('Timeout')) {
      console.warn('Supabase timeout');
    } else if (err instanceof TypeError) {
      console.warn('Network error (offline?)');
    } else {
      console.warn('Supabase operation failed:', err);
    }
    return fallback;
  }
}
```

### 26.3 Python Error Handling (Flocroscope)

```python
# Error handling patterns for supabase-py
import time
import logging

logger = logging.getLogger(__name__)

def safe_supabase_insert(sb, table: str, data: dict, max_retries: int = 3):
    """Insert with retry and exponential backoff."""
    for attempt in range(max_retries):
        try:
            result = sb.table(table).insert(data).execute()
            return result.data
        except Exception as e:
            wait = 2 ** attempt
            logger.warning(
                f"Supabase insert failed (attempt {attempt + 1}/{max_retries}): {e}. "
                f"Retrying in {wait}s..."
            )
            if attempt < max_retries - 1:
                time.sleep(wait)
            else:
                logger.error(f"Supabase insert failed after {max_retries} attempts")
                raise

def safe_supabase_update(sb, table: str, data: dict, match_col: str, match_val: str):
    """Update with error logging (no retry -- updates are idempotent)."""
    try:
        result = sb.table(table).update(data).eq(match_col, match_val).execute()
        return result.data
    except Exception as e:
        logger.warning(f"Supabase update failed: {e}")
        return None
```

---

## 27. Research Sources

### FlyBase & Drosophila Databases
- https://flybase.github.io/ -- FlyBase Developer Docs
- https://flybase.github.io/docs/api/ -- API Overview
- https://flybase.github.io/api/swagger-ui/ -- Swagger UI
- https://wiki.flybase.org/wiki/FlyBase:Gene_Report -- Gene Report structure
- https://wiki.flybase.org/wiki/FlyBase:Gene_Snapshots -- Gene Snapshots
- https://flybase.github.io/docs/chado/ -- Chado database schema
- https://flybase.org/commentaries/2024_08/ecitizenry.html -- Rate limits
- https://bdsc.indiana.edu/ -- BDSC Homepage
- https://bdsc.indiana.edu/stocks/stockdata.html -- BDSC CSV downloads
- https://pmc.ncbi.nlm.nih.gov/articles/PMC5107610/ -- Using FlyBase guide
- https://pmc.ncbi.nlm.nih.gov/articles/PMC11275189/ -- BDSC + FlyBase for research
- https://www.viennabiocenter.org/vbcf/vienna-drosophila-resource-center/ -- VDRC
- https://bioregistry.io/vdrc -- VDRC identifier registry

### Scientific Tool Ecosystems
- https://omero.readthedocs.io/en/stable/developers/json-api.html -- OMERO JSON API
- https://docs.openmicroscopy.org/omero/5.6.0/developers/json-api.html -- OMERO 5.6 API
- https://docs.galaxyproject.org/en/master/api_doc.html -- Galaxy API
- https://bioblend.readthedocs.io/en/latest/api_docs/galaxy/docs.html -- BioBlend
- https://github.com/usnistgov/NexusLIMS -- NexusLIMS source
- https://pmc.ncbi.nlm.nih.gov/articles/PMC8551308/ -- NexusLIMS paper
- https://pages.nist.gov/NexusLIMS/ -- NexusLIMS docs
- https://docs.benchling.com/docs/registering-entities -- Benchling entity linking
- https://www.benchling.com/notebook -- Benchling ELN overview

### Supabase & Architecture
- https://supabase.com/docs/reference/python/introduction -- Python client
- https://supabase.com/docs/reference/python/insert -- Insert operations
- https://supabase.com/docs/reference/python/update -- Update operations
- https://github.com/supabase/supabase-py -- Python client source
- https://github.com/supabase/realtime-py -- Python realtime source
- https://supabase.com/docs/guides/realtime/postgres-changes -- Realtime subscriptions
- https://supabase.com/docs/reference/javascript/subscribe -- JS channel API
- https://supabase.com/docs/guides/database/webhooks -- Database webhooks
- https://github.com/supabase/pg_net -- pg_net extension
- https://supabase.com/docs/guides/functions -- Edge Functions
- https://supabase.com/docs/guides/functions/cors -- Edge Function CORS
- https://supabase.com/docs/reference/javascript/storage-from-upload -- Storage upload
- https://supabase.com/docs/reference/javascript/storage-from-createsigneduploadurl -- Signed URLs
- https://github.com/orgs/supabase/discussions/38048 -- Multi-app shared DB
- https://github.com/supabase/supabase-py/issues/487 -- Python timeout issues

### Deep Linking & SPA Routing
- https://github.com/rafgraph/spa-github-pages -- SPA routing workaround
- https://github.com/orgs/community/discussions/64096 -- GH Pages SPA limitations

### QR Codes & Lab Labeling
- https://pmc.ncbi.nlm.nih.gov/articles/PMC10079063/ -- QR codes in academia
- https://computype.com/blog/laboratory-barcodes-guide/ -- Lab barcode standards
- https://www.qrcode.com/en/about/version.html -- QR code capacity by version

### Data Repositories
- https://developers.zenodo.org/ -- Zenodo REST API
- https://docs.figshare.com/ -- Figshare API v2

### Data Provenance & FAIR
- https://www.w3.org/submissions/prov-json/ -- PROV-JSON specification
- https://www.w3.org/2001/sw/wiki/PROV-FAQ -- PROV FAQ
- https://isa-specs.readthedocs.io/en/latest/isatab.html -- ISA-Tab specification
- https://isa-tools.org/index.html -- ISA tools
- https://fairplus.github.io/the-fair-cookbook/content/recipes/reusability/provenance.html -- FAIR provenance

### Network Paths & Clipboard
- https://learn.microsoft.com/en-us/answers/questions/1233970/ -- UNC paths in web apps
- https://developer.mozilla.org/en-US/docs/Web/API/Clipboard -- Clipboard API

### Neuroscience & Imaging
- https://www.nature.com/articles/nmeth.1468 -- Two-photon calcium imaging protocol
- https://pmc.ncbi.nlm.nih.gov/articles/PMC5887132/ -- Functional Imaging & Optogenetics in Drosophila
- http://flybase.org/reports/FBto0000558.html -- CsChrimson tool report

### Persistent Identifiers
- https://project-thor.readme.io/docs/project-glossary -- DOI/Handle/ARK glossary
- https://arks.org/about/comparing-arks-and-other-identifiers/ -- ARK comparison

### Offline-First & Sync
- https://www.powersync.com/blog/offline-first-apps-made-simple-supabase-powersync -- PowerSync
- https://rxdb.info/replication-supabase.html -- RxDB Supabase replication

---

## 28. Implementation Priority

### Phase 1 (Ship with Flobratory v1)

- [ ] Deep link handler (`?exp=`, `?e=`, `?source=`, `?new`, `?type`, `?tag`, `?owner`, `?status`)
- [ ] Source picker: Supabase query on `stocks` and `crosses` tables
- [ ] Source picker: localStorage fallback reading `flo-stocks` and `flo-crosses`
- [ ] Source display chip with Flomington deep link
- [ ] External link badges (BDSC, FlyBase, Janelia, NeuronBridge) -- URL generation only
- [ ] Raw data path input with format validation, convention warnings, copy button
- [ ] Path suggestion from experiment metadata
- [ ] Flocroscope session as free-text field with format hint
- [ ] Experiment label printing with QR codes (Avery L7161, 8-char prefix)
- [ ] Denormalized `sourceName` on experiments
- [ ] JSON and CSV export
- [ ] Static Open Graph meta tags
- [ ] `EXPERIMENT_FIELD_MAP` with `toSnake`/`toCamel` conversion
- [ ] Supabase push/pull for experiments and tags
- [ ] localStorage-first sync with debounced push
- [ ] Error handling with graceful degradation (4 levels)

### Phase 2 (After v1 ships)

- [ ] Flomington: experiment count badges on stocks/crosses
- [ ] Flomington: "View in Flobratory" and "New experiment in Flobratory" links
- [ ] Flocroscope: `flocroscope_sessions` table (SQL)
- [ ] Flocroscope: `SessionTracker` Python class with start/end/abort/link
- [ ] Flocroscope: data path validation from rig computer
- [ ] Flobratory: session picker UI with live status indicator
- [ ] Flobratory: Realtime sync (postgres_changes for experiments, tags, sessions)
- [ ] Supabase: RPC functions (`get_experiment_with_source`, `get_experiment_counts`, `search_experiments`)
- [ ] Supabase Edge Function: FlyBase CORS proxy (`flybase-proxy`)
- [ ] Supabase Storage: `experiment-attachments` bucket
- [ ] FlyBase API enrichment (gene snapshot tooltip)
- [ ] Source staleness detection (renamed/deleted stocks)
- [ ] BDSC CSV cache in Supabase Storage
- [ ] LWW conflict resolution for multi-device sync

### Phase 3 (Future)

- [ ] Zenodo deposit with DOI minting
- [ ] Figshare deposit
- [ ] ISA-Tab export for FAIR compliance
- [ ] PROV-JSON provenance export
- [ ] Supabase database webhooks (Slack/Teams notifications on experiment complete)
- [ ] Edge Function webhook handler (rich Slack blocks)
- [ ] OMERO integration (thumbnail URLs, iViewer links)
- [ ] Galaxy workflow invocation (via BioBlend)
- [ ] Experiment-type-specific metadata panels (optogenetics, 2p, immunostain)
- [ ] Analysis script integration examples (Python batch processing)
- [ ] Data provenance graph visualization
- [ ] Async Realtime listener in Flocroscope (Python)
