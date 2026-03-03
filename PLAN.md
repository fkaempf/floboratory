# Flobratory -- Definitive Implementation Plan

> Synthesized from 10 research reports (25,931 lines) covering competitive analysis of 13 tools, UX/workflow design, data architecture, visualization, collaboration/audit, integration patterns, and database performance benchmarks.

---

## 1. Executive Summary

Flobratory is the experiment manager in the lab tool suite. Flomington manages fly stocks and crosses. Flocroscope manages rig/stimulus sessions. Flobratory bridges the gap: it tracks which flies went into which experiment, what was done to them, what the results were, and where the raw data lives.

**Problem**: Experiment metadata is scattered across notebooks, file names, and memory. No structured record links Flomington stocks/crosses to raw data on the LMB server.

**Solution**: A standalone web app where each experiment session is a first-class record linking back to Flomington stocks/crosses and forward to raw data. Every experiment has a type, a status, a source genotype, protocol steps, notes, attachments, and a complete edit history.

**Competitive advantage**: Simplicity. Benchling has an NPS of -16 (54% detractors) and costs $5K--7K/user/year. RSpace requires server administration. SciNote's rigid 3-tier hierarchy frustrates users. Flobratory is free, offline-first, zero-install, and purpose-built for a Drosophila neuroscience lab.

**Key design principles** (distilled from analysis of 13 tools):

1. **Offline-first, sync-second** -- localStorage is primary; Supabase is the cloud backup
2. **Type-driven progressive disclosure** -- selecting an experiment type reveals only the relevant fields
3. **Flat over nested** -- no folders or project hierarchy; powerful filtering replaces nesting
4. **Auto-save always** -- no save button; changes persist immediately with a 1500 ms debounce to Supabase
5. **One file, zero tooling** -- single HTML file, CDN-loaded, no npm, no build step
6. **Shared vocabulary** -- the tag library and antibody catalog are team resources, not per-user
7. **Deep-link everything** -- every experiment, filter, and source is addressable via URL parameters

---

## 2. Architecture

### Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| Frontend | React 18 + Tailwind CSS via CDN | Matches Flomington; single-file; Babel standalone compiles JSX in-browser in ~200--500 ms for 3--5 users |
| Backend | Supabase PostgreSQL (shared project) | Same Supabase instance as Flomington; free tier: 500 MB / 10 GB bandwidth / 200 concurrent connections |
| Local storage | localStorage via `useLS` hook | Synchronous, simple, ~5 MB limit provides 3--5 years at ~1 MB/year growth |
| Encryption | StatiCrypt | Same password as Flomington; `--remember 30` for 30-day sessions |
| Hosting | GitHub Pages | `github.com/fkaempf/flobratory` at `fkaempf.github.io/flobratory` |
| Charts | Plotly.js basic bundle via CDN (~215 KB gzip) | Scientific pedigree; declarative JSON API; built-in zoom/pan/export |
| Z-stack viewer | Custom HTML5 Canvas (~40 lines) | Zero dependencies; channel compositing via `globalCompositeOperation` |

### File Structure

```text
flobratory/
  src/
    index.html          # THE app (single file, ~3000-4000 lines)
  PLAN.md               # This document
  research/             # Research reports (reference only, not deployed)
```

### Single-File Section Organization

Matches Flomington layout:

```text
Section                         Approx Lines   Purpose
------                          ------------   -------
[1]  HTML HEAD + CDN + CSS      1-400          CSS variables, .card glassmorphism,
                                               .badge, .banner-*, .bottom-nav pill,
                                               .section-header, keyframes, noise
                                               texture overlay, grainient shader,
                                               CDN imports (React, Babel, Tailwind,
                                               Supabase, Plotly)
[2]  CONSTANTS & CONFIG         400-500        USERS, TEMPS, TYPE_CONFIG, field
                                               maps, colors
[3]  UTILITY FUNCTIONS          500-650        uid, today, fmt, dFromNow, addDays,
                                               toSnake, toCamel, debounce, deepEqual
[4]  HOOKS                      650-750        useLS (identical to Flomington),
                                               useToast
[5]  SUPABASE LAYER             750-950        getSb, pull, push, delete, audit,
                                               realtime
[6]  SYNC ENGINE                950-1100       merge, offline queue, subscribe
[7]  UI PRIMITIVES              1100-1400      Btn (v=p/s/d/g/ok), Inp, Txt, Field,
                                               Modal (glassmorphism), Confirm,
                                               Toasts, PinLock, Pill/Badge, Lightbox
[8]  FEATURE COMPONENTS         1400-2800      ExperimentList, Editor, FilterBar,
                                               KanbanBoard, Dashboard, Settings
[9]  BACKGROUND EFFECTS         2800-3100      Grainient (WebGL2 shader), particles
[10] APP SHELL                  3100-3400      App component (useState + useLS
                                               state), header, bottom nav pill,
                                               tab routing
[11] RENDER                     3400-3410      ReactDOM.createRoot(...).render(...)
[12] HTML FOOTER                3410-3420      Closing tags
```

### CDN Dependencies

```html
<!-- React 18 (production) -->
<script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
<script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>

<!-- Babel standalone (JSX compilation) -->
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

<!-- Tailwind CSS -->
<script src="https://cdn.tailwindcss.com"></script>

<!-- Supabase client -->
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

<!-- Plotly.js basic bundle (charts) -->
<script src="https://cdn.plot.ly/plotly-basic-2.35.2.min.js"></script>
```

### Supabase Configuration

```javascript
// Shared with Flomington -- same project, same credentials
const SUPABASE_URL = 'https://rawkyzzqyvizrglanyzi.supabase.co';
// Anon key loaded from localStorage override or hardcoded default
// Keys: flo-sb-url, flo-sb-key (shared localStorage with Flomington on same origin)
```

---

## 3. Data Model

### Design Decisions

The two data architecture reports disagreed on several points. The table below records the definitive decisions with rationale:

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Table prefix | `flab_` | Required -- shared Supabase with Flomington (`flo_` prefix). Prevents name collisions. |
| Primary key type | `uuid` via `gen_random_uuid()` | Standard PostgreSQL pattern; works with Supabase RLS; avoids text PK collision risks. |
| Tags storage | `text[]` array on experiments | `text[]` with GIN index is 7x faster than a junction table JOIN (see database-architecture.md benchmarks). Simple to query with `@>`. |
| Antibodies storage | `jsonb` array on experiments | Structured metadata (name, host, dilution, target) fits JSONB naturally. Small cardinality (2--5 per experiment). |
| Sources | Single source per experiment | Multi-source is rare in practice. A source is a Flomington stock or cross. |
| Audit trail | Separate `flab_audit_log` table (server-only) | Queryable, unlimited history, atomic INSERTs, no localStorage bloat. Trigger-based for automatic capture. |
| Edit history on row | Removed | Replaced entirely by `flab_audit_log`. Fetched on-demand when user expands "Edit History." |
| Soft deletes | `deleted_at` column | Required for offline sync. Records stay in localStorage for 30 days after deletion. |
| Type-specific fields | `metadata` JSONB column | Extensible per-type config without schema migration. |

### SQL Schema

