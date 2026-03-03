# Flobratory Data Architecture Research Report

> Deep research into data models, sync strategies, and schema design for a Drosophila experiment lifecycle manager. Based on 50+ web searches across Benchling, LIMS systems, metadata standards, Supabase patterns, and PostgreSQL best practices.

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Industry Analysis: Lab Tool Data Models](#2-industry-analysis)
3. [Metadata Standards Deep Dive](#3-metadata-standards)
4. [PLAN.md Schema Critique](#4-schema-critique)
5. [Recommended Data Model](#5-recommended-data-model)
6. [Complete Supabase Schema (SQL)](#6-supabase-schema)
7. [Row-Level Security Policies](#7-rls-policies)
8. [Audit Trail Design](#8-audit-trail)
9. [Sync Strategy: localStorage to Supabase](#9-sync-strategy)
10. [Data Validation Rules](#10-data-validation)
11. [File Reference and Attachment Patterns](#11-file-references)
12. [Tagging System Design](#12-tagging-system)
13. [Data Export Formats](#13-data-export)
14. [Migration from Flomington Exp Bank](#14-migration)
15. [Schema Evolution Strategy](#15-schema-evolution)
16. [Performance Analysis](#16-performance)
17. [Multi-App Shared Supabase Patterns](#17-multi-app)
18. [localStorage Type Definitions](#18-type-definitions)
19. [Supabase Free Tier Constraints and Mitigations](#19-free-tier)
20. [Realtime Setup and Echo Suppression](#20-realtime)
21. [Full-Text Search for Experiment Discovery](#21-full-text-search)
22. [JSONB Metadata Validation with pg_jsonschema](#22-jsonschema)
23. [Audit Log Partitioning (Phase 2)](#23-partitioning)
24. [Enhanced Sync Algorithm with Complete Edge Case Handling](#24-sync-algorithm)
25. [Extended Data Validation](#25-extended-validation)
26. [Complete Schema Evolution Migration Scripts](#26-migrations)
27. [Extended Performance Analysis](#27-performance)
28. [Appendix: Complete Setup Script](#28-setup-script)
29. [Sources](#29-sources)

---

## 1. Executive Summary <a name="1-executive-summary"></a>

This report provides a comprehensive data architecture design for Flobratory based on deep research into industry tools (Benchling, eLabFTW, OpenBIS, OpenSpecimen, SENAITE), metadata standards (ISA framework, NWB, BIDS-Microscopy, MIAPPE), and Supabase/PostgreSQL best practices.

### Key Recommendations

1. **Normalize the schema** -- separate experiments from fly sources, results, file references, and audit logs. The PLAN.md single wide table approach works for Phase 1 but limits querying and data integrity.

2. **Use JSONB strategically** -- JSONB is 15,000x faster than EAV with GIN indexes for containment queries, and results in 3x smaller databases than EAV (Source: [Replacing EAV with JSONB](https://coussej.github.io/2016/01/14/Replacing-EAV-with-JSONB-in-PostgreSQL/)). Use it for type-specific metadata (imaging params, stim protocols) but NOT for data that needs cross-record querying (tags, antibodies, edit history).

3. **Separate audit trail table** -- the PLAN.md approach of a capped 50-entry JSONB array loses history permanently, is not queryable across experiments, and is not atomic under concurrent writes. Use a dedicated `audit_log` table with a PostgreSQL trigger function, or Supabase's `supa_audit` extension.

4. **Add `experiment_sources` junction table** -- experiments routinely use flies from multiple genotypes (experimental + control). The single-source PLAN.md design is too limiting.

5. **Soft deletes are mandatory** -- without `deleted_at`, offline sync breaks when device A deletes a record while device B is offline.

6. **localStorage is adequate** -- at ~2 KB/experiment, Flobratory will use ~1 MB/year for a lab generating 10 experiments/week. The 5-10 MB localStorage limit per origin gives 5-10 years of headroom. IndexedDB (1 GB+ capacity) is available as an upgrade path but adds complexity that is unnecessary now.

7. **Last-Write-Wins (LWW) is sufficient** -- for a lab of 7 users where simultaneous edits to the same experiment are rare (~<1% of writes), LWW with `updatedAt` timestamps is pragmatically correct. CRDTs add significant complexity (unbounded state growth, garbage collection, library dependencies) without proportional benefit.

8. **Share the Supabase project but namespace tables** -- prefix all Flobratory tables with `flab_` to avoid collisions with Flomington's `stocks`, `crosses`, `pins` tables.

### Architecture Decision Records

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Storage layer | localStorage (not IndexedDB) | Matches Flomington pattern; 5-10 MB limit is sufficient; synchronous API is simpler; Flomington's `useLS` hook is battle-tested |
| Sync strategy | LWW by `updatedAt` | Small team (<10), rare conflicts, matches Flomington pattern, no external dependencies |
| Flexible metadata | JSONB column | 15,000x faster than EAV with GIN index; 3x smaller storage; no need for separate property tables |
| Audit trail | Separate table + trigger | Queryable, atomic, unlimited history, no bloat on experiment rows |
| Tag storage | Junction table (`experiment_tags`) | Enables foreign key constraints, index statistics, and "find all experiments with tag X" queries |
| Antibody storage | Normalized table | Enables "which experiments used anti-GFP?" queries; reusable across experiments |
| File references | Separate `attachments` table | Unified model for z-stacks, plots, documents; sortable; typed |
| Soft deletes | `deleted_at` column | Required for offline sync correctness |
| Table namespace | `flab_` prefix | Avoids collision with Flomington tables in shared Supabase project |

---

## 2. Industry Analysis: Lab Tool Data Models <a name="2-industry-analysis"></a>

### 2.1 Benchling

Benchling is the most widely-used commercial ELN/LIMS in biotech. Its data model provides strong design patterns.

**Registry (Entity Storage)**
- Entities are typed objects (plasmids, cell lines, strains, antibodies, custom entities) stored in a central Registry.
- Each entity type has a **Schema** defining required/optional fields with typed values. Available types include: text, number, dropdown, entity link, date, checkbox, blob link, and more. (Source: [Benchling Schemas](https://docs.benchling.com/docs/schemas))
- **Schema fields** are typed, validated, and connected to the schema definition. **Custom fields** are free-form text, any name, no validation. This dual approach is instructive -- Flobratory should have both structured columns and a JSONB escape hatch.
- **Fieldsets** (2025 addition) allow shared structural constraints across multiple schemas, reducing data entry errors.
- **Parent-child entity links** model lineage: a plasmid (parent) can have multiple plasmid preps (children). The child schema designates which parent schemas are valid. (Source: [Enable Parent-Child Entity Links](https://help.benchling.com/hc/en-us/articles/25255835349773-Enable-Parent-Child-Entity-Links))

**Result Tables (Structured Experimental Data)**
- Result Tables live inside notebook entries and capture structured assay data.
- Defined by **Result Schemas** that enforce column types, required fields, and validation rules.
- Field types include float (with configurable decimal precision via `"decimalPrecision": 3` in JSON config), entity links, dropdowns, dates, and text.
- Result tables link back to Registry entities, creating bidirectional connections between samples and outcomes. (Source: [Configure Result schemas](https://help.benchling.com/hc/en-us/articles/39954802087949-Configure-Result-schemas))

**Audit Trail**
- Every record modification is logged with user ID, timestamp, and change details.
- Version history on notebook entries allows recovering earlier versions.
- Electronic signatures lock all earlier versions (read-only).
- Audit Trail API (V2 stable) enables programmatic retrieval in PDF/CSV format.
- Deleted archived rows in structured tables are now logged as audit events.
(Source: [Configuring audit logs](https://help.benchling.com/hc/en-us/articles/19617775113229-Configuring-audit-logs))

**Takeaway for Flobratory**: Benchling's separation of entity definitions (Registry schemas) from experimental observations (Result tables) is the gold standard. For Flobratory Phase 1, the experiment record IS both the entity and the observation. For Phase 2, adding an `experiment_results` table for structured per-trial data follows this pattern.

### 2.2 eLabFTW (Open Source ELN)

eLabFTW is the most popular open-source electronic lab notebook (MySQL backend). Its schema reveals how a mature ELN structures data.

**Core Tables** (Source: [eLabFTW GitHub discussions](https://github.com/elabftw/elabftw/discussions/3393)):
- `experiments` -- core experiment records with title, date, body (rich text)
- `items` -- database items/resources (reagents, equipment, etc.)
- `experiments_templates` / `item_types` -- templates for creating new entries
- `uploads` -- file attachments (with a `type` column: experiments, items, or experiments_templates)
- `tags2entity` -- junction table linking tags to entities (polymorphic, with entity type column)
- `x_steps` -- checklist steps per experiment
- `x_revisions` -- version history per experiment
- `x_comments` -- comments per experiment

**Metadata System** (Source: [eLabFTW Metadata docs](https://doc.elabftw.net/metadata.html)):
- Since v4.0, eLabFTW stores custom metadata as a JSONB column on experiments/items.
- The `extra_fields` key in the JSON defines custom form fields with properties:
  - `type`: date, select, number, radio, checkbox, text, url, email, time, datetime-local
  - `value`: the current value
  - `position`: ordering integer
  - `options`: array of choices for select/radio
  - `blank_value_on_duplicate`: boolean
  - `required`: boolean
- Groups can organize fields visually.

**Takeaway for Flobratory**: eLabFTW's `extra_fields` pattern in JSONB is exactly what Flobratory's `metadata` column should look like. The `x_steps` and `x_revisions` patterns confirm that steps (protocol) and revision history belong in separate tables for a mature system, but can start as embedded fields.

### 2.3 OpenBIS (ETH Zurich)

OpenBIS is a data management platform from ETH Zurich for complex biological experiments. (Source: [OpenBIS paper, BMC Bioinformatics](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-12-468))

**Hierarchy**: Space -> Project -> Experiment/Collection -> Sample -> Dataset

**Key Concepts**:
- **Entity types** (Experiment Types, Sample Types, Dataset Types) define schemas for each level
- **Property Types** are reusable, typed metadata fields that can be attached to any entity type
- Parent-child relationships between samples and between datasets
- **Structured + unstructured metadata**: typed properties for known fields, free-text for everything else
- Access control via Spaces with role-based permissions (observer, user, admin)

**Takeaway for Flobratory**: OpenBIS's hierarchy (Space -> Project -> Experiment -> Sample -> Dataset) maps to Flobratory as: Lab -> Project (Phase 2) -> Experiment -> Fly Source -> Raw Data. The concept of reusable Property Types maps to Flobratory's tag system.

### 2.4 LIMS Systems (OpenSpecimen, SENAITE, LabWare)

**OpenSpecimen** (Biobanking LIMS, 70+ institutions):
- Hierarchical: Collection Protocols -> Participants -> Visits -> Specimens -> Aliquots/Derivatives
- Custom forms attachable at any level (participant, visit, specimen)
- Field types: text, numeric, radio, checkbox, dropdowns, date pickers, sub-forms
- 100% REST API coverage

**SENAITE** (Open-source LIMS):
- Workflow-driven: samples move through defined states (registered -> received -> to_be_verified -> verified -> published)
- Permissions, visibility, and available actions depend on workflow state
- RESTful JSON API mediates between core and any external frontend

**Takeaway for Flobratory**: SENAITE's state-driven approach maps directly to Flobratory's `status` field. Available actions (edit protocol, add results, mark complete) should depend on status:
- `planned`: all fields editable, can transition to `in-progress` or `abandoned`
- `in-progress`: all fields editable, can transition to `complete` or `abandoned`
- `complete`: limited editing (notes, tags), requires confirmation to reopen
- `abandoned`: read-only, can be reopened to `planned`

### 2.5 FlyDisco (Branson Lab, Janelia)

FlyDisco is directly relevant -- it is a system for automated Drosophila behavioral analysis with optogenetic stimulation. (Source: [FlyDisco paper](https://www.janelia.org/publication/the-fly-disco-hardware-and-software-for-optogenetics-and-fine-grained-fly-behavior))

**Metadata approach**:
- Configuration-file-driven: settings directories contain pipeline config and stage-specific parameter files
- Experiment metadata: genotype, protocol, stimulus parameters, hardware configuration
- Tracks 21 keypoints per fly for behavioral classification
- Optogenetics-specific summary statistics and data visualization
- Modular and resumable analysis pipeline

**Takeaway for Flobratory**: FlyDisco's metadata fields (genotype, protocol, stimulus config, hardware setup) overlap heavily with Flobratory's needs. The Flocroscope session reference should eventually store structured parameters matching FlyDisco's configuration approach.

---

## 3. Metadata Standards Deep Dive <a name="3-metadata-standards"></a>

### 3.1 ISA Framework (Investigation-Study-Assay)

The ISA framework is the most widely adopted metadata standard for life science experiments. (Source: [ISA Abstract Model](https://isa-specs.readthedocs.io/en/latest/isamodel.html))

**Three-Tier Hierarchy**:

**Investigation** (project-level context):
- Identifier, Title, Description
- Submission Date, Public Release Date
- Ontology Source References (controlled vocabularies used)
- Publications (related papers with DOIs)
- Contacts (people involved, with roles and affiliations)
- Contains one or more Studies

**Study** (research unit):
- Identifier, Title, Description, Submission/Release Dates
- Study Design Descriptors (type of study, e.g., "time course", "dose response")
- Study Factors (independent variables being manipulated)
- Study Protocols (methods with parameters and components)
- Source -> Sample provenance (directed acyclic graph)
- Contains one or more Assays

**Assay** (analytical measurement):
- Measurement Type (what is being measured, e.g., "transcription profiling")
- Technology Type (how, e.g., "DNA microarray")
- Technology Platform (specific instrument/system)
- Links to Study Protocols applied
- Data Files (raw and processed, with format)
- Sample -> Extract -> Data provenance

**ISA-Tab File Structure** (Source: [ISA-Tab format](https://isa-specs.readthedocs.io/en/latest/isatab.html)):
- `i_investigation.txt`: Investigation metadata in column-oriented format, divided into sections
- `s_study.txt`: Study table file with rows = samples, columns = Source Name, Characteristics[], Protocol REF, Sample Name
- `a_assay.txt`: Assay table file with rows = measurements, columns = Sample Name, Protocol REF, Parameter Value[], Data File

Column header conventions:
- `Characteristics[organism]` -- material property
- `Parameter Value[temperature]` -- process parameter
- `Factor Value[dose]` -- experimental variable
- `Unit[degree Celsius]` -- unit qualification
- Each value can have `Term Accession Number` and `Term Source REF` for ontology annotations

**ISA-JSON Structure** (Source: [ISA-JSON format](https://isa-specs.readthedocs.io/en/latest/isajson.html)):

```json
{
  "@id": "investigation-001",
  "identifier": "i1",
  "title": "Investigation Title",
  "description": "...",
  "submissionDate": "2026-03-01",
  "studies": [
    {
      "@id": "study-001",
      "identifier": "s1",
      "title": "Study Title",
      "studyDesignDescriptors": [
        { "annotationValue": "time series design" }
      ],
      "factors": [
        { "factorName": "dose", "factorType": { "annotationValue": "dose" } }
      ],
      "protocols": [
        {
          "name": "two-photon calcium imaging",
          "protocolType": { "annotationValue": "data acquisition" },
          "parameters": [
            { "parameterName": { "annotationValue": "excitation wavelength" } }
          ]
        }
      ],
      "materials": {
        "sources": [{ "@id": "source-001", "name": "elav-GAL4 x UAS-GCaMP7f" }],
        "samples": [{ "@id": "sample-001", "name": "fly-batch-1", "derivesFrom": ["source-001"] }]
      },
      "assays": [
        {
          "measurementType": { "annotationValue": "calcium imaging" },
          "technologyType": { "annotationValue": "two-photon microscopy" },
          "dataFiles": [{ "name": "run001.tif", "type": "Raw Data File" }]
        }
      ]
    }
  ]
}
```

**Mapping ISA to Flobratory**:

| ISA Concept | Flobratory Equivalent | Implementation |
|---|---|---|
| Investigation | Project grouping (Phase 2) | `flab_projects` table |
| Study | Experiment record | `flab_experiments` table |
| Study Factor | Experiment type + metadata fields | `type` column + `metadata` JSONB |
| Study Protocol | Protocol text + type-specific config | `protocol` column + `metadata` JSONB |
| Assay | Individual measurement session | Phase 2: `flab_results` table |
| Source Material | Flomington stock/cross | `flab_experiment_sources` junction |
| Sample | Actual flies used | `male_count`, `female_count`, `fly_age` on source |
| Data File | Raw data reference | `raw_data_path` + `flab_attachments` table |
| Ontology Annotation | Tag with category | `flab_tags` table with `category` column |

### 3.2 NWB (Neurodata Without Borders)

NWB is the standard for neurophysiology data, directly relevant for 2P and optogenetics experiments. (Sources: [NWB Format Spec](https://nwb-schema.readthedocs.io/en/latest/format.html), [PyNWB ophys tutorial](https://pynwb.readthedocs.io/en/stable/tutorials/domain/ophys.html))

**Required NWBFile fields**:
- `session_description` (text)
- `identifier` (unique string)
- `session_start_time` (datetime with timezone)

**Subject metadata**:
- species, genotype, age, sex, description, subject_id
- For Drosophila: genotype is the GAL4/UAS cross name

**Two-Photon Imaging (ophys) hierarchy**:
1. `Device` -- microscope (name, description, manufacturer)
2. `OpticalChannel` -- per channel (name, description, emission_lambda in nm) **[REQUIRED]**
3. `ImagingPlane` -- imaging configuration (name, optical_channel, description, device, excitation_lambda, imaging_rate, indicator, location) **[REQUIRED for TwoPhotonSeries]**
4. `TwoPhotonSeries` -- raw data (name, data, imaging_plane, rate, unit)
5. `PlaneSegmentation` -- ROIs (DynamicTable, each row = one ROI)
6. `DfOverF` -- processed fluorescence traces

**Optogenetics hierarchy**:
1. `Device` -- stimulation device
2. `OptogeneticStimulusSite` -- stimulation location (name, device, description, excitation_lambda, location)
3. `OptogeneticSeries` -- stimulus time series (data, site, timestamps)
4. NWB extension `ndx-optogenetics` adds: stimulation hardware details, viral vectors, injection procedures

**Critical metadata fields for Flobratory (drawn from NWB)**:

For **optogenetics** experiments:
- `excitation_lambda` (stimulation wavelength, e.g., 625 nm for CsChrimson)
- LED/laser power (mW/cm2)
- Stimulus protocol (on/off timing)
- Retinal concentration and duration
- Fly age (days post eclosion)

For **2P imaging** experiments:
- `excitation_lambda` (e.g., 920 nm for GCaMP)
- `emission_lambda` per channel
- Objective (e.g., 25x 1.05NA water)
- Indicator (GCaMP7f, jRGECO1a, etc.)
- Brain region / imaging location
- Frame rate, z-planes, trial count

For **immunostaining**:
- Fixation method and duration
- Primary/secondary antibodies with host, dilution, target
- Mounting medium
- Microscope used for imaging
- Z-stack parameters (slices, step size)

### 3.3 BIDS-Microscopy Extension

BIDS (Brain Imaging Data Structure) Microscopy extension introduces: (Source: [BIDS Microscopy Spec](https://bids-specification.readthedocs.io/en/stable/modality-specific-files/microscopy.html))

- `sample-<label>` entity for distinguishing samples
- `stain-<label>` for different stains/antibodies
- `chunk-<label>` for tiled acquisitions
- Sidecar JSON files for metadata alongside data files
- OME-ZARR support for large microscopy data

**Key insight**: The BIDS sidecar pattern (small JSON alongside large data files) is exactly what Flobratory should be. The experiment record IS the sidecar metadata for whatever lives on the LMB server.

### 3.4 MIAPPE (Minimum Information About Plant Phenotyping)

While plant-focused, MIAPPE's checklist approach is instructive:
- Minimum required fields per experiment type
- Experiment completion should require certain fields to be filled
- Validation rules that vary by experiment category

**Applied to Flobratory**: Before marking an experiment as `complete`, enforce minimum metadata:
- All types: title, date, owner, at least one source, protocol (non-empty)
- Optogenetics: stimulus wavelength, power, protocol timing, retinal info
- 2P: excitation wavelength, objective, indicator, brain region
- Immunostain: at least one antibody, fixation method
- Behavior/FlyDisco: arena type, trial duration, number of flies

---

## 4. PLAN.md Schema Critique <a name="4-schema-critique"></a>

### What the Current Schema Gets Right

1. **Simple and pragmatic** -- a single table is fast to implement and matches the team's Flomington experience
2. **Denormalized source name** -- avoids cross-app lookups for display
3. **Type-conditional UI** -- showing different fields based on `type` is good UX
4. **Tag system** -- separate `tags` table with autocomplete and usage counting is well-designed
5. **Edit history on the record** -- simple for Phase 1

### Issues Identified

**Issue 1: Single-source limitation (HIGH priority)**
The schema supports only ONE source per experiment. In practice, experiments routinely use flies from multiple crosses (experimental genotype + control genotype) or compare a cross against a background stock. A junction table is essential.

**Issue 2: Edit history as JSONB array (HIGH priority)**
- Capped at 50 entries = permanent history loss
- Cannot query "all changes by user X across all experiments"
- JSONB array append is not atomic under concurrent writes
- Every save rewrites the entire array (I/O waste)
- Audit logs have a "write-heavy, read-seldom" profile -- they belong in an append-only table, not embedded in the record

**Issue 3: No soft deletes (HIGH priority)**
Hard deletes break offline sync. If device A deletes while device B is offline, device B will re-push the deleted record on next sync, creating a zombie. Soft deletes (with `deleted_at` timestamp) solve this.

**Issue 4: Wide table with type-conditional nullable columns (MEDIUM)**
Fields like `antibodies`, `stainProtocol`, `zStackPreview` only apply to immunostain experiments. Having them as nullable columns is technically wasteful but pragmatically acceptable for <1000 records. JSONB `metadata` is cleaner.

**Issue 5: Missing critical metadata fields (MEDIUM)**
For reproducibility (per NWB, BIDS, and calcium imaging checklists):
- Fly age (days post eclosion) -- the #1 most important variable for Drosophila experiments
- Rearing temperature
- Retinal concentration and duration (optogenetics)
- Excitation wavelength, objective, indicator (2P)
- Fixation method, mounting medium (immunostain)

**Issue 6: No project/investigation grouping (LOW, Phase 2)**
Related experiments have no grouping beyond tags.

**Issue 7: File storage strategy unclear (MEDIUM)**
The schema stores URLs/base64 but does not specify where uploaded files actually live.

**Issue 8: No table namespacing (MEDIUM)**
The PLAN.md tables (`experiments`, `tags`) have generic names that could collide with Flomington or future apps sharing the same Supabase project.

---

## 5. Recommended Data Model <a name="5-recommended-data-model"></a>

### Entity Relationship Diagram

```
flab_projects (Phase 2)
  |-- 1:N --> flab_experiments
                |-- 1:N --> flab_experiment_sources (junction to Flomington)
                |-- M:N --> flab_tags (via flab_experiment_tags junction)
                |-- 1:N --> flab_experiment_antibodies
                |-- 1:N --> flab_attachments
                |-- 1:N --> flab_audit_log (via trigger, server-only)

flab_tags (shared tag library, autocomplete)
```

### Table Definitions with Type Annotations

All tables use the `flab_` prefix to namespace within the shared Supabase project.

#### `flab_experiments` (Core record)

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | uuid PK | NO | `uuid_generate_v4()` | Unique identifier |
| `project_id` | uuid FK | YES | NULL | Link to project (Phase 2) |
| `title` | text | NO | `''` | Short descriptive name |
| `type` | text | NO | `'other'` | CHECK constraint enum |
| `status` | text | NO | `'planned'` | CHECK constraint enum |
| `date` | date | YES | NULL | Experiment date |
| `owner` | text | NO | `''` | User who ran the experiment |
| `protocol` | text | YES | `''` | Free-text protocol steps |
| `notes` | text | YES | `''` | Observations, issues |
| `raw_data_path` | text | YES | `''` | LMB server path |
| `flocroscope_ref` | text | YES | `''` | Flocroscope session ID |
| `metadata` | jsonb | NO | `'{}'` | Type-specific flexible fields |
| `created_at` | timestamptz | NO | `now()` | Creation timestamp |
| `updated_at` | timestamptz | NO | `now()` | Last modification |
| `updated_by` | text | YES | `''` | Last editor's name |
| `deleted_at` | timestamptz | YES | NULL | Soft delete (NULL = active) |

Valid `type` values: `optogenetics`, `2p`, `2p+vr`, `behavior`, `flydisco`, `vr`, `dissection`, `immunostain`, `other`

Valid `status` values: `planned`, `in-progress`, `complete`, `abandoned`

#### `flab_experiment_sources` (Junction to Flomington)

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | uuid PK | NO | `uuid_generate_v4()` | |
| `experiment_id` | uuid FK | NO | | References `flab_experiments.id` |
| `source_type` | text | NO | | `'stock'` or `'cross'` |
| `source_id` | text | NO | | Flomington stock/cross ID |
| `source_name` | text | YES | `''` | Denormalized display name |
| `role` | text | NO | `'experimental'` | `experimental`, `control`, `driver`, `effector`, `other` |
| `male_count` | integer | NO | `0` | Males used |
| `female_count` | integer | NO | `0` | Females used |
| `fly_age` | text | YES | `''` | e.g., "3-5d PE" |
| `notes` | text | YES | `''` | Source-specific notes |

#### `flab_tags` (Shared tag library)

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | uuid PK | NO | `uuid_generate_v4()` | |
| `name` | text | NO | | Display name |
| `category` | text | NO | `'general'` | Tag category |
| `color` | text | YES | `''` | Hex color for pill |
| `metadata` | jsonb | NO | `'{}'` | Category-specific data |
| `usage_count` | integer | NO | `0` | For autocomplete sorting |
| `created_by` | text | YES | `''` | Who created it |
| `created_at` | timestamptz | NO | `now()` | |
| UNIQUE | `(name, category)` | | | Prevent duplicates |

Valid `category` values: `general`, `antibody`, `protocol`, `reagent`, `brain_region`, `custom`

#### `flab_experiment_tags` (Junction)

| Column | Type | Description |
|--------|------|-------------|
| `experiment_id` | uuid FK | References `flab_experiments.id` |
| `tag_id` | uuid FK | References `flab_tags.id` |
| PRIMARY KEY | `(experiment_id, tag_id)` | |

#### `flab_experiment_antibodies` (Normalized antibody usage)

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | uuid PK | NO | `uuid_generate_v4()` | |
| `experiment_id` | uuid FK | NO | | References `flab_experiments.id` |
| `tag_id` | uuid FK | YES | NULL | Link to antibody tag |
| `name` | text | NO | `''` | Antibody name |
| `host` | text | YES | `''` | Host species |
| `dilution` | text | YES | `''` | e.g., "1:500" |
| `target` | text | YES | `''` | What it labels |
| `is_primary` | boolean | NO | `true` | Primary vs secondary |
| `notes` | text | YES | `''` | |

#### `flab_attachments` (File references)

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | uuid PK | NO | `uuid_generate_v4()` | |
| `experiment_id` | uuid FK | NO | | References `flab_experiments.id` |
| `type` | text | NO | `'other'` | Attachment category |
| `name` | text | NO | `''` | Display name / filename |
| `url` | text | YES | `''` | External URL or public Supabase URL |
| `storage_path` | text | YES | `''` | Supabase Storage bucket path |
| `mime_type` | text | YES | `''` | e.g., `image/png` |
| `caption` | text | YES | `''` | Description |
| `metadata` | jsonb | NO | `'{}'` | Type-specific extras |
| `sort_order` | integer | NO | `0` | Display ordering |
| `created_at` | timestamptz | NO | `now()` | |
| `created_by` | text | YES | `''` | |

Valid `type` values: `z_stack_preview`, `summary_plot`, `image`, `document`, `data`, `other`

#### `flab_audit_log` (Edit history -- server only, not synced to localStorage)

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | bigserial PK | NO | auto | Auto-increment |
| `table_name` | text | NO | | e.g., `flab_experiments` |
| `record_id` | uuid | NO | | ID of changed record |
| `operation` | text | NO | | `INSERT`, `UPDATE`, `DELETE` |
| `changed_fields` | jsonb | YES | | `{ field: { old: ..., new: ... } }` |
| `full_record` | jsonb | YES | | Snapshot for INSERT/DELETE |
| `user_name` | text | YES | `''` | Who made the change |
| `created_at` | timestamptz | NO | `now()` | |

### JSONB `metadata` Schemas by Experiment Type

The `metadata` JSONB column stores type-specific fields. Here are the recommended schemas:

**Common fields (any type)**:
```json
{
  "flyAge": "3-5 days post eclosion",
  "rearingTemp": "25C",
  "lightCycle": "12:12 LD",
  "food": "standard cornmeal",
  "rearingHumidity": "60%"
}
```

**Optogenetics**:
```json
{
  "stimWavelength": "625nm",
  "stimIntensity": "10 mW/cm2",
  "stimProtocol": "10s on / 50s off x 3 repeats",
  "retinalConc": "0.4mM all-trans retinal",
  "retinalDuration": "3 days",
  "retinalFood": "standard + retinal",
  "lightSource": "Thorlabs M625L4 LED",
  "flyAge": "3-5d PE",
  "rearingTemp": "25C"
}
```

**2P / 2P+VR**:
```json
{
  "excitationWavelength": "920nm",
  "laserPower": "30mW at sample",
  "objective": "Nikon 25x 1.05NA water",
  "indicator": "GCaMP7f",
  "brainRegion": "mushroom body, gamma lobe",
  "frameRate": "30 Hz",
  "pixelSize": "0.5 um/px",
  "zPlanes": 1,
  "trialCount": 20,
  "trialDuration": "60s",
  "interTrialInterval": "30s",
  "stimulusType": "visual gratings",
  "microscope": "Bruker Ultima IV",
  "flyAge": "3-5d PE"
}
```

**Immunostain**:
```json
{
  "fixationMethod": "4% PFA in PBS, 20 min RT",
  "permeabilization": "0.3% PBST, 3x 10 min",
  "blockingBuffer": "5% NGS in PBST, 1h RT",
  "mountingMedium": "Vectashield with DAPI",
  "microscope": "Leica SP8",
  "objective": "63x 1.4NA oil",
  "zStackSlices": 40,
  "zStepSize": "1 um",
  "channels": ["GFP (488nm)", "nc82 (647nm)", "DAPI (405nm)"],
  "imageFormat": "Leica .lif",
  "flyAge": "3-5d PE"
}
```

**Behavior / FlyDisco**:
```json
{
  "arenaType": "fly bubble",
  "arenaTemp": "25C",
  "arenaHumidity": "50%",
  "trialDuration": "300s",
  "numFlies": 10,
  "trackingMethod": "FlyTracker",
  "analysisVersion": "FlyDisco v2.1",
  "flyAge": "3-5d PE",
  "lightProtocol": "30s dark, 10s 625nm LED, 60s dark, repeat x3"
}
```

**VR**:
```json
{
  "vrSystem": "fictrac + FicTrac v2",
  "displayType": "LED arena",
  "stimulusType": "closed-loop bar tracking",
  "frameRate": "120 Hz",
  "flyAge": "3-5d PE",
  "walkingSubstrate": "air-supported ball"
}
```

---

## 6. Complete Supabase Schema (SQL) <a name="6-supabase-schema"></a>

Every design decision is explained in comments.

```sql
-- ============================================================
-- FLOBRATORY SCHEMA v1.0
-- Target: Supabase (PostgreSQL 15+)
-- Shared project with Flomington (stocks, crosses, pins tables)
-- All tables prefixed with flab_ to avoid namespace collisions
-- ============================================================

-- UUID generation (likely already enabled by Flomington)
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- ============================================================
-- EXPERIMENTS
-- The core table. Each row = one experiment session.
--
-- Design decisions:
-- 1. CHECK constraints instead of PostgreSQL ENUMs for type/status
--    because ENUMs cannot have values removed and require DROP/CREATE
--    to modify. CHECK constraints can be altered with a simple
--    ALTER TABLE ... DROP/ADD CONSTRAINT. This is critical for
--    schema evolution without downtime.
--    (Source: https://www.crunchydata.com/blog/enums-vs-check-constraints-in-postgres)
--
-- 2. JSONB metadata column for type-specific fields instead of
--    nullable columns. JSONB with GIN index is 15,000x faster than
--    EAV for containment queries and results in 3x smaller databases.
--    (Source: https://coussej.github.io/2016/01/14/Replacing-EAV-with-JSONB-in-PostgreSQL/)
--
-- 3. deleted_at for soft deletes -- required for offline sync.
--    Without it, a deletion on device A while device B is offline
--    causes device B to re-push the deleted record as a zombie.
--
-- 4. updated_at auto-maintained by trigger for LWW conflict resolution.
-- ============================================================
CREATE TABLE flab_experiments (
  id            uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  project_id    uuid,                              -- Phase 2: FK to flab_projects
  title         text NOT NULL DEFAULT '',
  type          text NOT NULL DEFAULT 'other'
                  CHECK (type IN (
                    'optogenetics', '2p', '2p+vr', 'behavior',
                    'flydisco', 'vr', 'dissection', 'immunostain', 'other'
                  )),
  status        text NOT NULL DEFAULT 'planned'
                  CHECK (status IN ('planned', 'in-progress', 'complete', 'abandoned')),
  date          date,
  owner         text NOT NULL DEFAULT '',
  protocol      text DEFAULT '',
  notes         text DEFAULT '',
  raw_data_path text DEFAULT '',
  flocroscope_ref text DEFAULT '',
  metadata      jsonb NOT NULL DEFAULT '{}'::jsonb,
  created_at    timestamptz NOT NULL DEFAULT now(),
  updated_at    timestamptz NOT NULL DEFAULT now(),
  updated_by    text DEFAULT '',
  deleted_at    timestamptz DEFAULT NULL             -- NULL = active record
);

-- INDEX STRATEGY:
-- Partial indexes exclude soft-deleted records (WHERE deleted_at IS NULL)
-- to keep the active working set small and fast.
-- Expected data volume: ~500 experiments/year, ~5000 over 10 years.
-- At this scale, ALL indexes will fit in memory (PostgreSQL shared_buffers).

-- For filtering by status on the experiment list page
CREATE INDEX idx_flab_exp_status ON flab_experiments(status)
  WHERE deleted_at IS NULL;

-- For filtering by type on the experiment list page
CREATE INDEX idx_flab_exp_type ON flab_experiments(type)
  WHERE deleted_at IS NULL;

-- For filtering by owner
CREATE INDEX idx_flab_exp_owner ON flab_experiments(owner)
  WHERE deleted_at IS NULL;

-- For sorting by date (most common sort)
CREATE INDEX idx_flab_exp_date ON flab_experiments(date DESC)
  WHERE deleted_at IS NULL;

-- For finding recently soft-deleted records (cleanup/purge job)
CREATE INDEX idx_flab_exp_deleted ON flab_experiments(deleted_at)
  WHERE deleted_at IS NOT NULL;

-- GIN index for JSONB metadata queries.
-- Uses jsonb_path_ops operator class which is smaller and faster
-- than the default operator class, but only supports the @> operator.
-- This is sufficient for our use case (e.g., WHERE metadata @> '{"indicator":"GCaMP7f"}')
-- (Source: https://supabase.com/docs/guides/database/postgres/indexes)
CREATE INDEX idx_flab_exp_metadata ON flab_experiments
  USING GIN (metadata jsonb_path_ops);

-- Auto-update updated_at timestamp on any modification.
-- This is the backbone of the LWW sync strategy.
CREATE OR REPLACE FUNCTION flab_update_timestamp()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER flab_experiments_updated_at
  BEFORE UPDATE ON flab_experiments
  FOR EACH ROW EXECUTE FUNCTION flab_update_timestamp();

-- ============================================================
-- EXPERIMENT SOURCES
-- Junction table linking experiments to Flomington stocks/crosses.
--
-- Design decision: Separate table instead of single source columns
-- on experiments, because:
-- 1. Experiments often compare experimental vs control genotypes
-- 2. Some experiments use flies from multiple crosses
-- 3. The 'role' column tracks WHY each source is in the experiment
-- 4. Fly counts and age are per-source, not per-experiment
-- ============================================================
CREATE TABLE flab_experiment_sources (
  id              uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  experiment_id   uuid NOT NULL REFERENCES flab_experiments(id) ON DELETE CASCADE,
  source_type     text NOT NULL CHECK (source_type IN ('stock', 'cross')),
  source_id       text NOT NULL,                     -- Flomington stock/cross ID
  source_name     text DEFAULT '',                   -- Denormalized for display
  role            text NOT NULL DEFAULT 'experimental'
                    CHECK (role IN ('experimental', 'control', 'driver', 'effector', 'other')),
  male_count      integer NOT NULL DEFAULT 0 CHECK (male_count >= 0),
  female_count    integer NOT NULL DEFAULT 0 CHECK (female_count >= 0),
  fly_age         text DEFAULT '',                   -- e.g. "3-5d PE"
  notes           text DEFAULT ''
);

-- For loading all sources for an experiment (the most common query)
CREATE INDEX idx_flab_src_experiment ON flab_experiment_sources(experiment_id);

-- For "find all experiments using this stock/cross" (cross-app deep link)
CREATE INDEX idx_flab_src_source ON flab_experiment_sources(source_id);

-- ============================================================
-- TAGS (shared tag library for autocomplete)
--
-- Design decision: Separate tags table + junction table instead of
-- JSONB array on experiments, because:
-- 1. Foreign key constraints ensure referential integrity
-- 2. PostgreSQL can maintain index statistics on junction table
--    (JSONB arrays have no statistics, planner flies blind)
--    (Source: https://www.heap.io/blog/when-to-avoid-jsonb-in-a-postgresql-schema)
-- 3. "Find all experiments with tag X" is a simple JOIN, not a
--    JSONB containment scan across all experiments
-- 4. Tag metadata (color, category) lives in one place, not
--    duplicated across every experiment's JSONB
-- ============================================================
CREATE TABLE flab_tags (
  id          uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  name        text NOT NULL,
  category    text NOT NULL DEFAULT 'general'
                CHECK (category IN (
                  'general', 'antibody', 'protocol', 'reagent',
                  'brain_region', 'custom'
                )),
  color       text DEFAULT '',
  metadata    jsonb NOT NULL DEFAULT '{}'::jsonb,
  usage_count integer NOT NULL DEFAULT 0 CHECK (usage_count >= 0),
  created_by  text DEFAULT '',
  created_at  timestamptz NOT NULL DEFAULT now(),
  UNIQUE(name, category)                              -- Prevent duplicate tags
);

-- ============================================================
-- EXPERIMENT_TAGS (junction table)
-- ============================================================
CREATE TABLE flab_experiment_tags (
  experiment_id uuid NOT NULL REFERENCES flab_experiments(id) ON DELETE CASCADE,
  tag_id        uuid NOT NULL REFERENCES flab_tags(id) ON DELETE CASCADE,
  PRIMARY KEY (experiment_id, tag_id)
);

-- For "find all experiments with this tag" queries
CREATE INDEX idx_flab_et_tag ON flab_experiment_tags(tag_id);

-- ============================================================
-- EXPERIMENT ANTIBODIES (normalized antibody usage)
--
-- Design decision: Normalized table instead of JSONB array because:
-- 1. Enables "which experiments used anti-GFP?" queries
-- 2. Antibody details are reusable across experiments via tag_id link
-- 3. Primary/secondary distinction is important for staining protocols
-- ============================================================
CREATE TABLE flab_experiment_antibodies (
  id              uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  experiment_id   uuid NOT NULL REFERENCES flab_experiments(id) ON DELETE CASCADE,
  tag_id          uuid REFERENCES flab_tags(id) ON DELETE SET NULL,
  name            text NOT NULL DEFAULT '',
  host            text DEFAULT '',                    -- mouse, rabbit, rat, chicken, etc.
  dilution        text DEFAULT '',                    -- e.g. "1:500"
  target          text DEFAULT '',                    -- what it labels
  is_primary      boolean NOT NULL DEFAULT true,
  notes           text DEFAULT ''
);

CREATE INDEX idx_flab_ab_experiment ON flab_experiment_antibodies(experiment_id);

-- ============================================================
-- ATTACHMENTS (unified file references)
--
-- Design decision: Single attachments table instead of three JSONB
-- fields (zStackPreview, summaryPlots, attachments) because:
-- 1. Unified model -- all file references in one table
-- 2. Sortable via sort_order column
-- 3. Typed via type column (z_stack_preview, summary_plot, etc.)
-- 4. Queryable ("find all summary plots across all experiments")
-- 5. metadata JSONB handles type-specific extras (z-stack slice count,
--    plot type, channel info) without polluting the schema
-- ============================================================
CREATE TABLE flab_attachments (
  id              uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  experiment_id   uuid NOT NULL REFERENCES flab_experiments(id) ON DELETE CASCADE,
  type            text NOT NULL DEFAULT 'other'
                    CHECK (type IN (
                      'z_stack_preview', 'summary_plot', 'image',
                      'document', 'data', 'other'
                    )),
  name            text NOT NULL DEFAULT '',
  url             text DEFAULT '',                    -- External URL or Supabase public URL
  storage_path    text DEFAULT '',                    -- Supabase Storage bucket path
  mime_type       text DEFAULT '',
  caption         text DEFAULT '',
  metadata        jsonb NOT NULL DEFAULT '{}'::jsonb, -- e.g. { slices: 40, channels: [...] }
  sort_order      integer NOT NULL DEFAULT 0,
  created_at      timestamptz NOT NULL DEFAULT now(),
  created_by      text DEFAULT ''
);

CREATE INDEX idx_flab_att_experiment ON flab_attachments(experiment_id);
CREATE INDEX idx_flab_att_type ON flab_attachments(type);

-- ============================================================
-- AUDIT LOG (edit history -- SERVER ONLY, not synced to localStorage)
--
-- Design decisions:
-- 1. Separate table (not JSONB on experiment) because:
--    - Queryable: "all changes by user X" is simple WHERE
--    - Atomic: INSERT is atomic, JSONB array append is not
--    - Unlimited: no 50-entry cap, history is never lost
--    - No bloat: experiment rows stay small
--    (Source: https://supabase.com/blog/postgres-audit)
--
-- 2. Server-only (not synced to localStorage) because:
--    - Audit logs are append-only and grow indefinitely
--    - They are primarily for admin review, not daily use
--    - Keeping server-only reduces localStorage usage
--    - The UI fetches audit entries on-demand
--
-- 3. bigserial instead of uuid for ID because:
--    - Audit logs are ordered by insertion time
--    - Serial IDs are smaller (8 bytes vs 16 bytes)
--    - Auto-increment is simpler for append-only data
--
-- 4. changed_fields stores field-level diffs for UPDATEs:
--    { "title": { "old": "old title", "new": "new title" },
--      "status": { "old": "planned", "new": "in-progress" } }
--    This enables showing "Flo changed status from planned to in-progress"
-- ============================================================
CREATE TABLE flab_audit_log (
  id              bigserial PRIMARY KEY,
  table_name      text NOT NULL,
  record_id       uuid NOT NULL,
  operation       text NOT NULL CHECK (operation IN ('INSERT', 'UPDATE', 'DELETE')),
  changed_fields  jsonb,                              -- For UPDATEs: { field: { old, new } }
  full_record     jsonb,                              -- For INSERT/DELETE: full snapshot
  user_name       text DEFAULT '',
  created_at      timestamptz NOT NULL DEFAULT now()
);

-- For fetching audit history for a specific record
CREATE INDEX idx_flab_audit_record ON flab_audit_log(record_id, created_at DESC);

-- For "all changes in table X recently" queries
CREATE INDEX idx_flab_audit_table ON flab_audit_log(table_name, created_at DESC);

-- ============================================================
-- AUDIT TRIGGER FUNCTION
-- Automatically records all changes to flab_experiments.
-- Computes field-level diffs for UPDATE operations.
-- Skips logging if only updated_at changed (avoids noise).
-- ============================================================
CREATE OR REPLACE FUNCTION flab_audit_trigger_fn()
RETURNS TRIGGER AS $$
DECLARE
  changes jsonb;
  col text;
  old_val jsonb;
  new_val jsonb;
BEGIN
  IF TG_OP = 'INSERT' THEN
    INSERT INTO flab_audit_log (table_name, record_id, operation, full_record, user_name)
    VALUES (
      TG_TABLE_NAME,
      NEW.id,
      'INSERT',
      to_jsonb(NEW),
      COALESCE(NEW.updated_by, NEW.owner, '')
    );
    RETURN NEW;

  ELSIF TG_OP = 'UPDATE' THEN
    -- Compute field-level diff
    changes := '{}'::jsonb;
    FOR col IN SELECT key FROM jsonb_each(to_jsonb(NEW))
    LOOP
      old_val := to_jsonb(OLD) -> col;
      new_val := to_jsonb(NEW) -> col;
      IF new_val IS DISTINCT FROM old_val THEN
        -- Skip updated_at from diff (it always changes, adds noise)
        IF col NOT IN ('updated_at') THEN
          changes := changes || jsonb_build_object(
            col, jsonb_build_object('old', old_val, 'new', new_val)
          );
        END IF;
      END IF;
    END LOOP;

    -- Only log if something meaningful changed
    IF changes != '{}'::jsonb THEN
      INSERT INTO flab_audit_log (table_name, record_id, operation, changed_fields, user_name)
      VALUES (
        TG_TABLE_NAME,
        NEW.id,
        'UPDATE',
        changes,
        COALESCE(NEW.updated_by, '')
      );
    END IF;
    RETURN NEW;

  ELSIF TG_OP = 'DELETE' THEN
    INSERT INTO flab_audit_log (table_name, record_id, operation, full_record, user_name)
    VALUES (TG_TABLE_NAME, OLD.id, 'DELETE', to_jsonb(OLD), '');
    RETURN OLD;
  END IF;

  RETURN NULL;
END;
$$ LANGUAGE plpgsql;

-- Attach audit trigger to experiments table
-- AFTER trigger so it only fires on successful operations
CREATE TRIGGER flab_experiments_audit
  AFTER INSERT OR UPDATE OR DELETE ON flab_experiments
  FOR EACH ROW EXECUTE FUNCTION flab_audit_trigger_fn();

-- ============================================================
-- PROJECTS (Phase 2 -- uncomment when ready)
-- Groups related experiments into a project/investigation,
-- mapping to the ISA "Investigation" concept.
-- ============================================================
-- CREATE TABLE flab_projects (
--   id          uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
--   title       text NOT NULL DEFAULT '',
--   description text DEFAULT '',
--   status      text DEFAULT 'active'
--                 CHECK (status IN ('active', 'archived')),
--   owner       text NOT NULL DEFAULT '',
--   created_at  timestamptz NOT NULL DEFAULT now(),
--   updated_at  timestamptz NOT NULL DEFAULT now(),
--   deleted_at  timestamptz DEFAULT NULL
-- );
--
-- ALTER TABLE flab_experiments ADD CONSTRAINT fk_flab_exp_project
--   FOREIGN KEY (project_id) REFERENCES flab_projects(id) ON DELETE SET NULL;
--
-- CREATE TRIGGER flab_projects_updated_at
--   BEFORE UPDATE ON flab_projects
--   FOR EACH ROW EXECUTE FUNCTION flab_update_timestamp();

-- ============================================================
-- SUPABASE STORAGE BUCKET (run in Supabase dashboard SQL editor)
-- ============================================================
-- INSERT INTO storage.buckets (id, name, public, file_size_limit)
-- VALUES ('flobratory-files', 'flobratory-files', true, 52428800);
-- -- 50 MB max file size (free tier limit)
--
-- CREATE POLICY "anon_upload_flobratory"
--   ON storage.objects FOR INSERT
--   WITH CHECK (bucket_id = 'flobratory-files');
--
-- CREATE POLICY "anon_read_flobratory"
--   ON storage.objects FOR SELECT
--   USING (bucket_id = 'flobratory-files');
--
-- CREATE POLICY "anon_delete_flobratory"
--   ON storage.objects FOR DELETE
--   USING (bucket_id = 'flobratory-files');
```

---

## 7. Row-Level Security Policies <a name="7-rls-policies"></a>

Flobratory uses the same auth pattern as Flomington: no Supabase Auth (the app is behind StatiCrypt encryption + per-user PINs), so RLS policies use the `anon` key. This means RLS serves as a safety net -- it ensures that even if the anon key leaks, the damage is scoped to what the policies allow.

**Important security context**: The Supabase anon key is embedded in the client-side JavaScript. With RLS enabled, this key can only perform operations explicitly allowed by policies. Without RLS, the anon key provides FULL read/write access to all tables. (Source: [Supabase Securing your API](https://supabase.com/docs/guides/api/securing-your-api))

```sql
-- ============================================================
-- ROW LEVEL SECURITY
-- Pattern: Enable RLS, then grant full anon access.
-- This matches Flomington's existing approach.
--
-- WHY bother with RLS if we allow everything?
-- 1. Defense in depth: if we add new tables, they are locked by default
-- 2. Audit log is read-only for anon (writes happen via trigger)
-- 3. Easy to tighten later if we add Supabase Auth
-- 4. Supabase requires RLS enabled for security dashboard compliance
-- ============================================================

ALTER TABLE flab_experiments ENABLE ROW LEVEL SECURITY;
ALTER TABLE flab_experiment_sources ENABLE ROW LEVEL SECURITY;
ALTER TABLE flab_tags ENABLE ROW LEVEL SECURITY;
ALTER TABLE flab_experiment_tags ENABLE ROW LEVEL SECURITY;
ALTER TABLE flab_experiment_antibodies ENABLE ROW LEVEL SECURITY;
ALTER TABLE flab_attachments ENABLE ROW LEVEL SECURITY;
ALTER TABLE flab_audit_log ENABLE ROW LEVEL SECURITY;

-- Full CRUD for anon role on data tables
CREATE POLICY "flab_anon_experiments" ON flab_experiments
  FOR ALL TO anon USING (true) WITH CHECK (true);

CREATE POLICY "flab_anon_sources" ON flab_experiment_sources
  FOR ALL TO anon USING (true) WITH CHECK (true);

CREATE POLICY "flab_anon_tags" ON flab_tags
  FOR ALL TO anon USING (true) WITH CHECK (true);

CREATE POLICY "flab_anon_exp_tags" ON flab_experiment_tags
  FOR ALL TO anon USING (true) WITH CHECK (true);

CREATE POLICY "flab_anon_antibodies" ON flab_experiment_antibodies
  FOR ALL TO anon USING (true) WITH CHECK (true);

CREATE POLICY "flab_anon_attachments" ON flab_attachments
  FOR ALL TO anon USING (true) WITH CHECK (true);

-- Audit log: READ-ONLY for anon. Writes happen via the trigger
-- function which runs as the table owner (security definer context).
CREATE POLICY "flab_anon_audit_read" ON flab_audit_log
  FOR SELECT TO anon USING (true);

-- The trigger function needs INSERT permission.
-- Since it runs in SECURITY INVOKER mode by default, and the
-- anon role is the one executing the UPDATE on experiments,
-- we need to allow anon INSERT on audit_log.
CREATE POLICY "flab_anon_audit_insert" ON flab_audit_log
  FOR INSERT TO anon WITH CHECK (true);
```

**Future: Tightened RLS with Supabase Auth**

If the lab migrates to Supabase Auth, policies can be role-scoped:

```sql
-- Example: Only owner can delete, anyone authenticated can read/write
-- CREATE POLICY "owner_delete_experiments" ON flab_experiments
--   FOR DELETE TO authenticated
--   USING (owner = (auth.jwt() ->> 'user_metadata')::json ->> 'name');
--
-- CREATE POLICY "authenticated_read_experiments" ON flab_experiments
--   FOR SELECT TO authenticated USING (true);
--
-- CREATE POLICY "authenticated_write_experiments" ON flab_experiments
--   FOR INSERT TO authenticated WITH CHECK (true);
--
-- CREATE POLICY "authenticated_update_experiments" ON flab_experiments
--   FOR UPDATE TO authenticated USING (true) WITH CHECK (true);
```

---

## 8. Audit Trail Design <a name="8-audit-trail"></a>

### Why Separate Table vs Embedded JSONB

| Aspect | JSONB on Record (PLAN.md) | Separate flab_audit_log (Recommended) |
|--------|--------------------------|---------------------------------------|
| Query "all edits by user X" | Full table scan, parse every JSONB array | `WHERE user_name = 'X'` with index |
| Query "all edits this week" | Full table scan | `WHERE created_at > '...'` with index |
| Storage growth | Bloats experiment rows (~2KB overhead per edit) | Grows independently, can be partitioned |
| History limit | Capped at 50 (PLAN.md), permanently lost | Unlimited, archivable |
| Concurrent safety | JSONB array append is NOT atomic | INSERT is atomic |
| Performance | Rewrites entire array on each save | Append-only, fast INSERT |
| Offline sync | Embedded in experiment = synced to localStorage | Server-only, no localStorage bloat |
| Trigger-based | No (app code must build diff) | Yes (PostgreSQL trigger computes diff automatically) |

### Hybrid Approach

The `flab_audit_log` table is the source of truth (server-only). For quick UI display, the experiment editor fetches the last 10 audit entries on demand when the user expands the "Edit History" section.

```javascript
// Fetch audit history for an experiment (on demand, not on every load)
async function fetchAuditHistory(experimentId, limit = 20) {
  const { data, error } = await getSupabase()
    .from('flab_audit_log')
    .select('*')
    .eq('record_id', experimentId)
    .order('created_at', { ascending: false })
    .limit(limit);
  if (error) { console.warn('Audit fetch failed:', error); return []; }
  return data || [];
}

// Format audit entry for display
function formatAuditEntry(entry) {
  if (entry.operation === 'INSERT') {
    return { user: entry.user_name, action: 'created this experiment', time: entry.created_at };
  }
  if (entry.operation === 'DELETE') {
    return { user: entry.user_name, action: 'deleted this experiment', time: entry.created_at };
  }
  // UPDATE: list changed fields
  const fields = Object.keys(entry.changed_fields || {});
  const descriptions = fields.map(f => {
    const change = entry.changed_fields[f];
    if (f === 'status') return `changed status from "${change.old}" to "${change.new}"`;
    if (f === 'title') return `renamed from "${change.old}" to "${change.new}"`;
    return `updated ${f}`;
  });
  return { user: entry.user_name, action: descriptions.join(', '), time: entry.created_at };
}
```

### Alternative: supa_audit Extension

Supabase provides `supa_audit`, a built-in extension for table auditing. (Source: [supa_audit GitHub](https://github.com/supabase/supa_audit))

```sql
-- Alternative to custom trigger: use supa_audit
CREATE EXTENSION IF NOT EXISTS supa_audit CASCADE;
SELECT audit.enable_tracking('flab_experiments'::regclass);
-- All changes to flab_experiments are now logged in audit.record_version
```

**Pros**: Zero custom code, maintained by Supabase, uses the record's primary key for stable `record_id`.
**Cons**: Less control over what is logged, separate schema (`audit.*`), stores full record snapshots (more storage than field-level diffs).

**Recommendation**: Use the custom trigger function for Phase 1 (more control, field-level diffs). Consider migrating to `supa_audit` if maintenance becomes a burden.

---

## 9. Sync Strategy: localStorage to Supabase <a name="9-sync-strategy"></a>

### Why localStorage (Not IndexedDB)

| Factor | localStorage | IndexedDB |
|--------|-------------|-----------|
| Capacity | 5-10 MB per origin | 1 GB+ (50-60% of disk) |
| API | Synchronous, simple | Asynchronous, complex |
| Data format | String-only (JSON.stringify) | Structured (objects, blobs, arrays) |
| Performance | Fast for <100 KB reads | 10x slower writes than localStorage |
| Flomington pattern | Already uses `useLS` hook | Would require new hook |
| Our data volume | ~2 MB/year | ~2 MB/year |
| Years of headroom | 3-5 years at 5 MB limit | Decades |

(Source: [localStorage vs IndexedDB comparison](https://dev.to/tene/localstorage-vs-indexeddb-javascript-guide-storage-limits-best-practices-fl5))

**Decision**: localStorage is correct for Flobratory's scale. At ~10 experiments/week with ~2 KB each, we use ~1 MB/year. The 5 MB limit gives 3-5 years of data, which is more than enough before an upgrade to IndexedDB (via a library like `localForage`) would be needed.

### Why LWW (Not CRDTs)

| Factor | Last-Write-Wins (LWW) | CRDTs |
|--------|----------------------|-------|
| Complexity | Trivial (compare timestamps) | Significant (library needed, state management) |
| Data loss risk | Possible if two users edit same record simultaneously | None (changes merge automatically) |
| Conflict frequency for our lab | <1% of writes (7 users, ~70 exp/week, different experiments) | N/A |
| State growth | None | Unbounded without garbage collection |
| Dependencies | None | Automerge (~150 KB) or Yjs (~25 KB) |
| Storage overhead | None | Metadata per field per operation |
| Debugging | Transparent (timestamps visible) | Opaque (CRDT state is complex) |

(Source: [CRDT Dictionary](https://www.iankduncan.com/engineering/2025-11-27-crdt-dictionary/), [Cascading Complexity of Offline-First](https://dev.to/biozal/the-cascading-complexity-of-offline-first-sync-why-crdts-alone-arent-enough-2gf))

**Decision**: LWW is correct for our use case. The risk of data loss is minimal because:
1. Users typically work on different experiments
2. Even when two users view the same experiment, they rarely edit the same fields simultaneously
3. The 3-second debounce means changes are pushed quickly
4. Realtime subscriptions propagate changes within seconds

If conflicts become a problem in practice, the upgrade path is **field-level LWW** (compare per-field timestamps), not CRDTs.

### localStorage Keys

| Key | Contents | Est. Size |
|-----|----------|-----------|
| `flab-experiments` | Array of experiment objects | ~1 KB/record |
| `flab-sources` | Array of experiment_source objects | ~0.3 KB/record |
| `flab-tags` | Array of tag objects | ~0.2 KB/record |
| `flab-exp-tags` | Array of `{experimentId, tagId}` pairs | ~0.05 KB/record |
| `flab-antibodies` | Array of experiment_antibody objects | ~0.3 KB/record |
| `flab-attachments` | Array of attachment objects (refs only, NOT file data) | ~0.4 KB/record |
| `flab-user` | Current user name string | ~20 bytes |
| `flab-sb-url` | Supabase URL override | ~60 bytes |
| `flab-sb-key` | Supabase key override | ~80 bytes |

### Sync Algorithm (Pseudocode)

```
ALGORITHM: Flobratory Sync Engine
Matches Flomington pattern with additions for soft deletes and multi-table sync.

== ON APP LOAD ==
1. READ all localStorage keys into React state (instant, synchronous)
2. RENDER UI immediately with local data
3. CALL supabasePull() in background:
   a. Fetch all tables in parallel (experiments, sources, tags, exp_tags, antibodies, attachments)
   b. For each table, MERGE(local, remote):
      - Build Map<id, record> from remote (remote wins by default)
      - For each local record:
        - If not in remote: add to merged (local-only, not yet pushed)
        - If in remote AND local.updatedAt > remote.updatedAt: local wins
        - If in remote AND local.updatedAt <= remote.updatedAt: remote wins
      - Result: merged array
   c. Write merged data to localStorage
   d. Update React state (triggers re-render with fresh data)
4. SUBSCRIBE to Supabase Realtime channel for live changes

== ON USER EDIT ==
1. Update React state immediately (optimistic)
2. useLS hook writes to localStorage synchronously
3. Start/reset 3-second debounce timer
4. After 3 seconds of no edits:
   a. Collect all dirty records (compare localStorage vs last-pushed snapshot)
   b. CALL supabasePush(dirtyRecords):
      - UPSERT to Supabase (onConflict: 'id')
      - On success: update last-pushed snapshot
      - On failure: retry after 5 seconds (max 3 retries), then warn user

== ON REALTIME EVENT ==
1. Receive postgres_changes event (INSERT, UPDATE, DELETE)
2. For INSERT/UPDATE:
   a. Convert snake_case to camelCase
   b. Find in localStorage by id
   c. If not found OR event.updatedAt > local.updatedAt: merge in
   d. Update React state
3. For DELETE (soft delete):
   a. Find in localStorage by id
   b. If found: set deletedAt from event data
   c. Update React state

== ON SOFT DELETE ==
1. Set record.deletedAt = now(), record.updatedAt = now(), record.updatedBy = currentUser
2. Write to localStorage (record stays, but is filtered from display)
3. Push to Supabase (UPDATE, not DELETE)
4. Other devices receive realtime UPDATE with deletedAt set

== PERIODIC CLEANUP (every app load) ==
1. Filter localStorage: remove records where deletedAt < 30 days ago
2. These records have been soft-deleted long enough that all devices have synced
```

### Core Sync Code

```javascript
// ============================================================
// FIELD MAPS: camelCase (JS) <-> snake_case (Supabase)
// ============================================================
const EXP_FIELDS = {
  id: 'id', projectId: 'project_id', title: 'title', type: 'type',
  status: 'status', date: 'date', owner: 'owner', protocol: 'protocol',
  notes: 'notes', rawDataPath: 'raw_data_path',
  flocroscopeRef: 'flocroscope_ref', metadata: 'metadata',
  createdAt: 'created_at', updatedAt: 'updated_at',
  updatedBy: 'updated_by', deletedAt: 'deleted_at'
};

const SRC_FIELDS = {
  id: 'id', experimentId: 'experiment_id', sourceType: 'source_type',
  sourceId: 'source_id', sourceName: 'source_name', role: 'role',
  maleCount: 'male_count', femaleCount: 'female_count',
  flyAge: 'fly_age', notes: 'notes'
};

const TAG_FIELDS = {
  id: 'id', name: 'name', category: 'category', color: 'color',
  metadata: 'metadata', usageCount: 'usage_count',
  createdBy: 'created_by', createdAt: 'created_at'
};

const ATT_FIELDS = {
  id: 'id', experimentId: 'experiment_id', type: 'type', name: 'name',
  url: 'url', storagePath: 'storage_path', mimeType: 'mime_type',
  caption: 'caption', metadata: 'metadata', sortOrder: 'sort_order',
  createdAt: 'created_at', createdBy: 'created_by'
};

// ── Generic converters ──
function toSnake(obj, map) {
  const out = {};
  for (const [camel, snake] of Object.entries(map)) {
    if (obj[camel] !== undefined) out[snake] = obj[camel];
  }
  return out;
}
function toCamel(obj, map) {
  const out = {};
  for (const [camel, snake] of Object.entries(map)) {
    if (obj[snake] !== undefined) out[camel] = obj[snake];
  }
  return out;
}

// ── Supabase client singleton ──
const SUPABASE_URL = 'https://rawkyzzqyvizrglanyzi.supabase.co';
let _sb = null;
function getSupabase() {
  if (!_sb) {
    const url = localStorage.getItem('flab-sb-url') || SUPABASE_URL;
    const key = localStorage.getItem('flab-sb-key') || DEFAULT_ANON_KEY;
    _sb = window.supabase.createClient(url, key);
  }
  return _sb;
}

// ── Pull all tables ──
async function supabasePull() {
  const sb = getSupabase();
  const [expR, srcR, tagR, etR, abR, attR] = await Promise.all([
    sb.from('flab_experiments').select('*'),
    sb.from('flab_experiment_sources').select('*'),
    sb.from('flab_tags').select('*'),
    sb.from('flab_experiment_tags').select('*'),
    sb.from('flab_experiment_antibodies').select('*'),
    sb.from('flab_attachments').select('*'),
  ]);
  return {
    experiments: (expR.data || []).map(r => toCamel(r, EXP_FIELDS)),
    sources: (srcR.data || []).map(r => toCamel(r, SRC_FIELDS)),
    tags: (tagR.data || []).map(r => toCamel(r, TAG_FIELDS)),
    expTags: etR.data || [],
    antibodies: abR.data || [],
    attachments: (attR.data || []).map(r => toCamel(r, ATT_FIELDS)),
  };
}

// ── Merge function (LWW by updatedAt) ──
function mergeByTimestamp(local, remote, tsField = 'updatedAt') {
  const merged = new Map();
  // Remote first
  for (const r of remote) merged.set(r.id, r);
  // Local overwrites only if newer
  for (const l of local) {
    const existing = merged.get(l.id);
    if (!existing) {
      merged.set(l.id, l); // local-only record, not yet on server
    } else if (l[tsField] && existing[tsField] &&
               new Date(l[tsField]) > new Date(existing[tsField])) {
      merged.set(l.id, l); // local is newer
    }
    // else: remote wins (newer or equal)
  }
  return [...merged.values()];
}

// For tables without updatedAt (junction tables, tags)
function mergeById(local, remote) {
  const merged = new Map();
  for (const r of remote) merged.set(r.id || `${r.experimentId}-${r.tagId}`, r);
  for (const l of local) {
    const key = l.id || `${l.experimentId}-${l.tagId}`;
    if (!merged.has(key)) merged.set(key, l);
  }
  return [...merged.values()];
}

// ── Push changes ──
async function supabasePush(experiments, sources, tags, expTags, antibodies, attachments) {
  const sb = getSupabase();
  const promises = [];

  if (experiments.length) {
    promises.push(
      sb.from('flab_experiments')
        .upsert(experiments.map(e => toSnake(e, EXP_FIELDS)), { onConflict: 'id' })
    );
  }
  if (sources.length) {
    promises.push(
      sb.from('flab_experiment_sources')
        .upsert(sources.map(s => toSnake(s, SRC_FIELDS)), { onConflict: 'id' })
    );
  }
  if (tags.length) {
    promises.push(
      sb.from('flab_tags')
        .upsert(tags.map(t => toSnake(t, TAG_FIELDS)), { onConflict: 'id' })
    );
  }
  // Junction tables: delete-and-reinsert pattern for simplicity
  // (experiment_tags has composite PK, upsert is tricky)

  await Promise.allSettled(promises);
}

// ── Realtime subscription ──
function subscribeToChanges(onUpdate) {
  const sb = getSupabase();
  const channel = sb.channel('flobratory-sync');

  ['flab_experiments', 'flab_tags', 'flab_experiment_sources',
   'flab_attachments', 'flab_experiment_antibodies'].forEach(table => {
    channel.on('postgres_changes',
      { event: '*', schema: 'public', table },
      (payload) => onUpdate(table, payload.eventType, payload.new, payload.old)
    );
  });

  channel.subscribe((status) => {
    if (status === 'SUBSCRIBED') console.log('Realtime connected');
  });

  return channel;
}

// ── Debounced push ──
let pushTimer = null;
function debouncedPush(getData) {
  clearTimeout(pushTimer);
  pushTimer = setTimeout(() => {
    const { experiments, sources, tags, expTags, antibodies, attachments } = getData();
    supabasePush(experiments, sources, tags, expTags, antibodies, attachments)
      .catch(err => console.warn('Push failed, will retry:', err));
  }, 3000);
}

// ── Soft delete ──
function softDelete(id, records, setRecords, userName) {
  const now = new Date().toISOString();
  setRecords(records.map(r =>
    r.id === id ? { ...r, deletedAt: now, updatedAt: now, updatedBy: userName } : r
  ));
}

// ── Active records filter ──
function activeRecords(records) {
  return records.filter(r => !r.deletedAt);
}

// ── Purge old soft-deletes (30 day retention) ──
function purgeOldDeletes(records) {
  const cutoff = Date.now() - (30 * 24 * 60 * 60 * 1000);
  return records.filter(r =>
    !r.deletedAt || new Date(r.deletedAt).getTime() > cutoff
  );
}
```

### Edge Cases and Error Handling

| Scenario | Handling |
|----------|----------|
| Network offline during push | Debounce timer resets on next edit. On app reload, pull-then-push catches up. |
| Supabase returns 429 (rate limit) | Exponential backoff: 5s, 10s, 20s. Max 3 retries then toast warning. |
| Concurrent edit (same record, different fields) | LWW at record level -- one edit overwrites the other. Acceptable for <10 users. |
| Concurrent edit (same record, same field) | Last timestamp wins. Earlier edit is lost. |
| App crashes mid-push | localStorage is already updated (optimistic). Next load re-pushes. |
| Supabase project paused (free tier, 1 week inactive) | App works fully offline via localStorage. Sync resumes when project wakes up. |
| localStorage full | Catch `QuotaExceededError` in `useLS` hook, toast "Storage full, please export and clear old data". |
| Realtime connection lost | supabase-js auto-reconnects. On reconnect, do a full pull to catch missed events. |

---

## 10. Data Validation Rules <a name="10-data-validation"></a>

### Database-Level Validation (PostgreSQL CHECK constraints)

```sql
-- Already defined in table creation above:
-- flab_experiments.type IN ('optogenetics', '2p', '2p+vr', ...)
-- flab_experiments.status IN ('planned', 'in-progress', 'complete', 'abandoned')
-- flab_experiment_sources.source_type IN ('stock', 'cross')
-- flab_experiment_sources.male_count >= 0
-- flab_experiment_sources.female_count >= 0
-- flab_tags.usage_count >= 0
-- flab_tags UNIQUE(name, category)

-- Additional domain constraints (add as needed):
-- ALTER TABLE flab_experiments ADD CHECK (char_length(title) <= 500);
-- ALTER TABLE flab_experiments ADD CHECK (date <= CURRENT_DATE + INTERVAL '1 year');
```

### Client-Side Validation (JavaScript)

Since Flobratory uses CDN-loaded React without a build step, Zod is not practical (it requires bundling). Instead, use plain JavaScript validation functions.

```javascript
// ============================================================
// VALIDATION RULES
// Returns { valid: boolean, errors: string[] }
// ============================================================

const VALID_TYPES = ['optogenetics', '2p', '2p+vr', 'behavior', 'flydisco',
                     'vr', 'dissection', 'immunostain', 'other'];
const VALID_STATUSES = ['planned', 'in-progress', 'complete', 'abandoned'];
const VALID_ROLES = ['experimental', 'control', 'driver', 'effector', 'other'];
const VALID_SOURCE_TYPES = ['stock', 'cross'];

function validateExperiment(exp) {
  const errors = [];

  // Required fields
  if (!exp.title || !exp.title.trim()) errors.push('Title is required');
  if (exp.title && exp.title.length > 500) errors.push('Title must be under 500 characters');
  if (!VALID_TYPES.includes(exp.type)) errors.push(`Invalid type: ${exp.type}`);
  if (!VALID_STATUSES.includes(exp.status)) errors.push(`Invalid status: ${exp.status}`);
  if (!exp.owner || !exp.owner.trim()) errors.push('Owner is required');

  // Date validation
  if (exp.date) {
    const d = new Date(exp.date);
    if (isNaN(d.getTime())) errors.push('Invalid date');
    const yearFromNow = new Date();
    yearFromNow.setFullYear(yearFromNow.getFullYear() + 1);
    if (d > yearFromNow) errors.push('Date cannot be more than 1 year in the future');
  }

  // Raw data path format hint (not enforced, just warned)
  if (exp.rawDataPath && !exp.rawDataPath.startsWith('//')) {
    errors.push('Raw data path should start with // (e.g., //lmb-server/data/...)');
  }

  return { valid: errors.length === 0, errors };
}

function validateSource(src) {
  const errors = [];
  if (!VALID_SOURCE_TYPES.includes(src.sourceType)) errors.push('Invalid source type');
  if (!src.sourceId || !src.sourceId.trim()) errors.push('Source ID is required');
  if (!VALID_ROLES.includes(src.role)) errors.push('Invalid role');
  if (src.maleCount < 0) errors.push('Male count cannot be negative');
  if (src.femaleCount < 0) errors.push('Female count cannot be negative');
  if (src.maleCount === 0 && src.femaleCount === 0) {
    errors.push('At least one fly (male or female) is required');
  }
  return { valid: errors.length === 0, errors };
}

// Completion checklist: minimum metadata before marking "complete"
function validateForCompletion(exp, sources, antibodies) {
  const errors = [];

  // Universal requirements
  if (!exp.title.trim()) errors.push('Title required');
  if (!exp.date) errors.push('Date required');
  if (sources.length === 0) errors.push('At least one fly source required');
  if (!exp.protocol || !exp.protocol.trim()) errors.push('Protocol required');

  // Type-specific requirements (drawn from NWB, MIAPPE standards)
  const m = exp.metadata || {};

  if (exp.type === 'optogenetics') {
    if (!m.stimWavelength) errors.push('Stimulus wavelength required (metadata.stimWavelength)');
    if (!m.stimProtocol) errors.push('Stimulus protocol required (metadata.stimProtocol)');
  }

  if (exp.type === '2p' || exp.type === '2p+vr') {
    if (!m.excitationWavelength) errors.push('Excitation wavelength required');
    if (!m.indicator) errors.push('Indicator (e.g., GCaMP7f) required');
    if (!m.brainRegion) errors.push('Brain region required');
  }

  if (exp.type === 'immunostain' || exp.type === 'dissection') {
    if (antibodies.length === 0) errors.push('At least one antibody required');
  }

  if (exp.type === 'behavior' || exp.type === 'flydisco') {
    if (!m.trialDuration) errors.push('Trial duration required');
  }

  return { valid: errors.length === 0, errors };
}
```

---

## 11. File Reference and Attachment Patterns <a name="11-file-references"></a>

### Three-Tier Strategy

**Tier 1: External Path References (Primary use case)**
- LMB server paths like `//lmb-server/data/flo/2026-03-01/exp001/`
- Stored in `raw_data_path` on the experiment
- NOT stored in Supabase Storage -- just text references
- Copy-to-clipboard interaction (network paths are not web URLs)
- Recommended path convention: `//lmb-server/data/<user>/<YYYY-MM-DD>/<experiment-type>/<session-name>/`

**Tier 2: URL References (Secondary)**
- External URLs to images, plots, documents hosted elsewhere
- Stored in `flab_attachments` table with `url` field
- Displayed as embedded images or clickable links

**Tier 3: Uploaded Files (Tertiary)**
- Small files uploaded directly (thumbnails, summary plots <50 MB)
- Stored in Supabase Storage bucket `flobratory-files`
- Referenced by `storage_path` in attachments table
- For localStorage offline: generate 200px JPEG thumbnail cached as base64
- Free tier limit: 50 MB per file, 1 GB total storage

(Source: [Supabase Storage Limits](https://supabase.com/docs/guides/storage/uploads/file-limits))

```javascript
// ── File upload to Supabase Storage ──
async function uploadFile(experimentId, file, type, caption, currentUser) {
  const sb = getSupabase();
  const ext = file.name.split('.').pop();
  const path = `experiments/${experimentId}/${Date.now()}-${file.name}`;

  // Upload to Supabase Storage (max 50 MB on free tier)
  const { error: uploadErr } = await sb.storage
    .from('flobratory-files')
    .upload(path, file, { contentType: file.type, upsert: false });
  if (uploadErr) throw uploadErr;

  // Get public URL
  const { data: urlData } = sb.storage
    .from('flobratory-files')
    .getPublicUrl(path);

  // Create attachment record
  const attachment = {
    id: crypto.randomUUID(),
    experimentId,
    type,
    name: file.name,
    url: urlData.publicUrl,
    storagePath: path,
    mimeType: file.type,
    caption: caption || '',
    metadata: {},
    sortOrder: 0,
    createdAt: new Date().toISOString(),
    createdBy: currentUser
  };

  // Save to Supabase
  await sb.from('flab_attachments')
    .insert(toSnake(attachment, ATT_FIELDS));

  return attachment;
}
```

---

## 12. Tagging System Design <a name="12-tagging-system"></a>

### Junction Table vs JSONB Array: Performance Analysis

For Flobratory's scale (~5000 experiments over 10 years, ~3 tags per experiment = ~15,000 junction rows):

| Query Pattern | JSONB Array | Junction Table | Winner |
|---|---|---|---|
| "Get tags for experiment X" | Fast (read one row's JSONB) | JOIN (2 tables) | JSONB |
| "Find experiments with tag Y" | Full scan with @> operator | Index lookup on tag_id | Junction |
| "How many experiments use tag Y?" | Full scan | COUNT with index | Junction |
| "Add tag to experiment" | Read-modify-write JSONB | INSERT one row | Junction |
| "Remove tag from experiment" | Read-modify-write JSONB | DELETE one row | Junction |
| Foreign key integrity | Impossible | Enforced | Junction |
| Index statistics | None (planner flies blind) | Full statistics | Junction |

(Source: [When To Avoid JSONB](https://www.heap.io/blog/when-to-avoid-jsonb-in-a-postgresql-schema), [JSONB vs Join queries](https://medium.com/@sruthiganesh/comparing-query-performance-in-postgresql-jsonb-vs-join-queries-ed63ef2da7cd))

**Decision**: Junction table. The "find experiments with tag X" query is critical for the filter bar, and junction tables provide full index statistics. At 15,000 rows, the JOIN is negligible overhead.

### Tag Lifecycle

```javascript
// Create or find a tag, increment usage count
async function ensureTag(name, category, createdBy) {
  const sb = getSupabase();

  // Try to find existing tag
  const { data: existing } = await sb
    .from('flab_tags')
    .select('*')
    .eq('name', name)
    .eq('category', category)
    .single();

  if (existing) {
    // Increment usage count
    await sb.from('flab_tags')
      .update({ usage_count: existing.usage_count + 1 })
      .eq('id', existing.id);
    return toCamel(existing, TAG_FIELDS);
  }

  // Create new tag
  const tag = {
    id: crypto.randomUUID(),
    name,
    category,
    color: generateTagColor(name),
    metadata: {},
    usageCount: 1,
    createdBy,
    createdAt: new Date().toISOString()
  };

  await sb.from('flab_tags')
    .insert(toSnake(tag, TAG_FIELDS));
  return tag;
}
```

---

## 13. Data Export Formats <a name="13-data-export"></a>

### JSON Export (ISA-JSON inspired)

```json
{
  "flobratory_version": "1.0.0",
  "exported_at": "2026-03-02T10:00:00Z",
  "exported_by": "Flo",
  "experiments": [
    {
      "id": "abc-123",
      "title": "GCaMP7f x elav optostim batch 3",
      "type": "optogenetics",
      "status": "complete",
      "date": "2026-03-01",
      "owner": "Flo",
      "sources": [
        {
          "type": "cross", "id": "c5",
          "name": "elav-GAL4 x UAS-jGCaMP7f",
          "role": "experimental", "males": 0, "females": 10
        }
      ],
      "protocol": "...",
      "metadata": { "stimWavelength": "625nm" },
      "tags": ["optogenetics", "GCaMP7f"],
      "antibodies": [],
      "attachments": [
        { "type": "summary_plot", "name": "response_curve.png", "url": "..." }
      ],
      "rawDataPath": "//lmb-server/data/flo/2026-03-01/opto/GCaMP7f-batch3/"
    }
  ]
}
```

### CSV Export (one row per experiment)

```javascript
function exportCSV(experiments, sources) {
  const header = 'id,title,type,status,date,owner,source_type,source_id,source_name,males,females,raw_data_path';
  const rows = experiments.filter(e => !e.deletedAt).map(e => {
    const src = sources.find(s => s.experimentId === e.id) || {};
    return [
      e.id,
      `"${(e.title || '').replace(/"/g, '""')}"`,
      e.type, e.status, e.date || '', e.owner,
      src.sourceType || '', src.sourceId || '',
      `"${(src.sourceName || '').replace(/"/g, '""')}"`,
      src.maleCount || 0, src.femaleCount || 0,
      `"${(e.rawDataPath || '').replace(/"/g, '""')}"`
    ].join(',');
  });
  return header + '\n' + rows.join('\n');
}
```

---

## 14. Migration from Flomington Exp Bank <a name="14-migration"></a>

### Current Exp Bank Structure

```javascript
// Per user, stored in localStorage as flo-exp-<user>
// Example: { "c5": { m: 8, f: 12, source: "cross" }, "s3": { m: 2, f: 4, source: "stock" } }
```

### Migration Function

```javascript
function migrateExpBank(stocks, crosses) {
  const USERS = ['Flo', 'Bella', 'Seba', 'Catherine', 'Tomke', 'Shahar', 'Myrto'];
  const experiments = [];
  const sources = [];

  for (const user of USERS) {
    const raw = localStorage.getItem(`flo-exp-${user}`);
    if (!raw) continue;
    let bank;
    try { bank = JSON.parse(raw); } catch { continue; }

    for (const [sourceId, entry] of Object.entries(bank)) {
      const isStock = entry.source === 'stock';
      const sourceList = isStock ? stocks : crosses;
      const sourceObj = sourceList.find(s => s.id === sourceId);
      const sourceName = sourceObj?.genotype || sourceObj?.name || sourceId;
      const crossData = !isStock ? crosses.find(c => c.id === sourceId) : null;
      const expType = crossData?.experimentType || 'other';

      const expId = crypto.randomUUID();
      const now = new Date().toISOString();

      experiments.push({
        id: expId, title: `${sourceName} experiment`, type: expType,
        status: 'planned', date: crossData?.experimentDate || null,
        owner: user, protocol: '', rawDataPath: '', flocroscopeRef: '',
        notes: `Migrated from Flomington exp bank. ${entry.m}M + ${entry.f}F collected.`,
        metadata: {}, createdAt: now, updatedAt: now, updatedBy: user, deletedAt: null
      });

      sources.push({
        id: crypto.randomUUID(), experimentId: expId,
        sourceType: entry.source, sourceId, sourceName,
        role: 'experimental', maleCount: entry.m || 0,
        femaleCount: entry.f || 0, flyAge: '', notes: ''
      });
    }
  }
  return { experiments, sources };
}
```

---

## 15. Schema Evolution Strategy <a name="15-schema-evolution"></a>

### Principles

1. **Add columns, never rename or remove** -- renaming breaks the field map; removing breaks existing queries. Deprecate by adding a comment and stopping use in new code.
2. **Expand-and-contract pattern** -- add new column alongside old, migrate data, switch app code, then deprecate old column.
3. **Use JSONB `metadata` for experimental fields** -- if a field is not proven essential across many experiments, put it in `metadata` first. Promote to a dedicated column only when it becomes a filter criterion.
4. **Version the field maps** -- the `toSnake`/`toCamel` functions act as a schema adapter. When schema changes, update the field map without touching the UI code.

(Source: [Supabase Database Migrations](https://supabase.com/docs/guides/deployment/database-migrations), [Zero-downtime migrations](https://medium.com/@shbhggrwl/database-schema-evolution-techniques-and-tools-for-zero-downtime-migrations-e0c5bc3f9ef3))

### Example: Adding a `project_id` column (Phase 2)

```sql
-- Step 1: Add column (nullable, no default = no table rewrite)
ALTER TABLE flab_experiments ADD COLUMN project_id uuid;

-- Step 2: Create projects table
CREATE TABLE flab_projects (
  id          uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  title       text NOT NULL DEFAULT '',
  description text DEFAULT '',
  status      text DEFAULT 'active' CHECK (status IN ('active', 'archived')),
  owner       text NOT NULL DEFAULT '',
  created_at  timestamptz NOT NULL DEFAULT now(),
  updated_at  timestamptz NOT NULL DEFAULT now(),
  deleted_at  timestamptz DEFAULT NULL
);

-- Step 3: Add foreign key (uses NOT VALID to skip validation of existing rows)
ALTER TABLE flab_experiments
  ADD CONSTRAINT fk_flab_exp_project
  FOREIGN KEY (project_id) REFERENCES flab_projects(id) ON DELETE SET NULL
  NOT VALID;

-- Step 4: Validate constraint in background (non-blocking)
ALTER TABLE flab_experiments VALIDATE CONSTRAINT fk_flab_exp_project;
```

### Example: Adding a new experiment type

```sql
-- CHECK constraints are easy to modify (unlike ENUMs):
ALTER TABLE flab_experiments DROP CONSTRAINT flab_experiments_type_check;
ALTER TABLE flab_experiments ADD CHECK (type IN (
  'optogenetics', '2p', '2p+vr', 'behavior', 'flydisco',
  'vr', 'dissection', 'immunostain', 'connectomics', 'other'  -- added 'connectomics'
));
```

---

## 16. Performance Analysis <a name="16-performance"></a>

### Expected Data Volumes

| Entity | Records/Year | Records/10 Years | Avg Row Size | Total Size |
|--------|-------------|-------------------|-------------|------------|
| Experiments | 500 | 5,000 | 2 KB | 10 MB |
| Sources | 600 | 6,000 | 200 B | 1.2 MB |
| Tags | 50 (cumulative) | 200 | 300 B | 60 KB |
| Experiment_tags | 1,500 | 15,000 | 32 B | 480 KB |
| Antibodies | 200 | 2,000 | 200 B | 400 KB |
| Attachments | 2,000 | 20,000 | 400 B | 8 MB |
| Audit_log | 5,000 | 50,000 | 500 B | 25 MB |
| **Total** | | | | **~45 MB** |

This is well within the 500 MB free tier (Supabase), leaving ~450 MB for Flomington data, indexes, and system overhead.

### localStorage Budget

| Key | Records/Year | Size/Record | Annual Growth | 5-Year Total |
|-----|-------------|-------------|---------------|--------------|
| `flab-experiments` | 500 | ~1 KB | ~500 KB | 2.5 MB |
| `flab-sources` | 600 | ~200 B | ~120 KB | 600 KB |
| `flab-tags` | 50 | ~200 B | ~10 KB | 50 KB |
| `flab-exp-tags` | 1,500 | ~40 B | ~60 KB | 300 KB |
| `flab-antibodies` | 200 | ~200 B | ~40 KB | 200 KB |
| `flab-attachments` | 2,000 | ~300 B | ~600 KB | 3 MB |
| **Total** | | | **~1.3 MB/year** | **~6.7 MB** |

At 5 MB localStorage limit: ~3.5 years before requiring cleanup or migration to IndexedDB.
At 10 MB localStorage limit: ~7 years.

**Mitigation**: Purge soft-deleted records (30-day retention), archive old experiments to export files, or migrate storage to IndexedDB using `localForage` (drop-in localStorage API backed by IndexedDB).

### Query Performance Expectations

All queries will be sub-millisecond at these volumes. The indexes are primarily for correctness (ensuring the planner uses the right access path) rather than raw speed. Even a sequential scan of 5,000 experiments takes <1ms on modern hardware.

The GIN index on `metadata` becomes relevant only if we query JSONB fields frequently in the filter bar (e.g., "find all experiments with indicator = GCaMP7f"). At 5,000 rows, even without the index, a sequential scan with `@>` operator takes <5ms.

### Supabase Realtime Limits

- Free tier: unlimited connections and API requests
- Messages: rate-limited per project (disconnects if exceeded, auto-reconnects)
- Message size: 1 MB max
- For Flobratory: ~1-2 realtime events per minute during active use -- well within any limit

(Source: [Supabase Realtime Limits](https://supabase.com/docs/guides/realtime/limits))

---

## 17. Multi-App Shared Supabase Patterns <a name="17-multi-app"></a>

Flobratory and Flomington share the same Supabase project. This is a supported pattern. (Source: [Supabase multi-app discussions](https://github.com/orgs/supabase/discussions/4471))

### Namespace Strategy: Table Prefix

Rather than PostgreSQL schema separation (which complicates Supabase's auto-generated REST API), use table name prefixes:

| App | Prefix | Tables |
|-----|--------|--------|
| Flomington | (none, legacy) | `stocks`, `crosses`, `pins` |
| Flobratory | `flab_` | `flab_experiments`, `flab_experiment_sources`, `flab_tags`, `flab_experiment_tags`, `flab_experiment_antibodies`, `flab_attachments`, `flab_audit_log` |
| Flocroscope | `scope_` (future) | `scope_sessions`, `scope_stimuli`, etc. |

**Why prefix instead of schema?**
- Supabase REST API auto-exposes the `public` schema. A separate schema would require configuring `db.schemas` in the API settings and prefixing all client queries with the schema name.
- Prefixed table names are visible in the Supabase dashboard without switching schemas.
- Simpler for a shared `anon` key -- all tables in `public` schema share the same RLS policy pattern.

(Source: [PostgreSQL Schema Recommendations](https://wiki.postgresql.org/wiki/Database_Schema_Recommendations_for_an_Application), [Running Multiple Projects on Single Supabase](https://nexty.dev/blogs/database-schema-isolation-and-migration))

### Cross-App Queries

Flobratory needs to read Flomington's `stocks` and `crosses` tables for the source picker:

```javascript
// Fetch Flomington stocks for source picker autocomplete
async function fetchFlomingtonSources() {
  const sb = getSupabase();
  const [stocksRes, crossesRes] = await Promise.all([
    sb.from('stocks').select('id, genotype, name, category, maintainer'),
    sb.from('crosses').select('id, name, male_stock, female_stock, owner, status')
  ]);
  return {
    stocks: stocksRes.data || [],
    crosses: crossesRes.data || []
  };
}
```

Or, read from Flomington's localStorage (if on the same origin -- which it is NOT, since they're separate GitHub Pages repos). Cross-origin localStorage is not shared. Therefore, **Supabase is the bridge** between Flomington and Flobratory for source lookups.

---

## 18. localStorage Type Definitions <a name="18-type-definitions"></a>

TypeScript-style type definitions for all localStorage data structures. These serve as documentation -- the actual app uses plain JavaScript.

```typescript
// ============================================================
// TYPE DEFINITIONS (documentation only -- app is plain JS)
// ============================================================

// -- Experiment --
interface Experiment {
  id: string;                    // UUID
  projectId: string | null;      // Phase 2
  title: string;
  type: 'optogenetics' | '2p' | '2p+vr' | 'behavior' | 'flydisco'
      | 'vr' | 'dissection' | 'immunostain' | 'other';
  status: 'planned' | 'in-progress' | 'complete' | 'abandoned';
  date: string | null;           // ISO date string "YYYY-MM-DD"
  owner: string;
  protocol: string;
  notes: string;
  rawDataPath: string;
  flocroscopeRef: string;
  metadata: Record<string, any>; // Type-specific JSONB
  createdAt: string;             // ISO datetime
  updatedAt: string;             // ISO datetime
  updatedBy: string;
  deletedAt: string | null;      // ISO datetime or null (active)
}

// -- Experiment Source --
interface ExperimentSource {
  id: string;
  experimentId: string;
  sourceType: 'stock' | 'cross';
  sourceId: string;              // Flomington ID
  sourceName: string;            // Denormalized display name
  role: 'experimental' | 'control' | 'driver' | 'effector' | 'other';
  maleCount: number;
  femaleCount: number;
  flyAge: string;
  notes: string;
}

// -- Tag --
interface Tag {
  id: string;
  name: string;
  category: 'general' | 'antibody' | 'protocol' | 'reagent'
          | 'brain_region' | 'custom';
  color: string;                 // Hex color
  metadata: Record<string, any>;
  usageCount: number;
  createdBy: string;
  createdAt: string;
}

// -- Experiment Tag (junction) --
interface ExperimentTag {
  experimentId: string;          // FK to Experiment
  tagId: string;                 // FK to Tag
}

// -- Experiment Antibody --
interface ExperimentAntibody {
  id: string;
  experimentId: string;
  tagId: string | null;          // FK to Tag (antibody category)
  name: string;
  host: string;                  // mouse, rabbit, rat, chicken, etc.
  dilution: string;              // "1:500"
  target: string;                // what it labels
  isPrimary: boolean;
  notes: string;
}

// -- Attachment --
interface Attachment {
  id: string;
  experimentId: string;
  type: 'z_stack_preview' | 'summary_plot' | 'image' | 'document'
      | 'data' | 'other';
  name: string;
  url: string;
  storagePath: string;           // Supabase Storage path
  mimeType: string;
  caption: string;
  metadata: Record<string, any>; // Type-specific
  sortOrder: number;
  createdAt: string;
  createdBy: string;
}

// -- Audit Log Entry (server only, not in localStorage) --
interface AuditLogEntry {
  id: number;                    // bigserial
  tableName: string;
  recordId: string;
  operation: 'INSERT' | 'UPDATE' | 'DELETE';
  changedFields: Record<string, { old: any; new: any }> | null;
  fullRecord: Record<string, any> | null;
  userName: string;
  createdAt: string;
}

// -- Metadata schemas per experiment type --

interface OptogeneticsMetadata {
  stimWavelength?: string;       // "625nm"
  stimIntensity?: string;        // "10 mW/cm2"
  stimProtocol?: string;         // "10s on / 50s off x 3"
  retinalConc?: string;          // "0.4mM"
  retinalDuration?: string;      // "3 days"
  retinalFood?: string;          // "standard + retinal"
  lightSource?: string;          // "Thorlabs M625L4 LED"
  flyAge?: string;
  rearingTemp?: string;
}

interface TwoPhotonMetadata {
  excitationWavelength?: string; // "920nm"
  laserPower?: string;           // "30mW at sample"
  objective?: string;            // "25x 1.05NA water"
  indicator?: string;            // "GCaMP7f"
  brainRegion?: string;          // "mushroom body"
  frameRate?: string;            // "30 Hz"
  pixelSize?: string;            // "0.5 um/px"
  zPlanes?: number;
  trialCount?: number;
  trialDuration?: string;
  interTrialInterval?: string;
  stimulusType?: string;
  microscope?: string;
  flyAge?: string;
}

interface ImmunostainMetadata {
  fixationMethod?: string;
  permeabilization?: string;
  blockingBuffer?: string;
  mountingMedium?: string;
  microscope?: string;
  objective?: string;
  zStackSlices?: number;
  zStepSize?: string;
  channels?: string[];
  imageFormat?: string;
  flyAge?: string;
}

interface BehaviorMetadata {
  arenaType?: string;
  arenaTemp?: string;
  arenaHumidity?: string;
  trialDuration?: string;
  numFlies?: number;
  trackingMethod?: string;
  analysisVersion?: string;
  flyAge?: string;
  lightProtocol?: string;
}

interface VRMetadata {
  vrSystem?: string;
  displayType?: string;
  stimulusType?: string;
  frameRate?: string;
  flyAge?: string;
  walkingSubstrate?: string;
}

// Common fields present in all metadata types
interface CommonMetadata {
  flyAge?: string;
  rearingTemp?: string;
  lightCycle?: string;
  food?: string;
  rearingHumidity?: string;
}
```

---

## 19. Supabase Free Tier Constraints and Mitigations <a name="19-free-tier"></a>

The lab uses Supabase's free tier. Here are the concrete limits and how Flobratory stays within them.

| Resource | Free Tier Limit | Flobratory Usage (Year 1) | Headroom |
|----------|----------------|---------------------------|----------|
| Database size | 500 MB | ~5 MB (Flobratory) + ~20 MB (Flomington) | ~475 MB |
| File storage | 1 GB | ~50 MB (thumbnails, plots) | ~950 MB |
| Database egress | 2 GB/month | ~50 MB (6 parallel pulls/day, 7 users, ~1 KB/pull) | ~1.95 GB |
| Storage egress | 2 GB/month | ~200 MB (image views) | ~1.8 GB |
| Edge function invocations | 500K/month | 0 (not used) | 500K |
| Monthly active users (Auth) | 50K | 0 (StatiCrypt, no Supabase Auth) | 50K |
| Realtime peak connections | 500 | 2-3 (simultaneous lab users) | ~497 |
| Active projects | 2 | 1 (shared with Flomington) | 1 |

(Sources: [Supabase Pricing](https://supabase.com/pricing), [Supabase pricing breakdown (UI Bakery)](https://uibakery.io/blog/supabase-pricing), [Supabase pricing deep dive (Metacto)](https://www.metacto.com/blogs/the-true-cost-of-supabase-a-comprehensive-guide-to-pricing-integration-and-maintenance))

### Critical: Project Pausing

Free tier projects pause after 7 days of inactivity. For a lab that uses the app daily this is not an issue, but during holidays or conference travel the project may pause. Mitigations:

1. **localStorage is the primary store** -- the app works fully offline when Supabase is paused. The loading screen should detect a paused project (HTTP 503 response) and show "Supabase paused -- working offline" instead of blocking the UI.
2. **Resume from dashboard** -- any team member can unpause from the Supabase dashboard.
3. **Periodic keep-alive** -- if pausing becomes an issue, a free cron service (e.g., cron-job.org) can ping the Supabase REST endpoint weekly.

```javascript
// Detect paused project during pull
async function supabasePull() {
  const sb = getSupabase();
  try {
    const { data, error, status } = await sb.from('flab_experiments').select('id').limit(1);
    if (status === 503 || (error && error.message.includes('project is paused'))) {
      console.warn('Supabase project is paused. Working offline.');
      return null; // Caller uses localStorage data as-is
    }
    // ... proceed with full pull
  } catch (err) {
    if (err.message?.includes('Failed to fetch')) {
      console.warn('Network offline. Working from localStorage.');
      return null;
    }
    throw err;
  }
}
```

### PostgREST Default Row Limit

Supabase's PostgREST returns a maximum of 1,000 rows per query by default. At 500 experiments/year, Flobratory will hit this limit in ~2 years. Mitigations:

1. **Increase the limit** in Supabase Dashboard -> Settings -> API -> Max Rows (set to 10,000).
2. **Or paginate**: fetch in batches of 1,000 using `.range(0, 999)`, `.range(1000, 1999)`, etc.

```javascript
// Paginated pull for tables that may exceed 1000 rows
async function pullAllRows(table, fieldMap) {
  const sb = getSupabase();
  const PAGE_SIZE = 1000;
  let allRows = [];
  let offset = 0;
  let hasMore = true;

  while (hasMore) {
    const { data, error } = await sb
      .from(table)
      .select('*')
      .range(offset, offset + PAGE_SIZE - 1)
      .order('created_at', { ascending: true });

    if (error) throw error;
    if (!data || data.length === 0) {
      hasMore = false;
    } else {
      allRows = allRows.concat(data.map(r => toCamel(r, fieldMap)));
      offset += PAGE_SIZE;
      if (data.length < PAGE_SIZE) hasMore = false;
    }
  }
  return allRows;
}
```

(Source: [PostgREST row limit discussion](https://github.com/orgs/supabase/discussions/3765), [Fetching all rows with pagination](https://mulungood.com/supabase-all-rows-pagination))

---

## 20. Realtime Setup and Echo Suppression <a name="20-realtime"></a>

### Enabling Realtime for Flobratory Tables

Supabase Realtime requires tables to be added to the `supabase_realtime` publication. This is done in the Supabase Dashboard (Database -> Publications -> supabase_realtime -> toggle tables), or via SQL:

```sql
-- Enable realtime for Flobratory tables
-- Run this in the Supabase SQL editor after creating the tables
ALTER PUBLICATION supabase_realtime ADD TABLE flab_experiments;
ALTER PUBLICATION supabase_realtime ADD TABLE flab_tags;
ALTER PUBLICATION supabase_realtime ADD TABLE flab_experiment_sources;
ALTER PUBLICATION supabase_realtime ADD TABLE flab_attachments;
ALTER PUBLICATION supabase_realtime ADD TABLE flab_experiment_antibodies;
-- Do NOT add flab_audit_log (too noisy, server-only data)
-- Do NOT add flab_experiment_tags (managed via parent record sync)
```

(Source: [Supabase Postgres Changes docs](https://supabase.com/docs/guides/realtime/postgres-changes), [Enable Realtime discussion](https://github.com/orgs/supabase/discussions/13680))

### Echo Suppression

Supabase Realtime does not natively suppress echoes (a client receiving its own changes back). Without handling, this causes a feedback loop: client edits -> pushes -> receives own change via realtime -> merges (no-op but triggers re-render) -> re-pushes -> ...

**Solution**: Track locally-pushed record IDs with a timestamp, and ignore realtime events for those IDs within a short window.

```javascript
// Echo suppression for realtime events
const recentPushes = new Map(); // id -> timestamp
const ECHO_WINDOW_MS = 5000; // 5 second window

function markAsPushed(id) {
  recentPushes.set(id, Date.now());
  // Cleanup old entries
  for (const [key, ts] of recentPushes) {
    if (Date.now() - ts > ECHO_WINDOW_MS) recentPushes.delete(key);
  }
}

function isEcho(id) {
  const ts = recentPushes.get(id);
  if (!ts) return false;
  if (Date.now() - ts < ECHO_WINDOW_MS) return true;
  recentPushes.delete(id);
  return false;
}

// In the realtime handler:
function handleRealtimeEvent(table, eventType, newRecord, oldRecord) {
  const id = newRecord?.id || oldRecord?.id;
  if (isEcho(id)) {
    // This is our own change coming back. Ignore it.
    return;
  }
  // Otherwise, merge the remote change into local state
  // ...
}

// In the push function, mark records:
async function supabasePush(experiments, /* ... */) {
  experiments.forEach(e => markAsPushed(e.id));
  // ... actual push logic
}
```

### Reconnection Strategy

When the realtime connection drops (network loss, Supabase maintenance), `supabase-js` auto-reconnects. However, changes made during the disconnection are missed. On reconnection, do a full pull:

```javascript
function subscribeToChanges(onUpdate, onReconnect) {
  const sb = getSupabase();
  const channel = sb.channel('flobratory-sync');

  // Subscribe to postgres_changes for each table
  ['flab_experiments', 'flab_tags', 'flab_experiment_sources',
   'flab_attachments', 'flab_experiment_antibodies'].forEach(table => {
    channel.on('postgres_changes',
      { event: '*', schema: 'public', table },
      (payload) => onUpdate(table, payload.eventType, payload.new, payload.old)
    );
  });

  channel.subscribe((status, err) => {
    if (status === 'SUBSCRIBED') {
      console.log('Realtime connected');
    } else if (status === 'CHANNEL_ERROR') {
      console.warn('Realtime channel error:', err);
    } else if (status === 'TIMED_OUT') {
      console.warn('Realtime timed out, will auto-reconnect');
    }
  });

  // Detect reconnection: listen for online event + channel state
  window.addEventListener('online', () => {
    console.log('Network back online. Doing full pull to catch up.');
    onReconnect(); // This triggers a full supabasePull()
  });

  return channel;
}
```

---

## 21. Full-Text Search for Experiment Discovery <a name="21-full-text-search"></a>

As the experiment count grows, simple ILIKE filters become insufficient. PostgreSQL's built-in full-text search provides a scalable solution without external dependencies.

### Generated tsvector Column

Add a generated column that automatically maintains a search vector from the experiment's text fields:

```sql
-- Add a generated tsvector column for full-text search
-- This column auto-updates when title, protocol, or notes change
ALTER TABLE flab_experiments ADD COLUMN search_vector tsvector
  GENERATED ALWAYS AS (
    setweight(to_tsvector('english', coalesce(title, '')), 'A') ||     -- title has highest weight
    setweight(to_tsvector('english', coalesce(protocol, '')), 'B') ||  -- protocol is secondary
    setweight(to_tsvector('english', coalesce(notes, '')), 'C') ||     -- notes are tertiary
    setweight(to_tsvector('english', coalesce(owner, '')), 'D')        -- owner is lowest weight
  ) STORED;

-- GIN index for fast full-text queries
CREATE INDEX idx_flab_exp_search ON flab_experiments USING GIN (search_vector)
  WHERE deleted_at IS NULL;
```

(Source: [PostgreSQL Full Text Search Tables and Indexes](https://www.postgresql.org/docs/current/textsearch-tables.html), [Optimizing Full Text Search with tsvector (Thoughtbot)](https://thoughtbot.com/blog/optimizing-full-text-search-with-postgres-tsvector-columns-and-triggers))

### Query Pattern

```javascript
// Full-text search across experiments
async function searchExperiments(query) {
  if (!query || query.trim().length < 2) return [];
  const sb = getSupabase();

  // Convert user query to tsquery format
  // Split words and join with & (AND) operator
  const tsQuery = query.trim().split(/\s+/).map(w => w + ':*').join(' & ');

  const { data, error } = await sb
    .from('flab_experiments')
    .select('*')
    .is('deleted_at', null)
    .textSearch('search_vector', tsQuery)
    .order('date', { ascending: false })
    .limit(50);

  return (data || []).map(r => toCamel(r, EXP_FIELDS));
}
```

**Note on scientific terms**: PostgreSQL's `english` text search configuration stems words (e.g., "imaging" -> "imag"). Scientific terms like "GCaMP7f", "CsChrimson", or "elav-GAL4" are treated as unknown words and passed through un-stemmed, which is actually correct behavior -- you want exact matches for gene names and genotypes.

---

## 22. JSONB Metadata Validation with pg_jsonschema <a name="22-jsonschema"></a>

Supabase provides the `pg_jsonschema` extension for validating JSONB columns against JSON Schema definitions. This can enforce that type-specific metadata has the correct structure.

(Source: [pg_jsonschema docs](https://supabase.com/docs/guides/database/extensions/pg_jsonschema), [pg_jsonschema GitHub](https://github.com/supabase/pg_jsonschema))

```sql
-- Enable pg_jsonschema
CREATE EXTENSION IF NOT EXISTS pg_jsonschema WITH SCHEMA extensions;

-- Validate metadata structure with a CHECK constraint.
-- This schema allows ANY object (since metadata varies by type)
-- but enforces that specific keys, when present, have correct types.
ALTER TABLE flab_experiments ADD CONSTRAINT flab_exp_metadata_valid
  CHECK (
    extensions.jsonb_matches_schema(
      '{
        "type": "object",
        "properties": {
          "flyAge": { "type": "string" },
          "rearingTemp": { "type": "string" },
          "lightCycle": { "type": "string" },
          "food": { "type": "string" },
          "stimWavelength": { "type": "string" },
          "stimIntensity": { "type": "string" },
          "excitationWavelength": { "type": "string" },
          "indicator": { "type": "string" },
          "brainRegion": { "type": "string" },
          "frameRate": { "type": "string" },
          "zPlanes": { "type": "integer", "minimum": 0 },
          "trialCount": { "type": "integer", "minimum": 0 },
          "zStackSlices": { "type": "integer", "minimum": 0 },
          "numFlies": { "type": "integer", "minimum": 0 },
          "channels": { "type": "array", "items": { "type": "string" } }
        },
        "additionalProperties": true
      }'::json,
      metadata
    )
  );
```

**Design note**: The schema uses `"additionalProperties": true` so that unknown fields are accepted. This preserves the flexibility of JSONB while catching type errors (e.g., `"zPlanes": "three"` would be rejected because it expects an integer). This is the "open for extension, validated where possible" approach used by eLabFTW's `extra_fields` system.

---

## 23. Audit Log Partitioning (Phase 2) <a name="23-partitioning"></a>

At 5,000 audit entries/year, the `flab_audit_log` table is small enough to remain unpartitioned for several years. When it reaches ~50,000+ rows, consider monthly partitioning for faster cleanup and query performance.

(Source: [Audit logging with Postgres partitioning (Elephas)](https://elephas.io/audit-logging-with-postgres-partitioning/), [PostgreSQL Partitioning docs](https://www.postgresql.org/docs/current/ddl-partitioning.html))

```sql
-- Phase 2: Convert audit_log to partitioned table
-- This requires dropping and recreating the table (data migration needed)

-- Step 1: Rename the old table
ALTER TABLE flab_audit_log RENAME TO flab_audit_log_old;

-- Step 2: Create partitioned table
CREATE TABLE flab_audit_log (
  id              bigserial,
  table_name      text NOT NULL,
  record_id       uuid NOT NULL,
  operation       text NOT NULL CHECK (operation IN ('INSERT', 'UPDATE', 'DELETE')),
  changed_fields  jsonb,
  full_record     jsonb,
  user_name       text DEFAULT '',
  created_at      timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (id, created_at)  -- partition key must be in PK
) PARTITION BY RANGE (created_at);

-- Step 3: Create partitions (one per quarter for manageable size)
CREATE TABLE flab_audit_log_2026_q1 PARTITION OF flab_audit_log
  FOR VALUES FROM ('2026-01-01') TO ('2026-04-01');
CREATE TABLE flab_audit_log_2026_q2 PARTITION OF flab_audit_log
  FOR VALUES FROM ('2026-04-01') TO ('2026-07-01');
CREATE TABLE flab_audit_log_2026_q3 PARTITION OF flab_audit_log
  FOR VALUES FROM ('2026-07-01') TO ('2026-10-01');
CREATE TABLE flab_audit_log_2026_q4 PARTITION OF flab_audit_log
  FOR VALUES FROM ('2026-10-01') TO ('2027-01-01');
-- Create future partitions as needed

-- Step 4: Migrate data from old table
INSERT INTO flab_audit_log SELECT * FROM flab_audit_log_old;

-- Step 5: Drop old table
DROP TABLE flab_audit_log_old;

-- Step 6: Recreate indexes on partitioned table
CREATE INDEX idx_flab_audit_record_part ON flab_audit_log(record_id, created_at DESC);
CREATE INDEX idx_flab_audit_table_part ON flab_audit_log(table_name, created_at DESC);
```

### Scheduled Cleanup with pg_cron

Supabase provides `pg_cron` on all tiers (including free). Use it to automatically create new partitions and drop old ones:

```sql
-- Enable pg_cron
CREATE EXTENSION IF NOT EXISTS pg_cron;

-- Schedule quarterly partition creation (runs on first day of each quarter)
SELECT cron.schedule(
  'create-audit-partition',
  '0 0 1 1,4,7,10 *',  -- midnight on Jan 1, Apr 1, Jul 1, Oct 1
  $$
    DO $$
    DECLARE
      start_date date := date_trunc('quarter', now());
      end_date date := date_trunc('quarter', now() + interval '3 months');
      partition_name text := 'flab_audit_log_' ||
        to_char(start_date, 'YYYY') || '_q' ||
        to_char(start_date, 'Q');
    BEGIN
      EXECUTE format(
        'CREATE TABLE IF NOT EXISTS %I PARTITION OF flab_audit_log FOR VALUES FROM (%L) TO (%L)',
        partition_name, start_date, end_date
      );
    END $$;
  $$
);

-- Schedule cleanup of audit entries older than 2 years
SELECT cron.schedule(
  'cleanup-old-audit',
  '0 3 1 * *',  -- 3 AM on the first of each month
  $$DELETE FROM flab_audit_log WHERE created_at < now() - interval '2 years'$$
);

-- Schedule cleanup of soft-deleted experiments older than 90 days
SELECT cron.schedule(
  'purge-soft-deletes',
  '0 4 * * 0',  -- 4 AM every Sunday
  $$DELETE FROM flab_experiments WHERE deleted_at IS NOT NULL AND deleted_at < now() - interval '90 days'$$
);
```

(Source: [pg_cron Supabase docs](https://supabase.com/docs/guides/database/extensions/pg_cron), [Supabase Cron module](https://supabase.com/modules/cron))

---

## 24. Enhanced Sync Algorithm with Complete Edge Case Handling <a name="24-sync-algorithm"></a>

This section expands on Section 9 with production-grade edge case handling.

### Complete useLS Hook (matches Flomington pattern)

```javascript
// ============================================================
// useLS: useState backed by localStorage
// Identical to Flomington's hook -- shared pattern across apps.
//
// Key behaviors:
// 1. Lazy initialization from localStorage (only on first render)
// 2. Writes to localStorage synchronously on every state change
// 3. Listens for cross-tab changes via 'storage' event
// 4. Handles QuotaExceededError gracefully
// ============================================================
function useLS(key, init) {
  const [v, setV] = React.useState(() => {
    try {
      const s = localStorage.getItem(key);
      return s ? JSON.parse(s) : init;
    } catch {
      return init;
    }
  });

  // Cross-tab sync: if another tab changes the same key, update state
  React.useEffect(() => {
    function onStorage(e) {
      if (e.key === key) {
        try {
          const s = localStorage.getItem(key);
          setV(s ? JSON.parse(s) : init);
        } catch {
          setV(init);
        }
      }
    }
    window.addEventListener('storage', onStorage);
    return () => window.removeEventListener('storage', onStorage);
  }, [key, init]);

  // Persist to localStorage on every change
  React.useEffect(() => {
    try {
      localStorage.setItem(key, JSON.stringify(v));
    } catch (err) {
      if (err.name === 'QuotaExceededError') {
        console.error('localStorage full! Key:', key,
          'Size:', JSON.stringify(v).length, 'bytes');
        // Try to recover by purging soft-deleted records
        tryRecoverStorage(key, v, setV);
      }
    }
  }, [key, v]);

  return [v, setV];
}

// Attempt to free space when localStorage is full
function tryRecoverStorage(key, currentValue, setValue) {
  if (!Array.isArray(currentValue)) return;

  // Strategy 1: Purge soft-deleted records older than 7 days (aggressive)
  const sevenDaysAgo = Date.now() - (7 * 24 * 60 * 60 * 1000);
  const pruned = currentValue.filter(r =>
    !r.deletedAt || new Date(r.deletedAt).getTime() > sevenDaysAgo
  );

  if (pruned.length < currentValue.length) {
    console.warn(`Purged ${currentValue.length - pruned.length} old soft-deleted records from ${key}`);
    try {
      localStorage.setItem(key, JSON.stringify(pruned));
      setValue(pruned);
      return;
    } catch { /* still full */ }
  }

  // Strategy 2: Warn user to export and clear data
  console.error('localStorage is critically full. Please export data and clear old records.');
}
```

### Complete Sync Engine with Retry Logic

```javascript
// ============================================================
// SYNC ENGINE -- Production-grade implementation
// ============================================================

const PUSH_DEBOUNCE_MS = 3000;
const MAX_RETRIES = 3;
const RETRY_DELAYS = [5000, 10000, 20000]; // exponential backoff

let pushTimer = null;
let pushRetryCount = 0;

// ── Full Pull with Error Handling ──
async function supabasePull() {
  const sb = getSupabase();
  if (!sb) return null;

  try {
    // Check if project is accessible
    const testReq = await sb.from('flab_experiments').select('id').limit(1);
    if (testReq.status === 503) {
      console.warn('Supabase project paused. Working offline.');
      return null;
    }
    if (testReq.error && testReq.error.code === 'PGRST301') {
      console.warn('JWT expired or invalid. Check Supabase key.');
      return null;
    }

    // Pull all tables in parallel
    const [expR, srcR, tagR, etR, abR, attR] = await Promise.all([
      pullAllRows('flab_experiments', EXP_FIELDS),
      pullAllRows('flab_experiment_sources', SRC_FIELDS),
      pullAllRows('flab_tags', TAG_FIELDS),
      sb.from('flab_experiment_tags').select('*'),
      sb.from('flab_experiment_antibodies').select('*'),
      pullAllRows('flab_attachments', ATT_FIELDS),
    ]);

    return {
      experiments: expR || [],
      sources: srcR || [],
      tags: tagR || [],
      expTags: (etR.data || []).map(r => ({
        experimentId: r.experiment_id, tagId: r.tag_id
      })),
      antibodies: abR.data || [],
      attachments: attR || [],
    };
  } catch (err) {
    if (err.message?.includes('Failed to fetch')) {
      console.warn('Network offline. Working from localStorage.');
    } else {
      console.error('Pull failed:', err);
    }
    return null;
  }
}

// ── Push with Retry and Error Classification ──
async function supabasePush(experiments, sources, tags, expTags, antibodies, attachments) {
  const sb = getSupabase();
  if (!sb) return;

  // Mark records as pushed (for echo suppression)
  experiments.forEach(e => markAsPushed(e.id));
  sources.forEach(s => markAsPushed(s.id));

  const results = await Promise.allSettled([
    experiments.length ? sb.from('flab_experiments')
      .upsert(experiments.map(e => toSnake(e, EXP_FIELDS)), { onConflict: 'id' }) : null,
    sources.length ? sb.from('flab_experiment_sources')
      .upsert(sources.map(s => toSnake(s, SRC_FIELDS)), { onConflict: 'id' }) : null,
    tags.length ? sb.from('flab_tags')
      .upsert(tags.map(t => toSnake(t, TAG_FIELDS)), { onConflict: 'id' }) : null,
    attachments.length ? sb.from('flab_attachments')
      .upsert(attachments.map(a => toSnake(a, ATT_FIELDS)), { onConflict: 'id' }) : null,
  ].filter(Boolean));

  // Check for failures
  const failures = results.filter(r => r.status === 'rejected' ||
    (r.status === 'fulfilled' && r.value?.error));

  if (failures.length > 0) {
    pushRetryCount++;
    if (pushRetryCount <= MAX_RETRIES) {
      const delay = RETRY_DELAYS[pushRetryCount - 1] || 20000;
      console.warn(`Push failed (attempt ${pushRetryCount}/${MAX_RETRIES}). Retrying in ${delay}ms...`);
      setTimeout(() => supabasePush(experiments, sources, tags, expTags, antibodies, attachments), delay);
    } else {
      console.error('Push failed after max retries. Changes are saved locally and will sync on next load.');
      pushRetryCount = 0;
      // Show toast to user
    }
  } else {
    pushRetryCount = 0; // Reset on success
  }
}

// ── Junction Table Sync (experiment_tags) ──
// Junction tables with composite PKs require special handling.
// Strategy: delete all tags for an experiment, then reinsert.
// This is safe because junction rows have no independent state.
async function syncExperimentTags(experimentId, tagIds) {
  const sb = getSupabase();

  // Delete existing tags for this experiment
  await sb.from('flab_experiment_tags')
    .delete()
    .eq('experiment_id', experimentId);

  // Insert new tag associations
  if (tagIds.length > 0) {
    await sb.from('flab_experiment_tags')
      .insert(tagIds.map(tagId => ({
        experiment_id: experimentId,
        tag_id: tagId
      })));
  }
}

// ── Debounced Push ──
function debouncedPush(getData) {
  clearTimeout(pushTimer);
  pushTimer = setTimeout(() => {
    const data = getData();
    supabasePush(
      data.experiments, data.sources, data.tags,
      data.expTags, data.antibodies, data.attachments
    ).catch(err => console.warn('Debounced push error:', err));
  }, PUSH_DEBOUNCE_MS);
}
```

(Sources: [Supabase upsert docs](https://supabase.com/docs/reference/javascript/upsert), [Upsert with composite PK discussion](https://github.com/orgs/supabase/discussions/36532))

### Merge Algorithm Edge Cases

```javascript
// ============================================================
// MERGE: LWW with edge case handling
// ============================================================

function mergeByTimestamp(local, remote, tsField = 'updatedAt') {
  const merged = new Map();

  // Pass 1: Load all remote records
  for (const r of remote) merged.set(r.id, r);

  // Pass 2: Local overwrites only if strictly newer
  for (const l of local) {
    const existing = merged.get(l.id);
    if (!existing) {
      // Local-only record (not yet on server, or created offline)
      merged.set(l.id, l);
    } else {
      const localTs = l[tsField] ? new Date(l[tsField]).getTime() : 0;
      const remoteTs = existing[tsField] ? new Date(existing[tsField]).getTime() : 0;

      if (localTs > remoteTs) {
        merged.set(l.id, l); // Local is strictly newer
      }
      // If equal or remote is newer: remote wins (already in map)
    }
  }

  // Pass 3: Handle soft-delete propagation
  // If remote has deletedAt but local does not, remote wins (deletion propagation)
  // If local has deletedAt but remote does not, it depends on timestamps
  // This is already handled by the timestamp comparison above

  return [...merged.values()];
}

// ── Merge for junction tables (no timestamp, union-based) ──
function mergeJunction(local, remote) {
  // For junction tables, we take the UNION of local and remote
  // Duplicates are handled by the composite PK
  const seen = new Set();
  const merged = [];

  for (const r of [...remote, ...local]) {
    const key = `${r.experimentId || r.experiment_id}-${r.tagId || r.tag_id}`;
    if (!seen.has(key)) {
      seen.add(key);
      merged.push(r);
    }
  }
  return merged;
}

// ── Orphan cleanup after merge ──
// Remove sources/tags/antibodies/attachments that reference deleted experiments
function cleanupOrphans(experiments, sources, expTags, antibodies, attachments) {
  const activeExpIds = new Set(experiments.map(e => e.id));

  return {
    sources: sources.filter(s => activeExpIds.has(s.experimentId)),
    expTags: expTags.filter(et => activeExpIds.has(et.experimentId)),
    antibodies: antibodies.filter(ab => activeExpIds.has(ab.experimentId)),
    attachments: attachments.filter(att => activeExpIds.has(att.experimentId)),
  };
}
```

---

## 25. Extended Data Validation <a name="25-extended-validation"></a>

### Database-Level Constraints (Complete Set)

These are all the CHECK constraints defined across all tables, consolidated for reference:

```sql
-- ============================================================
-- COMPLETE CONSTRAINT CATALOG
-- ============================================================

-- flab_experiments
-- CHECK: type IN ('optogenetics', '2p', '2p+vr', 'behavior', 'flydisco', 'vr', 'dissection', 'immunostain', 'other')
-- CHECK: status IN ('planned', 'in-progress', 'complete', 'abandoned')
-- CHECK: metadata validated by pg_jsonschema (see Section 22)
-- TRIGGER: updated_at auto-set on UPDATE

-- flab_experiment_sources
-- CHECK: source_type IN ('stock', 'cross')
-- CHECK: role IN ('experimental', 'control', 'driver', 'effector', 'other')
-- CHECK: male_count >= 0
-- CHECK: female_count >= 0
-- FK: experiment_id REFERENCES flab_experiments(id) ON DELETE CASCADE

-- flab_tags
-- CHECK: category IN ('general', 'antibody', 'protocol', 'reagent', 'brain_region', 'custom')
-- CHECK: usage_count >= 0
-- UNIQUE: (name, category)

-- flab_experiment_tags
-- FK: experiment_id REFERENCES flab_experiments(id) ON DELETE CASCADE
-- FK: tag_id REFERENCES flab_tags(id) ON DELETE CASCADE
-- PK: (experiment_id, tag_id)

-- flab_experiment_antibodies
-- FK: experiment_id REFERENCES flab_experiments(id) ON DELETE CASCADE
-- FK: tag_id REFERENCES flab_tags(id) ON DELETE SET NULL

-- flab_attachments
-- CHECK: type IN ('z_stack_preview', 'summary_plot', 'image', 'document', 'data', 'other')
-- FK: experiment_id REFERENCES flab_experiments(id) ON DELETE CASCADE

-- flab_audit_log
-- CHECK: operation IN ('INSERT', 'UPDATE', 'DELETE')

-- Additional constraints to add after table creation:
ALTER TABLE flab_experiments ADD CONSTRAINT flab_exp_title_length
  CHECK (char_length(title) <= 500);

ALTER TABLE flab_experiments ADD CONSTRAINT flab_exp_date_range
  CHECK (date IS NULL OR (date >= '2020-01-01' AND date <= CURRENT_DATE + INTERVAL '1 year'));

ALTER TABLE flab_experiments ADD CONSTRAINT flab_exp_owner_not_empty
  CHECK (char_length(trim(owner)) > 0);

ALTER TABLE flab_tags ADD CONSTRAINT flab_tag_name_not_empty
  CHECK (char_length(trim(name)) > 0);

ALTER TABLE flab_tags ADD CONSTRAINT flab_tag_name_length
  CHECK (char_length(name) <= 200);

ALTER TABLE flab_experiment_sources ADD CONSTRAINT flab_src_id_not_empty
  CHECK (char_length(trim(source_id)) > 0);

ALTER TABLE flab_attachments ADD CONSTRAINT flab_att_name_not_empty
  CHECK (char_length(trim(name)) > 0);

ALTER TABLE flab_attachments ADD CONSTRAINT flab_att_has_ref
  CHECK (char_length(trim(url)) > 0 OR char_length(trim(storage_path)) > 0);
```

### Client-Side Validation (Complete Per-Field Rules)

```javascript
// ============================================================
// FIELD-LEVEL VALIDATION RULES
// Each function returns { valid: boolean, errors: string[], warnings: string[] }
// Errors block save. Warnings are advisory.
// ============================================================

const USERS = ['Flo', 'Bella', 'Seba', 'Catherine', 'Tomke', 'Shahar', 'Myrto'];

function validateExperiment(exp, sources, antibodies) {
  const errors = [];
  const warnings = [];

  // ── Title ──
  if (!exp.title || !exp.title.trim()) errors.push('Title is required');
  else if (exp.title.length > 500) errors.push('Title must be under 500 characters');

  // ── Type ──
  if (!VALID_TYPES.includes(exp.type)) errors.push(`Invalid type: "${exp.type}"`);

  // ── Status ──
  if (!VALID_STATUSES.includes(exp.status)) errors.push(`Invalid status: "${exp.status}"`);

  // ── Owner ──
  if (!exp.owner || !exp.owner.trim()) errors.push('Owner is required');
  else if (!USERS.includes(exp.owner)) warnings.push(`Unknown user: "${exp.owner}"`);

  // ── Date ──
  if (exp.date) {
    const d = new Date(exp.date);
    if (isNaN(d.getTime())) errors.push('Invalid date format');
    else {
      if (d < new Date('2020-01-01')) errors.push('Date cannot be before 2020');
      const nextYear = new Date();
      nextYear.setFullYear(nextYear.getFullYear() + 1);
      if (d > nextYear) errors.push('Date cannot be more than 1 year in the future');
    }
  } else if (exp.status === 'complete') {
    warnings.push('Completed experiments should have a date');
  }

  // ── Raw data path ──
  if (exp.rawDataPath) {
    if (!exp.rawDataPath.startsWith('//')) {
      warnings.push('Raw data path should start with // (e.g., //lmb-server/data/...)');
    }
    if (exp.rawDataPath.includes('\\')) {
      warnings.push('Use forward slashes (/) not backslashes (\\) in paths');
    }
  } else if (exp.status === 'complete') {
    warnings.push('Completed experiments should have a raw data path');
  }

  // ── Sources ──
  if (!sources || sources.length === 0) {
    if (exp.status !== 'planned') {
      warnings.push('Experiment has no fly sources');
    }
  } else {
    sources.forEach((src, i) => {
      if (!VALID_SOURCE_TYPES.includes(src.sourceType)) {
        errors.push(`Source ${i + 1}: invalid type "${src.sourceType}"`);
      }
      if (!src.sourceId || !src.sourceId.trim()) {
        errors.push(`Source ${i + 1}: source ID is required`);
      }
      if (src.maleCount < 0) errors.push(`Source ${i + 1}: male count cannot be negative`);
      if (src.femaleCount < 0) errors.push(`Source ${i + 1}: female count cannot be negative`);
      if (src.maleCount === 0 && src.femaleCount === 0 && exp.status !== 'planned') {
        warnings.push(`Source ${i + 1}: no flies recorded`);
      }
    });
  }

  // ── Antibodies (for immunostain) ──
  if ((exp.type === 'immunostain' || exp.type === 'dissection') && exp.status === 'complete') {
    if (!antibodies || antibodies.length === 0) {
      warnings.push('Immunostain/dissection experiments should have at least one antibody');
    }
  }

  // ── Metadata type-specific warnings ──
  const m = exp.metadata || {};
  if (exp.status === 'complete') {
    if (!m.flyAge) warnings.push('Fly age not recorded (metadata.flyAge)');
    if (!m.rearingTemp) warnings.push('Rearing temperature not recorded (metadata.rearingTemp)');

    if (exp.type === 'optogenetics') {
      if (!m.stimWavelength) warnings.push('Stimulus wavelength not recorded');
      if (!m.stimProtocol) warnings.push('Stimulus protocol not recorded');
      if (!m.retinalConc) warnings.push('Retinal concentration not recorded');
    }

    if (exp.type === '2p' || exp.type === '2p+vr') {
      if (!m.excitationWavelength) warnings.push('Excitation wavelength not recorded');
      if (!m.indicator) warnings.push('Calcium indicator not recorded');
      if (!m.brainRegion) warnings.push('Brain region not recorded');
      if (!m.objective) warnings.push('Objective not recorded');
    }

    if (exp.type === 'immunostain') {
      if (!m.fixationMethod) warnings.push('Fixation method not recorded');
      if (!m.mountingMedium) warnings.push('Mounting medium not recorded');
    }
  }

  return { valid: errors.length === 0, errors, warnings };
}
```

---

## 26. Complete Schema Evolution Migration Scripts <a name="26-migrations"></a>

This section provides the full set of migration scripts needed to evolve the schema over time. Each migration is idempotent (safe to run multiple times).

### Migration 001: Initial Schema (v1.0.0)

This is the SQL from Section 6 -- the complete initial schema. Save as `001_initial_schema.sql`.

### Migration 002: Add Full-Text Search (v1.1.0)

```sql
-- 002_add_full_text_search.sql
-- Adds generated tsvector column and GIN index for experiment search.
-- Safe to run on existing data (generated column auto-populates).

ALTER TABLE flab_experiments ADD COLUMN IF NOT EXISTS search_vector tsvector
  GENERATED ALWAYS AS (
    setweight(to_tsvector('english', coalesce(title, '')), 'A') ||
    setweight(to_tsvector('english', coalesce(protocol, '')), 'B') ||
    setweight(to_tsvector('english', coalesce(notes, '')), 'C') ||
    setweight(to_tsvector('english', coalesce(owner, '')), 'D')
  ) STORED;

CREATE INDEX IF NOT EXISTS idx_flab_exp_search ON flab_experiments
  USING GIN (search_vector) WHERE deleted_at IS NULL;
```

### Migration 003: Add pg_jsonschema Validation (v1.1.0)

```sql
-- 003_add_jsonschema_validation.sql
-- Enables pg_jsonschema and adds metadata validation.
-- NOTE: Ensure pg_jsonschema is available in your Supabase instance.

CREATE EXTENSION IF NOT EXISTS pg_jsonschema WITH SCHEMA extensions;

-- Only add constraint if it does not already exist
DO $$
BEGIN
  IF NOT EXISTS (
    SELECT 1 FROM information_schema.table_constraints
    WHERE constraint_name = 'flab_exp_metadata_valid'
    AND table_name = 'flab_experiments'
  ) THEN
    ALTER TABLE flab_experiments ADD CONSTRAINT flab_exp_metadata_valid
      CHECK (
        extensions.jsonb_matches_schema(
          '{
            "type": "object",
            "properties": {
              "flyAge": { "type": "string" },
              "rearingTemp": { "type": "string" },
              "zPlanes": { "type": "integer", "minimum": 0 },
              "trialCount": { "type": "integer", "minimum": 0 },
              "zStackSlices": { "type": "integer", "minimum": 0 },
              "numFlies": { "type": "integer", "minimum": 0 },
              "channels": { "type": "array", "items": { "type": "string" } }
            },
            "additionalProperties": true
          }'::json,
          metadata
        )
      );
  END IF;
END $$;
```

### Migration 004: Add Domain Constraints (v1.2.0)

```sql
-- 004_add_domain_constraints.sql
-- Adds additional CHECK constraints for data integrity.
-- Uses DO blocks for idempotency.

DO $$ BEGIN
  ALTER TABLE flab_experiments ADD CONSTRAINT flab_exp_title_length
    CHECK (char_length(title) <= 500);
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

DO $$ BEGIN
  ALTER TABLE flab_experiments ADD CONSTRAINT flab_exp_date_range
    CHECK (date IS NULL OR (date >= '2020-01-01' AND date <= CURRENT_DATE + INTERVAL '1 year'));
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

DO $$ BEGIN
  ALTER TABLE flab_experiments ADD CONSTRAINT flab_exp_owner_not_empty
    CHECK (char_length(trim(owner)) > 0);
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

DO $$ BEGIN
  ALTER TABLE flab_tags ADD CONSTRAINT flab_tag_name_not_empty
    CHECK (char_length(trim(name)) > 0);
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

DO $$ BEGIN
  ALTER TABLE flab_experiment_sources ADD CONSTRAINT flab_src_id_not_empty
    CHECK (char_length(trim(source_id)) > 0);
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;
```

### Migration 005: Add Projects Table (Phase 2, v2.0.0)

```sql
-- 005_add_projects.sql
-- Phase 2: Project/Investigation grouping

CREATE TABLE IF NOT EXISTS flab_projects (
  id          uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  title       text NOT NULL DEFAULT '',
  description text DEFAULT '',
  status      text DEFAULT 'active'
                CHECK (status IN ('active', 'archived')),
  owner       text NOT NULL DEFAULT '',
  created_at  timestamptz NOT NULL DEFAULT now(),
  updated_at  timestamptz NOT NULL DEFAULT now(),
  deleted_at  timestamptz DEFAULT NULL
);

CREATE TRIGGER flab_projects_updated_at
  BEFORE UPDATE ON flab_projects
  FOR EACH ROW EXECUTE FUNCTION flab_update_timestamp();

-- Add FK (NOT VALID skips checking existing rows)
DO $$ BEGIN
  ALTER TABLE flab_experiments ADD CONSTRAINT fk_flab_exp_project
    FOREIGN KEY (project_id) REFERENCES flab_projects(id) ON DELETE SET NULL
    NOT VALID;
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

-- Validate FK in background
ALTER TABLE flab_experiments VALIDATE CONSTRAINT fk_flab_exp_project;

-- RLS
ALTER TABLE flab_projects ENABLE ROW LEVEL SECURITY;
CREATE POLICY "flab_anon_projects" ON flab_projects
  FOR ALL TO anon USING (true) WITH CHECK (true);

-- Realtime
ALTER PUBLICATION supabase_realtime ADD TABLE flab_projects;

-- Audit trigger
CREATE TRIGGER flab_projects_audit
  AFTER INSERT OR UPDATE OR DELETE ON flab_projects
  FOR EACH ROW EXECUTE FUNCTION flab_audit_trigger_fn();
```

### Migration 006: Add Experiment Results Table (Phase 2, v2.1.0)

```sql
-- 006_add_results.sql
-- Phase 2: Structured per-trial/per-fly results
-- Maps to Benchling's "Result Tables" and ISA's "Assay" concept.

CREATE TABLE IF NOT EXISTS flab_experiment_results (
  id              uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  experiment_id   uuid NOT NULL REFERENCES flab_experiments(id) ON DELETE CASCADE,
  trial_number    integer,                    -- trial index within experiment
  fly_id          text,                       -- individual fly identifier if tracked
  result_type     text NOT NULL DEFAULT 'measurement'
                    CHECK (result_type IN ('measurement', 'observation', 'score', 'trace', 'other')),
  label           text DEFAULT '',            -- what this result represents
  numeric_value   double precision,           -- quantitative result
  text_value      text DEFAULT '',            -- qualitative result
  unit            text DEFAULT '',            -- measurement unit
  metadata        jsonb NOT NULL DEFAULT '{}'::jsonb, -- additional structured data
  created_at      timestamptz NOT NULL DEFAULT now(),
  created_by      text DEFAULT ''
);

CREATE INDEX idx_flab_results_experiment ON flab_experiment_results(experiment_id);
CREATE INDEX idx_flab_results_type ON flab_experiment_results(result_type);

ALTER TABLE flab_experiment_results ENABLE ROW LEVEL SECURITY;
CREATE POLICY "flab_anon_results" ON flab_experiment_results
  FOR ALL TO anon USING (true) WITH CHECK (true);
```

### Migration 007: Add New Experiment Type (Example)

```sql
-- 007_add_connectomics_type.sql
-- Example of adding a new experiment type.
-- CHECK constraints are easy to modify (unlike ENUMs).

ALTER TABLE flab_experiments DROP CONSTRAINT IF EXISTS flab_experiments_type_check;
ALTER TABLE flab_experiments ADD CONSTRAINT flab_experiments_type_check
  CHECK (type IN (
    'optogenetics', '2p', '2p+vr', 'behavior', 'flydisco',
    'vr', 'dissection', 'immunostain', 'connectomics', 'other'
  ));

-- Update the client-side validation constant:
-- const VALID_TYPES = [..., 'connectomics'];
-- Update the field map if needed (no change, type is a text column).
```

### Running Migrations

Since Flobratory does not use Supabase CLI (it is a single-file app deployed via GitHub Pages), migrations are run manually in the Supabase SQL Editor. The recommended workflow:

1. Copy the SQL from the migration file
2. Open Supabase Dashboard -> SQL Editor
3. Paste and run
4. Verify with `SELECT count(*) FROM flab_experiments` (or similar)
5. Note the migration version in a comment at the top of the app's source

```javascript
// At the top of the app:
// Database schema version: 004 (domain constraints)
// To upgrade: run migration scripts 005+ in Supabase SQL Editor
const DB_SCHEMA_VERSION = 4;
```

---

## 27. Extended Performance Analysis <a name="27-performance"></a>

### Index Size Estimates

At 5,000 experiments with indexes:

| Index | Type | Est. Size | Rationale |
|-------|------|-----------|-----------|
| `idx_flab_exp_status` | btree partial | ~40 KB | 4 distinct values, partial (active only) |
| `idx_flab_exp_type` | btree partial | ~40 KB | 9 distinct values, partial |
| `idx_flab_exp_owner` | btree partial | ~40 KB | 7 distinct values, partial |
| `idx_flab_exp_date` | btree partial | ~80 KB | date, DESC, partial |
| `idx_flab_exp_metadata` | GIN jsonb_path_ops | ~200 KB | Compressed inverted index |
| `idx_flab_exp_search` | GIN tsvector | ~400 KB | Full-text search vector |
| **Total indexes on experiments** | | **~800 KB** | |

At these sizes, every index fits entirely in PostgreSQL's shared_buffers (Supabase free tier: ~256 MB). Sequential scans may actually be faster than index scans for some queries because the entire table fits in a single 8KB page worth of data.

(Source: [PostgreSQL GIN Index internals (pganalyze)](https://pganalyze.com/blog/gin-index), [JSONB GIN index size with jsonb_path_ops](https://dev.to/polliog/postgresql-jsonb-gin-indexes-why-your-queries-are-slow-and-how-to-fix-them-12a0))

### GIN Index Overhead for Small Tables

GIN indexes have write amplification: every INSERT/UPDATE to a JSONB column requires updating the inverted index. For large JSONB objects this can be significant. However, for Flobratory's metadata column (~500 bytes avg), the overhead is negligible.

The `jsonb_path_ops` operator class produces indexes 2-3x smaller than the default `jsonb_ops` class because it hashes paths into a single index entry instead of indexing each key separately. The trade-off is that it only supports the `@>` (containment) operator, not `?` (existence) or `?|`/`?&` (any/all existence). This is sufficient for Flobratory's use case.

### Query Pattern Performance Estimates

| Query | Plan | Est. Time | Notes |
|-------|------|-----------|-------|
| List all active experiments | Seq scan (5K rows) | <1 ms | Entire table in memory |
| Filter by type = '2p' | Index scan on idx_flab_exp_type | <1 ms | ~500 rows of 5K |
| Filter by tag (JOIN) | Nested loop: idx_flab_et_tag -> idx_flab_exp_id | <1 ms | ~15K junction rows |
| Search "GCaMP mushroom body" | GIN scan on search_vector | <2 ms | Matches ~50 rows |
| Metadata filter: indicator = GCaMP7f | GIN scan on metadata @> | <1 ms | |
| Audit history for one experiment | Index scan on idx_flab_audit_record | <1 ms | ~10 entries/experiment |
| All changes by user "Flo" | Seq scan on audit_log | 1-5 ms | No index on user_name; add if needed |
| Pull all tables (6 parallel queries) | 6x seq scans | 10-50 ms total | Network latency dominates |

### localStorage Performance

| Operation | Est. Time | Notes |
|-----------|-----------|-------|
| Read 500 experiments (~500 KB) | <5 ms | JSON.parse is fast for <1 MB |
| Write 500 experiments (~500 KB) | <10 ms | JSON.stringify + setItem |
| Read all 6 keys (~1 MB total) | <10 ms | Synchronous, blocking |
| Write all 6 keys (~1 MB total) | <20 ms | Can cause micro-jank on low-end devices |

**Recommendation**: Do not write all 6 keys on every edit. Only write the key that changed. The `useLS` hook already does this (it writes only its own key on state change).

---

## 28. Appendix: Complete Setup Script <a name="28-setup-script"></a>

This is the single SQL script to run in the Supabase SQL Editor to set up the entire Flobratory schema from scratch.

```sql
-- ============================================================
-- FLOBRATORY COMPLETE SETUP SCRIPT
-- Run this in Supabase SQL Editor to create all tables, indexes,
-- triggers, RLS policies, and realtime publications.
-- Idempotent: safe to run multiple times.
-- ============================================================

-- Extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- ── Tables ──────────────────────────────────────────────────

CREATE TABLE IF NOT EXISTS flab_experiments (
  id              uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  project_id      uuid,
  title           text NOT NULL DEFAULT '',
  type            text NOT NULL DEFAULT 'other'
                    CHECK (type IN ('optogenetics','2p','2p+vr','behavior','flydisco','vr','dissection','immunostain','other')),
  status          text NOT NULL DEFAULT 'planned'
                    CHECK (status IN ('planned','in-progress','complete','abandoned')),
  date            date,
  owner           text NOT NULL DEFAULT '',
  protocol        text DEFAULT '',
  notes           text DEFAULT '',
  raw_data_path   text DEFAULT '',
  flocroscope_ref text DEFAULT '',
  metadata        jsonb NOT NULL DEFAULT '{}'::jsonb,
  created_at      timestamptz NOT NULL DEFAULT now(),
  updated_at      timestamptz NOT NULL DEFAULT now(),
  updated_by      text DEFAULT '',
  deleted_at      timestamptz DEFAULT NULL
);

CREATE TABLE IF NOT EXISTS flab_experiment_sources (
  id              uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  experiment_id   uuid NOT NULL REFERENCES flab_experiments(id) ON DELETE CASCADE,
  source_type     text NOT NULL CHECK (source_type IN ('stock','cross')),
  source_id       text NOT NULL,
  source_name     text DEFAULT '',
  role            text NOT NULL DEFAULT 'experimental'
                    CHECK (role IN ('experimental','control','driver','effector','other')),
  male_count      integer NOT NULL DEFAULT 0 CHECK (male_count >= 0),
  female_count    integer NOT NULL DEFAULT 0 CHECK (female_count >= 0),
  fly_age         text DEFAULT '',
  notes           text DEFAULT ''
);

CREATE TABLE IF NOT EXISTS flab_tags (
  id              uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  name            text NOT NULL,
  category        text NOT NULL DEFAULT 'general'
                    CHECK (category IN ('general','antibody','protocol','reagent','brain_region','custom')),
  color           text DEFAULT '',
  metadata        jsonb NOT NULL DEFAULT '{}'::jsonb,
  usage_count     integer NOT NULL DEFAULT 0 CHECK (usage_count >= 0),
  created_by      text DEFAULT '',
  created_at      timestamptz NOT NULL DEFAULT now(),
  UNIQUE(name, category)
);

CREATE TABLE IF NOT EXISTS flab_experiment_tags (
  experiment_id   uuid NOT NULL REFERENCES flab_experiments(id) ON DELETE CASCADE,
  tag_id          uuid NOT NULL REFERENCES flab_tags(id) ON DELETE CASCADE,
  PRIMARY KEY (experiment_id, tag_id)
);

CREATE TABLE IF NOT EXISTS flab_experiment_antibodies (
  id              uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  experiment_id   uuid NOT NULL REFERENCES flab_experiments(id) ON DELETE CASCADE,
  tag_id          uuid REFERENCES flab_tags(id) ON DELETE SET NULL,
  name            text NOT NULL DEFAULT '',
  host            text DEFAULT '',
  dilution        text DEFAULT '',
  target          text DEFAULT '',
  is_primary      boolean NOT NULL DEFAULT true,
  notes           text DEFAULT ''
);

CREATE TABLE IF NOT EXISTS flab_attachments (
  id              uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  experiment_id   uuid NOT NULL REFERENCES flab_experiments(id) ON DELETE CASCADE,
  type            text NOT NULL DEFAULT 'other'
                    CHECK (type IN ('z_stack_preview','summary_plot','image','document','data','other')),
  name            text NOT NULL DEFAULT '',
  url             text DEFAULT '',
  storage_path    text DEFAULT '',
  mime_type       text DEFAULT '',
  caption         text DEFAULT '',
  metadata        jsonb NOT NULL DEFAULT '{}'::jsonb,
  sort_order      integer NOT NULL DEFAULT 0,
  created_at      timestamptz NOT NULL DEFAULT now(),
  created_by      text DEFAULT ''
);

CREATE TABLE IF NOT EXISTS flab_audit_log (
  id              bigserial PRIMARY KEY,
  table_name      text NOT NULL,
  record_id       uuid NOT NULL,
  operation       text NOT NULL CHECK (operation IN ('INSERT','UPDATE','DELETE')),
  changed_fields  jsonb,
  full_record     jsonb,
  user_name       text DEFAULT '',
  created_at      timestamptz NOT NULL DEFAULT now()
);

-- ── Indexes ─────────────────────────────────────────────────

CREATE INDEX IF NOT EXISTS idx_flab_exp_status ON flab_experiments(status) WHERE deleted_at IS NULL;
CREATE INDEX IF NOT EXISTS idx_flab_exp_type ON flab_experiments(type) WHERE deleted_at IS NULL;
CREATE INDEX IF NOT EXISTS idx_flab_exp_owner ON flab_experiments(owner) WHERE deleted_at IS NULL;
CREATE INDEX IF NOT EXISTS idx_flab_exp_date ON flab_experiments(date DESC) WHERE deleted_at IS NULL;
CREATE INDEX IF NOT EXISTS idx_flab_exp_deleted ON flab_experiments(deleted_at) WHERE deleted_at IS NOT NULL;
CREATE INDEX IF NOT EXISTS idx_flab_exp_metadata ON flab_experiments USING GIN (metadata jsonb_path_ops);
CREATE INDEX IF NOT EXISTS idx_flab_src_experiment ON flab_experiment_sources(experiment_id);
CREATE INDEX IF NOT EXISTS idx_flab_src_source ON flab_experiment_sources(source_id);
CREATE INDEX IF NOT EXISTS idx_flab_et_tag ON flab_experiment_tags(tag_id);
CREATE INDEX IF NOT EXISTS idx_flab_ab_experiment ON flab_experiment_antibodies(experiment_id);
CREATE INDEX IF NOT EXISTS idx_flab_att_experiment ON flab_attachments(experiment_id);
CREATE INDEX IF NOT EXISTS idx_flab_att_type ON flab_attachments(type);
CREATE INDEX IF NOT EXISTS idx_flab_audit_record ON flab_audit_log(record_id, created_at DESC);
CREATE INDEX IF NOT EXISTS idx_flab_audit_table ON flab_audit_log(table_name, created_at DESC);

-- ── Trigger Functions ───────────────────────────────────────

CREATE OR REPLACE FUNCTION flab_update_timestamp()
RETURNS TRIGGER AS $$
BEGIN NEW.updated_at = now(); RETURN NEW; END;
$$ LANGUAGE plpgsql;

CREATE OR REPLACE FUNCTION flab_audit_trigger_fn()
RETURNS TRIGGER AS $$
DECLARE changes jsonb; col text; old_val jsonb; new_val jsonb;
BEGIN
  IF TG_OP = 'INSERT' THEN
    INSERT INTO flab_audit_log (table_name, record_id, operation, full_record, user_name)
    VALUES (TG_TABLE_NAME, NEW.id, 'INSERT', to_jsonb(NEW), COALESCE(NEW.updated_by, NEW.owner, ''));
    RETURN NEW;
  ELSIF TG_OP = 'UPDATE' THEN
    changes := '{}'::jsonb;
    FOR col IN SELECT key FROM jsonb_each(to_jsonb(NEW)) LOOP
      old_val := to_jsonb(OLD) -> col; new_val := to_jsonb(NEW) -> col;
      IF new_val IS DISTINCT FROM old_val AND col NOT IN ('updated_at') THEN
        changes := changes || jsonb_build_object(col, jsonb_build_object('old', old_val, 'new', new_val));
      END IF;
    END LOOP;
    IF changes != '{}'::jsonb THEN
      INSERT INTO flab_audit_log (table_name, record_id, operation, changed_fields, user_name)
      VALUES (TG_TABLE_NAME, NEW.id, 'UPDATE', changes, COALESCE(NEW.updated_by, ''));
    END IF;
    RETURN NEW;
  ELSIF TG_OP = 'DELETE' THEN
    INSERT INTO flab_audit_log (table_name, record_id, operation, full_record, user_name)
    VALUES (TG_TABLE_NAME, OLD.id, 'DELETE', to_jsonb(OLD), '');
    RETURN OLD;
  END IF;
  RETURN NULL;
END;
$$ LANGUAGE plpgsql;

-- ── Triggers ────────────────────────────────────────────────

DROP TRIGGER IF EXISTS flab_experiments_updated_at ON flab_experiments;
CREATE TRIGGER flab_experiments_updated_at
  BEFORE UPDATE ON flab_experiments
  FOR EACH ROW EXECUTE FUNCTION flab_update_timestamp();

DROP TRIGGER IF EXISTS flab_experiments_audit ON flab_experiments;
CREATE TRIGGER flab_experiments_audit
  AFTER INSERT OR UPDATE OR DELETE ON flab_experiments
  FOR EACH ROW EXECUTE FUNCTION flab_audit_trigger_fn();

-- ── Row-Level Security ──────────────────────────────────────

ALTER TABLE flab_experiments ENABLE ROW LEVEL SECURITY;
ALTER TABLE flab_experiment_sources ENABLE ROW LEVEL SECURITY;
ALTER TABLE flab_tags ENABLE ROW LEVEL SECURITY;
ALTER TABLE flab_experiment_tags ENABLE ROW LEVEL SECURITY;
ALTER TABLE flab_experiment_antibodies ENABLE ROW LEVEL SECURITY;
ALTER TABLE flab_attachments ENABLE ROW LEVEL SECURITY;
ALTER TABLE flab_audit_log ENABLE ROW LEVEL SECURITY;

-- Drop existing policies to avoid conflicts on re-run
DO $$ BEGIN
  DROP POLICY IF EXISTS "flab_anon_experiments" ON flab_experiments;
  DROP POLICY IF EXISTS "flab_anon_sources" ON flab_experiment_sources;
  DROP POLICY IF EXISTS "flab_anon_tags" ON flab_tags;
  DROP POLICY IF EXISTS "flab_anon_exp_tags" ON flab_experiment_tags;
  DROP POLICY IF EXISTS "flab_anon_antibodies" ON flab_experiment_antibodies;
  DROP POLICY IF EXISTS "flab_anon_attachments" ON flab_attachments;
  DROP POLICY IF EXISTS "flab_anon_audit_read" ON flab_audit_log;
  DROP POLICY IF EXISTS "flab_anon_audit_insert" ON flab_audit_log;
END $$;

CREATE POLICY "flab_anon_experiments" ON flab_experiments FOR ALL TO anon USING (true) WITH CHECK (true);
CREATE POLICY "flab_anon_sources" ON flab_experiment_sources FOR ALL TO anon USING (true) WITH CHECK (true);
CREATE POLICY "flab_anon_tags" ON flab_tags FOR ALL TO anon USING (true) WITH CHECK (true);
CREATE POLICY "flab_anon_exp_tags" ON flab_experiment_tags FOR ALL TO anon USING (true) WITH CHECK (true);
CREATE POLICY "flab_anon_antibodies" ON flab_experiment_antibodies FOR ALL TO anon USING (true) WITH CHECK (true);
CREATE POLICY "flab_anon_attachments" ON flab_attachments FOR ALL TO anon USING (true) WITH CHECK (true);
CREATE POLICY "flab_anon_audit_read" ON flab_audit_log FOR SELECT TO anon USING (true);
CREATE POLICY "flab_anon_audit_insert" ON flab_audit_log FOR INSERT TO anon WITH CHECK (true);

-- ── Realtime Publications ───────────────────────────────────
-- NOTE: Run these separately if you get permission errors.
-- They may require dashboard toggle instead.

-- ALTER PUBLICATION supabase_realtime ADD TABLE flab_experiments;
-- ALTER PUBLICATION supabase_realtime ADD TABLE flab_tags;
-- ALTER PUBLICATION supabase_realtime ADD TABLE flab_experiment_sources;
-- ALTER PUBLICATION supabase_realtime ADD TABLE flab_attachments;
-- ALTER PUBLICATION supabase_realtime ADD TABLE flab_experiment_antibodies;

-- ============================================================
-- SETUP COMPLETE
-- Verify: SELECT count(*) FROM information_schema.tables
--         WHERE table_name LIKE 'flab_%';
-- Expected: 7 tables
-- ============================================================
```

---

## 29. Sources <a name="29-sources"></a>

### Benchling
- [Benchling Schemas API docs](https://docs.benchling.com/docs/schemas)
- [Configure Registry schemas](https://help.benchling.com/hc/en-us/articles/39935326052493-Configure-Registry-schemas)
- [Enable Parent-Child Entity Links](https://help.benchling.com/hc/en-us/articles/25255835349773-Enable-Parent-Child-Entity-Links)
- [Enforce Lineage for Entity Relationships](https://help.benchling.com/hc/en-us/articles/9684225761677-Enforce-Lineage-for-Entity-Relationships)
- [Configure Result schemas](https://help.benchling.com/hc/en-us/articles/39954802087949-Configure-Result-schemas)
- [Creating Result schemas and tables](https://help.benchling.com/hc/en-us/articles/9684211058957-Creating-Result-schemas-and-tables)
- [Capture data with Results](https://help.benchling.com/hc/en-us/articles/39954660101773-Capture-data-with-Results)
- [Configuring audit logs](https://help.benchling.com/hc/en-us/articles/19617775113229-Configuring-audit-logs)
- [Version history for entries](https://help.benchling.com/hc/en-us/articles/9684259028877-Access-the-version-history-for-an-entry)
- [Benchling API Reference](https://benchling.com/api/reference)
- [Registering Entities](https://docs.benchling.com/docs/registering-entities)

### eLabFTW
- [eLabFTW Metadata documentation](https://doc.elabftw.net/metadata.html)
- [eLabFTW as flexible data entry system (GitHub discussion)](https://github.com/elabftw/elabftw/discussions/4857)
- [Database table normalization discussion](https://github.com/elabftw/elabftw/discussions/3393)
- [SQL column name harmonization](https://github.com/elabftw/elabftw/discussions/3411)
- [Machine readable custom fields RFC](https://github.com/elabftw/elabftw/discussions/2461)

### OpenBIS
- [OpenBIS: flexible framework for complex data (paper)](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-12-468)
- [OpenBIS Data Modelling (Python docs)](https://openbis.readthedocs.io/en/latest/user-documentation/advance-features/openbis-data-modelling.html)
- [OpenBIS User Documentation](https://unlimited.ethz.ch/display/openBISDoc2010/openBIS+User+Documentation)

### LIMS Systems
- [OpenSpecimen configurability](https://www.openspecimen.org/configurability/)
- [OpenSpecimen Biobanking LIMS features](https://www.openspecimen.org/biobanking-lims-features/)
- [SENAITE Sample Basics](https://www.senaite.com/docs/sample-basics.html)
- [LabWare LIMS Guide](https://www.labware.com/lims-guide)

### ISA Framework
- [ISA Abstract Model Specification](https://isa-specs.readthedocs.io/en/latest/isamodel.html)
- [ISA-Tab format specification](https://isa-specs.readthedocs.io/en/latest/isatab.html)
- [ISA-JSON format specification](https://isa-specs.readthedocs.io/en/latest/isajson.html)
- [ISA-Tab configuration specification (Nature PDF)](https://www.nature.com/documents/scidata-isatab-specification.pdf)
- [ISA API paper (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8444265/)
- [ISA tools homepage](https://isa-tools.org/format/specification.html)
- [ISA-Tab Examples](https://isa-tools.org/format/examples.html)

### NWB (Neurodata Without Borders)
- [NWB Format Specification 2.10.0](https://nwb-schema.readthedocs.io/en/latest/format.html)
- [PyNWB Calcium Imaging Tutorial](https://pynwb.readthedocs.io/en/stable/tutorials/domain/ophys.html)
- [PyNWB ophys module API](https://pynwb.readthedocs.io/en/stable/pynwb.ophys.html)
- [NWB optogenetics extension (ndx-optogenetics)](https://github.com/rly/ndx-optogenetics)
- [NWB optogenetics support discussion](https://github.com/NeurodataWithoutBorders/nwb-schema/issues/517)
- [Two-photon calcium imaging review (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC10732251/)
- [Calcium imaging checklist (focalplane)](https://focalplane.biologists.com/2021/04/12/a-biologists-checklist-for-calcium-imaging-and-optogenetic-analysis/)

### BIDS Microscopy
- [BIDS Microscopy specification](https://bids-specification.readthedocs.io/en/stable/modality-specific-files/microscopy.html)

### FlyDisco
- [FlyDisco paper (Janelia)](https://www.janelia.org/publication/the-fly-disco-hardware-and-software-for-optogenetics-and-fine-grained-fly-behavior)
- [FlyDiscoAnalysis GitHub](https://github.com/kristinbranson/FlyDiscoAnalysis)

### Supabase
- [Managing JSON and unstructured data](https://supabase.com/docs/guides/database/json)
- [Managing Indexes in PostgreSQL](https://supabase.com/docs/guides/database/postgres/indexes)
- [Query Optimization](https://supabase.com/docs/guides/database/query-optimization)
- [Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [Securing your API](https://supabase.com/docs/guides/api/securing-your-api)
- [Understanding API keys](https://supabase.com/docs/guides/api/api-keys)
- [Realtime Limits](https://supabase.com/docs/guides/realtime/limits)
- [Realtime Benchmarks](https://supabase.com/docs/guides/realtime/benchmarks)
- [Storage file limits](https://supabase.com/docs/guides/storage/uploads/file-limits)
- [Storage access control](https://supabase.com/docs/guides/storage/security/access-control)
- [Signed upload URLs](https://supabase.com/docs/reference/javascript/storage-from-createsigneduploadurl)
- [Database Functions](https://supabase.com/docs/guides/database/functions)
- [Postgres Triggers](https://supabase.com/docs/guides/database/postgres/triggers)
- [Database Migrations](https://supabase.com/docs/guides/deployment/database-migrations)
- [Declarative database schemas](https://supabase.com/docs/guides/local-development/declarative-database-schemas)
- [Postgres Auditing in 150 lines of SQL (blog)](https://supabase.com/blog/postgres-audit)
- [supa_audit extension (GitHub)](https://github.com/supabase/supa_audit)
- [Supabase Pricing](https://supabase.com/pricing)
- [Multi-database discussion](https://github.com/orgs/supabase/discussions/4471)
- [Edge Functions architecture](https://supabase.com/docs/guides/functions/architecture)
- [Postgres Changes (Realtime)](https://supabase.com/docs/guides/realtime/postgres-changes)
- [Enable Realtime discussion](https://github.com/orgs/supabase/discussions/13680)
- [PostgREST row limit discussion](https://github.com/orgs/supabase/discussions/3765)
- [Fetching all rows with pagination (mulungood)](https://mulungood.com/supabase-all-rows-pagination)
- [pg_jsonschema extension docs](https://supabase.com/docs/guides/database/extensions/pg_jsonschema)
- [pg_jsonschema GitHub](https://github.com/supabase/pg_jsonschema)
- [pg_cron extension docs](https://supabase.com/docs/guides/database/extensions/pg_cron)
- [Supabase Cron module](https://supabase.com/modules/cron)

### PostgreSQL
- [JSONB vs EAV: Replacing EAV with JSONB](https://coussej.github.io/2016/01/14/Replacing-EAV-with-JSONB-in-PostgreSQL/)
- [EAV design: don't do it (CYBERTEC)](https://www.cybertec-postgresql.com/en/entity-attribute-value-eav-design-in-postgresql-dont-do-it/)
- [JSONB vs EAV comparison](https://www.razsamuel.com/postgresql-jsonb-vs-eav-dynamic-data/)
- [When to avoid JSONB (Heap)](https://www.heap.io/blog/when-to-avoid-jsonb-in-a-postgresql-schema)
- [Unnecessary JSON dynamic columns anti-pattern (EDB)](https://www.enterprisedb.com/blog/postgresql-anti-patterns-unnecessary-jsonhstore-dynamic-columns)
- [Enums vs CHECK constraints (Crunchy Data)](https://www.crunchydata.com/blog/enums-vs-check-constraints-in-postgres)
- [Native enums or CHECK constraints (Close)](https://making.close.com/posts/native-enums-or-check-constraints-in-postgresql/)
- [Domain Types documentation](https://www.postgresql.org/docs/current/domains.html)
- [Temporal Tables extension](https://github.com/arkhipov/temporal_tables)
- [Audit trigger wiki](https://wiki.postgresql.org/wiki/Audit_trigger)
- [Trigger-based audit log (Medium)](https://medium.com/israeli-tech-radar/postgresql-trigger-based-audit-log-fd9d9d5e412c)
- [Full text search introduction](https://www.postgresql.org/docs/current/textsearch-intro.html)
- [Full text search tables and indexes](https://www.postgresql.org/docs/current/textsearch-tables.html)
- [Optimizing Full Text Search with tsvector (Thoughtbot)](https://thoughtbot.com/blog/optimizing-full-text-search-with-postgres-tsvector-columns-and-triggers)
- [Custom dictionaries for text search](https://www.postgresql.org/docs/current/textsearch-dictionaries.html)
- [Schema Recommendations for Applications](https://wiki.postgresql.org/wiki/Database_Schema_Recommendations_for_an_Application)
- [PostgreSQL Schemas documentation](https://www.postgresql.org/docs/current/ddl-schemas.html)
- [PostgreSQL Partitioning documentation](https://www.postgresql.org/docs/current/ddl-partitioning.html)
- [Audit logging with Postgres partitioning (Elephas)](https://elephas.io/audit-logging-with-postgres-partitioning/)
- [GIN Index internals (pganalyze)](https://pganalyze.com/blog/gin-index)
- [JSONB GIN index size with jsonb_path_ops](https://dev.to/polliog/postgresql-jsonb-gin-indexes-why-your-queries-are-slow-and-how-to-fix-them-12a0)

### Offline-First Architecture
- [Offline-First Architecture: Designing for Reality (Medium)](https://medium.com/@jusuftopic/offline-first-architecture-designing-for-reality-not-just-the-cloud-e5fd18e50a79)
- [Offline-first frontend apps 2025 (LogRocket)](https://blog.logrocket.com/offline-first-frontend-apps-2025-indexeddb-sqlite/)
- [CRDT Dictionary (Ian Duncan)](https://www.iankduncan.com/engineering/2025-11-27-crdt-dictionary/)
- [Cascading Complexity of Offline-First Sync (DEV)](https://dev.to/biozal/the-cascading-complexity-of-offline-first-sync-why-crdts-alone-arent-enough-2gf)
- [TypeScript CRDT Toolkits (Medium)](https://medium.com/@2nick2patel2/typescript-crdt-toolkits-for-offline-first-apps-conflict-free-sync-without-tears-df456c7a169b)
- [Offline sync conflict resolution patterns (Sachith)](https://www.sachith.co.uk/offline-sync-conflict-resolution-patterns-architecture-trade%E2%80%91offs-practical-guide-feb-19-2026/)
- [Field-level merge strategies (Medium)](https://medium.com/@pranavdixit20/beyond-timestamps-advanced-conflict-resolution-in-offline-first-django-apps-ii-5e3d9f36541b)
- [localStorage vs IndexedDB comparison (DEV)](https://dev.to/tene/localstorage-vs-indexeddb-javascript-guide-storage-limits-best-practices-fl5)
- [localStorage vs IndexedDB vs OPFS vs WASM-SQLite (RxDB)](https://rxdb.info/articles/localstorage-indexeddb-cookies-opfs-sqlite-wasm.html)
- [PowerSync + Supabase integration](https://docs.powersync.com/integration-guides/supabase-+-powersync)
- [RxDB Supabase replication plugin](https://rxdb.info/replication-supabase.html)
- [RxDB Supabase (GitHub)](https://github.com/marceljuenemann/rxdb-supabase)

### Tagging System Design
- [JSONB vs Join queries comparison (Medium)](https://medium.com/@sruthiganesh/comparing-query-performance-in-postgresql-jsonb-vs-join-queries-ed63ef2da7cd)
- [Normalized query performance comparison (Medium)](https://medium.com/@sruthiganesh/part-2-comparing-normalised-query-performance-in-postgresql-jsonb-vs-join-queries-ed63ef2da7cd)
- [JSON in PostgreSQL: how to use it right (CYBERTEC)](https://www.cybertec-postgresql.com/en/json-postgresql-how-to-use-it-right/)

### Migration and Schema Evolution
- [Zero-downtime migration strategies (Medium)](https://medium.com/@shbhggrwl/database-schema-evolution-techniques-and-tools-for-zero-downtime-migrations-e0c5bc3f9ef3)
- [Zero-downtime migration that worked (Medium)](https://medium.com/@systemdesignwithsage/the-schema-migration-strategy-that-finally-worked-without-downtime-36657492b8e2)
- [Multi-schema best practices (DEV)](https://dev.to/haraf/best-practices-for-handling-multiple-schemas-in-the-same-database-across-applications-with-1bkp)
- [Running multiple projects on single Supabase (NEXTY)](https://nexty.dev/blogs/database-schema-isolation-and-migration)

### Data Management
- [Organizing microscopy data](https://nickgeorge.net/science/organizing-microscopy-data/)
- [UCSF: Dealing with Imaging Data](https://calm.ucsf.edu/dealing-imaging-data)
- [Microscopy data management (JMU)](https://www.jmu.edu/microscopy/access-and-training/microscopy-data-management.pdf)
- [Saving and Opening Data Files (UNC MSL)](https://www.med.unc.edu/microscopy/resources/rigor-and-reproducibility/saving-and-opening-data-files/)