```sql
-- ============================================================
-- FLOBRATORY SCHEMA
-- Run in Supabase SQL editor (shared project with Flomington)
-- ============================================================

-- Timestamp trigger (reusable)
CREATE OR REPLACE FUNCTION flab_update_timestamp()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- ============================================================
-- EXPERIMENTS (core table)
-- ============================================================
CREATE TABLE flab_experiments (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  title         text NOT NULL DEFAULT '',
  type          text NOT NULL DEFAULT 'other'
                  CHECK (type IN (
                    'optogenetics', '2p', '2p+vr', 'behavior',
                    'flydisco', 'vr', 'dissection', 'immunostain', 'other'
                  )),
  status        text NOT NULL DEFAULT 'planned'
                  CHECK (status IN (
                    'planned', 'in-progress', 'needs-review',
                    'complete', 'abandoned'
                  )),
  date          date DEFAULT CURRENT_DATE,
  owner         text NOT NULL DEFAULT '',

  -- Source link (to Flomington stock or cross)
  source_type   text CHECK (source_type IN ('stock', 'cross')),
  source_id     text,              -- Flomington stock/cross UUID
  source_name   text DEFAULT '',   -- Denormalized display name

  -- Fly counts
  male_count    int,
  female_count  int,

  -- Protocol and notes
  protocol      text DEFAULT '',
  notes         text DEFAULT '',

  -- Immunostain-specific
  antibodies    jsonb DEFAULT '[]'::jsonb,
    -- [{name, host, dilution, target}]
  stain_protocol text DEFAULT '',

  -- Data references
  raw_data_path   text DEFAULT '',   -- LMB server path
  flocroscope_ref text DEFAULT '',   -- Flocroscope session ID

  -- Attachments (URLs, not file uploads)
  z_stack_preview jsonb,             -- {url, slices, channels[]}
  summary_plots   jsonb DEFAULT '[]'::jsonb,
    -- [{url, caption, plotType}]
  attachments     jsonb DEFAULT '[]'::jsonb,
    -- [{name, url, type}]

  -- Flexible type-specific metadata
  metadata      jsonb DEFAULT '{}'::jsonb,
    -- Optogenetics: {lightSource, intensity, pulsePattern, retinalConcentration}
    -- 2P:          {laserWavelength, laserPower, objective, scanRate, zPlanes, regionOfInterest}
    -- Behavior:    {arenaType, temperature, trialDuration, numTrials, stimulus}
    -- VR:          {arenaType, stimulusProtocol, ballTracking}

  -- Tags (text array with GIN index)
  tags          text[] DEFAULT '{}',

  -- Review/approval metadata
  reviewed_by   text,
  reviewed_at   timestamptz,
  locked_at     timestamptz,
  locked_by     text,

  -- Timestamps and tracking
  created_at    timestamptz NOT NULL DEFAULT now(),
  updated_at    timestamptz NOT NULL DEFAULT now(),
  updated_by    text DEFAULT '',
  deleted_at    timestamptz DEFAULT NULL
);

-- Indexes
CREATE INDEX idx_flab_exp_type       ON flab_experiments(type);
CREATE INDEX idx_flab_exp_status     ON flab_experiments(status);
CREATE INDEX idx_flab_exp_owner      ON flab_experiments(owner);
CREATE INDEX idx_flab_exp_date       ON flab_experiments(date);
CREATE INDEX idx_flab_exp_source     ON flab_experiments(source_id);
CREATE INDEX idx_flab_exp_tags       ON flab_experiments USING GIN(tags);
CREATE INDEX idx_flab_exp_antibodies ON flab_experiments USING GIN(antibodies);
CREATE INDEX idx_flab_exp_deleted    ON flab_experiments(deleted_at)
  WHERE deleted_at IS NOT NULL;
CREATE INDEX idx_flab_exp_updated    ON flab_experiments(updated_at);

-- Auto-update timestamp
CREATE TRIGGER flab_experiments_updated_at
  BEFORE UPDATE ON flab_experiments
  FOR EACH ROW EXECUTE FUNCTION flab_update_timestamp();

-- ============================================================
-- TAGS (shared tag library for autocomplete)
-- ============================================================
CREATE TABLE flab_tags (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name        text NOT NULL UNIQUE,
  category    text NOT NULL DEFAULT 'general'
                CHECK (category IN (
                  'general', 'antibody', 'protocol', 'anatomy', 'custom'
                )),
  color       text DEFAULT '#71717a',  -- zinc-500 default
  metadata    jsonb DEFAULT '{}'::jsonb,
    -- For antibodies: {host, dilution, target}
    -- For anatomy:    {fbbt_id, parent_region}
  usage_count int NOT NULL DEFAULT 0,
  created_by  text DEFAULT '',
  created_at  timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX idx_flab_tags_name     ON flab_tags(name);
CREATE INDEX idx_flab_tags_category ON flab_tags(category);
CREATE INDEX idx_flab_tags_usage    ON flab_tags(usage_count DESC);

-- ============================================================
-- AUDIT LOG (server-only, trigger-populated)
-- ============================================================
CREATE TABLE flab_audit_log (
  id             bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  table_name     text NOT NULL,
  record_id      uuid NOT NULL,
  operation      text NOT NULL CHECK (operation IN ('INSERT', 'UPDATE', 'DELETE')),
  user_name      text DEFAULT '',
  changed_fields jsonb,
    -- For UPDATE: {field: {old: val, new: val}, ...}
    -- For INSERT: null (full record in new_data)
    -- For DELETE: null (full record in old_data)
  old_data       jsonb,
  new_data       jsonb,
  created_at     timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX idx_flab_audit_record  ON flab_audit_log(record_id);
CREATE INDEX idx_flab_audit_created ON flab_audit_log(created_at);
CREATE INDEX idx_flab_audit_user    ON flab_audit_log(user_name);

-- Audit trigger function
CREATE OR REPLACE FUNCTION flab_audit_trigger()
RETURNS TRIGGER AS $$
DECLARE
  changed jsonb := '{}'::jsonb;
  col text;
BEGIN
  IF TG_OP = 'UPDATE' THEN
    -- Compute field-level diff
    FOR col IN SELECT column_name FROM information_schema.columns
      WHERE table_name = TG_TABLE_NAME AND table_schema = TG_TABLE_SCHEMA
    LOOP
      IF to_jsonb(NEW) -> col IS DISTINCT FROM to_jsonb(OLD) -> col THEN
        changed := changed || jsonb_build_object(
          col, jsonb_build_object(
            'old', to_jsonb(OLD) -> col,
            'new', to_jsonb(NEW) -> col
          )
        );
      END IF;
    END LOOP;

    -- Skip if only updated_at changed (auto-trigger noise)
    IF changed - 'updated_at' = '{}'::jsonb THEN
      RETURN NEW;
    END IF;

    INSERT INTO flab_audit_log
      (table_name, record_id, operation, user_name, changed_fields, old_data, new_data)
    VALUES
      (TG_TABLE_NAME, NEW.id, 'UPDATE',
       COALESCE(NEW.updated_by, ''), changed, to_jsonb(OLD), to_jsonb(NEW));

  ELSIF TG_OP = 'INSERT' THEN
    INSERT INTO flab_audit_log
      (table_name, record_id, operation, user_name, new_data)
    VALUES
      (TG_TABLE_NAME, NEW.id, 'INSERT',
       COALESCE(NEW.owner, NEW.created_by, ''), to_jsonb(NEW));

  ELSIF TG_OP = 'DELETE' THEN
    INSERT INTO flab_audit_log
      (table_name, record_id, operation, old_data)
    VALUES
      (TG_TABLE_NAME, OLD.id, 'DELETE', to_jsonb(OLD));
  END IF;

  RETURN COALESCE(NEW, OLD);
END;
$$ LANGUAGE plpgsql;

-- Attach audit trigger
CREATE TRIGGER flab_experiments_audit
  AFTER INSERT OR UPDATE OR DELETE ON flab_experiments
  FOR EACH ROW EXECUTE FUNCTION flab_audit_trigger();

-- ============================================================
-- ROW LEVEL SECURITY
-- Pattern: Enable RLS, grant full anon access (auth via StatiCrypt)
-- ============================================================
ALTER TABLE flab_experiments ENABLE ROW LEVEL SECURITY;
ALTER TABLE flab_tags        ENABLE ROW LEVEL SECURITY;
ALTER TABLE flab_audit_log   ENABLE ROW LEVEL SECURITY;

CREATE POLICY "flab_anon_experiments" ON flab_experiments
  FOR ALL TO anon USING (true) WITH CHECK (true);

CREATE POLICY "flab_anon_tags" ON flab_tags
  FOR ALL TO anon USING (true) WITH CHECK (true);

CREATE POLICY "flab_anon_audit_read" ON flab_audit_log
  FOR SELECT TO anon USING (true);

CREATE POLICY "flab_anon_audit_insert" ON flab_audit_log
  FOR INSERT TO anon WITH CHECK (true);

-- Enable realtime
ALTER PUBLICATION supabase_realtime ADD TABLE flab_experiments;
ALTER PUBLICATION supabase_realtime ADD TABLE flab_tags;
```

### JSONB Metadata Schemas by Type

**Optogenetics** (`metadata` column):

```json
{
  "lightSource": "617nm LED",
  "intensity": "5 mW/mm2",
  "pulsePattern": "10Hz, 50ms on, 50ms off",
  "retinalConcentration": "100uM",
  "expressionSystem": "UAS-CsChrimson"
}
```

**Two-Photon** (`metadata` column):

```json
{
  "laserWavelength": "920nm",
  "laserPower": "15 mW",
  "objective": "25x/1.05 Nikon",
  "scanRate": "30 Hz",
  "zPlanes": 5,
  "regionOfInterest": "fan-shaped body"
}
```

**Behavior / FlyDisco** (`metadata` column):

```json
{
  "arenaType": "FlyDisco",
  "temperature": "25C",
  "trialDuration": "300s",
  "numTrials": 3,
  "stimulus": "looming disc, 20deg/s"
}
```

**Antibodies** (`antibodies` column -- immunostain/dissection):

```json
[
  {"name": "anti-GFP", "host": "rabbit", "dilution": "1:500", "target": "GFP"},
  {"name": "nc82", "host": "mouse", "dilution": "1:100", "target": "Bruchpilot"}
]
```

### Field Map (camelCase JS to snake_case SQL)

```javascript
const EXP_FIELDS = {
  id: 'id', title: 'title', type: 'type', status: 'status',
  date: 'date', owner: 'owner',
  sourceType: 'source_type', sourceId: 'source_id', sourceName: 'source_name',
  maleCount: 'male_count', femaleCount: 'female_count',
  protocol: 'protocol', notes: 'notes',
  antibodies: 'antibodies', stainProtocol: 'stain_protocol',
  rawDataPath: 'raw_data_path', flocroscopeRef: 'flocroscope_ref',
  zStackPreview: 'z_stack_preview', summaryPlots: 'summary_plots',
  attachments: 'attachments', metadata: 'metadata', tags: 'tags',
  reviewedBy: 'reviewed_by', reviewedAt: 'reviewed_at',
  lockedAt: 'locked_at', lockedBy: 'locked_by',
  createdAt: 'created_at', updatedAt: 'updated_at',
  updatedBy: 'updated_by', deletedAt: 'deleted_at',
};

const TAG_FIELDS = {
  id: 'id', name: 'name', category: 'category', color: 'color',
  metadata: 'metadata', usageCount: 'usage_count',
  createdBy: 'created_by', createdAt: 'created_at',
};
```

### localStorage Keys

| Key | Contents | Estimated Size |
|-----|----------|----------------|
| `flab-experiments` | Array of experiment objects | ~2 KB/record |
| `flab-tags` | Array of tag objects | ~0.2 KB/record |
| `flab-user` | Current user name | ~20 bytes |
| `flo-sb-url` | Supabase URL override (shared with Flomington) | ~60 bytes |
| `flo-sb-key` | Supabase key override (shared with Flomington) | ~80 bytes |
| `flo-stocks` | Flomington stocks cache (read-only by Flobratory) | varies |
| `flo-crosses` | Flomington crosses cache (read-only by Flobratory) | varies |
| `flo-user` | Flomington user (shared, Flobratory reads this) | ~20 bytes |

### Sync Strategy

**Algorithm**: Last-Write-Wins (LWW) by `updatedAt` timestamp. Matches Flomington's pattern.

```text
ON APP LOAD:
  1. Read localStorage into React state (instant, synchronous)
  2. Render UI immediately
  3. Pull from Supabase in background
  4. Merge: remote wins unless local.updatedAt > remote.updatedAt
  5. Write merged data to localStorage + React state
  6. Subscribe to Supabase Realtime for live changes

ON USER EDIT:
  1. Update React state (optimistic)
  2. useLS writes to localStorage (synchronous)
  3. Debounce 1500 ms, then UPSERT to Supabase

ON SOFT DELETE:
  1. Set deletedAt = now(), updatedAt = now()
  2. Record stays in localStorage (filtered from display)
  3. Push to Supabase as UPDATE (not DELETE)
  4. Purge from localStorage after 30 days
```

---

## 4. Screens and UI

### Flomington UI Consistency Mandate

Flobratory must feel like the **same app** as Flomington. These patterns are copied verbatim:

| Pattern | How Flomington Does It | How Flobratory Matches |
|---------|------------------------|------------------------|
| Navigation | Floating bottom pill nav bar (`.bottom-nav`) | Identical, different tab icons/labels |
| Header | Sticky, `rgba(9,9,11,0.8)` + `blur(20px)`, app name left, user selector right | Identical, "Flobratory" instead of "Flomington" |
| Cards | Glassmorphism `.card` with `backdrop-filter: blur(40px)`, hover lift `-4px` | Same `.card` class for experiment cards |
| Modals | Centered, glassmorphism backdrop, `border-radius: 28px`, `animation: modal-in` | Same `Modal` component for experiment editor |
| Buttons | `Btn` with `v=p/s/d/g/ok/advance` variants, gradient backgrounds | Identical `Btn` component |
| Inputs | `Inp`/`Txt`/`Field` with `var(--surface)` bg, `var(--border)` border | Identical components |
| Toasts | Fixed `bottom-28`, `anim-in`/`anim-out`, undo support | Identical `Toasts` + `useToast` |
| Confirm | Red delete + gray cancel buttons in `.card` modal | Identical `Confirm` component |
| PIN lock | SHA-256 hash, numeric keypad, 4-digit, per-user storage | Identical `PinLock` component |
| Badges | `.badge`: tiny, rounded-full, `backdrop-filter: blur(8px)` | Same class, different colors per type/status |
| Section headers | `.section-header`: 11px uppercase tracking-wide `var(--text-3)` | Identical styling |
| Banners | `.banner-red`/`.banner-amber`/`.banner-green` gradient backgrounds | Same for status warnings |
| Background | Grainient WebGL2 shader (+ particles, squares, dots, snow) | Shared `bgEffect` via `flo-bg` localStorage key |
| Animations | `cubic-bezier(0.16, 1, 0.3, 1)` easing, `active:scale-[0.97]` | Same timing functions |
| Touch targets | Minimum 44px (`.touch` class) | Same accessibility standard |
| Noise overlay | `body::before` SVG fractalNoise at `opacity: 0.015` | Same overlay |

### Color System (CSS Variables)

Flobratory uses the **same CSS custom property system** as Flomington. All colors are referenced via `var(--name)`, not Tailwind utility classes, ensuring visual consistency.

```css
:root {
  --bg: #09090b;
  --surface: rgba(255,255,255,0.05);
  --surface-2: rgba(255,255,255,0.08);
  --surface-3: rgba(255,255,255,0.12);
  --border: rgba(255,255,255,0.08);
  --border-2: rgba(255,255,255,0.14);
  --text-1: #fafafa;              /* Primary text */
  --text-2: #a1a1aa;              /* Secondary text */
  --text-3: #52525b;              /* Tertiary / disabled */
  --accent: #8b5cf6;              /* Purple -- primary accent */
  --accent-2: #a78bfa;            /* Lighter purple -- hover, focus rings */
  --accent-glow: rgba(139,92,246,0.15);
  --accent-glow-2: rgba(139,92,246,0.08);
  --green: #22c55e;
  --amber: #f59e0b;
  --red: #ef4444;
  --radius: 16px;
  --radius-sm: 12px;
  --radius-xs: 8px;
}
```

**Additional status/type colors** (used inline, not as CSS variables):

| Token | Hex | Usage |
|-------|-----|-------|
| emerald-500 | `#10b981` | "Complete" status |
| amber-500 | `#f59e0b` | "In-progress" status |
| sky-500 | `#0ea5e9` | "Planned" status |
| rose-500 | `#f43f5e` | "Abandoned" status |
| orange-500 | `#f97316` | "Needs-review" status |

### Status Badge Colors

| Status | Background | Text | Dot |
|--------|------------|------|-----|
| `planned` | `bg-sky-500/10` | `text-sky-400` | `bg-sky-500` |
| `in-progress` | `bg-amber-500/10` | `text-amber-400` | `bg-amber-500` |
| `needs-review` | `bg-orange-500/10` | `text-orange-400` | `bg-orange-500` |
| `complete` | `bg-emerald-500/10` | `text-emerald-400` | `bg-emerald-500` |
| `abandoned` | `bg-rose-500/10` | `text-rose-400` | `bg-rose-500` |

### Type Pill Colors

| Type | Background | Text |
|------|------------|------|
| `optogenetics` | `bg-red-500/20` | `text-red-300` |
| `2p` | `bg-green-500/20` | `text-green-300` |
| `2p+vr` | `bg-teal-500/20` | `text-teal-300` |
| `behavior` | `bg-blue-500/20` | `text-blue-300` |
| `flydisco` | `bg-purple-500/20` | `text-purple-300` |
| `vr` | `bg-cyan-500/20` | `text-cyan-300` |
| `dissection` | `bg-pink-500/20` | `text-pink-300` |
| `immunostain` | `bg-yellow-500/20` | `text-yellow-300` |
| `other` | `bg-zinc-500/20` | `text-zinc-300` |

### Navigation: Floating Bottom Pill Nav

Flomington uses a **floating bottom pill nav bar**, not top tabs. Flobratory uses the identical pattern:

```css
.bottom-nav {
  position: fixed; bottom: 16px; left: 50%; transform: translateX(-50%);
  z-index: 40;
  background: rgba(24,24,27,0.85);
  backdrop-filter: blur(20px) saturate(180%);
  border: 1px solid rgba(255,255,255,0.08);
  border-radius: 999px;
  padding: 6px 8px; display: flex; gap: 4px;
  box-shadow: 0 8px 32px rgba(0,0,0,0.4);
}
.nav-item { min-width: 72px; border-radius: 999px; }
.nav-item.active { background: var(--accent-glow); }
.nav-item span { font-size: 9px; font-weight: 600; }
```

**Nav items**:

1. **Home** (beaker icon) -- experiment list + dashboard metrics
2. **+** (FAB) -- center button, creates new experiment
3. **Settings** (gear icon) -- config, tag library, import/export, admin PIN

### Header

```javascript
<header className="px-4 py-3 sticky top-0 z-20"
  style={{
    background: 'rgba(9,9,11,0.8)',
    backdropFilter: 'blur(20px) saturate(180%)',
    borderBottom: '1px solid var(--border)'
  }}>
  <div className="max-w-6xl mx-auto flex items-center justify-between">
    <h1 className="text-lg font-extrabold tracking-tight"
      style={{ color: 'var(--text-1)' }}>Flobratory</h1>
    <select value={currentUser} onChange={...}>{USERS.map(...)}</select>
    <span style={{ color: 'var(--text-3)' }}>{date} · {syncDot}</span>
  </div>
</header>
```

### Screen 1: Experiment List (Home)

```text
+----------------------------------------------------------------+
| FLOBRATORY                       [Flo v]  Mar 3 · *            |
+----------------------------------------------------------------+
| [Search by title or genotype...         ]  [Clear all]         |
|                                                                |
| Type: [All v]  Status: [All v]  Owner: [All v]  Date: [Any v] |
| Tags: [+ Add tag filter]                                      |
| Active: [type: 2p x] [owner: Flo x]                           |
+----------------------------------------------------------------+
| [List view]  [Kanban view]                   42 experiments    |
+----------------------------------------------------------------+
|                                                                |
| +------------------------------------------------------------+ |
| | [opto] GCaMP7f x elav optostim batch 3           [...]     | |
| |        Mar 1, 2026 | Flo | 5M 3F | elav-Gal4 >            | |
| |        [in-progress] [#batch3] [#retinal]                  | |
| +------------------------------------------------------------+ |
|                                                                |
| +------------------------------------------------------------+ |
| | [imm]  anti-GFP whole brain series A              [...]    | |
| |        Feb 26 | Kim | 8M 8F | R22H11-GFP >                | |
| |        [complete] [#confocal] [#GFP] [#nc82]               | |
| +------------------------------------------------------------+ |
|                                                                |
|                 [Home]  [+]  [Settings]                        |
+----------------------------------------------------------------+
```

**Cards use Flomington's glassmorphism `.card` class**:

```css
.card {
  background: rgba(255,255,255,0.03);
  border: 1px solid rgba(255,255,255,0.06);
  border-radius: var(--radius);
  backdrop-filter: blur(40px) saturate(1.6);
  transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
}
.card::before { /* subtle top highlight gradient */ }
.card:hover { transform: translateY(-4px); /* elevated state */ }
```

**Filter logic**: All filters are AND-chained. Text search matches title, sourceName, notes, protocol, and tags.

**Kanban view**: Three columns -- Planned, In Progress, Complete. Cards are draggable between columns (status change). Uses native HTML5 drag-and-drop (no library needed for 3 columns).

**Overflow menu** (`...` on each card):

- Edit -- opens editor
- Duplicate -- clones experiment with today's date and "planned" status
- Status submenu -- available transitions only
- Delete -- type-to-confirm dialog

### Screen 2: Experiment Editor (Full-Screen Modal)

Opens as a **centered full-screen modal** with Flomington's glassmorphism backdrop. Uses the same `Modal` component with `wide` prop. Scrollable content area with accordion sections and progressive disclosure based on experiment type.

```javascript
// Same modal pattern as Flomington stock modal
<Modal open={!!editingExp} onClose={closeEditor}
       title={exp.title || 'New Experiment'} wide>
  {/* editor content */}
</Modal>
```

```text
+----------------------------------------------------------------+
| [<] GCaMP7f x elav optostim batch 3      [Saved] [lock icon]  |
+----------------------------------------------------------------+
| Type: [optogenetics v]  Status: [in-progress v]  Date: [Mar 1]|
| Owner: [Flo v]                                                 |
+----------------------------------------------------------------+
|                                                                |
| v SOURCE                                                       |
|   Type: [Stock v]                                              |
|   Source: [elav-Gal4 > UAS-GCaMP7f  x]  [-> Flomington]      |
|   Males: [5]  Females: [3]                                     |
|                                                                |
| v PROTOCOL                                                     |
|   [textarea with protocol steps]                               |
|                                                                |
| v NOTES                                                        |
|   [textarea with observations]                                 |
|                                                                |
| v TYPE-SPECIFIC FIELDS  (conditionally visible per type)       |
|   Light source: [617nm LED]                                    |
|   Intensity: [5 mW/mm2]                                       |
|   Pulse pattern: [10Hz, 50ms on, 50ms off]                    |
|   Retinal: [100uM]                                             |
|                                                                |
| > ANTIBODY TAGS  (visible for immunostain/dissection)          |
|                                                                |
| > Z-STACK PREVIEW  (visible for immunostain)                   |
|                                                                |
| > SUMMARY PLOTS  (visible for behavior/vr/2p+vr/flydisco)     |
|                                                                |
| v DATA REFERENCES                                              |
|   LMB path: [//lmb-server/data/flo/...]  [Copy]               |
|   Flocroscope: [session-id]                                    |
|                                                                |
| v TAGS                                                         |
|   [batch3 x] [retinal x] [+ Add tag]                          |
|                                                                |
| > EDIT HISTORY  (expandable, fetched on-demand from audit_log) |
|                                                                |
| --- DANGER ZONE ---                                            |
| [Delete Experiment]                                            |
+----------------------------------------------------------------+
```

**Type-conditional sections**:

| Section | Visible When Type Is |
|---------|----------------------|
| Type-specific fields | Always (fields change per type via `metadata` schema) |
| Antibody tags | `immunostain`, `dissection` |
| Stain protocol | `immunostain`, `dissection` |
| Z-stack preview | `immunostain` |
| Summary plots | `behavior`, `vr`, `2p+vr`, `flydisco`, `optogenetics` |
| Flocroscope ref | `2p`, `2p+vr`, `optogenetics`, `vr` |

**Auto-save**: Every field change triggers a 1500 ms debounce. The inline save indicator shows "Saving..." then "Saved" then fades. No save button exists.

**Source picker**: Searchable dropdown that queries Flomington stocks and crosses via Supabase (with localStorage fallback). Shows genotype, stock center ID, and maintainer. Selecting a source populates `sourceType`, `sourceId`, and `sourceName`, and provides a clickable link to Flomington.

### Screen 3: Settings

```text
+----------------------------------------------------------------+
| SUPABASE CONNECTION                                            |
|   URL: [https://rawkyzzqyvizrglanyzi.supabase.co]             |
|   Key: [sb_publishable_...]                                   |
|   Status: Connected (green dot) | Last sync: 2 min ago        |
|   [Test]  [Force Sync]                                         |
|                                                                |
| USER                                                           |
|   [Flo v]  (shared user list: Flo, Bella, Seba, ...)          |
|                                                                |
| DATA                                                           |
|   [Export JSON]  [Import JSON]                                 |
|   [Load Demo Data]                                             |
|   Local: 12 experiments, 24 tags (48 KB)                       |
|   Cloud: 12 experiments, 24 tags (synced)                      |
|                                                                |
| TAG LIBRARY                                                    |
|   [Search tags...]                                             |
|   batch3    general   #gray    7 uses  [Edit] [Delete]         |
|   anti-GFP  antibody  #green   4 uses  [Edit] [Delete]        |
|   nc82      antibody  #blue    3 uses  [Edit] [Delete]        |
|   [+ Add Tag]                                                  |
|                                                                |
| ADMIN                                                          |
|   [Enter Admin PIN]  (same PIN gate as Flomington)             |
+----------------------------------------------------------------+
```

---

## 5. Key Components

### Component Hierarchy

```text
App
 +-- PinLock
 +-- Header (sticky, blurred backdrop)
 +-- [Tab: home]
 |    +-- FilterBar
 |    |    +-- SearchInput (debounced 300 ms)
 |    |    +-- FilterDropdown (type, status, owner)
 |    |    +-- DateRangeFilter
 |    |    +-- TagFilter (autocomplete from tag library)
 |    |    +-- ActiveFilterChips
 |    +-- ViewToggle (list | kanban)
 |    +-- ExperimentList / KanbanBoard
 |    |    +-- ExperimentCard (repeated)
 |    |         +-- TypePill, StatusBadge, SourceChip, TagPills
 |    +-- ExperimentEditor (Modal with wide prop)
 |         +-- EditorHeader (title, type, status, date, owner)
 |         +-- SourceSection + SourcePicker
 |         +-- ProtocolSection (textarea)
 |         +-- NotesSection (textarea)
 |         +-- TypeConfigSection (dynamic fields from metadata schema)
 |         +-- AntibodySection (conditional)
 |         +-- ZStackPreview (conditional)
 |         +-- SummaryPlots (conditional) + PlotGallery + Lightbox
 |         +-- DataRefsSection (rawDataPath, flocroscopeRef)
 |         +-- TagSection (tag input with autocomplete)
 |         +-- AuditHistory (expandable, on-demand fetch)
 |         +-- DangerZone (delete with type-to-confirm)
 +-- [Tab: settings]
 |    +-- SupabaseConfig
 |    +-- UserSelector
 |    +-- ImportExport
 |    +-- DemoDataLoader
 |    +-- TagLibraryManager
 |    +-- AdminPIN
 +-- BackgroundEffect (grainient/particles/squares/dots/snow)
 +-- BottomNav (floating pill: Home | + | Settings)
 +-- Toasts (fixed bottom-28, above nav)
```

### State Management: useState + useLS

Flomington does **not** use useReducer or Context. It uses plain `useState` and `useLS` hooks directly in the App component. Flobratory follows the same pattern:

```javascript
function App() {
  const [currentUser, setCurrentUser] = useLS('flo-user', 'Flo');
  const [locked, setLocked] = useState(true);
  const [tab, setTab] = useState('home');
  const [experiments, setExperiments] = useLS('flab-experiments', []);
  const [tags, setTags] = useLS('flab-tags', []);
  const [editingExp, setEditingExp] = useState(null);
  const [filters, setFilters] = useState({
    type: '', status: '', owner: '', search: '', tags: []
  });
  const [view, setView] = useState('list');
  const [bgEffect, setBgEffect] = useLS('flo-bg', 'grainient');
  const toast = useToast();
  // ... helper functions, sync logic
}
```

All state lives in the App component and is passed as props. No Context, no useReducer. This matches Flomington exactly.

### Reusable UI Primitives (Copied from Flomington)

These components are **identical** to Flomington's implementations:

- **`Btn`** -- Button with variants: `v="p"` (purple gradient), `v="s"` (surface), `v="d"` (destructive red), `v="g"` (ghost), `v="ok"` (green), `v="advance"` (dark purple)
- **`Inp`** -- Input with `w-full px-4 py-3 text-sm rounded-xl` + `var(--surface)` background, `var(--border)` border
- **`Txt`** -- Textarea with same styling + `resize-y`
- **`Field`** -- Label wrapper: 11px uppercase, tracking-wider, font-semibold, `var(--text-3)` color
- **`Modal`** -- Centered glassmorphism modal with backdrop blur, `animation: modal-in 0.35s`, escape to close
- **`Confirm`** -- Delete confirmation with red/cancel buttons
- **`Toasts`** -- Fixed `bottom-28`, `rgba(24,24,27,0.9)` background, `anim-in`/`anim-out`, undo support
- **`useToast`** -- Returns `{ items, add(msg, undoFn?), rm(id) }`
- **`PinLock`** -- Identical PIN system with `hashPin()` using SHA-256 + `'flo-salt'`

**New primitives for Flobratory** (not in Flomington):

- **Pill/Badge** -- `.badge` class: `font-size: 0.6rem; padding: 3px 8px; border-radius: 99px; font-weight: 600`
- **TagInput** -- Autocomplete input that adds/removes `text[]` tags
- **FilterDropdown** -- Highlighted when active, click-outside to close
- **Lightbox** -- Full-screen image viewer with prev/next, keyboard navigation
- **Accordion** -- Collapsible sections with chevron indicator

---

## 6. Visualization and Dashboard

### Dashboard Layout

When the user has experiments, the top of the Home tab shows summary metrics. This is not a separate tab -- it lives above the experiment list.

**Tier 1: Metric Cards** (always visible, one row)

| Metric | Computation | Display |
|--------|-------------|---------|
| Total Experiments | `experiments.length` | Large number |
| Active (In-Progress) | `.filter(e => e.status === 'in-progress').length` | Number + amber dot |
| This Week | Experiments where `date` is within current ISO week | Number |
| Completion Rate | `complete / (complete + abandoned)` | Percentage |

**Tier 2: Charts** (collapsible section below metrics, rendered with Plotly.js)

| Chart | Type | Data |
|-------|------|------|
| Experiments by Type | Horizontal bar | Count per type |
| Experiments per Week | Line chart | Weekly counts, last 12 weeks |
| Status Distribution | Donut | Counts per status |
| Activity Heatmap | Custom SVG calendar (GitHub-style) | Experiments per day, trailing 365 days |

**Plotly dark theme config** (shared across all charts):

```javascript
const PLOTLY_LAYOUT = {
  paper_bgcolor: 'transparent',
  plot_bgcolor: 'transparent',
  font: { color: '#a1a1aa' },
  margin: { l: 40, r: 20, t: 10, b: 30 },
  xaxis: { gridcolor: '#27272a' },
  yaxis: { gridcolor: '#27272a' },
};
const PLOTLY_CONFIG = { displayModeBar: false, responsive: true };
```

### Z-Stack Preview Viewer

Custom HTML5 Canvas component (~40 lines). No library dependency.

- URL input or paste for the preview image
- If multi-slice: range slider to scrub Z position
- Channel toggle buttons: GFP / nc82 / merge
- Channel compositing via Canvas `globalCompositeOperation: 'lighter'`
- Lightweight preview only -- not a full analysis tool

### Summary Plot Gallery

Grid layout (`grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3`) with:

- Thumbnail images with aspect-square crop
- Caption text below each image
- Plot type label pill (trajectory, ethogram, response-curve, dF/F-trace, arena-heatmap, histogram, raster-plot, tuning-curve, other)
- Click to open Lightbox (full-screen, keyboard prev/next)
- Edit button on hover for caption/URL changes

### Activity Heatmap (SVG Calendar)

Custom SVG component (not Plotly). GitHub-style contribution calendar showing experiment density per day over the trailing year. Cell colors range from `zinc-900` (0 experiments) through `violet-300` (3+ experiments). Tooltip on hover shows date and count.

---

## 7. Collaboration and Audit

### Experiment Status State Machine

```text
                      +--> [abandoned]
                      |    (requires note)
                      |
[planned] --> [in-progress] --> [needs-review] --> [complete]
                  ^                   |                 |
                  |                   |                 |
                  +--- (return) ------+                 |
                  |                                     |
                  +--------- (reopen) ------------------+
```

**Transition rules**:

| From | To | Who | Side Effect |
|------|----|-----|-------------|
| planned | in-progress | Owner, PI | Logs status change |
| in-progress | needs-review | Owner only | Locks experiment |
| in-progress | abandoned | Owner, PI | Requires abandonment note |
| needs-review | complete | PI only | Logs approval, locks permanently |
| needs-review | in-progress | PI only | Requires return comment, unlocks |
| complete | in-progress | PI only | Logs reopen event |
| abandoned | in-progress | Owner, PI | Logs resurrection |

**Locking behavior**: When status is `needs-review`, `complete`, or `abandoned`, all form fields render as read-only with a lock icon and explanation banner at the top.

### Audit Trail

The `flab_audit_log` table captures every INSERT, UPDATE, and DELETE via PostgreSQL trigger. This is the source of truth for "who changed what and when."

**UI**: The "Edit History" section in the experiment editor is collapsed by default. When expanded, it fetches the last 20 audit entries from Supabase and displays them as a timeline:

```text
TODAY
  [o] 3:15 PM  Flo    changed status from "planned" to "in-progress"
  [o] 10:00 AM Flo    created this experiment

YESTERDAY
  (no activity)
```

**Offline note**: Audit entries are server-only (not in localStorage). If the user is offline, the display shows "Connect to view edit history." The audit trigger fires on Supabase when the sync push happens, so offline edits are captured when they eventually sync.

### Soft Advisory Locking (Phase 2)

For future implementation using Supabase Realtime Presence:

- When a user opens an experiment editor, track their presence on that experiment's channel
- If another user is already editing, show a yellow banner: "Kim is also viewing this experiment"
- No hard lock -- both users can edit (LWW resolves conflicts)
- Advisory only, matching the lab's collaborative culture

---

## 8. Integrations and Cross-Links

### Deep Link URL Scheme

All deep links use URL query parameters (GitHub Pages SPA constraint).

| Parameter | Example | Action |
|-----------|---------|--------|
| `exp=<uuid>` | `?exp=abc123` | Open experiment detail |
| `e=<8-char>` | `?e=abc12345` | Short link (prefix match) |
| `source=<id>` | `?source=xyz` | Filter experiments by Flomington source |
| `type=<type>` | `?type=2p` | Filter by experiment type |
| `owner=<name>` | `?owner=Flo` | Filter by owner |
| `new` | `?new` | Open new experiment form |
| `new&stock=<id>` | `?new&stock=xyz` | New experiment pre-filled with stock source |
| `new&cross=<id>` | `?new&cross=xyz` | New experiment pre-filled with cross source |
| `session=<ref>` | `?session=flo-001` | Find experiment by Flocroscope session ref |

### Flobratory to Flomington

Each experiment's source chip is a clickable link:

```text
[elav-Gal4 > UAS-GCaMP7f  ->]
```

Clicking opens `https://fkaempf.github.io/flomington?stock=<sourceId>` (or `?cross=` for crosses).

**Link generation function**:

```javascript
function flomingtonSourceLink(sourceType, sourceId) {
  const param = sourceType === 'stock' ? 'stock' : 'cross';
  return `https://fkaempf.github.io/flomington?${param}=${sourceId}`;
}
```

### Flomington to Flobratory

On Flomington's stock modal / cross card, show an experiment count badge linking to Flobratory:

```text
[3 experiments ->]  // links to ?source=<stockId>
```

Phase 1: Manual -- user navigates between apps. Phase 2: Badge auto-populated via shared Supabase query.

### Flobratory to Flocroscope

The `flocroscopeRef` field stores a session ID (plain text for now). When Flocroscope adds session tracking, this becomes a clickable link. The field is visible for rig-related types (`2p`, `2p+vr`, `optogenetics`, `vr`).

### Flobratory to LMB Server

The `rawDataPath` field uses monospace display with a format hint (`//lmb-server/data/<user>/<date>/...`) and a copy-to-clipboard button. Not a clickable link (network paths are not web URLs).

### External Links (Shared with Flomington)

```javascript
// FlyBase report page
function flybaseUrl(fbId) {
  const m = String(fbId).match(/\b(FB(?:gn|al|st|tp|ti))\d{7,10}\b/i);
  return m ? `https://flybase.org/reports/${m[0]}` : null;
}

// Bloomington stock page
function bdscUrl(stockNum) {
  const id = String(stockNum).replace(/\D/g, '');
  return id ? `https://bdsc.indiana.edu/stocks/${id}` : null;
}
```

### URL Parameter Collision Prevention

Flobratory lives at `/flobratory` and Flomington at `/flomington` -- separate GitHub Pages paths. Each app only reads its own parameters. No collision is possible.

### Shared localStorage Between Apps

Since both apps are on `fkaempf.github.io`, they share localStorage. Flobratory reads Flomington's cached data:

| Key | Set By | Read By |
|-----|--------|---------|
| `flo-sb-url` | Flomington Settings | Both |
| `flo-sb-key` | Flomington Settings | Both |
| `flo-stocks` | Flomington sync | Flobratory (source picker fallback) |
| `flo-crosses` | Flomington sync | Flobratory (source picker fallback) |
| `flo-user` | Flomington header | Flobratory (shared user) |

---

## 9. Templates and Automation

### Experiment Templates (Saved Protocols)

Each experiment type has a default set of visible fields (progressive disclosure). Users can also save protocol text as reusable templates stored in the tag library with `category: 'protocol'`.

**Type-driven field configuration**:

```javascript
const TYPE_CONFIG = {
  optogenetics: {
    visibleSections: [
      'source', 'protocol', 'notes', 'typeConfig',
      'summaryPlots', 'rawData', 'flocroscope', 'tags'
    ],
    metadataFields: [
      { key: 'lightSource',           label: 'Light Source',       type: 'text',   placeholder: '617nm LED' },
      { key: 'intensity',             label: 'Intensity',          type: 'text',   placeholder: '5 mW/mm2' },
      { key: 'pulsePattern',          label: 'Pulse Pattern',      type: 'text',   placeholder: '10Hz, 50ms on' },
      { key: 'retinalConcentration',  label: 'Retinal',            type: 'text',   placeholder: '100uM' },
      { key: 'expressionSystem',      label: 'Expression System',  type: 'text',   placeholder: 'UAS-CsChrimson' },
    ],
  },
  '2p': {
    visibleSections: [
      'source', 'protocol', 'notes', 'typeConfig',
      'summaryPlots', 'rawData', 'flocroscope', 'tags'
    ],
    metadataFields: [
      { key: 'laserWavelength',  label: 'Laser Wavelength',  type: 'text',   placeholder: '920nm' },
      { key: 'laserPower',       label: 'Laser Power',       type: 'text',   placeholder: '15 mW' },
      { key: 'objective',        label: 'Objective',          type: 'text',   placeholder: '25x/1.05 Nikon' },
      { key: 'scanRate',         label: 'Scan Rate',          type: 'text',   placeholder: '30 Hz' },
      { key: 'zPlanes',          label: 'Z-Planes',           type: 'number', placeholder: '5' },
      { key: 'regionOfInterest', label: 'ROI',                type: 'text',   placeholder: 'fan-shaped body' },
    ],
  },
  immunostain: {
    visibleSections: [
      'source', 'protocol', 'notes', 'antibodies',
      'stainProtocol', 'zStack', 'summaryPlots', 'rawData', 'tags'
    ],
    metadataFields: [],  // antibodies have their own section
  },
  behavior: {
    visibleSections: [
      'source', 'protocol', 'notes', 'typeConfig',
      'summaryPlots', 'rawData', 'tags'
    ],
    metadataFields: [
      { key: 'arenaType',      label: 'Arena Type',      type: 'text',   placeholder: 'FlyDisco' },
      { key: 'temperature',    label: 'Temperature',     type: 'text',   placeholder: '25C' },
      { key: 'trialDuration',  label: 'Trial Duration',  type: 'text',   placeholder: '300s' },
      { key: 'numTrials',      label: 'Num Trials',      type: 'number', placeholder: '3' },
      { key: 'stimulus',       label: 'Stimulus',        type: 'text',   placeholder: 'looming disc, 20deg/s' },
    ],
  },
  flydisco: {
    visibleSections: [
      'source', 'protocol', 'notes', 'typeConfig',
      'summaryPlots', 'rawData', 'tags'
    ],
    metadataFields: [
      { key: 'arenaType',      label: 'Arena Type',      type: 'text',   placeholder: 'FlyDisco' },
      { key: 'temperature',    label: 'Temperature',     type: 'text',   placeholder: '25C' },
      { key: 'trialDuration',  label: 'Trial Duration',  type: 'text',   placeholder: '300s' },
      { key: 'numTrials',      label: 'Num Trials',      type: 'number', placeholder: '3' },
      { key: 'stimulus',       label: 'Stimulus',        type: 'text',   placeholder: 'optogenetic, 627nm' },
    ],
  },
  vr: {
    visibleSections: [
      'source', 'protocol', 'notes', 'typeConfig',
      'summaryPlots', 'rawData', 'flocroscope', 'tags'
    ],
    metadataFields: [
      { key: 'arenaType',         label: 'Arena Type',         type: 'text', placeholder: 'LED arena + ball' },
      { key: 'stimulusProtocol',  label: 'Stimulus Protocol',  type: 'text', placeholder: 'rotating stripe' },
      { key: 'ballTracking',      label: 'Ball Tracking',      type: 'text', placeholder: 'FicTrac' },
    ],
  },
  '2p+vr': {
    visibleSections: [
      'source', 'protocol', 'notes', 'typeConfig',
      'summaryPlots', 'rawData', 'flocroscope', 'tags'
    ],
    metadataFields: [
      { key: 'laserWavelength',   label: 'Laser Wavelength',  type: 'text', placeholder: '920nm' },
      { key: 'laserPower',        label: 'Laser Power',       type: 'text', placeholder: '15 mW' },
      { key: 'objective',         label: 'Objective',          type: 'text', placeholder: '25x/1.05 Nikon' },
      { key: 'scanRate',          label: 'Scan Rate',          type: 'text', placeholder: '30 Hz' },
      { key: 'arenaType',         label: 'Arena Type',         type: 'text', placeholder: 'LED arena + ball' },
      { key: 'stimulusProtocol',  label: 'VR Stimulus',        type: 'text', placeholder: 'looming disc' },
    ],
  },
  dissection: {
    visibleSections: [
      'source', 'protocol', 'notes', 'antibodies',
      'stainProtocol', 'rawData', 'tags'
    ],
    metadataFields: [],
  },
  other: {
    visibleSections: ['source', 'protocol', 'notes', 'rawData', 'tags'],
    metadataFields: [],
  },
};
```

### Duplicate Experiment

One-click duplication from the overflow menu. Creates a copy with:

- Same title + " (copy)"
- Same type, source, protocol, tags, metadata
- Status reset to "planned"
- Date set to today
- Male/female counts cleared
- Notes, summaryPlots, and zStack cleared
- New UUID

### Quick-Note Feature

A speed action accessible from the experiment card overflow menu or a floating "Quick Note" button. Opens a small modal with a textarea. The note is appended to the experiment's `notes` field with a timestamp prefix:

```text
[Mar 3, 14:22] User-typed note here
```

(Prefixed with two newlines to separate from existing notes.)

---

## 10. Implementation Roadmap

### Phase 1: Core (Steps 1--6)

#### Step 1: Scaffold (Copy Flomington's Shell)

- Create `flobratory/src/index.html` by copying Flomington's `index.html` as a starting point
- Keep verbatim from Flomington:
  - All CSS (`:root` variables, `.card`, `.badge`, `.banner-*`, `.bottom-nav`, `.nav-item`, `.section-header`, `.touch`, keyframes, noise overlay)
  - CDN imports: React 18, Tailwind, Babel, Supabase client (add Plotly.js)
  - `useLS` hook (identical)
  - `useToast` hook + `Toasts` component (identical)
  - `PinLock` component + `hashPin()` (identical, same lab password hash)
  - `Btn`, `Inp`, `Txt`, `Field` components (identical)
  - `Modal`, `Confirm` components (identical)
  - Background effects (grainient shader, particles, etc.)
  - Header component (change "Flomington" to "Flobratory")
  - Bottom nav pill (change tab names: Home | + | Settings)
  - `uid()`, `today()`, `fmt()`, `dFromNow()`, `addDays()` utilities
  - `USERS` constant (same user list)
  - Export/import JSON pattern
- Remove Flomington-specific code: stock/cross components, virgin bank, flip schedules
- StatiCrypt: same password, `--template-title 'Flobratory'`, `--template-color-primary '#8b5cf6'`

#### Step 2: Supabase Schema

- Run the SQL schema from Section 3 in the Supabase SQL editor
- Create `flab_experiments`, `flab_tags`, and `flab_audit_log` tables
- Enable RLS policies
- Enable Realtime publication
- Create audit trigger function
- Verify with a test INSERT

#### Step 3: Experiment List Screen

- Filter bar with dropdowns (type, status, owner) and text search
- Experiment cards with: type pill, title, date, owner, source chip, fly counts, status badge, tag pills
- Floating action button for new experiment
- Empty state: "No experiments yet. Create your first experiment."
- Sort by date (default), title, status

#### Step 4: Experiment Editor

- Full-screen modal with all fields from the data model
- Type-conditional sections (progressive disclosure)
- Auto-save with 1500 ms debounce
- Source picker searching Flomington stocks/crosses (Supabase-first, localStorage fallback)
- Accordion sections for protocol, notes, type-specific fields, data refs, tags
- Delete with type-to-confirm dialog

#### Step 5: Antibody Tag System and Tag Library

- Tag input with autocomplete from `flab_tags` table
- Antibody section with structured input (name, host, dilution, target)
- Auto-fill from existing antibody tags in the library
- New tags auto-saved with `usageCount` tracking
- Tag library management in Settings

#### Step 6: Sync Engine

- `supabasePull()` -- fetch experiments + tags, merge with localStorage via LWW
- `supabasePush()` -- upsert dirty records with 1500 ms debounce
- `subscribeToChanges()` -- Supabase Realtime subscription
- Soft delete support (`deletedAt` column, 30-day local retention)
- Sync status indicator in header (idle / syncing / error / offline)

### Phase 2: Rich Features (Steps 7--10)

#### Step 7: Z-Stack Preview and Summary Plots

- Z-stack preview component with slider and channel toggles
- Summary plot gallery with grid layout and lightbox
- Plot type labels (trajectory, ethogram, response-curve, dF/F-trace, etc.)
- URL input for image references (no file upload)

#### Step 8: Dashboard Metrics and Charts

- Metric cards (total, active, this week, completion rate)
- Plotly.js charts (experiments by type, per week, status donut)
- SVG activity heatmap calendar
- Collapsible dashboard section above experiment list

#### Step 9: Cross-Links and Deep Links

- URL parameter parser for all deep link patterns
- Flobratory source chips linking to Flomington
- Flomington experiment badges (requires Flomington code change)
- Link generation functions for sharing

#### Step 10: Demo Data, Polish, and Review Workflow

- 7 demo experiments covering all types (specification in Section 13)
- Pre-loaded demo tags
- Kanban view (drag-and-drop status changes)
- Status state machine with transition validation
- "Needs review" workflow (PI approval)
- Audit history timeline in editor
- Duplicate experiment action
- Quick-note feature

### Phase 3: Future Enhancements (Not in Initial Build)

- Keyboard shortcuts (`/`, Cmd+K for search, Cmd+N for new)
- Flocroscope session auto-link via Supabase Realtime
- Supabase Presence for advisory locking ("Kim is viewing this")
- ISA-Tab export for data sharing
- CSV import for bulk experiment creation
- Markdown rendering in notes
- GitHub Actions weekly backup (`supabase db dump`)

---

## 11. Design Principles

These 14 principles are distilled from analysis of what users love and hate about Benchling, RSpace, SciNote, LabArchives, Quartzy, Notion, Asana, and Monday:

1. **Simplicity is the feature** -- Benchling's NPS is -16 because complexity breeds frustration. Every feature must pass: "Does a Drosophila postdoc need this at the bench?"

2. **Progressive disclosure** -- Show only what is needed for the current experiment type. A behavior experiment does not need antibody fields; an immunostain does not need VR arena settings.

3. **No folders, no hierarchy** -- SciNote's rigid Projects > Experiments > Tasks hierarchy is the most common complaint. Flobratory keeps experiments flat with powerful filtering.

4. **Auto-save is non-negotiable** -- LabArchives users cite "auto-logoff" as their top complaint. Flobratory saves every change with zero user action.

5. **Offline-first** -- Lab benches have unreliable Wi-Fi. The app must work fully offline with localStorage, syncing when connectivity returns.

6. **Type-driven forms** -- Inspired by RSpace's Form + Template pattern. Selecting an experiment type configures which fields are visible, with no separate form creation step.

7. **Shared vocabulary** -- Tags, antibodies, and protocol templates are team resources. The tag library enables consistent categorization across all lab members.

8. **Deep links for everything** -- Every experiment, filter state, and source is addressable via URL. This enables sharing via Slack, QR codes, and cross-app linking.

9. **Duplicate freely** -- SciNote users' top request is "copy experiment." Flobratory makes duplication a one-click action from the card overflow menu.

10. **The PI sees everything** -- Naturally achieved via shared Supabase. No complex permission model needed for a 3--5 person lab. The review workflow adds lightweight oversight.

11. **Respect the scientist's time** -- Touch targets are 48px minimum for bench-side use. No confirmation dialogs for routine actions. Quick-note for fast observations.

12. **Visual identity matters** -- Monday.com's success proves that visual polish drives adoption. Flobratory uses a consistent violet-on-dark theme with colored pills and badges for fast scanning.

13. **Data portability** -- Benchling's top criticism is data lock-in. Flobratory stores everything in standard PostgreSQL, exports to JSON, and keeps a full copy in localStorage.

14. **WCAG 2.1 compliance** -- Custom violet focus rings (`outline: 2px solid #a78bfa`), `aria-live` regions for dynamic updates, `prefers-reduced-motion` respected, skip-to-content link, and focus trapping in modals.

---

## 12. Verification Checklist

### Functional Verification

1. Create an experiment of each type (9 types). Verify type-conditional sections appear/hide correctly when switching types.
2. Link an experiment to a Flomington stock. Click the source chip. Verify it opens the correct Flomington deep link.
3. Link an experiment to a Flomington cross. Perform the same verification.
4. Add antibody tags to an immunostain experiment. Verify autocomplete suggests existing antibodies from the tag library.
5. Add a new antibody not in the library. Verify it appears in the tag library with category "antibody."
6. Add a z-stack preview URL to an immunostain. Verify the preview renders with channel toggles.
7. Add summary plots to a behavior experiment. Verify gallery grid and lightbox navigation.
8. Copy a raw data path to clipboard. Verify clipboard content matches the field.
9. Filter experiments by type, status, owner, date range, and tags. Verify AND-chaining works correctly.
10. Text search for a genotype string. Verify it matches experiments by `sourceName`.
11. Clear all filters. Verify all experiments are shown.
12. Verify Supabase sync: create an experiment in one browser, confirm it appears in another.
13. Verify offline mode: disconnect Wi-Fi, create an experiment, reconnect, verify it syncs.
14. Edit an experiment as a different user. Expand "Edit History." Verify the audit log shows the field-level change.
15. Delete an experiment with the type-to-confirm dialog. Verify it disappears from the list.
16. Load demo data. Verify all 7 experiments are populated with correct fields.
17. Switch between list view and kanban view. Verify experiments appear in the correct columns.
18. Duplicate an experiment. Verify the copy has "planned" status, today's date, and a "(copy)" suffix.
19. Change status from "in-progress" to "needs-review." Verify the experiment becomes read-only.
20. As PI, approve a "needs-review" experiment. Verify it transitions to "complete" and records the approval.

### Technical Verification

21. Verify localStorage keys: `flab-experiments` and `flab-tags` contain valid JSON after operations.
22. Verify `flab_audit_log` table in Supabase contains entries for all INSERTs and UPDATEs.
23. Verify soft delete: deleted experiment has `deleted_at` set in both localStorage and Supabase; is filtered from UI display.
24. Verify LWW merge: edit the same experiment on two devices; most recent edit wins after sync.
25. Verify Supabase Realtime: change an experiment in the Supabase dashboard; verify the app updates within seconds.
26. Verify StatiCrypt encryption: access the deployed URL, enter the password, verify the app loads.
27. Verify mobile responsiveness: test on a tablet-sized viewport (768px); all controls are usable.
28. Verify accessibility: navigate the entire app using keyboard only (Tab, Enter, Escape, Arrow keys).
29. Verify focus ring visibility: all interactive elements show the violet focus ring on keyboard focus.
30. Verify `prefers-reduced-motion`: enable reduced motion in OS settings; confirm no animations play.

### Deployment

```bash
npx staticrypt src/index.html -d . --short --remember 30 \
  --template-title 'Flobratory' \
  --template-instructions 'Enter the lab password.' \
  --template-color-primary '#8b5cf6' \
  --template-color-secondary '#09090b' \
  -p "0a1fams"
```

---

## 13. Demo Data Specification

Seven experiments covering all major types, realistic for a Drosophila neuroscience lab.

### Demo Experiment 1: In-Progress Optogenetics

- **Title**: "CsChrimson x DNa02 optostim batch 3"
- **Type**: optogenetics | **Status**: in-progress | **Date**: today
- **Owner**: "Flo" | **Source**: stock "elav-Gal4 > UAS-CsChrimson (#25)" | 5M 5F
- **Protocol**: "1. Select 3-5 day old males fed 400uM ATR for 48h / 2. Load into FlyDisco arenas / 3. Baseline: 5 min, no light / 4. Stimulation: 5 min, 627nm, 10Hz 50% duty / 5. Post-stim: 5 min, no light"
- **Tags**: `["optogenetics", "CsChrimson", "DNa02", "batch3", "retinal"]`
- **Metadata**: `{lightSource: "627nm LED", intensity: "5 mW/mm2", pulsePattern: "10Hz, 50ms on", retinalConcentration: "400uM"}`
- **rawDataPath**: `"//lmb-server/data/flo/2026-03-03/opto_csChrimson_batch3"`

### Demo Experiment 2: In-Progress Two-Photon

- **Title**: "LC10 calcium imaging session 4"
- **Type**: 2p | **Status**: in-progress | **Date**: today
- **Owner**: "Flo" | **Source**: stock "LC10-GCaMP7f (#31)" | 3M 0F
- **Protocol**: "1. Select 5-day old males / 2. Mount, head-fix with UV glue / 3. Remove cuticle over optic lobe / 4. Apply HL3 saline / 5. 2P: 920nm, 15mW, 256x256, 30Hz, single plane"
- **Tags**: `["LC10", "calcium"]`
- **Metadata**: `{laserWavelength: "920nm", laserPower: "15 mW", objective: "25x/1.05 Nikon", scanRate: "30 Hz", zPlanes: 1, regionOfInterest: "optic lobe"}`
- **rawDataPath**: `"//lmb-server/data/flo/2026-03-03/2p_lc10_sess4"`

### Demo Experiment 3: Complete Immunostain

- **Title**: "anti-GFP whole brain confocal series A"
- **Type**: immunostain | **Status**: complete | **Date**: 5 days ago
- **Owner**: "Kim" | **Source**: stock "R22H11-GFP (#8)" | 8M 8F
- **Antibodies**: `[{name: "anti-GFP", host: "rabbit", dilution: "1:500", target: "GFP"}, {name: "nc82", host: "mouse", dilution: "1:100", target: "Bruchpilot"}]`
- **Tags**: `["confocal", "whole-brain", "GFP", "nc82"]`
- **rawDataPath**: `"//lmb-server/data/kim/2026-02-26/confocal_R22H11_seriesA"`
- **zStackPreview**: `{url: "demo-zstack-placeholder.jpg", slices: 130, channels: ["GFP-488", "nc82-647", "merge"]}`

### Demo Experiment 4: Complete FlyDisco

- **Title**: "FlyDisco courtship assay run 7"
- **Type**: flydisco | **Status**: complete | **Date**: 8 days ago
- **Owner**: "Flo" | **Source**: cross "fru-Gal4 x UAS-CsChrimson (X#3)" | 16M 16F
- **Tags**: `["courtship", "optogenetics", "fru"]`
- **summaryPlots**: `[{url: "demo-ethogram.jpg", caption: "Ethogram: behavior over time", plotType: "ethogram"}, {url: "demo-courtship-index.jpg", caption: "Courtship index by arena", plotType: "response-curve"}]`

### Demo Experiment 5: Complete 2P+VR

- **Title**: "LC10 VR looming response mapping"
- **Type**: 2p+vr | **Status**: complete | **Date**: 12 days ago
- **Owner**: "Flo" | **Source**: stock "LC10-GCaMP7f (#31)" | 5M 0F
- **Tags**: `["LC10", "looming", "VR", "calcium"]`
- **flocroscopeRef**: `"flocroscope-session-2026-0219-001"`
- **summaryPlots**: `[{url: "demo-lc10-tuning.jpg", caption: "LC10 size-speed tuning", plotType: "tuning-curve"}, {url: "demo-ball-traces.jpg", caption: "Ball traces during looming", plotType: "trajectory"}]`

### Demo Experiment 6: Abandoned Dissection

- **Title**: "TH-GFP brain dissection for dopamine mapping"
- **Type**: dissection | **Status**: abandoned | **Date**: 10 days ago
- **Owner**: "Kim" | **Source**: stock "TH-GFP (#14)" | 6M 6F
- **Notes**: "ABANDONED: GFP signal too weak. Will try TH-LexA > LexAop-GFP instead."
- **Tags**: `["dopamine", "TH", "abandoned"]`

### Demo Experiment 7: Planned VR

- **Title**: "VR stripe fixation behavior characterization"
- **Type**: vr | **Status**: planned | **Date**: 3 days from now
- **Owner**: "Kim" | **Source**: stock "Canton-S (#1)" | null M, null F
- **Tags**: `["VR", "fixation", "wild-type"]`

### Demo Tags (Pre-Loaded into `flab_tags`)

| Name | Category | Color | Metadata |
|------|----------|-------|----------|
| batch3 | general | `#71717a` | `{}` |
| retinal | general | `#f97316` | `{}` |
| LC10 | general | `#10b981` | `{}` |
| calcium | general | `#0ea5e9` | `{}` |
| confocal | general | `#8b5cf6` | `{}` |
| whole-brain | general | `#a78bfa` | `{}` |
| GFP | general | `#22c55e` | `{}` |
| courtship | general | `#f43f5e` | `{}` |
| dopamine | general | `#f59e0b` | `{}` |
| looming | general | `#06b6d4` | `{}` |
| VR | general | `#06b6d4` | `{}` |
| fixation | general | `#71717a` | `{}` |
| wild-type | general | `#71717a` | `{}` |
| fru | general | `#ec4899` | `{}` |
| TH | general | `#f59e0b` | `{}` |
| CsChrimson | general | `#ef4444` | `{}` |
| DNa02 | general | `#10b981` | `{}` |
| optogenetics | general | `#ef4444` | `{}` |
| abandoned | general | `#f43f5e` | `{}` |
| anti-GFP | antibody | `#22c55e` | `{host: "rabbit", dilution: "1:500", target: "GFP"}` |
| nc82 | antibody | `#3b82f6` | `{host: "mouse", dilution: "1:100", target: "Bruchpilot"}` |

---

## 14. Research Sources

This plan synthesizes findings from the following research reports:

| Report | Lines | Key Contributions |
|--------|-------|-------------------|
| `research/ux-workflow-design.md` | 3,142 | Benchling deep-dive, Kanban design, filter UX, form patterns, auto-save, mobile bench-side UX, accessibility, wireframes, demo data, component hierarchy |
| `research/data-architecture.md` | 3,705 | Normalized schema with `flab_` prefix, RLS policies, sync strategy, LWW justification, audit trail design, localStorage key map, JSONB metadata schemas, field maps, sync engine code |
| `research/visualization-dashboard.md` | 2,603 | Plotly.js recommendation, chart configurations, z-stack viewer code, SVG heatmap calendar, gallery/lightbox components, metric card designs, activity feed |
| `research/collaboration-audit.md` | 2,436 | Soft advisory locking via Supabase Presence, hybrid audit trail, review/approval workflow, state machine design, commenting system, ALCOA+ principles |
| `research/integration-crosslinks.md` | 4,362 | Deep link URL scheme, bidirectional Flomington links, Flocroscope integration, FlyBase/BDSC URLs, source picker implementation, shared localStorage, QR codes |
| `research/database-architecture.md` | 2,150 | `text[]` tags performance benchmarks (7x faster than junction table), JSONB validation, simpler schema, trigger-based audit, free tier analysis |
| `research/synthesis-benchling-rspace-scinote.md` | 1,567 | Benchling NPS -16, simplicity as competitive advantage, RSpace form+template pattern, SciNote 3-tier hierarchy, feature comparison matrix |
| `research/synthesis-labarchives-quartzy-snapgene.md` | 1,671 | Widget system, onboarding patterns, auto-logoff as top complaint, Duke survey data, copy-experiment as top request |
| `research/synthesis-flybase-openbis-sapio-labkey.md` | 2,139 | FlyBase API endpoints, Chado schema, genotype nomenclature, `formatGenotype()` function, FBbt anatomy terms, OpenBIS Dropbox ETL pattern |
| `research/synthesis-notion-asana-monday.md` | 2,156 | View types (table/board/calendar/gallery), relation properties, automation rules, Monday.com color system, adoption strategy |
