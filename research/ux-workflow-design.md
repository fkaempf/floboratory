# Flobratory UX/Workflow Design Research Report

> Deep research into ELN tools, scientific project management, fly lab workflows, mobile lab UX, form design patterns, accessibility, and onboarding -- informing the design of Flobratory, the experiment lifecycle manager in the Flomington/Flobratory/Flocroscope lab tool suite.

---

## Table of Contents

1. [Benchling Deep Dive](#1-benchling-deep-dive)
2. [Electronic Lab Notebooks Compared](#2-electronic-lab-notebooks-compared)
3. [Real Drosophila Lab Workflows](#3-real-drosophila-lab-workflows)
4. [Kanban for Science](#4-kanban-for-science)
5. [Filter and Search UX](#5-filter-and-search-ux)
6. [Form Design for Complex Data](#6-form-design-for-complex-data)
7. [Auto-Save Patterns](#7-auto-save-patterns)
8. [Mobile and Bench-Side UX](#8-mobile-and-bench-side-ux)
9. [Accessibility in Lab Tools](#9-accessibility-in-lab-tools)
10. [Onboarding and Empty States](#10-onboarding-and-empty-states)
11. [Template and Protocol Reuse](#11-template-and-protocol-reuse)
12. [Wireframes for Every Screen](#12-wireframes-for-every-screen)
13. [Implementation Recommendations](#13-implementation-recommendations)
14. [Design Principles Summary](#14-design-principles-summary)
15. [Deep-Dive Expansions](#15-deep-dive-expansions)
    - 15.1 VR Experiment Workflows
    - 15.2 Dissection Workflows (Brain and Imaginal Disc)
    - 15.3 Multi-Day Immunostaining Timeline
    - 15.4 Thumb Zone and Glove-Friendly Design
    - 15.5 Bottom Sheet Implementation Detail
    - 15.6 Auto-Growing Textareas
    - 15.7 Image Gallery and Lightbox for Summary Plots
    - 15.8 Edit History Timeline
    - 15.9 Date Picker Design
    - 15.10 First-Time Experience Flow
    - 15.11 Demo Data Specification
    - 15.12 Comprehensive WCAG 2.1 Compliance
    - 15.13 Quick-Note Bottom Sheet Wireframe
    - 15.14 Overflow Menu Wireframe
    - 15.15 Delete Confirmation Wireframe
    - 15.16 Toast/Snackbar Notifications
    - 15.17 Settings Screen (Mobile) Wireframe
    - 15.18 Antibody Tag Editor Wireframe
16. [Sources (Expanded)](#16-sources-expanded)

---

## 1. Benchling Deep Dive

### 1.1 How Benchling Structures Experiments

Benchling organizes work in a hierarchy: **Organizations > Teams > Projects > Folders > Entries**. The "Entry" is the atomic unit -- a rich document combining free text, structured tables, protocols, linked entities, and file attachments on a single scrollable page. This mirrors the mental model of "one experiment = one page in my notebook."

Key structural decisions Benchling makes:

- **Entries live inside Projects and Folders.** This gives a filesystem-like tree. Flobratory should NOT copy this -- our tag+filter model is more flexible for a small team.
- **Entries have a fixed header** with title, creation date, author, and project assignment. Below that is freeform content.
- **Entries can contain multiple protocols.** A single entry might document a week of related work with three different sub-protocols.

**Relevance to Flobratory**: Our experiment record is analogous to a Benchling entry, but more structured (typed fields for source, counts, data paths) and less freeform. This is intentional -- Flobratory captures metadata that Benchling leaves unstructured.

### 1.2 Benchling's Experiment Creation Flow (Step by Step)

Based on Benchling's help documentation and blog guides ([source](https://help.benchling.com/hc/en-us/articles/39971013709965-Plan-experiments-and-collect-data-in-the-Notebook), [source](https://www.benchling.com/blog/notebook-guide)):

1. Click **"Global Create" (+)** in the top navigation bar.
2. Select **"Entry"** from the dropdown (other options: Sequence, Plate, etc.).
3. Choose creation method:
   - **Blank entry** -- empty document.
   - **From template** -- pick from Template Collections configured by admins.
4. Fill in header fields: **Title, Project, Folder** (required), plus optional metadata.
5. Click **"Create"** -- the entry opens immediately in the editor.
6. In the editor body, type content or use:
   - **`/` (slash command)** to insert elements: table, protocol, image, divider, checklist, code block, Results table.
   - **`@` (at-mention)** to link entities: other entries, sequences, samples, people.
7. To add a protocol: click **"Add Protocol"** tab at top-left, search the protocol library, and insert it. The protocol appears as a collapsible section with steps.
8. To add structured data: **Insert > Results Table** -- choose a pre-configured schema, then fill in rows. Rows must be explicitly **"Submitted"** (blue button) to persist.
9. Auto-save handles all text changes. Results tables require explicit submission.

**Key insight**: Benchling separates "free text" (auto-saved) from "structured data" (explicitly submitted). This dual-save pattern prevents accidental commits of incomplete structured data while keeping notes fluid. Flobratory should use auto-save for everything since our structured data (type, status, counts) is simpler than Benchling's Results tables.

### 1.3 Benchling's Slash Commands and @-Mentions

The `/` command palette is Benchling's most praised UX feature ([source](https://www.benchling.com/blog/tips-and-tricks-for-the-benchling-notebook)). Typing `/` opens an inline menu:

```
/table        Insert a data table
/protocol     Insert a protocol from library
/results      Insert a Results table
/image        Insert an image
/divider      Insert a horizontal divider
/checklist    Insert a checklist
/code         Insert a code block
/heading      Insert a heading (H1-H3)
```

The `@`-mention system creates inline links: typing `@GCaMP7f` finds and links to registered sequences, samples, or entries with that name. Mentioned collaborators receive email notifications.

**Relevance to Flobratory**: Slash commands are overkill for our structured form. But the `@`-mention concept maps directly to our source picker -- typing a stock or cross name should search Flomington data inline.

### 1.4 Benchling Templates

Benchling's template system has three tiers ([source](https://help.benchling.com/hc/en-us/articles/39939099777933-Configure-Notebook-templates-and-Template-Collections)):

1. **Entry Templates**: Pre-formatted entries with placeholder sections, tables, and instructions. Can be "modifiable" (user can edit structure) or "fill-in-only" (locked structure, user fills blanks).
2. **Sub-Templates**: Reusable content blocks (e.g., safety headers, common methods sections) insertable into any entry.
3. **Template Collections**: Admin-curated folders grouping related templates by workflow or team.

Templates can include:
- Pre-configured Results table schemas
- Protocol steps with checkboxes
- Placeholder text with instructions ("Enter your sample ID here")
- Locked sections that users cannot modify

**Relevance to Flobratory**: Our Phase 1 approach (experiment duplication) is simpler and sufficient. If we add formal templates later, the key lesson from Benchling is: templates should define STRUCTURE (which sections appear, what fields exist) not CONTENT (specific values). And the "fill-in-only" vs "modifiable" distinction is worth preserving.

### 1.5 Benchling 2025: New Features

At Benchtalk 2025, Benchling announced ([source](https://www.benchling.com/blog/heres-everything-we-released-at-benchtalk-2025)):

- **Automation Designer**: Orchestrate entire workflows from a notebook entry, triggering instrument runs with every step tracked.
- **Experiment Optimization**: ML-powered feature that trains models on past experiment data to recommend optimal conditions for the next iteration. Designed for multi-dimensional optimization (pH, temperature, concentration).
- **Compose Agent**: Conversational AI that creates entries and templates from uploaded protocol images, handwritten notes, or verbal descriptions.
- **Insights Labs**: Dashboard for visualizing trends across experiments.

**Relevance to Flobratory**: These are enterprise features beyond our scope, but the Compose Agent concept validates a future direction: letting users photograph a whiteboard protocol or paste a text protocol and having it auto-structured into Flobratory fields.

### 1.6 Benchling vs. Notion for Labs

Benchling is purpose-built for biology with molecular tools (sequence editor, CRISPR design, plate management). Notion is a general-purpose workspace that labs adopt for flexibility ([source](https://www.scispot.com/blog/top-benchling-alternatives-competitors)).

| Aspect | Benchling | Notion |
|--------|-----------|--------|
| Structure | Fixed hierarchy (Project > Folder > Entry) | Flexible databases with custom properties |
| Templates | Admin-controlled, versioned | User-created, easily shared |
| Entity linking | Deep integration (sequences, samples, plates) | Relational database links |
| Status tracking | Limited (entry-level metadata) | Excellent (Status property + Kanban view) |
| Mobile | Web-responsive, no native app | Native iOS/Android apps |
| Cost | Expensive ($1000+/seat/year for full) | Free tier available, $8-10/user/month |
| Best for | Regulated biotech, molecular biology | Flexible project tracking, small teams |

**Key insight**: Notion's database-view toggling (table/kanban/calendar/gallery) is the single most impactful UX pattern Flobratory should borrow. Benchling's entry-level approach to status tracking is weak -- it relies on folder organization rather than explicit status fields. Flobratory's status-first model (planned/in-progress/complete/abandoned) combined with Notion-style view switching is the right hybrid.

---

## 2. Electronic Lab Notebooks Compared

### 2.1 SciNote

**Hierarchy**: Projects > Experiments > Tasks. Each task can have protocols loaded from a shared repository.

**Workflow Canvas** ([source](https://www.scinote.net/product/managing-work/)): SciNote's standout feature is a visual canvas where tasks are arranged and connected with arrows to show dependencies. This creates a flowchart-like view of experiment steps. A "Table View" toggle shows the same data as a list with status columns.

**Protocol Loading** ([source](https://support.scinote.net/hc/en-us/articles/115001800252-How-to-load-a-protocol-from-a-repository-to-a-task-)): Users click "Load protocol" on a task, select from the repository, and the protocol appears as interactive steps with checkboxes. Checking a step records the timestamp and user in the activity log. Checklists get individual activity tracking -- each check/uncheck is a logged event.

**Experiment Duplication** ([source](https://knowledgebase.scinote.net/en/knowledge/how-to-make-a-copy-of-an-experiment)): Copies structure (description, task layout, protocol steps) but NOT results, assigned users, comments, or status. This "copy structure, not data" pattern is critical.

**Mobile App** ([source](https://www.scinote.net/eln-mobile-app/)): Dedicated iOS/Android app lets users view tasks, check off protocol steps, and post results in real time. Designed for bench-side use.

**Relevance to Flobratory**: SciNote's protocol-as-checklist pattern could inform a future enhancement where Flobratory's protocol textarea is optionally rendered as a checklist (lines starting with `- [ ]` become interactive checkboxes). The duplication pattern is directly adopted in our design.

### 2.2 eLabFTW

**Custom Categories and Statuses** ([source](https://doc.elabftw.net/user-guide.html)): Admins define experiment categories (types) and status options. Each has a name, color, and optional icon. Both Categories and Status can be NULL (not set), providing flexibility.

**Template System** ([source](https://doc.elabftw.net/features.html)): Templates exist for both Experiments and Resources. Templates can include locked steps that cannot be modified when an experiment is created from the template. Users can "Insert template" to import content from any existing template, combining multiple templates into one experiment.

**Tag System**: Tags are shared across the team. Any user can create tags. Tags function as a flexible alternative to folders -- an experiment can have many tags, and the tag list view groups experiments by tag.

**Export Formats**: PDF, PDF/A, JSON, ZIP, ELN format, CSV. The ELN format is a standardized archive format for portability between ELN systems.

**Responsive Design**: Works on desktop, tablet, and smartphone browsers. No native app -- relies on responsive web design.

**Relevance to Flobratory**: eLabFTW validates our approach: type (category) + status as separate top-level concepts with distinct colors, tags as the primary flexible grouping mechanism, and responsive web design over native apps. The locked-step template feature is interesting for Phase 3 templates.

### 2.3 RSpace

**Document Versioning** ([source](https://www.researchspace.com/features)): Every change creates a new version. Old versions are never overwritten. The full history is accessible via a version timeline. This builds extreme trust.

**Integrated Inventory (RSINV)**: ELN and inventory stay in sync. Sample locations, quantities, and associated experiment data are always current.

**Search** ([source](https://www.researchspace.com/features)): Full-text search with Lucene structured queries, Boolean logic, metadata filters. Can search across years of data from many users.

**Relevance to Flobratory**: Our `editHistory` JSONB array provides lighter-weight versioning than RSpace's full document versions, but it's sufficient for our scale. The search capabilities highlight the importance of fast, multi-faceted filtering in the experiment list.

### 2.4 LabArchives

**Notebook > Folders > Pages** metaphor mirrors a physical lab notebook. Pages support rich text, tables, images, file uploads, and custom widgets.

**Copy Entry Feature** ([source](https://www.labarchives.com/blog/you-asked-for-copy-workflows-and-we-built-them)): One of LabArchives' most requested features. Duplicates any page including widgets to a new location. Users reported it "dramatically reduced time" for repetitive experiments.

**Mobile Browser Access**: LabArchives works in mobile browsers rather than requiring a native app. Scientists can take notes and upload phone camera photos directly.

**Relevance to Flobratory**: The overwhelming demand for the Copy Entry feature validates that experiment duplication should be a Phase 1 priority, not a "nice to have."

### 2.5 Findings App

Findings is a native Mac/iOS lab notebook focused on protocol execution ([source](https://findingsapp.com/), [source](https://apps.apple.com/us/app/findings-lab-notebook/id922844272)).

**Protocols as Primary Building Blocks**: Experiments are built by adding one or more protocols. Each protocol contains steps that function as an interactive checklist.

**Timers and Timestamps**: Any step can have a countdown timer, stopwatch, or timestamp attached. Running timers are accessible from the experiment list -- you can see all active countdowns without opening individual experiments. Local notifications remind you when timers complete.

**Quick Notes**: Tap to add a timestamped observation to any experiment without navigating to it. This captures fleeting observations during bench work.

**Offline-First**: Data is stored locally (PARStore format), not on a server. Syncs between Mac and iOS via iCloud.

**Apple Watch Support**: View running timers and receive notifications on your wrist.

**Relevance to Flobratory**: The timer-on-list and quick-note patterns are directly applicable. The "current experiment" banner concept in our design is inspired by Findings' approach to surfacing active work without navigation.

### 2.6 Nota (Mobile ELN Concept)

Nota is a UX design case study by Tim Ng ([source](https://tim-ng.me/work/nota)) exploring mobile-first ELN design.

**Key Research Findings from Nota**:
- Scientists enjoy organizing digital notes but struggle to capture their thought process in text.
- ELNs are designed for desktop -- there's a disconnect between completing tasks at the bench and recording details at the computer.
- Two documentation formats uniquely enabled by mobile: **camera photos** and **voice notes**.

**Design Solutions**:
- Save photo or voice entries into existing project folders with one tap.
- Access experimental workflows (protocols) and reagent databases from mobile.
- Minimize typing -- use selection, scanning, and dictation instead.

**Relevance to Flobratory**: Validates our "capture now, organize later" principle. The voice note concept is interesting for future enhancement but beyond Phase 1 scope. Photo URL pasting is our pragmatic equivalent.

### 2.7 Labfolder Go

Labfolder Go is the first ELN with integrated voice-powered mobile assistance ([source](https://labforward.io/blog/labfolder-go-app-press-release)).

**Key Features**:
- Dictate notes in real time in the lab
- Attach pictures with voice annotations
- Set hands-free timers and reminders during experiments
- Apply electronic signatures for compliance
- Seamlessly transfer data to the desktop Labfolder ELN

**Relevance to Flobratory**: Voice capture is aspirational but impractical for a CDN-loaded single-page app. The key lesson is that bench-side UX should minimize manual text input -- use selection, toggles, and pre-filled values whenever possible.

---

## 3. Real Drosophila Lab Workflows

Understanding the actual workflows scientists follow is essential for designing Flobratory's UX. Here are the detailed protocols for each experiment type our app tracks.

### 3.1 Daily Fly Lab Routine

Based on research from Bloomington Stock Center and published protocols ([source](https://thenode.biologists.com/a-day-in-the-life-of-a-drosophila-lab/lablife/), [source](https://bdsc.indiana.edu/information/fly-culture.html)):

**Morning (8-10 AM)**:
1. **Collect virgins**: Female flies that haven't mated, needed for genetic crosses. Must be collected within hours of eclosion (hatching), which peaks in the morning. Scientists check vials under a stereomicroscope, anesthetize flies with CO2, and sort by sex and phenotype.
2. **Set up crosses**: Place virgin females with males of the desired genotype in fresh food vials. Label vials with cross information, date, and researcher name.
3. **Flip stocks**: Transfer adult flies to fresh food vials/bottles every 10-14 days to maintain stocks. This is bulk work -- tap old vial onto new vial.

**Midday (10 AM - 2 PM)**:
4. **Run experiments**: This is when most imaging, behavior, and optogenetics experiments happen. Flies of the correct age and genotype are selected from crosses set up days or weeks earlier.
5. **Dissections**: For immunostaining, flies are anesthetized and brains/tissues are dissected under the stereomicroscope.

**Afternoon (2-6 PM)**:
6. **Imaging**: Confocal microscopy for immunostained samples, or two-photon imaging for live preparations.
7. **Data management**: Transfer data from acquisition computers to the lab server, organize folders, start analysis.
8. **Record keeping**: Update lab notebooks with results, observations, and next steps.

**Key insight for Flobratory**: Experiment creation often happens BEFORE the experiment (during planning) or AFTER (during record-keeping). The actual experiment is when scientists have the LEAST time for data entry. This means:
- Quick experiment creation (pre-fill as much as possible)
- Quick status change (planned -> in-progress with one tap)
- Quick note addition during the experiment
- Detailed data entry after the experiment

### 3.2 Optogenetics Protocol (Detailed Steps)

Based on published protocols ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC4151318/), [source](https://pmc.ncbi.nlm.nih.gov/articles/PMC5887132/)):

1. **Retinal feeding (3-5 days before experiment)**:
   - Prepare food with 0.2-0.4 mM all-trans retinal (ATR)
   - Transfer flies expressing channelrhodopsin (e.g., UAS-CsChrimson) to ATR food
   - Keep in the dark to prevent premature activation
   - Record: ATR concentration, feeding start date, genotype

2. **Fly selection (day of experiment)**:
   - Select flies of correct age (typically 3-7 days old)
   - Anesthetize with CO2, sort by sex and phenotype
   - Record: number of males/females, age, any phenotype notes

3. **Mounting/preparation**:
   - For behavior: load into arena chambers
   - For imaging: mount head-fixed under microscope
   - Record: mounting method, arena configuration

4. **Stimulation**:
   - Configure light stimulus parameters (wavelength, intensity, pulse duration, frequency)
   - Run stimulation protocol
   - Record: all stimulus parameters, protocol file name/version

5. **Data acquisition**:
   - Record behavioral video or calcium imaging data
   - Record: acquisition settings, file names, raw data path on server

6. **Data transfer and analysis**:
   - Transfer raw data to LMB server
   - Run analysis pipeline
   - Record: server path, analysis script version, summary results

**What Flobratory should capture per step**:
- Steps 1-2: Covered by `sourceType`, `sourceId`, `maleCount`, `femaleCount`, and the protocol text field
- Steps 3-4: Covered by `protocol` field (free text for parameters)
- Steps 5-6: Covered by `rawDataPath`, `flocroscopeRef`, `summaryPlots`

### 3.3 Immunostaining Protocol (Detailed Steps)

Based on published protocols ([source](https://www.nature.com/articles/nprot.2006.336), [source](https://pmc.ncbi.nlm.nih.gov/articles/PMC5755316/)):

**Day 1: Dissection and Fixation (~2 hours)**
1. Anesthetize flies with CO2
2. Dissect brains/tissues in cold PBS under stereomicroscope
3. Fix in 4% paraformaldehyde (PFA) for 20-45 minutes at room temperature
4. Wash 3x in PBT (PBS + 0.3% Triton X-100)

**Day 1-2: Blocking and Primary Antibody (~overnight)**
5. Block in 5-10% normal goat serum in PBT for 30-60 minutes
6. Incubate in primary antibody solution overnight at 4C
   - Record: antibody name, host species, dilution, target

**Day 2-3: Secondary Antibody (~overnight)**
7. Wash 3x in PBT (15 minutes each)
8. Incubate in fluorescent secondary antibody overnight at 4C
   - Record: secondary antibody, fluorophore, dilution

**Day 3-4: Mounting and Imaging**
9. Wash 3x in PBT
10. Mount in Vectashield or similar mounting medium
11. Image on confocal microscope
    - Record: objective, z-step, channels, laser settings

**Total timeline: 2-5 days depending on antibody incubation times.**

**What Flobratory should capture**:
- `antibodies` JSONB array: primary and secondary antibodies with name, host, dilution, target
- `stainProtocol`: free text for fixation times, wash details, mounting medium
- `zStackPreview`: thumbnail of confocal result
- `rawDataPath`: path to confocal image files on server

### 3.4 Two-Photon Calcium Imaging Protocol

Based on STAR Protocols ([source](https://www.sciencedirect.com/science/article/pii/S2666166725006008)):

1. **Fly preparation**: Collect flies expressing calcium indicator (e.g., GCaMP7f) in neurons of interest. Age 3-7 days.
2. **Recording chamber setup**: 3D-printed chamber with transparent window.
3. **Fly mounting**: Head-fix fly in chamber, secure with UV glue.
4. **Brain surgery**: Remove cuticle over brain region of interest to create optical window.
5. **Buffer application**: Apply saline solution to exposed brain.
6. **Two-photon imaging**: Configure laser wavelength, power, scan settings. Record neural activity.
7. **Optional: combine with VR or optogenetics** for stimulus-response experiments.
8. **Data analysis**: ROI extraction, signal processing, visualization.

**What Flobratory should capture**: Source genotype, protocol (imaging parameters, surgery details), raw data path, Flocroscope ref (if VR combined), summary plots (calcium traces, response curves).

### 3.5 Behavior / FlyDisco Protocol

Based on Janelia Research Campus FlyDisco documentation ([source](https://www.researchgate.net/publication/385665972_The_Fly_Disco_Hardware_and_software_for_optogenetics_and_fine-grained_fly_behavior_analysis)):

1. **Arena setup**: Cylindrical chambers (16.8mm diameter, 7mm height) with removable glass ceiling. 8 chambers per base plate for high throughput.
2. **Fly loading**: Aspirate flies into chambers without anesthesia (to avoid behavioral artifacts).
3. **Acclimatization**: Let flies recover for 1-5 minutes.
4. **Recording**: High-resolution video at 60fps. Optional synchronized optogenetic stimulation.
5. **Automated tracking**: DeepLabCut pose estimation tracks 21 keypoints per fly.
6. **Behavioral analysis**: Compute location, orientation, wing posture. Classify behaviors (aggression, courtship, grooming).

**What Flobratory should capture**: Source genotype, fly counts, protocol (arena config, acclimatization time, stimulus parameters), Flocroscope ref, raw data path, summary plots (ethograms, trajectory plots).

### 3.6 Mapping Workflows to Flobratory Fields

| Workflow Phase | Flobratory Field(s) | When Filled |
|---------------|---------------------|-------------|
| Plan experiment | title, type, date, owner, tags | Before experiment |
| Select flies | sourceType, sourceId, sourceName, maleCount, femaleCount | Before or during |
| Define protocol | protocol, stainProtocol | Before experiment |
| Select antibodies | antibodies | Before experiment (immunostain) |
| Run experiment | status -> "in-progress" | Start of experiment |
| Record observations | notes | During experiment |
| Transfer data | rawDataPath, flocroscopeRef | After experiment |
| Analyze and visualize | summaryPlots, zStackPreview | After experiment |
| Complete | status -> "complete" | After analysis |

---

## 4. Kanban for Science

### 4.1 Does Kanban Work for Experiments?

Yes -- with caveats. Research shows kanban boards are increasingly used in scientific labs ([source](https://veronikach.com/habits-productivity/keeping-track-of-your-research-projects-with-kanban/), [source](https://kanbantool.com/blog/agile-kanban-for-research-work), [source](https://bitesizebio.com/85737/agile-project-management-biologists/)).

**What works**:
- **Pipeline visibility**: Scientists and PIs can see at a glance how many experiments are planned, running, and completed. This is invaluable for lab meetings.
- **Bottleneck detection**: If 10 experiments are stuck in "in-progress" for weeks, something is wrong.
- **Simple status model**: Unlike software development (where kanban columns might include "code review", "QA", "staging"), lab experiments have a simple lifecycle: planned -> running -> done.
- **Batch awareness**: Many experiments are batch processes (immunostaining multiple samples simultaneously). Kanban makes it easy to see batches.

**What doesn't work**:
- **Work-in-progress (WIP) limits**: Classic kanban limits items per column to prevent overcommitment. This doesn't map well to a lab where multiple experiments run simultaneously as a matter of course.
- **Cycle time metrics**: Experiments have wildly different durations (a behavior session is 1 hour; an immunostain is 5 days). Cycle time averages are meaningless.
- **Swim lanes by assignee**: In a small fly lab, everyone sees everything. Per-person lanes add clutter without value.

**Real examples from research**:
- A biology lab at Janelia uses kanban columns: **Idea > Incubator > Doing > Preprint/Revise > Under Review > Published** ([source](https://veronikach.com/habits-productivity/keeping-track-of-your-research-projects-with-kanban/))
- A pharmaceutical company used kanban to manage drug development, identifying bottlenecks in clinical trials ([source](https://kanbantool.com/blog/agile-kanban-for-research-work))
- ClickUp offers a "Scientists Kanban Board" template with columns: **Planning > Experimentation > Analysis > Publication** ([source](https://clickup.com/templates/kanban-board/scientists))

### 4.2 Flobratory's Kanban Design

Based on this research, Flobratory's kanban should:

1. **Use exactly 3 visible columns**: `Planned`, `In Progress`, `Complete`. The `Abandoned` column is hidden by default (toggle to show).
2. **No WIP limits**: Scientists know their capacity.
3. **No swim lanes**: Everyone sees all experiments.
4. **Compact cards**: Title, type pill, date, owner only. No room for full metadata.
5. **Drag-and-drop status change**: Moving a card between columns updates the status field. Show a confirmation toast.
6. **Filter bar applies to kanban too**: Filtering by type/owner/date reduces the cards in all columns.
7. **Mobile-friendly**: On narrow screens, columns scroll horizontally (swipe left/right). Each column is full-width.

---

## 5. Filter and Search UX

### 5.1 Lessons from PubMed

PubMed's 2024 filter interface redesign ([source](https://www.nlm.nih.gov/pubs/techbull/so24/so24_pubmed_filters_improvements.html)) provides excellent patterns for scientific filtering:

- **Most-used filters appear first.** Publication date was moved to the top based on user research showing it's the most common filter.
- **"See all filters" expands categories.** Not all options are visible by default.
- **Info icons explain filter behavior.** Hovering over a filter shows what it does.
- **Active filters show as removable pills.** Users can see and clear applied filters at a glance.
- **Filters were redesigned based on usability testing** with librarians, clinicians, and scientists from different backgrounds.

### 5.2 Faceted Search Best Practices

Key patterns from research ([source](https://www.uxmatters.com/mt/archives/2009/09/best-practices-for-designing-faceted-search-filters.php), [source](https://www.nngroup.com/articles/filter-categories-values/), [source](https://www.algolia.com/blog/ux/faceted-search-and-navigation)):

- **Relevance-first ordering**: Filters should be ordered by how often users need them, not alphabetically.
- **Contextual adaptation**: Show only relevant filter options based on current data. If no experiments have type "vr", don't show "vr" in the type filter (or show it grayed with count 0).
- **Show result counts**: Each filter option should show how many items match: "optogenetics (7)", "immunostain (3)".
- **Instant filtering**: Results update as filters are selected (no "Apply" button needed for a small dataset).
- **Clear all**: One-click to reset all filters.
- **Persist filter state**: Remember the user's last filter configuration across sessions (localStorage).

### 5.3 Flobratory Filter Bar Design

Based on this research, the filter bar should work as follows:

**Filter categories (in order of relevance)**:
1. **Status** -- most important for daily workflow (usually "show me in-progress experiments")
2. **Type** -- second most common filter ("show me all immunostains")
3. **Owner** -- important when multiple people use the system
4. **Date range** -- for finding experiments from a specific period
5. **Tags** -- for custom grouping
6. **Source** -- for finding all experiments using a specific stock/cross

**Text search**: A search box that matches against title, source name, protocol text, notes, and tags. This is a global filter that intersects with the faceted filters.

**Implementation pattern**:
```
Filter state shape:
{
  status: string[] | null,    // e.g., ["in-progress", "planned"]
  type: string[] | null,      // e.g., ["optogenetics"]
  owner: string[] | null,
  dateRange: { from: Date, to: Date } | null,
  tags: string[] | null,
  source: string | null,
  search: string | null
}
```

Filters combine with AND logic (experiments must match ALL active filters). Within a filter category, values combine with OR logic (type = "optogenetics" OR "2p").

**Mobile adaptation**: On screens < 768px, the filter bar collapses to a single "Filters" button. Tapping it opens a bottom sheet with all filter options. Active filters show as a count badge on the button: "Filters (3)".

---

## 6. Form Design for Complex Data

### 6.1 Progressive Disclosure Research

Progressive disclosure is essential for Flobratory's experiment editor, which has 20+ fields. Key research findings ([source](https://www.nngroup.com/articles/progressive-disclosure/), [source](https://www.interaction-design.org/literature/topics/progressive-disclosure), [source](https://blog.logrocket.com/ux-design/progressive-disclosure-ux-types-use-cases/)):

- **18% of users abandon forms that feel too long or complicated.** Even if the total field count is the same, progressive disclosure reduces perceived complexity.
- **Keep disclosure levels below three.** If you need more than three nesting levels, reorganize your content.
- **Conditional disclosure**: Reveal fields when a condition is met (e.g., selecting type = "immunostain" reveals antibody fields). This is the most relevant pattern for Flobratory.
- **The "one thing per page" pattern** (GOV.UK) shows one question per screen. Too extreme for Flobratory -- scientists need to see and edit multiple related fields simultaneously.

### 6.2 Reducing Cognitive Load in the Experiment Editor

NNGroup's 4 principles for reducing cognitive load in forms ([source](https://www.nngroup.com/articles/4-principles-reduce-cognitive-load/)):

1. **Remove unnecessary fields**: Every field should earn its place. Don't ask for data that won't be used.
2. **Group related fields**: Source info together, data references together, protocol info together.
3. **Use smart defaults**: Pre-fill date with today, owner with current user, status with "planned."
4. **Provide context**: Placeholder text, format hints, and examples reduce guessing.

### 6.3 Accordion Sections

Research on accordion patterns ([source](https://www.nngroup.com/articles/accordions-on-desktop/), [source](https://uxpatterns.dev/patterns/content-management/accordion)):

- **Allow multiple sections open simultaneously** (multi-expand). Auto-collapsing when opening a new section frustrates users who need to reference multiple sections.
- **Make the entire header row clickable**, not just the icon.
- **Use chevron icons** (down = expanded, right = collapsed) as affordance.
- **Keep essential fields always visible** -- don't put required fields inside collapsed sections.
- **Preserve open/closed state** across navigation (if user collapses "Edit History", keep it collapsed when they return).

### 6.4 Flobratory Editor Section Hierarchy

Based on this research, the experiment editor should have this section structure:

**Always visible (not collapsible)**:
- Title (large inline-editable text)
- Type selector, Status selector (side by side)
- Date picker, Owner selector (side by side)

**Collapsible sections (default open)**:
- Fly Source (source picker, male/female counts)
- Protocol (textarea)
- Notes (textarea)

**Collapsible sections (default closed, opened by type)**:
- Antibody Tags (immunostain, dissection)
- Stain Protocol (immunostain, dissection)
- Z-Stack Preview (immunostain)
- Summary Plots (behavior, vr, 2p+vr, flydisco, optogenetics, 2p)

**Collapsible sections (default closed)**:
- Data References (rawDataPath, flocroscopeRef)
- Tags
- Edit History

**Implementation note**: When the user changes the experiment type, auto-expand relevant conditional sections with a smooth CSS transition. Don't auto-collapse sections that were manually opened.

### 6.5 Form Validation

Research on form validation ([source](https://www.koombea.com/blog/data-entry-screen-design-examples/)):

- **Use "late" inline validation**: Trigger errors after the user leaves a field (on blur), not while typing.
- **Empty field validation on submission**: Only validate required fields when the user tries to submit or navigate away.
- **Positive feedback**: Green checkmark when a field passes validation.

For Flobratory:
- **Required fields**: title (non-empty), type, date. That's it -- everything else is optional.
- **Soft warnings** (yellow, not red): Show a warning if status is "complete" but rawDataPath is empty ("Consider adding a data path before marking complete"). These are dismissible, not blocking.
- **No validation on protocol/notes**: Free text fields should never show errors.

---

## 7. Auto-Save Patterns

### 7.1 Research Findings

Auto-save is the standard across modern ELNs and productivity tools. Key patterns ([source](https://ui-patterns.com/patterns/autosave), [source](https://blog.codeminer42.com/auto-saving-forms-done-right-1-2/), [source](https://design.gitlab.com/usability/saving-and-feedback), [source](https://medium.com/@brooklyndippo/to-save-or-to-autosave-autosaving-patterns-in-modern-web-applications-39c26061aa6b)):

**Google Docs pattern**:
- Changes are saved continuously as the user types
- Status indicator shows: "Saving..." (with spinner) -> "Saved to Drive" (with timestamp)
- If offline, shows: "Trying to connect..." with periodic retry
- No save button anywhere

**GitLab Pajamas Design System** ([source](https://design.gitlab.com/usability/saving-and-feedback)):
- "Saving..." combined with a spinner for background activity
- "Saved" combined with a timestamp like "Saved just now" or "Saved 1 min ago"
- Indicating the current status reassures users their progress won't be lost

**Key rule**: Never mix auto-save and manual save in the same form. If some fields auto-save and others require clicking "Save", users will be confused about what's persisted.

### 7.2 Optimistic UI with localStorage + Supabase

Flobratory uses localStorage as the primary data store with Supabase sync ([source](https://signaldb.js.org/supabase/), [source](https://github.com/orgs/supabase/discussions/357)). The auto-save pattern should be:

```
User types -> immediate localStorage write (optimistic)
           -> debounce 1500ms -> Supabase push (background)
           -> on success: update "Saved" indicator
           -> on failure: show "Sync failed" warning, data is safe in localStorage
```

**Save indicator states**:

| State | Visual | Duration |
|-------|--------|----------|
| Idle (no changes) | Nothing visible | Persistent |
| Saving to localStorage | Nothing visible (instant) | <50ms |
| Syncing to Supabase | Small spinner + "Syncing..." text | 1-3 seconds |
| Synced | Checkmark + "Saved" | Fades after 3 seconds |
| Sync failed | Red dot + "Offline - saved locally" | Persistent until resolved |

**Implementation pattern**:
```jsx
// Save indicator component concept
function SaveIndicator({ syncState }) {
  if (syncState === 'idle') return null;
  if (syncState === 'syncing') return (
    <span className="text-xs text-zinc-400 flex items-center gap-1">
      <Spinner size="xs" /> Syncing...
    </span>
  );
  if (syncState === 'synced') return (
    <span className="text-xs text-green-400 flex items-center gap-1 animate-fade-out">
      <CheckIcon /> Saved
    </span>
  );
  if (syncState === 'failed') return (
    <span className="text-xs text-red-400 flex items-center gap-1">
      <AlertIcon /> Offline - saved locally
    </span>
  );
}
```

### 7.3 What NOT to Do

- **Don't use a toast for every successful save.** With debounced auto-save, that's a toast every 1.5 seconds. Extremely annoying.
- **Don't show "Unsaved changes" warnings** on navigation. There are no unsaved changes -- everything is auto-saved.
- **Don't delay localStorage writes.** The optimistic write to localStorage should happen on every keystroke (or at least on every blur). The debounce is only for Supabase sync.

---

## 8. Mobile and Bench-Side UX

### 8.1 The Physical Reality of Bench Work

Scientists at the bench face real physical constraints ([source](https://revvitysignals.com/blog/electronic-lab-notebooks-elns-hands-free-data-capture-your-lab-bench), [source](https://www.labmanager.com/bridging-the-gap-with-mobile-electronic-lab-notebooks-30460)):

- **Wearing nitrile gloves**: Touchscreens respond to gloves but with reduced precision. Small tap targets are very difficult.
- **One hand occupied**: Often holding forceps, pipette, or vial in one hand.
- **Wet hands**: Handling buffers and reagents means screens get wet/smudged.
- **Time pressure**: Many protocol steps are time-sensitive (fixation times, incubation durations).
- **Eyes on the microscope**: During dissection or sorting, the scientist is looking through the microscope, not at their phone.

### 8.2 Mobile Design Requirements

Based on the physical reality:

**Touch targets**: Minimum **48x48px** (Material Design 3 recommendation). For status change buttons and common actions, prefer **56x56px**.

**Bottom-anchored controls**: Following the thumb zone research, all primary actions should be in the bottom 40% of the screen. This means:
- FAB at bottom-right (standard position)
- "Current experiment" quick actions at the bottom
- Navigation tabs at the bottom (not a top nav bar)

**One-tap actions**: The most common bench-side tasks should require exactly one tap:
- Change status (planned -> in-progress)
- Add a quick note
- Mark an experiment as complete

**Minimal typing**: Use selection-based inputs wherever possible:
- Combobox for source (search and select, don't type genotypes)
- Dropdown for type and status
- Date picker (default to today)
- Tag autocomplete (select from existing tags)

### 8.3 "Current Experiment" Banner Design

When the user has an experiment in `in-progress` status that was last edited today:

```
MOBILE (< 640px):
+--------------------------------------+
| > Running: GCaMP7f opto batch 3      |
| [+ Note] [Complete] [Open]      [x] |
+--------------------------------------+

DESKTOP (>= 640px):
+------------------------------------------------------------------+
| Currently running: GCaMP7f x elav optostim batch 3               |
| [+ Add Note]  [Mark Complete]  [Open in Editor]             [x]  |
+------------------------------------------------------------------+
```

**Behavior**:
- Appears at the top of the experiment list, above the filter bar
- Dismissible with [x] (dismissed for the current session only)
- "Add Note" opens a minimal textarea modal -- type a note, it's appended to the experiment's `notes` field with a timestamp
- "Mark Complete" changes status to `complete` with a confirmation
- "Open in Editor" navigates to the full experiment editor
- If multiple experiments are in-progress, show the most recently edited one with a "(+2 more)" link

### 8.4 Responsive Breakpoints

Following Tailwind's mobile-first approach ([source](https://tailwindcss.com/docs/responsive-design)):

| Breakpoint | Screen | Layout |
|-----------|--------|--------|
| < 640px (default) | Phone portrait | Single column, bottom nav, compact cards, FAB |
| 640-768px (sm) | Phone landscape / small tablet | Single column, slightly wider cards |
| 768-1024px (md) | Tablet | Two-column filter bar, wider cards |
| 1024-1280px (lg) | Laptop | Full filter bar, kanban columns visible |
| >= 1280px (xl) | Desktop | Maximum width container, comfortable spacing |

**Card layout grid**:
```css
/* Mobile-first Tailwind classes */
grid grid-cols-1        /* Phone: 1 card per row */
sm:grid-cols-1          /* Small: still 1 */
md:grid-cols-2          /* Tablet: 2 cards per row */
lg:grid-cols-2          /* Laptop: 2 cards */
xl:grid-cols-3          /* Desktop: 3 cards */
gap-3 sm:gap-4          /* Tighter gap on mobile */
```

### 8.5 Bottom Sheet Pattern for Mobile Modals

On mobile, modals should be **bottom sheets** that slide up from the bottom of the screen. This keeps content within thumb reach.

```
BOTTOM SHEET (new experiment):
+--------------------------------------+
|                                      |
|                                      |
|  (dimmed background)                 |
|                                      |
+--------------------------------------+
|  ----  (drag handle)                 |
|                                      |
|  New Experiment                      |
|                                      |
|  Title: [                        ]   |
|  Type:  [optogenetics         v]     |
|  Date:  [2026-03-02             ]    |
|                                      |
|  Start from:                         |
|  (o) Blank                           |
|  ( ) Duplicate recent...             |
|  ( ) Protocol template...            |
|                                      |
|  [    Create & Edit    ]             |
+--------------------------------------+
```

The drag handle at the top allows swiping down to dismiss. The sheet occupies approximately 60-70% of screen height.

---

## 9. Accessibility in Lab Tools

### 9.1 Color Accessibility

WCAG 2.1 requirements and color-blind friendly design ([source](https://venngage.com/blog/color-blind-friendly-palette/), [source](https://it.wisc.edu/learn/make-it-accessible/accessible-data-visualizations/)):

- **4.5:1 contrast ratio** for normal text, **3:1 for large text and UI components**
- **Color must not be the sole means of conveying information** (WCAG 1.4.1). Status badges must include text labels, not just colored dots.
- Approximately **8% of men and 0.5% of women** have some form of color vision deficiency.

**Flobratory's color system must pair colors with text labels**:

| Element | Color | Always Paired With |
|---------|-------|--------------------|
| Status: planned | Gray `#94a3b8` | Text label "planned" |
| Status: in-progress | Amber `#f59e0b` | Text label "in progress" |
| Status: complete | Green `#22c55e` | Text label "complete" |
| Status: abandoned | Muted `#9ca3af` | Text label "abandoned" |
| Type pills | Various | Text label with type name |
| Tags | User-defined colors | Text label with tag name |

**Type pill colors** should be distinguishable in both normal and color-blind vision:

| Type | Color | Hex | Safe for color blindness? |
|------|-------|-----|--------------------------|
| optogenetics | Orange | `#f97316` | Yes -- distinct brightness |
| 2p | Blue | `#3b82f6` | Yes |
| 2p+vr | Indigo | `#6366f1` | Pair with "2p+vr" text |
| behavior | Purple | `#a855f7` | Yes |
| flydisco | Pink | `#ec4899` | Yes |
| vr | Teal | `#14b8a6` | Yes |
| dissection | Yellow | `#eab308` | Pair with text |
| immunostain | Emerald | `#10b981` | May confuse with blue for deuteranopia -- use text |
| other | Slate | `#64748b` | Yes |

### 9.2 Keyboard Accessibility

Based on research ([source](https://www.smashingmagazine.com/2019/06/ux-optimizations-keyboard-only-assistive-technology-users/), [source](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/)):

**Essential keyboard support for Flobratory**:
- **Tab** navigates between form fields, buttons, and interactive elements
- **Enter** activates buttons, selects dropdown options, opens experiment cards
- **Escape** closes modals, dropdowns, and the FAB speed dial
- **Arrow keys** navigate within dropdowns, date pickers, and kanban columns

**Keyboard shortcuts for power users**:
- `N` -- New experiment (opens quick-create modal)
- `F` -- Focus the search/filter input
- `/` -- Same as `F` (matches Benchling/Notion convention)
- `K` -- Toggle kanban view
- `?` -- Show keyboard shortcut help
- `Escape` -- Close any open modal or dropdown

**ARIA requirements**:
- Accordion sections: `aria-expanded="true/false"` on headers, `role="region"` on content
- Status badges: `role="status"` with descriptive text
- FAB speed dial: `aria-haspopup="menu"` on the FAB, `role="menu"` on the speed dial
- Combobox: Full ARIA combobox pattern per W3C APG ([source](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/))

### 9.3 Screen Reader Considerations

- Experiment cards should have `aria-label` summarizing key info: "GCaMP7f optostim batch 3, optogenetics, planned, March 1 2026"
- Status changes should announce: `aria-live="polite"` region with "Status changed to in-progress"
- Save indicator should use `aria-live="polite"` to announce save state changes

---

## 10. Onboarding and Empty States

### 10.1 Empty State Research

Empty states are critical for first-time users ([source](https://www.nngroup.com/articles/empty-state-interface-design/), [source](https://www.smashingmagazine.com/2017/02/user-onboarding-empty-states-mobile-apps/), [source](https://carbondesignsystem.com/patterns/empty-states-pattern/)):

- **First-time use empty states introduce users to an app** when no data exists yet. Without one, users hit a dead end.
- **Use positive language**: "Start by creating your first experiment" NOT "You don't have any experiments."
- **Provide a clear primary action**: A prominent button to create the first item.
- **Consider pre-built content**: Sample data that lets users explore the app before committing their own data.
- **Contextual guidance**: Explain what the feature does and why it's valuable.

### 10.2 Flobratory Empty States

**Experiment list (first launch, no experiments)**:
```
+--------------------------------------------------+
| [Flobratory logo]              [User: Flo v]     |
|                                                    |
| [Experiments]  [Settings]                          |
+--------------------------------------------------+
|                                                    |
|          (illustration: lab flask icon)            |
|                                                    |
|     Your experiment log is empty                   |
|                                                    |
|     Track your fly experiments from planning       |
|     through completion. Link to Flomington         |
|     stocks, attach data, and never lose            |
|     track of what you did.                         |
|                                                    |
|     [  Create First Experiment  ]                  |
|                                                    |
|     or  [Load Demo Data]                           |
|                                                    |
+--------------------------------------------------+
```

**Kanban view (no experiments in a column)**:
```
| Planned (0)     |
| --------------- |
|                 |
| No experiments  |
| planned yet.    |
|                 |
| [+ Create]      |
|                 |
```

**Filter results (no matches)**:
```
+--------------------------------------------------+
|  No experiments match your filters.               |
|                                                    |
|  Try adjusting your filters or                     |
|  [clear all filters].                              |
+--------------------------------------------------+
```

**Notes field (empty)**:
```
Placeholder text:
"Observations, issues, unexpected results...
Tip: Notes are timestamped in edit history."
```

**Protocol field (empty)**:
```
Placeholder text:
"Describe the experimental protocol...
e.g., ATR concentration, feeding schedule,
stimulation parameters, imaging settings"
```

**Placeholder text should be experiment-type-specific**:
- `optogenetics`: "ATR concentration, retinal feeding schedule, light stimulus parameters..."
- `immunostain`: "Fixation time, blocking solution, antibody incubation conditions..."
- `behavior`: "Arena configuration, acclimatization time, recording duration..."
- `2p`: "Laser wavelength, power, scan rate, ROI selection, Z-stack parameters..."

### 10.3 Demo Data

The "Load Demo Data" button should create 6-8 realistic experiments spanning different types. These should feel like real experiments a fly lab would run, using realistic genotypes, dates, and protocols. Demo data helps users understand the app's capabilities before investing time in their own data.

Demo experiments should include:
1. A `planned` optogenetics experiment (future date)
2. An `in-progress` 2p calcium imaging experiment (today)
3. A `complete` immunostaining experiment with antibodies and z-stack preview
4. A `complete` behavior experiment with summary plots
5. A `complete` flydisco experiment
6. An `abandoned` dissection experiment with a note explaining why
7. A `complete` 2p+vr experiment
8. A `planned` vr experiment

---

## 11. Template and Protocol Reuse

### 11.1 Research on Protocol Management

protocols.io is the leading platform for scientific protocol sharing ([source](https://www.protocols.io/)). Its key insight: **versioning of protocols is critical** so that the exact version used in an experiment can be identified. This increases reproducibility.

SciNote's protocol repository ([source](https://support.scinote.net/hc/en-us/articles/115001800252)) stores protocols centrally, and users "load" a protocol into a task. The loaded copy is independent -- modifications don't affect the original. This is the "fork" model (vs. a "link" model where changes propagate).

eLabFTW's template system ([source](https://doc.elabftw.net/features.html)) allows templates to have **locked steps** that cannot be modified when an experiment is created from the template. This ensures compliance with standard operating procedures.

### 11.2 Three-Phase Template Strategy for Flobratory

**Phase 1 (Launch): Experiment Duplication**

The simplest and most impactful feature. Every experiment card has a "Duplicate" action.

What gets copied:
- title (with " (copy)" appended)
- type
- sourceType, sourceId, sourceName
- protocol
- antibodies, stainProtocol (if applicable)
- tags

What does NOT get copied:
- id (new UUID generated)
- date (set to today)
- status (set to "planned")
- owner (set to current user)
- notes (blank)
- rawDataPath (blank)
- flocroscopeRef (blank)
- summaryPlots, zStackPreview (blank)
- attachments (blank)
- maleCount, femaleCount (blank -- these change per run)
- editHistory (fresh, with "Created by duplication from [original title]" as first entry)
- createdAt, updatedAt (fresh timestamps)

**Phase 2: Protocol Text Snippets**

Saved protocol text blocks that can be inserted when creating an experiment.

Implementation using the existing `tags` table:
```
Tag entry for a protocol snippet:
{
  id: "uuid",
  name: "Standard opto protocol (CsChrimson)",
  category: "protocol",
  color: "#f97316",
  metadata: {
    text: "1. Prepare ATR food (0.4mM all-trans retinal)...",
    type: "optogenetics",      // suggested experiment type
    version: 1,
    lastUpdated: "2026-03-01"
  },
  usageCount: 12,
  createdBy: "Flo"
}
```

In the quick-create modal, selecting "From protocol template" shows these snippets filtered by the selected experiment type. The protocol text is pre-filled into the new experiment.

**Phase 3: Full Experiment Templates**

Admin-defined templates stored as special entries in the experiments table (or a new `experiment_templates` table). These pre-fill type, protocol, tags, and even default source. Deferred because:
1. The lab needs usage patterns to emerge first
2. Experiment duplication covers 80% of the use case
3. Protocol snippets cover most of the remaining 20%

### 11.3 Tag Library and Autocomplete

**Autocomplete behavior** (based on tag input UX research, [source](https://kombai.com/mui/chip/)):

1. User clicks the tag input area
2. A text cursor appears. As user types, a dropdown shows matching suggestions sorted by `usageCount` (most-used first)
3. Each suggestion shows: tag name, category icon, usage count
4. If no match, the last option shows: `Create "[typed text]"` with a + icon
5. Pressing Enter or clicking a suggestion adds the tag as a removable pill
6. New tags are saved to the `tags` table with `usageCount: 1`
7. Using an existing tag increments its `usageCount`

**Tag pill rendering**:
```
[batch3 x] [retinal x] [pilot x]
```

Each pill shows the tag name and a small x to remove. Color comes from the tag's `color` field, defaulting to a neutral gray if unset.

**Antibody tag pills** (special rendering for `category: 'antibody'`):
```
[anti-GFP (rb 1:500) x] [anti-nc82 (ms 1:100) x]
```

Shows name, host abbreviation, and dilution. Full metadata in a tooltip on hover: "anti-GFP | Host: rabbit | Dilution: 1:500 | Target: GFP protein".

---

## 12. Wireframes for Every Screen

### 12.1 Experiment List -- Card View (Desktop)

```
+------------------------------------------------------------------------+
| FLOBRATORY                                            [User: Flo  v]   |
|                                                                         |
| [Experiments]  [Settings]                                               |
+------------------------------------------------------------------------+
|                                                                         |
| FILTER BAR                                                              |
| [Status v] [Type v] [Owner v] [Date: Any  v]  [Search...          Q]  |
|                                                                         |
| Applied: [in-progress x] [optogenetics x]              [Clear all]     |
|                                                                         |
| Showing 3 of 12 experiments    View: [= List] [||| Kanban]  [Date v]  |
+------------------------------------------------------------------------+
|                                                                         |
| +----------------------------------+ +----------------------------------+
| | [opto]  GCaMP7f x elav optostim  | | [opto]  CsChrimson DNa01 stim   |
| |         batch 3                   | |         series 2                 |
| |                                   | |                                  |
| | Mar 1, 2026  |  Flo              | | Feb 27, 2026  |  Kim             |
| | 5m / 3f  |  elav-GCaMP7f >       | | 8m / 0f  |  DNa01-CsChrimson >  |
| |                                   | |                                  |
| | [in-progress]  in progress 2d     | | [in-progress]  in progress 4d    |
| | [#batch3] [#retinal]             | | [#retinal] [#DNa01]             |
| |                              ...  | |                              ... |
| +----------------------------------+ +----------------------------------+
|                                                                         |
| +----------------------------------+                                    |
| | [opto]  ReaChR x TH > optostim  |                                    |
| |         pilot                     |                                    |
| |                                   |                                    |
| | Feb 25, 2026  |  Flo             |                                    |
| | 3m / 3f  |  TH-ReaChR >          |                                    |
| |                                   |                                    |
| | [in-progress]  in progress 6d    |                                    |
| | [#pilot]                          |                                    |
| |                              ...  |                                    |
| +----------------------------------+                                    |
|                                                                         |
|                                                              [+] FAB   |
+------------------------------------------------------------------------+
```

**Card anatomy (desktop)**:
- **Top row**: Type pill (colored, e.g., "opto" for optogenetics) + title
- **Middle**: Date | Owner (line 1), Fly counts | Source link (line 2)
- **Bottom**: Status badge with duration indicator, tag pills
- **Overflow**: `...` menu (Edit, Duplicate, Change Status, Delete)

### 12.2 Experiment List -- Card View (Mobile, < 640px)

```
+--------------------------------------+
| FLOBRATORY              [Flo v]      |
| [Experiments] [Settings]             |
+--------------------------------------+
| > Running: GCaMP7f batch 3           |
| [+Note] [Complete] [Open]       [x] |
+--------------------------------------+
| [Filters (2)]  [Q]    [= | |||]     |
| Showing 3 of 12                      |
+--------------------------------------+
|                                      |
| +----------------------------------+ |
| | [opto]  Mar 1  [in-progress]     | |
| | GCaMP7f x elav optostim batch 3  | |
| | Flo | 5m/3f | elav-GCaMP7f       | |
| | [#batch3] [#retinal]             | |
| +----------------------------------+ |
|                                      |
| +----------------------------------+ |
| | [opto]  Feb 27  [in-progress]    | |
| | CsChrimson DNa01 stim series 2   | |
| | Kim | 8m/0f | DNa01-CsChrimson   | |
| | [#retinal] [#DNa01]              | |
| +----------------------------------+ |
|                                      |
| +----------------------------------+ |
| | [opto]  Feb 25  [in-progress]    | |
| | ReaChR x TH optostim pilot       | |
| | Flo | 3m/3f | TH-ReaChR          | |
| | [#pilot]                          | |
| +----------------------------------+ |
|                                      |
|                             [+] FAB  |
+--------------------------------------+
```

**Key mobile differences**:
- Current experiment banner at top
- Filter bar collapsed to "Filters (2)" button + search icon
- Cards are single-column, full width
- Type pill and status badge share top row to save vertical space
- Dates shortened (no year)
- Owner abbreviated

### 12.3 Experiment List -- Kanban View (Desktop)

```
+------------------------------------------------------------------------+
| (same header, filter bar)                                               |
| Showing 12 experiments         View: [= List] [||| *Kanban*]           |
+------------------------------------------------------------------------+
|                                                                         |
| Planned (3)         | In Progress (3)      | Complete (5)              |
| ------------------- | -------------------- | ------------------------ |
|                     |                      |                           |
| +----------------+  | +----------------+   | +----------------+       |
| | [opto]         |  | | [opto]         |   | | [immuno]       |       |
| | GCaMP7f batch4 |  | | GCaMP7f batch3 |   | | anti-GFP       |       |
| | Mar 5 | Flo    |  | | Mar 1 | Flo    |   | | confocal       |       |
| +----------------+  | +----------------+   | | Feb 28 | Kim   |       |
|                     |                      | +----------------+       |
| +----------------+  | +----------------+   |                           |
| | [2p]           |  | | [opto]         |   | +----------------+       |
| | LC10 imaging   |  | | CsChrimson     |   | | [behav]        |       |
| | session        |  | | DNa01 series 2 |   | | FlyDisco run 7 |       |
| | Mar 4 | Flo    |  | | Feb 27 | Kim   |   | | Feb 26 | Flo   |       |
| +----------------+  | +----------------+   | +----------------+       |
|                     |                      |                           |
| +----------------+  | +----------------+   | +----------------+       |
| | [vr]           |  | | [opto]         |   | | [2p+vr]        |       |
| | VR arena test  |  | | ReaChR pilot   |   | | LC10 VR resp   |       |
| | Mar 3 | Kim    |  | | Feb 25 | Flo   |   | | Feb 24 | Flo   |       |
| +----------------+  | +----------------+   | +----------------+       |
|                     |                      |                           |
|                     |                      | +----------------+       |
| [+ Add]             | [+ Add]              | | [dissect]      |       |
|                     |                      | | Brain dissect  |       |
|                     |                      | | batch 2        |       |
|                     |                      | | Feb 22 | Kim   |       |
|                     |                      | +----------------+       |
|                     |                      |                           |
|                     |                      | +----------------+       |
|                     |                      | | [immuno]       |       |
|                     |                      | | nc82 stain     |       |
|                     |                      | | Feb 20 | Flo   |       |
|                     |                      | +----------------+       |
|                                                                         |
|                     [Show abandoned (1)]                                |
+------------------------------------------------------------------------+
```

**Kanban card anatomy** (compact):
- Type pill + truncated title (2 lines max)
- Date | Owner
- No tags, no fly counts (too much detail for kanban cards)

**Interaction**: Drag card between columns to change status. On drop, show confirmation toast and record in editHistory.

### 12.4 Kanban View (Mobile, < 640px)

```
+--------------------------------------+
| (header, filters as mobile list)     |
+--------------------------------------+
|                                      |
| [< Planned (3)] [In Progress (3)] > |
|                                      |
| +----------------------------------+ |
| | [opto]  GCaMP7f batch 3          | |
| | Mar 1 | Flo                       | |
| |   [-> Complete]  [-> Planned]    | |
| +----------------------------------+ |
|                                      |
| +----------------------------------+ |
| | [opto]  CsChrimson DNa01 s2     | |
| | Feb 27 | Kim                      | |
| |   [-> Complete]  [-> Planned]    | |
| +----------------------------------+ |
|                                      |
| +----------------------------------+ |
| | [opto]  ReaChR pilot             | |
| | Feb 25 | Flo                      | |
| |   [-> Complete]  [-> Planned]    | |
| +----------------------------------+ |
|                                      |
+--------------------------------------+
```

**Mobile kanban**: Columns are horizontally scrollable (swipe). Drag-and-drop is replaced with explicit status change buttons on each card since drag-and-drop is unreliable on mobile touch.

### 12.5 Experiment Editor (Desktop)

```
+------------------------------------------------------------------------+
| [< Back to List]   Experiment Editor              Synced [checkmark]   |
+------------------------------------------------------------------------+
|                                                                         |
| [GCaMP7f x elav optostim batch 3                              ] (h1)  |
|                                                                         |
| Type: [optogenetics  v]     Status: [in-progress  v]                   |
| Date: [2026-03-01       ]   Owner:  [Flo           v]                  |
|                                                                         |
+------------------------------------------------------------------------+
|                                                                         |
| v FLY SOURCE                                                            |
| +--------------------------------------------------------------------+ |
| | Source: [Search stocks and crosses...                           ]  | |
| |                                                                    | |
| | Selected: elav-GCaMP7f (Stock #42)                                | |
| |   Genotype: w[1118]; P{elav-Gal4}/CyO; P{UAS-GCaMP7f}/TM3      | |
| |   [View in Flomington ->]                                         | |
| |                                                                    | |
| | Males: [ 5 ]    Females: [ 3 ]                                    | |
| +--------------------------------------------------------------------+ |
|                                                                         |
| v PROTOCOL                                                              |
| +--------------------------------------------------------------------+ |
| | 1. Prepare ATR food: 0.4mM all-trans retinal in standard          | |
| |    cornmeal medium. Wrap vials in foil.                            | |
| | 2. Transfer 3-5 day old flies to ATR food. Feed for 3 days        | |
| |    in the dark (25C incubator, lights off).                        | |
| | 3. Mount flies head-fixed in custom chamber with UV glue.         | |
| | 4. Stimulate with 625nm LED:                                       | |
| |    - 1s ON / 4s OFF, 10 trials                                    | |
| |    - Power: 0.1 mW/mm2                                            | |
| | 5. Record GCaMP7f fluorescence via 2-photon:                      | |
| |    - 920nm excitation, 20mW at sample                              | |
| |    - 512x512 pixels, 30Hz frame rate                               | |
| |    - 5 z-planes, 2um spacing                                      | |
| +--------------------------------------------------------------------+ |
|                                                                         |
| v NOTES                                                                 |
| +--------------------------------------------------------------------+ |
| | Batch 3 of the GCaMP7f x elav optostim series. Flies look         | |
| | healthy after ATR feeding. Note: one female escaped during         | |
| | mounting - reduced to 2f. Will record extra trials to              | |
| | compensate for lower n.                                            | |
| |                                                                    | |
| | Update 3/1 14:30: First 3 flies show strong responses.            | |
| | 4th fly has weak GCaMP signal - may be poor expression.           | |
| +--------------------------------------------------------------------+ |
|                                                                         |
| v SUMMARY PLOTS                                                        |
| +--------------------------------------------------------------------+ |
| | [+ Add Plot]                                                       | |
| |                                                                    | |
| | +------------------+  +------------------+                         | |
| | | [response curve] |  | [heatmap]        |                        | |
| | | calcium trace    |  | trial-averaged   |                        | |
| | | avg across ROIs  |  | responses by ROI |                        | |
| | |        [x]       |  |        [x]       |                        | |
| | +------------------+  +------------------+                         | |
| +--------------------------------------------------------------------+ |
|                                                                         |
| v DATA REFERENCES                                                       |
| +--------------------------------------------------------------------+ |
| | Raw Data Path:                                                     | |
| | [//lmb-server/data/flo/2026-03-01/opto_gcam7f_batch3  ] [Copy]   | |
| | Hint: //lmb-server/data/<user>/<date>/...                         | |
| |                                                                    | |
| | Flocroscope Session:                                               | |
| | [                                                        ]         | |
| | Hint: Flocroscope session ID (auto-linked in the future)          | |
| +--------------------------------------------------------------------+ |
|                                                                         |
| v TAGS                                                                  |
| +--------------------------------------------------------------------+ |
| | [batch3 x] [retinal x] [elav x] [+ Add tag...]                   | |
| +--------------------------------------------------------------------+ |
|                                                                         |
| > EDIT HISTORY (collapsed)                                              |
|                                                                         |
| -------------------------------------------------------------------- |
| [Delete Experiment]                                                    |
+------------------------------------------------------------------------+
```

### 12.6 Experiment Editor (Mobile, < 640px)

```
+--------------------------------------+
| [<]  Edit Experiment  [Synced]       |
+--------------------------------------+
|                                      |
| [GCaMP7f x elav optostim batch 3  ] |
|                                      |
| Type: [optogenetics         v]      |
| Status: [in-progress        v]      |
| Date: [2026-03-01              ]    |
| Owner: [Flo                  v]     |
|                                      |
+--------------------------------------+
| v FLY SOURCE                         |
|                                      |
| Source:                              |
| [Search stocks/crosses...      ]    |
|                                      |
| > elav-GCaMP7f (Stock #42)          |
|   w; elav-Gal4/CyO; UAS-GCaMP7f    |
|   [View in Flomington ->]           |
|                                      |
| Males: [ 5 ]  Females: [ 3 ]        |
+--------------------------------------+
| v PROTOCOL                           |
|                                      |
| [1. Prepare ATR food: 0.4mM        |
|  all-trans retinal in standard      |
|  cornmeal medium...                  |
|                                      |
|  (auto-expanding textarea)           |
| ]                                    |
+--------------------------------------+
| v NOTES                              |
|                                      |
| [Batch 3 of the GCaMP7f series...  |
| ]                                    |
+--------------------------------------+
| v SUMMARY PLOTS                      |
|                                      |
| [+ Add Plot]                         |
|                                      |
| +----------------+                   |
| | [response crv] |                   |
| | calcium trace  |                   |
| |       [x]      |                   |
| +----------------+                   |
|                                      |
| +----------------+                   |
| | [heatmap]      |                   |
| | trial-avg      |                   |
| |       [x]      |                   |
| +----------------+                   |
+--------------------------------------+
| v DATA REFERENCES                    |
| ...                                  |
+--------------------------------------+
| v TAGS                               |
| [batch3 x] [retinal x] [+ Add...]  |
+--------------------------------------+
| > EDIT HISTORY                       |
+--------------------------------------+
| [Delete Experiment]                  |
+--------------------------------------+
```

**Key mobile differences**:
- Type/Status/Date/Owner stack vertically (one per row)
- Plot thumbnails go single-column
- Sections use full-width accordion headers with sticky behavior
- Textareas get minimum height of 120px for comfortable thumb-typing

### 12.7 New Experiment Modal (Desktop)

```
+--------------------------------------------------+
|                                                    |
|   New Experiment                            [x]   |
|                                                    |
|   Title *                                          |
|   [                                          ]    |
|                                                    |
|   Type *                                           |
|   [optogenetics                           v]      |
|                                                    |
|   Date                                             |
|   [2026-03-02                              ]      |
|   (defaults to today)                              |
|                                                    |
|   ─────────────────────────────────────────        |
|                                                    |
|   Start from:                                      |
|                                                    |
|   (o) Blank experiment                             |
|                                                    |
|   ( ) Duplicate a recent experiment                |
|       [GCaMP7f x elav batch 3          v]         |
|       (shows last 10 experiments)                  |
|                                                    |
|   ( ) From protocol template                       |
|       [Standard opto protocol          v]          |
|       (shows saved protocol snippets)              |
|                                                    |
|   ─────────────────────────────────────────        |
|                                                    |
|   [Cancel]                    [Create & Edit]     |
|                                                    |
+--------------------------------------------------+
```

### 12.8 New Experiment Modal (Mobile -- Bottom Sheet)

```
+--------------------------------------+
|                                      |
|  (dimmed overlay)                    |
|                                      |
+--------------------------------------+
| ──── (drag handle)                   |
|                                      |
| New Experiment                       |
|                                      |
| Title *                              |
| [                               ]   |
|                                      |
| Type *                               |
| [optogenetics                v]     |
|                                      |
| Date                                 |
| [2026-03-02                    ]    |
|                                      |
| Start from:                          |
| (o) Blank                            |
| ( ) Duplicate recent...              |
| ( ) Protocol template...             |
|                                      |
| [      Create & Edit       ]        |
+--------------------------------------+
```

### 12.9 Source Picker (Combobox Detail)

When the user clicks the source search input:

```
Source: [elav                              ]
       +----------------------------------+
       | STOCKS                            |
       | > elav-GCaMP7f (#42)             |
       |   w; elav-Gal4/CyO; UAS-GCaMP7f |
       | > elav-GFP (#18)                  |
       |   w; elav-Gal4; UAS-mCD8::GFP   |
       |                                   |
       | CROSSES                           |
       | > elav x CsChrimson (X#7)        |
       |   elav-Gal4 x UAS-CsChrimson    |
       +----------------------------------+
```

**Behavior**:
- Type to filter (searches stock/cross names and genotypes)
- Results grouped by Stocks / Crosses with visual section headers
- Each result shows: name, ID, abbreviated genotype
- Click to select -- dropdown closes, preview chip appears below
- Preview chip shows full genotype and a link to Flomington

**Implementation (combobox pattern, [source](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/))**:
```jsx
// Conceptual component structure
<SourcePicker
  value={experiment.sourceId}
  onSelect={(source) => {
    updateExperiment({
      sourceType: source.type,  // 'stock' or 'cross'
      sourceId: source.id,
      sourceName: source.name,
    });
  }}
  dataSource={flomingtonData}  // from shared Supabase or localStorage
/>
```

### 12.10 FAB Speed Dial

```
DEFAULT STATE (FAB closed):
                                    [+]


EXPANDED STATE (on long-press or click):
                          [  Quick Note  ] (3)
                          [Change Status ] (2)
                          [ New Experiment] (1)
                                    [x]
```

**Behavior**:
- Single tap on FAB: opens "New Experiment" modal (most common action)
- Long-press (>300ms) on FAB: expands speed dial with 3 options
- Speed dial options are labeled (not just icons) for clarity
- On mobile, speed dial options use large touch targets (56px height)
- Tapping outside the speed dial closes it
- Each option has a subtle background panel for readability

### 12.11 Settings Screen

```
+------------------------------------------------------------------------+
| FLOBRATORY                                            [User: Flo  v]   |
|                                                                         |
| [Experiments]  [*Settings*]                                             |
+------------------------------------------------------------------------+
|                                                                         |
| SUPABASE CONNECTION                                                     |
| +--------------------------------------------------------------------+ |
| | URL:  [https://xxxxx.supabase.co                    ]              | |
| | Key:  [eyJhbGciOiJIUzI1NiIs...                      ]             | |
| |                                                                    | |
| | Status: [Connected - green dot]  Last sync: 2 min ago             | |
| | [Test Connection]  [Force Sync Now]                                | |
| +--------------------------------------------------------------------+ |
|                                                                         |
| USER                                                                    |
| +--------------------------------------------------------------------+ |
| | Current user: [Flo                              v]                 | |
| | (Same user list as Flomington)                                     | |
| +--------------------------------------------------------------------+ |
|                                                                         |
| DATA MANAGEMENT                                                         |
| +--------------------------------------------------------------------+ |
| | [Export All Data (JSON)]                                           | |
| | [Import Data (JSON)]                                               | |
| | [Load Demo Data]                                                   | |
| |                                                                    | |
| | Local storage: 12 experiments, 24 tags (48 KB)                    | |
| | Supabase: 12 experiments, 24 tags (synced)                        | |
| +--------------------------------------------------------------------+ |
|                                                                         |
| TAG LIBRARY                                                             |
| +--------------------------------------------------------------------+ |
| | [Search tags...                                    ]               | |
| |                                                                    | |
| | Name              Category    Color    Uses   Actions              | |
| | batch3            general     #gray    7      [Edit] [Del]        | |
| | retinal           general     #orange  5      [Edit] [Del]        | |
| | anti-GFP          antibody    #green   4      [Edit] [Del]        | |
| |   rb 1:500 > GFP protein                                          | |
| | anti-nc82          antibody    #blue    3      [Edit] [Del]        | |
| |   ms 1:100 > Bruchpilot                                           | |
| | pilot             general     #yellow  2      [Edit] [Del]        | |
| | Standard opto     protocol    #orange  12     [Edit] [Del]        | |
| |   protocol                                                        | |
| |                                                                    | |
| | [+ Add Tag]                                                        | |
| +--------------------------------------------------------------------+ |
|                                                                         |
| ADMIN                                                                   |
| +--------------------------------------------------------------------+ |
| | [Enter Admin PIN]                                                  | |
| | (Required for: Delete all data, Edit Supabase config)             | |
| +--------------------------------------------------------------------+ |
|                                                                         |
| ABOUT                                                                   |
| +--------------------------------------------------------------------+ |
| | Flobratory v1.0.0                                                  | |
| | Part of the lab tool suite:                                        | |
| |   Flomington (stocks/crosses) | Flocroscope (rig/stimulus)       | |
| |                                                                    | |
| | [Keyboard shortcuts: ?]                                            | |
| +--------------------------------------------------------------------+ |
+------------------------------------------------------------------------+
```

### 12.12 Keyboard Shortcuts Help Modal

```
+--------------------------------------------------+
|   Keyboard Shortcuts                        [x]  |
|                                                    |
|   NAVIGATION                                       |
|   N         New experiment                         |
|   F or /    Focus search                           |
|   K         Toggle kanban view                     |
|   Esc       Close modal / back to list             |
|                                                    |
|   EXPERIMENT LIST                                  |
|   Enter     Open selected experiment               |
|   Arrow     Navigate between cards                 |
|                                                    |
|   EXPERIMENT EDITOR                                |
|   Ctrl+S    Force sync to Supabase                 |
|   Ctrl+D    Duplicate this experiment              |
|                                                    |
|   GENERAL                                          |
|   ?         Show this help                         |
+--------------------------------------------------+
```

### 12.13 Delete Confirmation Dialog

```
+--------------------------------------------------+
|                                                    |
|   Delete Experiment?                        [x]   |
|                                                    |
|   "GCaMP7f x elav optostim batch 3"              |
|                                                    |
|   This action cannot be undone. The experiment    |
|   record and all associated data (notes, plots,   |
|   edit history) will be permanently removed.      |
|                                                    |
|   Type the experiment title to confirm:           |
|   [                                          ]    |
|                                                    |
|   [Cancel]                  [Delete] (disabled    |
|                              until title matches)  |
+--------------------------------------------------+
```

### 12.14 Copy-to-Clipboard Interaction

Based on research ([source](https://www.patternfly.org/components/clipboard-copy/), [source](https://cloudscape.design/components/copy-to-clipboard/)):

```
IDLE STATE:
Raw Data Path:
[//lmb-server/data/flo/2026-03-01/opto_batch3  ] [Copy icon]

AFTER CLICK (for 2 seconds):
Raw Data Path:
[//lmb-server/data/flo/2026-03-01/opto_batch3  ] [Checkmark] Copied

RETURNS TO IDLE after 2 seconds.
```

**Implementation**:
- Monospace font (`font-mono` in Tailwind) for the path display
- The field is read-write (user can edit the path)
- Copy button uses `navigator.clipboard.writeText()`
- On success: icon changes from clipboard to checkmark, text "Copied" appears for 2s
- On failure: show toast "Copy failed -- select and copy manually"
- `aria-live="polite"` announces "Copied to clipboard" for screen readers

---

## 13. Implementation Recommendations

### 13.1 Component Architecture

Based on the single-file React 18 + Tailwind CDN architecture (matching Flomington):

```
Major Components:
├── App
│   ├── Header (logo, user selector, save indicator)
│   ├── TabBar (Experiments, Settings)
│   ├── ExperimentList
│   │   ├── CurrentExperimentBanner
│   │   ├── FilterBar
│   │   │   ├── FilterDropdown (reusable for each filter)
│   │   │   └── SearchInput
│   │   ├── ViewToggle (list / kanban)
│   │   ├── CardListView
│   │   │   └── ExperimentCard (reusable)
│   │   ├── KanbanView
│   │   │   ├── KanbanColumn
│   │   │   └── KanbanCard (compact variant)
│   │   ├── EmptyState
│   │   └── FAB + SpeedDial
│   ├── ExperimentEditor
│   │   ├── EditorHeader (title, type, status, date, owner)
│   │   ├── CollapsibleSection (reusable wrapper)
│   │   ├── SourcePicker (combobox)
│   │   ├── ProtocolEditor (textarea)
│   │   ├── NotesEditor (textarea)
│   │   ├── AntibodyTags (conditional)
│   │   ├── ZStackPreview (conditional)
│   │   ├── SummaryPlots (conditional)
│   │   ├── DataReferences (rawDataPath, flocroscopeRef)
│   │   ├── TagInput (autocomplete chips)
│   │   └── EditHistory (collapsed log)
│   ├── NewExperimentModal / BottomSheet
│   ├── Settings
│   │   ├── SupabaseConfig
│   │   ├── UserSelector
│   │   ├── DataManagement (import/export/demo)
│   │   ├── TagLibrary
│   │   └── AdminSection
│   └── KeyboardShortcutsModal
```

### 13.2 Reusable Component Patterns

**CollapsibleSection** -- used for every accordion section in the editor:

```jsx
function CollapsibleSection({ title, defaultOpen, children, visible = true }) {
  const [open, setOpen] = React.useState(defaultOpen);
  if (!visible) return null;  // progressive disclosure

  return (
    <div className="border-b border-zinc-800">
      <button
        onClick={() => setOpen(!open)}
        className="w-full flex items-center justify-between py-3 px-1
                   text-sm font-medium text-zinc-300 hover:text-white"
        aria-expanded={open}
      >
        {title}
        <ChevronIcon className={`transform transition-transform
                                 ${open ? 'rotate-0' : '-rotate-90'}`} />
      </button>
      {open && (
        <div className="pb-4 px-1" role="region">
          {children}
        </div>
      )}
    </div>
  );
}
```

**FilterDropdown** -- reusable for Status, Type, Owner filters:

```jsx
function FilterDropdown({ label, options, selected, onChange, counts }) {
  const [open, setOpen] = React.useState(false);
  const hasSelection = selected && selected.length > 0;

  return (
    <div className="relative">
      <button
        onClick={() => setOpen(!open)}
        className={`px-3 py-1.5 rounded-full text-xs border
                    ${hasSelection
                      ? 'border-violet-500 text-violet-300 bg-violet-500/10'
                      : 'border-zinc-700 text-zinc-400 hover:border-zinc-500'}`}
      >
        {label} {hasSelection && `(${selected.length})`}
        <ChevronDown />
      </button>
      {open && (
        <div className="absolute top-full mt-1 bg-zinc-900 border border-zinc-700
                        rounded-lg shadow-xl z-50 min-w-48">
          {options.map(opt => (
            <label key={opt.value} className="flex items-center gap-2 px-3 py-2
                                              hover:bg-zinc-800 cursor-pointer">
              <input type="checkbox"
                checked={selected?.includes(opt.value)}
                onChange={() => onChange(toggleValue(selected, opt.value))}
              />
              <span>{opt.label}</span>
              {counts && (
                <span className="ml-auto text-zinc-500 text-xs">
                  {counts[opt.value] || 0}
                </span>
              )}
            </label>
          ))}
        </div>
      )}
    </div>
  );
}
```

**ExperimentCard** -- the main list card:

```jsx
function ExperimentCard({ exp, onOpen, onDuplicate, onStatusChange }) {
  const typeColor = TYPE_COLORS[exp.type] || '#64748b';
  const statusColor = STATUS_COLORS[exp.status] || '#94a3b8';

  return (
    <div
      onClick={() => onOpen(exp.id)}
      className="bg-zinc-900/50 border border-zinc-800 rounded-xl p-4
                 hover:border-zinc-600 cursor-pointer transition-colors"
      role="article"
      aria-label={`${exp.title}, ${exp.type}, ${exp.status}, ${exp.date}`}
    >
      {/* Row 1: type pill + title */}
      <div className="flex items-start gap-2 mb-2">
        <TypePill type={exp.type} color={typeColor} />
        <h3 className="text-sm font-medium text-zinc-100 line-clamp-2">
          {exp.title}
        </h3>
        <OverflowMenu exp={exp}
          onDuplicate={onDuplicate}
          onStatusChange={onStatusChange}
        />
      </div>

      {/* Row 2: date, owner */}
      <div className="flex items-center gap-2 text-xs text-zinc-400 mb-2">
        <span>{formatDate(exp.date)}</span>
        <span>|</span>
        <span>{exp.owner}</span>
        {(exp.maleCount || exp.femaleCount) && (
          <>
            <span>|</span>
            <span>{exp.maleCount || 0}m / {exp.femaleCount || 0}f</span>
          </>
        )}
      </div>

      {/* Row 3: source link */}
      {exp.sourceName && (
        <div className="mb-2">
          <SourceChip
            name={exp.sourceName}
            type={exp.sourceType}
            id={exp.sourceId}
          />
        </div>
      )}

      {/* Row 4: status + tags */}
      <div className="flex items-center flex-wrap gap-1.5">
        <StatusBadge status={exp.status} color={statusColor} />
        {exp.tags?.map(tag => (
          <TagPill key={tag} name={tag} />
        ))}
      </div>
    </div>
  );
}
```

### 13.3 Type-Conditional Section Visibility

The progressive disclosure logic for which sections appear based on experiment type:

```jsx
const SECTION_VISIBILITY = {
  // section:       [types where visible]
  antibodyTags:     ['immunostain', 'dissection'],
  stainProtocol:    ['immunostain', 'dissection'],
  zStackPreview:    ['immunostain'],
  summaryPlots:     ['optogenetics', '2p', '2p+vr', 'behavior', 'flydisco', 'vr'],
};

function isSectionVisible(section, experimentType) {
  const types = SECTION_VISIBILITY[section];
  if (!types) return true; // sections not in map are always visible
  return types.includes(experimentType);
}

// Usage in editor:
<CollapsibleSection
  title="Antibody Tags"
  defaultOpen={true}
  visible={isSectionVisible('antibodyTags', experiment.type)}
>
  <AntibodyTagEditor ... />
</CollapsibleSection>
```

### 13.4 Auto-Save Debounce Pattern

Matching Flomington's existing pattern:

```jsx
function useAutoSave(experiment, setExperiment, currentUser) {
  const saveTimeoutRef = React.useRef(null);
  const [syncState, setSyncState] = React.useState('idle');

  const updateField = React.useCallback((field, value) => {
    const oldValue = experiment[field];
    if (oldValue === value) return;

    // 1. Immediate localStorage write (optimistic)
    const updated = {
      ...experiment,
      [field]: value,
      updatedAt: new Date().toISOString(),
      updatedBy: currentUser,
      editHistory: [
        ...(experiment.editHistory || []).slice(-49),
        {
          user: currentUser,
          field,
          oldValue: typeof oldValue === 'object'
            ? JSON.stringify(oldValue) : String(oldValue),
          newValue: typeof value === 'object'
            ? JSON.stringify(value) : String(value),
          timestamp: new Date().toISOString(),
        }
      ],
    };
    setExperiment(updated);
    saveToLocalStorage(updated);  // immediate

    // 2. Debounced Supabase sync
    setSyncState('syncing');
    clearTimeout(saveTimeoutRef.current);
    saveTimeoutRef.current = setTimeout(async () => {
      try {
        await pushToSupabase(updated);
        setSyncState('synced');
        setTimeout(() => setSyncState('idle'), 3000);
      } catch (err) {
        setSyncState('failed');
        console.error('Supabase sync failed:', err);
      }
    }, 1500);
  }, [experiment, currentUser]);

  return { updateField, syncState };
}
```

### 13.5 Filter State Management

```jsx
function useExperimentFilters(experiments) {
  const [filters, setFilters] = useLS('flobratory-filters', {
    status: null,
    type: null,
    owner: null,
    dateRange: null,
    tags: null,
    source: null,
    search: null,
  });

  const filtered = React.useMemo(() => {
    return experiments.filter(exp => {
      if (filters.status?.length && !filters.status.includes(exp.status))
        return false;
      if (filters.type?.length && !filters.type.includes(exp.type))
        return false;
      if (filters.owner?.length && !filters.owner.includes(exp.owner))
        return false;
      if (filters.dateRange) {
        const d = new Date(exp.date);
        if (filters.dateRange.from && d < new Date(filters.dateRange.from))
          return false;
        if (filters.dateRange.to && d > new Date(filters.dateRange.to))
          return false;
      }
      if (filters.tags?.length) {
        const expTags = exp.tags || [];
        if (!filters.tags.some(t => expTags.includes(t))) return false;
      }
      if (filters.source && exp.sourceId !== filters.source)
        return false;
      if (filters.search) {
        const q = filters.search.toLowerCase();
        const searchable = [
          exp.title, exp.sourceName, exp.protocol, exp.notes,
          ...(exp.tags || [])
        ].filter(Boolean).join(' ').toLowerCase();
        if (!searchable.includes(q)) return false;
      }
      return true;
    });
  }, [experiments, filters]);

  // Compute counts for filter options
  const counts = React.useMemo(() => ({
    status: countBy(experiments, 'status'),
    type: countBy(experiments, 'type'),
    owner: countBy(experiments, 'owner'),
  }), [experiments]);

  return { filters, setFilters, filtered, counts };
}
```

### 13.6 Experiment Duplication

```jsx
function duplicateExperiment(original, currentUser) {
  return {
    id: crypto.randomUUID(),
    title: original.title + ' (copy)',
    type: original.type,
    status: 'planned',
    date: new Date().toISOString().split('T')[0],
    owner: currentUser,
    createdAt: new Date().toISOString(),

    // Copied from original
    sourceType: original.sourceType,
    sourceId: original.sourceId,
    sourceName: original.sourceName,
    protocol: original.protocol,
    antibodies: original.antibodies ? [...original.antibodies] : null,
    stainProtocol: original.stainProtocol,
    tags: original.tags ? [...original.tags] : [],

    // NOT copied -- set to blank/default
    maleCount: null,
    femaleCount: null,
    notes: '',
    rawDataPath: '',
    flocroscopeRef: '',
    zStackPreview: null,
    summaryPlots: [],
    attachments: [],

    // Fresh metadata
    editHistory: [{
      user: currentUser,
      field: 'created',
      oldValue: '',
      newValue: `Duplicated from "${original.title}" (${original.id})`,
      timestamp: new Date().toISOString(),
    }],
    updatedAt: new Date().toISOString(),
    updatedBy: currentUser,
  };
}
```

---

## 14. Design Principles Summary

1. **Form over wizard.** A single-page editor with progressive disclosure, not a multi-step wizard. Scientists are experts who create experiments frequently. A wizard patronizes them.

2. **Duplicate, don't template (Phase 1).** Experiment duplication is simpler and more useful than formal templates. Templates can come in Phases 2-3 after usage patterns emerge. The "copy structure, not data" rule prevents stale data leaking into new experiments.

3. **Kanban for status, list for search.** Offer both views. Kanban gives pipeline visibility at lab meetings; list view gives search and filter power for daily use.

4. **Auto-save always, no save button.** Show a subtle "Syncing.../Saved" indicator. Only use toasts for errors and status changes, never for routine saves.

5. **Quick-add from anywhere.** The FAB speed dial and "current experiment" banner reduce friction for bench-side use. The most common bench actions (add note, change status) should take exactly one tap.

6. **Type drives layout.** Experiment type is the primary lever for progressive disclosure. Selecting a type reveals only the relevant sections, keeping the form manageable.

7. **Link, don't copy.** Link to Flomington stocks/crosses by ID. Show genotype inline for convenience, but the source of truth is Flomington. Deep links connect the apps.

8. **Mobile-aware, not mobile-first.** Flobratory is primarily used at a desk (data entry, analysis, review). But it must work well on phones for bench-side quick entries (add note, change status, check experiment details). Design desktop-first with responsive adaptation for mobile.

9. **Tags over folders.** Tags are more flexible than folders for a small team. One experiment can have many tags. Keep the tag library shared and autocomplete-driven.

10. **History is free.** Auto-record all field changes in `editHistory`. This builds trust, supports reproducibility, and requires no extra effort from the user.

11. **Accessibility from day one.** Color is never the sole means of conveying information. All status badges have text labels. Keyboard navigation works throughout. ARIA attributes are on all interactive components.

12. **Empty states are onboarding.** Every empty state (first launch, empty filter results, empty kanban column) provides guidance and a clear next action. Demo data lets users explore before committing.

13. **Respect the physical reality of bench work.** Large touch targets (48px+), bottom-anchored controls, minimal typing, one-tap common actions. Scientists wear gloves and hold forceps -- every tap costs attention.

14. **Consistent visual language.** Type pills use the same colors everywhere (list, kanban, editor). Status badges use the same colors everywhere. This builds muscle memory.

---

## 15. Deep-Dive Expansions

The following sections provide expanded detail on areas that were identified as needing deeper treatment.

### 15.1 Expanded Drosophila Workflow: VR (Virtual Reality) Experiments

Based on published research on tethered flight and walking VR arenas ([source](https://mpinb.mpg.de/en/research-groups/groups/neural-circuits/news/virtuelle-realit%C3%A4t-f%C3%BCr-fliegen-eine-neue-methode-f%C3%BCr-messungen-am-aktiven-tier.html), [source](https://www.janelia.org/archive/fly-ball-tracker), [source](https://www.science.org/content/article/fly-enters-virtual-reality-chamber-and-insect-science-may-never-be-same)):

**Ball Arena VR Setup (step by step)**:
1. **Tether the fly**: Anesthetize with cold air, glue a metal pin to thorax, suspend in magnetic holder.
2. **Position on air-supported ball**: The fly walks on a lightweight ball floating on an air cushion. Ball rotation is tracked by optical sensors (similar to an optical mouse) to infer the fly's intended walking direction and speed.
3. **Configure visual display**: LED dome or projection system surrounds the fly. The virtual environment updates in real-time based on the fly's ball movements (closed-loop VR). Alternatively, pre-programmed visual patterns are replayed (open-loop).
4. **Simultaneous recording**: During VR, the fly's neural activity can be recorded via two-photon calcium imaging through a window in the head. This is the `2p+vr` experiment type in Flobratory.
5. **Session recording**: Flocroscope (or similar rig controller) manages stimulus delivery, ball tracking data acquisition, and synchronization with imaging.
6. **Data output**: Ball tracking traces (x, y, heading), visual stimulus log, calcium imaging time series, synchronized timestamps.

**What Flobratory captures for VR experiments**:
- `type`: "vr" (VR only) or "2p+vr" (VR combined with two-photon imaging)
- `protocol`: Arena type, ball specifications, visual display configuration, open-loop vs closed-loop, stimulus description
- `flocroscopeRef`: Flocroscope session ID that recorded ball tracking + stimulus delivery
- `rawDataPath`: Path to ball tracking data, imaging data, stimulus logs
- `summaryPlots`: Trajectory plots (fly's virtual path), heading direction histograms, turning bias analysis

**Tool reference**: CAVE (Closed-loop Arenas for Virtual Environments) is an open-source Unity-based tool for designing VR experiments. It simplifies experiment design with a visual editor, handles data storage, and generates session metadata -- potentially a future integration point for Flobratory.

### 15.2 Expanded Drosophila Workflow: Dissection (Brain and Imaginal Disc)

Based on published protocols ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC4542997/), [source](https://pmc.ncbi.nlm.nih.gov/articles/PMC5226341/), [source](https://luolab.stanford.edu/sites/g/files/sbiybj20556/files/media/file/wu_and_luo_braindiss_natprot_2006.pdf)):

**Adult Brain Dissection (detailed)**:

1. **Preparation** (~5 min):
   - Fill dissection dish (Sylgard-coated Petri dish) with cold PBS or PTN buffer
   - Prepare fine forceps (Dumont #5 or #55), dissection microscope with good illumination
   - Anesthetize flies with CO2, transfer to cold pad

2. **Head isolation** (~1 min per fly):
   - Hold base of proboscis with one pair of forceps
   - Gently pull fly head away from body with the other pair
   - Transfer head to dissection dish with cold buffer

3. **Brain exposure** (~3-5 min per fly):
   - Hold one eye with forceps, grasp proboscis to create opening into head capsule
   - Slowly peel head cuticle apart to expose the brain
   - Clear residual cuticle, air sacs, and trachea
   - **Critical**: preserve optic lobes, central brain, and subesophageal ganglion (SOG) intact

4. **Transfer to fixative** (~20 min fixation batch):
   - Use P20 pipette (set to 5 uL) to transfer brain to fixing solution (4% PFA)
   - Continue dissecting more brains while previous ones fix
   - Typical yield: 4-10 brains per 20-min dissection session

5. **Post-fixation**: Proceed to immunostaining protocol or store in buffer at 4C

**Larval Imaginal Disc Dissection (different procedure)**:
1. Place 3rd-instar larvae in PBS for self-cleaning swim
2. Grab mouth hooks with one pair of forceps, body at one-third length with other
3. Pull apart to evert internal organs
4. Remove salivary glands, fat body, and gut
5. Isolate imaginal discs (wing, eye-antenna, leg, haltere) by careful dissection
6. Transfer to fixative

**What Flobratory captures for dissection**:
- `protocol`: Buffer used, forceps type, fixation time, sample type (brain vs disc vs other)
- `notes`: Number of successful dissections, quality notes, any issues
- `maleCount` / `femaleCount`: Number of flies dissected
- `antibodies` + `stainProtocol`: If proceeding to immunostaining

**Key timing insight for UX**: A single dissection session involves 20-40 minutes of continuous microscope work per batch. Scientists do NOT check their phone or computer during dissection. All data entry happens BEFORE (protocol planning) or AFTER (recording what was done). The "current experiment" banner and quick-note features are useful only during breaks between batches.

### 15.3 Expanded Drosophila Workflow: Multi-Day Immunostaining Timeline

Immunostaining is unique among Flobratory experiment types because it spans **multiple days** with distinct steps each day. This has UX implications:

```
Day 0: Plan experiment, prepare solutions
  |
Day 1: Dissect, fix, block, add primary antibody
  |     (experiment status: in-progress)
  |
Day 2: Wash, add secondary antibody
  |     (no Flobratory action needed -- same session)
  |
Day 3: Wash, mount slides
  |     (still in-progress)
  |
Day 4-5: Image on confocal
  |     (still in-progress, add rawDataPath)
  |
Day 5-7: Process images, create z-stack previews
       (status -> complete, add zStackPreview + summaryPlots)
```

**UX implication**: The `notes` field for immunostain experiments should encourage timestamped updates across multiple days. The placeholder text should suggest this pattern:

```
Placeholder for immunostain notes:
"Record progress across days:
Day 1 (dissection): Number of brains, fixation notes...
Day 2 (antibodies): Incubation conditions, any changes...
Day 3 (mounting): Mounting medium, slide labels...
Day 4+ (imaging): Confocal settings, image quality..."
```

### 15.4 Expanded Mobile UX: Thumb Zone and Glove-Friendly Design

#### The Thumb Zone Problem

Research by Steven Hoober ([source](https://www.smashingmagazine.com/2016/09/the-thumb-zone-designing-for-mobile-users/)) found that 49% of smartphone users hold their phone in one hand and use their thumb for interaction. 75% of all touch interactions are thumb-driven. The thumb has a natural arc that creates three zones:

```
Phone Screen Thumb Zone Map:
+---------------------------+
|  HARD    |  HARD   | HARD |  <-- top of screen
|----------|---------|------|
|  OK      |  EASY   | OK   |
|----------|---------|------|
|  EASY    |  EASY   | EASY |  <-- bottom of screen
+---------------------------+
         (right thumb)
```

**Flobratory mobile layout rule**: Primary interactive elements (FAB, tab bar, quick actions, "Create" button) must be in the EASY zone (bottom 40% of screen). Secondary elements (filter button, search, view toggle) can be in the OK zone (middle). Navigation and status-only elements (header, save indicator, title) go at the top.

#### Glove-Friendly Design

NNGroup research on touch targets ([source](https://www.nngroup.com/articles/touch-target-size/)) recommends minimum 48x48px targets. But with nitrile lab gloves, precision drops significantly because:

- Glove material reduces the conductive area that registers on capacitive screens
- Finger pad contact area increases (more spread), reducing precision
- Users often use fingertip rather than pad with gloves, which helps for precision but is slower

**Flobratory-specific recommendations for glove use**:

| Element | Minimum Size | Recommended | Notes |
|---------|-------------|-------------|-------|
| FAB button | 56x56px | 64x64px | Primary action, must be easy to hit |
| Status change buttons | 48x48px | 56x48px | Wide for readable label |
| Filter dropdown triggers | 36x36px | 44x36px | OK -- secondary action, desk use mostly |
| Tag pills (remove x) | 24x24px | 32x32px | Smallest allowed, but removal is non-critical |
| Accordion section headers | Full width x 48px | Full width x 56px | Entire row is clickable |
| Card tap target | Full card area | Full card area | Card itself is the target |
| Text input fields | 44px height | 48px height | Input is single-tap, typing is harder with gloves |

#### Bottom Navigation on Mobile

Instead of tab navigation at the top (which is in the HARD zone for thumb reach), Flobratory should use bottom navigation on mobile screens:

```
MOBILE BOTTOM NAVIGATION (< 640px):
+--------------------------------------+
|  (main content area)                 |
|                                      |
|                                      |
|                             [+] FAB  |
+--------------------------------------+
| [Experiments]         [Settings]     |
|     (icon)              (icon)       |
+--------------------------------------+
```

On desktop (>= 1024px), the tab bar stays at the top per the existing design. Between 640px-1024px (tablet), either position works -- default to bottom.

### 15.5 Expanded Mobile UX: Bottom Sheet Implementation Detail

Based on NNGroup research on bottom sheets ([source](https://www.nngroup.com/articles/bottom-sheet/)) and Material Design guidelines ([source](https://m3.material.io/components/bottom-sheets/guidelines)):

**When to use bottom sheets in Flobratory**:
- New Experiment creation (mobile only)
- Filter panel (mobile only)
- Quick Note addition
- Status change confirmation
- Source picker results (when dropdown would be too small)

**When NOT to use bottom sheets**:
- The full experiment editor (use a full page instead)
- Settings (use a full page)
- Delete confirmation (use a centered dialog -- too important to be at the bottom)

**Bottom sheet states** (Material Design 3):

```
STATE 1: PEEKING (partial)
+--------------------------------------+
|                                      |
|                                      |
|  (dimmed scrim overlay)              |
|                                      |
+--------------------------------------+
| ────── (grab handle)                 |
| Title                                |
| First few inputs visible...          |
+--------------------------------------+
  ^ 40% of screen height

STATE 2: EXPANDED (full content)
+--------------------------------------+
| ────── (grab handle)                 |
| Title                          [x]  |
|                                      |
| All content visible                  |
|                                      |
| [Primary Action Button]             |
+--------------------------------------+
  ^ 70-90% of screen height

STATE 3: DISMISSED
(smooth slide-down animation, scrim fades)
```

**Dismiss methods** (all must work):
1. Swipe down on grab handle
2. Tap the [x] close button (visible, not hidden behind grab handle gesture)
3. Tap the dimmed scrim area outside the sheet
4. Press Escape key (keyboard users)
5. Press device back button (Android)

**Critical accessibility note**: Research shows many users are not aware that swiping the grab handle dismisses the sheet. Always include a visible Close button or X icon.

### 15.6 Expanded Form Design: Auto-Growing Textareas

The protocol and notes fields are free-text areas that can range from one line to many paragraphs. Fixed-height textareas create two problems: (1) too tall wastes space when content is short, (2) too short forces scrolling within the field when content is long.

**Solution: Auto-growing textarea** ([source](https://css-tricks.com/the-cleanest-trick-for-autogrowing-textareas/), [source](https://cruip.com/auto-growing-textarea-with-tailwind-css/)):

The cleanest implementation uses CSS Grid to overlay the textarea with a hidden div that mirrors its content. The div pushes the grid row height, and the textarea fills it:

```jsx
function AutoGrowTextarea({ value, onChange, placeholder, minRows = 3 }) {
  return (
    <div className="grid">
      {/* Hidden div that mirrors content to drive height */}
      <div
        className="col-start-1 row-start-1 whitespace-pre-wrap invisible
                   text-sm p-3 border"
        aria-hidden="true"
      >
        {value || placeholder}{'\n'}
      </div>
      {/* Actual textarea overlaid on top */}
      <textarea
        value={value}
        onChange={e => onChange(e.target.value)}
        placeholder={placeholder}
        className="col-start-1 row-start-1 resize-none overflow-hidden
                   text-sm p-3 border border-zinc-700 rounded-lg
                   bg-zinc-900/50 text-zinc-100 placeholder-zinc-500
                   focus:border-violet-500 focus:ring-1 focus:ring-violet-500"
        style={{ minHeight: `${minRows * 1.5 + 1.5}rem` }}
      />
    </div>
  );
}
```

**Behavior**:
- Textarea starts at `minRows` height (3 rows for protocol, 2 rows for notes)
- As user types and content wraps, the textarea grows smoothly
- When content is deleted, it shrinks back (never below `minRows`)
- No scrollbar inside the textarea -- all content is always visible
- `resize-none` prevents manual resizing (the auto-grow handles it)

### 15.7 Expanded Form Design: Image Gallery and Lightbox for Summary Plots

Summary plots (calcium traces, ethograms, trajectory plots, response curves) are displayed in a thumbnail grid within the experiment editor. Based on lightbox gallery UX research ([source](https://www.w3schools.com/howto/howto_js_lightbox.asp)):

**Thumbnail Grid Layout**:
```
Desktop (>= 768px): 3 columns
Tablet (640-768px): 2 columns
Mobile (< 640px): 1 column (full width)
```

**Thumbnail Card Anatomy**:
```
+---------------------------+
| +------------------------+|
| |                        ||
| |    [Image Preview]     ||
| |                        ||
| +------------------------+|
| Caption: [editable text ] |
| Type: [response curve  v] |
|              [x] Remove   |
+---------------------------+
```

**Lightbox Modal (click to expand)**:
```
+------------------------------------------------------------------------+
|                                                        [x] Close       |
|                                                                         |
|  [<]                                                           [>]     |
|                                                                         |
|               +------------------------------------------+              |
|               |                                          |              |
|               |                                          |              |
|               |          FULL-SIZE IMAGE                  |              |
|               |                                          |              |
|               |                                          |              |
|               +------------------------------------------+              |
|                                                                         |
|  Caption: calcium trace avg across ROIs                                |
|  Type: response curve                                                   |
|  1 of 3                                                                |
|                                                                         |
+------------------------------------------------------------------------+
```

**Lightbox navigation**:
- Left/Right arrow keys navigate between images
- Swipe left/right on mobile
- Escape closes the lightbox
- Click outside the image closes the lightbox
- [<] and [>] buttons on left/right sides
- Current position indicator ("1 of 3") at the bottom

**Add Plot flow**:
1. Click [+ Add Plot]
2. Modal appears with two options:
   - **Paste URL**: Text input for image URL. On paste, fetch preview.
   - **Upload File**: File picker filtered to image types. Selected file is stored as base64 in localStorage (for thumbnails) or uploaded to Supabase storage (future).
3. After image is added, caption field auto-focuses for the user to type a description.
4. Plot type dropdown (response curve, heatmap, ethogram, trajectory, raster, histogram, other) provides categorization.

### 15.8 Expanded Form Design: Edit History Timeline

The `editHistory` JSONB array stores field-level changes. Based on audit trail UI research ([source](https://www.c-sharpcorner.com/article/implementing-an-audit-trail-ui-displaying-field-level-changes-side-by-side/)):

**Edit History Section Layout (expanded)**:
```
> EDIT HISTORY                                                    [v]
+--------------------------------------------------------------------+
|                                                                    |
| Flo  changed status                              2 hours ago      |
|   planned -> in-progress                                           |
|                                                                    |
| Flo  changed maleCount                           2 hours ago      |
|   (empty) -> 5                                                     |
|                                                                    |
| Flo  changed femaleCount                         2 hours ago      |
|   (empty) -> 3                                                     |
|                                                                    |
| Flo  changed protocol                            3 hours ago      |
|   (added 5 lines)                                                  |
|                                                                    |
| Kim  changed title                               yesterday        |
|   "GCaMP7f opto batch 3" -> "GCaMP7f x elav optostim batch 3"   |
|                                                                    |
| Flo  created this experiment                     Mar 1, 2026      |
|                                                                    |
| Showing 6 of 6 changes                                            |
+--------------------------------------------------------------------+
```

**Design decisions**:
- Reverse chronological order (newest first)
- For text fields (protocol, notes): show "(added N lines)" or "(removed N lines)" rather than dumping full old/new values, which would be unreadably long
- For short fields (title, status, counts): show "oldValue -> newValue" inline
- Relative timestamps ("2 hours ago", "yesterday") with absolute date on hover/tap
- User name in bold at the start of each entry
- The "created" entry is always last and is styled differently (creation icon)
- Capped at 50 entries (oldest trimmed per PLAN.md). Show count: "Showing 50 of 50+ changes"
- Default collapsed to reduce editor length. The section header shows the count: "EDIT HISTORY (6)"

### 15.9 Expanded Form Design: Date Picker

Based on NNGroup's date input guidelines ([source](https://www.nngroup.com/articles/date-input/)) and Smashing Magazine's date picker design guide ([source](https://www.smashingmagazine.com/2017/07/designing-perfect-date-time-picker/)):

**Experiment Date Field**:
- **Default value**: Today's date (when creating a new experiment)
- **Input method**: Combined text input + calendar dropdown
  - User can type a date directly (format: YYYY-MM-DD, with hint below)
  - Clicking the calendar icon opens a month-view calendar dropdown
  - Selected date highlights in the calendar
- **No time component**: Experiments are tracked by date only, not time. This keeps the UI simpler and matches how scientists think ("I did this experiment on Tuesday").

**Date Range Filter** (in the filter bar):
```
Date: [Any            v]
  > Today
  > Yesterday
  > This week
  > Last 7 days
  > Last 30 days
  > This month
  > Custom range...
      From: [2026-02-01  ] To: [2026-03-01  ]
```

**Design choice**: Preset ranges cover 90% of use cases. "Custom range" expands to show From/To date inputs for full flexibility. On mobile, the preset list is sufficient and the custom range is hidden behind a "Custom..." option at the bottom.

### 15.10 Expanded Onboarding: First-Time Experience Flow

Based on onboarding UX research ([source](https://www.appcues.com/blog/choosing-the-right-onboarding-ux-pattern), [source](https://www.nngroup.com/articles/onboarding-tutorials/), [source](https://www.toptal.com/designers/product-design/guide-to-onboarding-ux)):

**Flobratory should use "contextual help" NOT a product tour**. Here's why:

- Product tours (sequential tooltip walkthroughs) have a **91% skip rate** according to Appcues research. Most users click "Skip" immediately.
- Flobratory is a simple app (two tabs: Experiments and Settings) with a clear primary action (create an experiment). A tour is unnecessary.
- **Contextual help** -- showing guidance exactly when and where the user needs it -- is far more effective.

**Recommended onboarding flow**:

1. **First launch**: Empty state screen with welcoming copy, "Create First Experiment" button, and "Load Demo Data" link (already designed in section 10.2).

2. **First experiment creation**: When the user opens the quick-create modal for the first time, show a subtle hint below the Title field:
   ```
   Tip: You can also duplicate an existing experiment
   to reuse its protocol and source.
   ```
   This hint appears only once (tracked in localStorage: `flobratory-hints-seen`).

3. **First editor visit**: When the user opens the experiment editor for the first time, show a brief callout at the top:
   ```
   +--------------------------------------------------------------------+
   | This experiment auto-saves as you type. No save button needed.    |
   | Sections below adapt based on the experiment type you select.     |
   |                                                    [Got it]       |
   +--------------------------------------------------------------------+
   ```
   This is a one-time informational banner, not a tooltip or tour. Clicking "Got it" dismisses it permanently.

4. **First source picker use**: When the user clicks the source search field, show placeholder text:
   ```
   Search by stock name, cross name, or genotype...
   Data from your shared Flomington database.
   ```

5. **First kanban view**: When the user toggles to kanban for the first time, show a brief callout:
   ```
   Drag experiments between columns to change their status.
   ```
   (On mobile: "Tap status buttons on cards to move them between columns.")

**What we do NOT do**:
- No multi-step product tour
- No modal overlay with feature highlights
- No "welcome" splash screen (the empty state IS the welcome)
- No forced onboarding steps before the user can use the app

### 15.11 Expanded Onboarding: Demo Data Specification

The "Load Demo Data" feature should create realistic, interconnected demo experiments. Here is the full specification for each demo experiment:

**Demo Experiment 1: Planned Optogenetics**
```
title: "CsChrimson x DNa02 optostim batch 1"
type: optogenetics
status: planned
date: (tomorrow's date)
owner: "Flo"
sourceType: cross
sourceId: (demo cross ID)
sourceName: "DNa02-CsChrimson (X#12)"
maleCount: null
femaleCount: null
protocol: "1. Prepare ATR food: 0.4mM all-trans retinal in standard cornmeal medium\n2. Transfer 3-5 day old males to ATR food, feed 3 days in dark (25C)\n3. Mount head-fixed in custom chamber with UV glue\n4. Stimulate with 625nm LED: 1s ON / 4s OFF, 10 trials, 0.1 mW/mm2\n5. Record GCaMP7f fluorescence via 2-photon at 920nm"
notes: ""
tags: ["batch1", "DNa02", "retinal"]
rawDataPath: ""
```

**Demo Experiment 2: In-Progress 2P Calcium Imaging**
```
title: "LC10 calcium imaging session 4"
type: 2p
status: in-progress
date: (today's date)
owner: "Flo"
sourceType: stock
sourceId: (demo stock ID)
sourceName: "LC10-GCaMP7f (#31)"
maleCount: 3
femaleCount: 0
protocol: "1. Select 5-day old males expressing GCaMP7f in LC10 neurons\n2. Mount in recording chamber, head-fix with UV glue\n3. Remove cuticle over optic lobe\n4. Apply HL3 saline\n5. 2P imaging: 920nm, 15mW, 256x256, 30Hz, single plane"
notes: "Session 4 of LC10 series. First 2 flies showed good GCaMP signal.\nFly 3 had bubbles under the window -- redid surgery."
tags: ["LC10", "calcium"]
rawDataPath: "//lmb-server/data/flo/2026-03-03/2p_lc10_sess4"
```

**Demo Experiment 3: Complete Immunostain**
```
title: "anti-GFP whole brain confocal series A"
type: immunostain
status: complete
date: (5 days ago)
owner: "Kim"
sourceType: stock
sourceId: (demo stock ID)
sourceName: "R22H11-GFP (#8)"
maleCount: 8
femaleCount: 8
protocol: "Standard whole-brain immunostaining protocol:\n- Fix: 4% PFA, 30 min RT\n- Block: 5% NGS in PBT, 1hr\n- Primary: anti-GFP rabbit 1:500, 2 nights 4C\n- Secondary: Alexa488 goat anti-rabbit 1:500, 2 nights 4C\n- Counter: nc82 mouse 1:100 / Alexa647 goat anti-mouse 1:500\n- Mount: Vectashield"
stainProtocol: "DPX-based clearing. 3x 15min PBT washes between each step. Used fresh PFA batch #2026-02."
notes: "16 brains dissected, 14 survived staining. 2 lost during wash steps.\nGood signal in mushroom body and fan-shaped body.\nSome background in optic lobes -- may need to increase blocking time.\n\nImaged on Zeiss LSM 880, 20x objective, 1um z-step, 130 slices."
antibodies: [
  { name: "anti-GFP", host: "rabbit", dilution: "1:500", target: "GFP" },
  { name: "nc82", host: "mouse", dilution: "1:100", target: "Bruchpilot" }
]
tags: ["confocal", "whole-brain", "GFP", "nc82"]
rawDataPath: "//lmb-server/data/kim/2026-02-26/confocal_R22H11_seriesA"
zStackPreview: { url: "demo-zstack-placeholder.jpg", slices: 130, channels: ["GFP-488", "nc82-647", "merge"] }
summaryPlots: [
  { url: "demo-max-projection.jpg", caption: "Maximum intensity projection, merge", plotType: "other" }
]
```

**Demo Experiment 4: Complete Behavior**
```
title: "FlyDisco courtship assay run 7"
type: flydisco
status: complete
date: (8 days ago)
owner: "Flo"
sourceType: cross
sourceId: (demo cross ID)
sourceName: "fru-Gal4 x UAS-CsChrimson (X#3)"
maleCount: 16
femaleCount: 16
protocol: "FlyDisco standard protocol:\n- 8 arenas, 2 males + 2 females per arena\n- Load by aspiration (no CO2)\n- 2 min acclimatization\n- 5 min baseline recording\n- 5 min 627nm LED stimulation (10Hz, 50% duty)\n- 5 min post-stimulus recording\n- 60fps recording, 15 min total"
notes: "Good data from 7/8 arenas. Arena #4 had a dead female -- excluded.\nStrong courtship increase during stimulation in 5/7 arenas.\nOne arena showed no effect -- checking genotype."
tags: ["courtship", "optogenetics", "fru"]
rawDataPath: "//lmb-server/data/flo/2026-02-23/flydisco_fru_run7"
summaryPlots: [
  { url: "demo-ethogram.jpg", caption: "Ethogram: behavior classification over time", plotType: "ethogram" },
  { url: "demo-courtship-index.jpg", caption: "Courtship index by arena", plotType: "response curve" }
]
```

**Demo Experiment 5: Complete 2P+VR**
```
title: "LC10 VR looming response mapping"
type: 2p+vr
status: complete
date: (12 days ago)
owner: "Flo"
sourceType: stock
sourceId: (demo stock ID)
sourceName: "LC10-GCaMP7f (#31)"
maleCount: 5
femaleCount: 0
protocol: "Tethered VR + 2P imaging:\n- Mount fly on air-supported ball in LED arena\n- Present looming disc stimuli (5 sizes, 3 speeds)\n- Record ball movements + GCaMP7f in LC10\n- 920nm 2P, 256x256, 30Hz\n- 10 trials per condition, pseudorandomized"
notes: "Strong LC10 responses to large, fast looming stimuli.\nSmall stimuli elicited weak or no responses.\nBall tracking shows escape-like turns correlated with LC10 peak."
tags: ["LC10", "looming", "VR", "calcium"]
rawDataPath: "//lmb-server/data/flo/2026-02-19/2pvr_lc10_loom"
flocroscopeRef: "flocroscope-session-2026-0219-001"
summaryPlots: [
  { url: "demo-lc10-tuning.jpg", caption: "LC10 size-speed tuning curves", plotType: "response curve" },
  { url: "demo-ball-traces.jpg", caption: "Ball tracking traces during looming", plotType: "trajectory" }
]
```

**Demo Experiment 6: Abandoned Dissection**
```
title: "TH-GFP brain dissection for dopamine mapping"
type: dissection
status: abandoned
date: (10 days ago)
owner: "Kim"
sourceType: stock
sourceId: (demo stock ID)
sourceName: "TH-GFP (#14)"
maleCount: 6
femaleCount: 6
protocol: "Standard brain dissection in cold PBS.\nTarget: dopaminergic neurons via TH-GFP reporter."
notes: "ABANDONED: GFP signal was too weak in this line for reliable imaging.\nDissected 4 brains, checked under fluorescence scope -- barely visible.\nWill try TH-LexA > LexAop-GFP line instead.\n\nSee experiment 'TH-LexA brain dissection' for retry."
tags: ["dopamine", "TH", "abandoned"]
```

**Demo Experiment 7: Planned VR**
```
title: "VR stripe fixation behavior characterization"
type: vr
status: planned
date: (3 days from now)
owner: "Kim"
sourceType: stock
sourceId: (demo stock ID)
sourceName: "Canton-S (#1)"
maleCount: null
femaleCount: null
protocol: "Open-loop VR stripe fixation:\n- Tether on ball in LED arena\n- Present rotating stripe pattern at 30deg/s\n- Record ball tracking for 10 min per fly\n- n=10 flies per condition"
notes: ""
tags: ["VR", "fixation", "wild-type"]
```

**Demo Tags** (pre-loaded into `tags` table):
```
General: batch1, LC10, courtship, dopamine, pilot, wild-type, VR, fixation, looming, calcium, confocal, whole-brain, GFP, retinal, fru, TH, DNa02, abandoned
Antibody: anti-GFP (rabbit, 1:500, GFP), nc82 (mouse, 1:100, Bruchpilot)
Protocol: "Standard opto protocol (CsChrimson)", "Standard immunostaining protocol"
```

### 15.12 Expanded Accessibility: Comprehensive WCAG 2.1 Compliance Checklist

Based on research ([source](https://webaim.org/techniques/keyboard/), [source](https://web.dev/learn/accessibility/focus), [source](https://vispero.com/resources/managing-focus-and-visible-focus-indicators-practical-accessibility-guidance-for-the-web/)):

#### Focus Management

**Focus indicators**: Never remove the default browser focus ring without providing an equally prominent custom indicator. Flobratory's dark theme means the default blue outline may be hard to see. Use a custom focus style:

```css
/* Global focus style for Flobratory */
*:focus-visible {
  outline: 2px solid #a78bfa;   /* violet-400 -- visible on dark bg */
  outline-offset: 2px;
  border-radius: 4px;
}
```

**Focus trapping in modals**: When a modal (new experiment, delete confirmation, lightbox) is open, Tab should cycle through only the modal's focusable elements. Focus should not escape behind the modal to the underlying page. On close, focus returns to the element that triggered the modal.

**Skip link**: As the first focusable element on the page, provide a hidden-until-focused "Skip to main content" link:

```html
<a href="#main-content" class="sr-only focus:not-sr-only focus:absolute
   focus:top-2 focus:left-2 focus:z-50 focus:bg-violet-600 focus:text-white
   focus:px-4 focus:py-2 focus:rounded">
  Skip to main content
</a>
```

#### ARIA Landmarks

```html
<body>
  <header role="banner">         <!-- App header with logo, user selector -->
  <nav role="navigation">        <!-- Tab bar: Experiments / Settings -->
  <main id="main-content" role="main">  <!-- Current tab content -->
  <aside role="complementary">   <!-- Filter sidebar (if applicable) -->
</body>
```

#### Reduced Motion

Users with vestibular disorders can enable "Reduce Motion" in their OS settings. Flobratory must respect this ([source](https://web.dev/articles/prefers-reduced-motion)):

```css
/* Default: smooth transitions */
.collapsible-section-content {
  transition: max-height 200ms ease-out, opacity 200ms ease-out;
}
.kanban-card {
  transition: transform 150ms ease;
}
.save-indicator {
  transition: opacity 300ms ease;
}

/* Reduced motion: instant transitions */
@media (prefers-reduced-motion: reduce) {
  .collapsible-section-content,
  .kanban-card,
  .save-indicator,
  .bottom-sheet,
  .modal-overlay {
    transition: none !important;
    animation: none !important;
  }
}
```

**What this affects in Flobratory**:
- Accordion section expand/collapse: instant instead of animated
- Kanban card drag: no transform animation during drag
- Modal/bottom sheet open/close: instant appear/disappear
- Save indicator fade-in/fade-out: instant
- Toast appear/disappear: instant
- Progressive disclosure (type change revealing sections): instant

#### Screen Reader Announcements

Use `aria-live` regions for dynamic content changes:

```html
<!-- Status change announcements -->
<div aria-live="polite" class="sr-only" id="status-announcer">
  <!-- JS updates this text when status changes -->
  Status changed to in-progress
</div>

<!-- Save state announcements -->
<div aria-live="polite" class="sr-only" id="save-announcer">
  Saved to cloud
</div>

<!-- Filter result count -->
<div aria-live="polite" class="sr-only" id="filter-announcer">
  Showing 3 of 12 experiments
</div>
```

### 15.13 Expanded Wireframes: Quick-Note Bottom Sheet

When the user taps "Quick Note" from the FAB speed dial or the current experiment banner:

```
MOBILE (bottom sheet):
+--------------------------------------+
|                                      |
|  (dimmed scrim)                      |
|                                      |
+--------------------------------------+
| ────── (grab handle)                 |
|                                      |
| Add Note to:                         |
| GCaMP7f x elav optostim batch 3     |
|                                      |
| +----------------------------------+ |
| |                                  | |
| |  (auto-growing textarea)        | |
| |  Placeholder: "Quick             | |
| |   observation..."                | |
| |                                  | |
| +----------------------------------+ |
|                                      |
| Will be appended with timestamp:     |
| "[Mar 3, 14:22] Your note here"    |
|                                      |
| [Cancel]          [Add Note]        |
+--------------------------------------+

DESKTOP (small modal):
+----------------------------------------------+
|                                                |
|  Add Note                               [x]  |
|  to: GCaMP7f x elav optostim batch 3         |
|                                                |
|  +------------------------------------------+ |
|  |                                          | |
|  |  (auto-growing textarea)                | |
|  |                                          | |
|  +------------------------------------------+ |
|                                                |
|  Timestamp: Mar 3, 2026 14:22                 |
|                                                |
|  [Cancel]                    [Add Note]       |
|                                                |
+----------------------------------------------+
```

**Behavior**:
- Textarea auto-focuses when the sheet/modal opens (keyboard is ready on mobile)
- The note is prepended with a timestamp and appended to the experiment's `notes` field with a blank line separator
- If the experiment's `notes` field already has content, the new note goes at the END (separated by `\n\n`)
- Format of appended text: `\n\n[Mar 3, 14:22] User-typed note here`
- After adding, show a toast: "Note added to GCaMP7f batch 3"
- The modal/sheet closes automatically after adding

### 15.14 Expanded Wireframes: Overflow Menu on Cards

The three-dot overflow menu (`...`) on each experiment card provides quick actions without opening the editor. Based on overflow menu UX research ([source](https://www.nngroup.com/articles/contextual-menus-guidelines/), [source](https://uxdesign.cc/dot-dot-dot-7ce6170bfc7f)):

```
Card with overflow menu open:
+----------------------------------+
| [opto]  GCaMP7f x elav optostim |
|         batch 3              ... |
|                        +--------+----+
| Mar 1, 2026  |  Flo   | Edit        |
| 5m / 3f  |  elav >    | Duplicate   |
|                        |-------------|
| [in-progress] 2d      | > Planned   |
| [#batch3] [#retinal]  | > Complete  |
|                        | > Abandoned |
|                        |-------------|
|                        | Delete      |
+------------------------+-------------+
```

**Menu structure**:
1. **Edit** -- opens the experiment editor (same as clicking the card)
2. **Duplicate** -- creates a copy and opens the quick-create modal pre-filled
3. **Status submenu** -- shows available status transitions (excluding current status). Selecting one changes status immediately with a toast confirmation.
4. **Delete** -- opens the delete confirmation dialog

**Design details**:
- Menu items have 48px height minimum for touch targets
- "Delete" is styled in muted red text (`text-red-400`)
- Status options show colored dots matching status badge colors
- On mobile, the overflow menu becomes a bottom sheet instead of a dropdown (avoids position overflow issues on small screens)
- Keyboard: Enter/Space on `...` opens menu, Arrow keys navigate, Enter selects, Escape closes

### 15.15 Expanded Wireframes: Delete Confirmation

Based on destructive action UX research ([source](https://uxpsychology.substack.com/p/how-to-design-better-destructive), [source](https://www.nngroup.com/articles/confirmation-dialog/), [source](https://cloudscape.design/patterns/resource-management/delete/delete-with-additional-confirmation/)):

```
DESKTOP (centered modal):
+--------------------------------------------------+
|                                                    |
|  (!) Delete Experiment                      [x]   |
|                                                    |
|  Are you sure you want to delete:                 |
|  "GCaMP7f x elav optostim batch 3"               |
|                                                    |
|  This will permanently remove the experiment      |
|  record, all notes, attached plots, and edit      |
|  history. This action cannot be undone.           |
|                                                    |
|  To confirm, type the experiment title:           |
|  [                                          ]     |
|                                                    |
|  [Cancel]          [Delete Experiment]            |
|                     ^-- disabled until title       |
|                         matches exactly            |
+--------------------------------------------------+

MOBILE (centered modal, NOT bottom sheet):
+--------------------------------------+
|                                      |
| (!) Delete Experiment          [x]  |
|                                      |
| Delete "GCaMP7f x elav             |
| optostim batch 3"?                   |
|                                      |
| This cannot be undone.              |
|                                      |
| Type the title to confirm:          |
| [                              ]    |
|                                      |
| [Cancel]   [Delete Experiment]      |
+--------------------------------------+
```

**Why type-to-confirm**: This pattern (used by GitHub, AWS, MailChimp) prevents accidental deletion. The user must consciously type the experiment title, which forces them to read and acknowledge what they are deleting. The Delete button remains disabled (grayed out) until the typed text exactly matches the title.

**Why NOT a bottom sheet**: Delete is a critical, irreversible action. Bottom sheets feel casual and dismissible. A centered modal with a dimmed scrim conveys seriousness. This is consistent with how GitHub handles repository deletion.

### 15.16 Expanded Wireframes: Toast/Snackbar Notifications

Based on toast UX research ([source](https://blog.logrocket.com/ux-design/toast-notifications/), [source](https://medium.com/design-bootcamp/ux-blueprint-01-snackbar-vs-toast-decoding-the-subtle-differences-in-design-systems-8ad82ff61115)):

**When Flobratory shows toasts**:

| Event | Toast Text | Duration | Has Action? |
|-------|-----------|----------|-------------|
| Status changed | "Status changed to in-progress" | 4s | Undo |
| Experiment created | "Experiment created" | 3s | No |
| Experiment duplicated | "Experiment duplicated" | 3s | Open |
| Experiment deleted | "Experiment deleted" | 5s | Undo (if possible) |
| Note added (quick-note) | "Note added to [title]" | 3s | No |
| Tag created | "Tag '[name]' created" | 3s | No |
| Sync error | "Sync failed -- data saved locally" | Persistent | Retry |
| Demo data loaded | "8 demo experiments loaded" | 4s | No |
| Data exported | "Data exported to JSON" | 3s | No |

**When Flobratory does NOT show toasts**:
- Successful auto-save (use the inline "Saved" indicator instead)
- Filter changes
- View toggle (list/kanban)
- Accordion expand/collapse
- Any routine interaction that doesn't change data

**Toast positioning**:
- Desktop: bottom-center, 24px from bottom edge
- Mobile: bottom-center, above the bottom navigation bar (so it doesn't overlap)

**Toast anatomy**:
```
+--------------------------------------------------+
| [icon]  Status changed to in-progress    [Undo]  |
+--------------------------------------------------+
```

- Left: Status icon (checkmark for success, warning for error)
- Center: Message text (1 line, max 60 characters)
- Right: Optional action button ("Undo", "Retry", "Open")
- Auto-dismiss after duration, or dismiss on swipe/click
- Only ONE toast visible at a time (queue additional toasts)

### 15.17 Expanded Wireframes: Settings Screen (Mobile)

```
+--------------------------------------+
| [<]  Settings                        |
+--------------------------------------+
|                                      |
| SUPABASE CONNECTION                  |
| +----------------------------------+ |
| | URL:                             | |
| | [https://xxxxx.supabase.co  ]   | |
| |                                  | |
| | Key:                             | |
| | [eyJhbGci...              ]     | |
| |                                  | |
| | Status: Connected (green dot)    | |
| | Last sync: 2 min ago             | |
| |                                  | |
| | [Test]    [Force Sync]          | |
| +----------------------------------+ |
|                                      |
| USER                                 |
| +----------------------------------+ |
| | [Flo                        v]  | |
| +----------------------------------+ |
|                                      |
| DATA                                 |
| +----------------------------------+ |
| | [Export JSON]  [Import JSON]     | |
| | [Load Demo Data]                 | |
| |                                  | |
| | Local: 12 exp, 24 tags (48 KB)  | |
| | Cloud: 12 exp, 24 tags (synced) | |
| +----------------------------------+ |
|                                      |
| TAG LIBRARY                          |
| +----------------------------------+ |
| | [Search tags...             ]   | |
| |                                  | |
| | batch3     general  #gray   7   | |
| |                        [E] [D]  | |
| | retinal    general  #org    5   | |
| |                        [E] [D]  | |
| | anti-GFP   antibody #grn   4   | |
| |   rb 1:500 > GFP      [E] [D]  | |
| | nc82       antibody #blue  3   | |
| |   ms 1:100 > Brp      [E] [D]  | |
| |                                  | |
| | [+ Add Tag]                      | |
| +----------------------------------+ |
|                                      |
| ADMIN                                |
| +----------------------------------+ |
| | [Enter Admin PIN]                | |
| +----------------------------------+ |
|                                      |
| ABOUT                                |
| +----------------------------------+ |
| | Flobratory v1.0.0               | |
| | Flomington | Flocroscope links   | |
| | [Keyboard shortcuts: ?]         | |
| +----------------------------------+ |
|                                      |
+--------------------------------------+
| [Experiments]         [Settings]     |
+--------------------------------------+
```

**Mobile-specific details**:
- Bottom navigation bar visible (Experiments / Settings tabs)
- Tag library table uses compact layout with abbreviated columns
- Edit [E] and Delete [D] buttons are small icon buttons (32x32px minimum)
- Sections are collapsible to reduce scroll length
- Supabase URL and Key fields use monospace font and are horizontally scrollable for long values

### 15.18 Expanded Wireframes: Antibody Tag Editor

The antibody tag section (visible for immunostain and dissection types) needs a specialized input since antibody tags carry structured metadata (name, host, dilution, target) beyond what a simple text tag provides.

```
v ANTIBODY TAGS

Existing:
[anti-GFP (rb 1:500) x] [nc82 (ms 1:100) x]

Add antibody:
+--------------------------------------------------------------------+
| Name:      [anti-Bruchpilot            ]  (autocomplete from lib) |
| Host:      [mouse                    v]  (dropdown: rabbit,       |
|                                            mouse, rat, goat,      |
|                                            chicken, guinea pig)   |
| Dilution:  [1:100                      ]  (text, e.g. "1:500")   |
| Target:    [Bruchpilot protein         ]  (free text)             |
|                                                                    |
| [Cancel]                              [Add Antibody]              |
+--------------------------------------------------------------------+
```

**Behavior**:
- The "Name" field autocompletes from existing antibody tags in the `tags` table
- If an existing antibody is selected, Host, Dilution, and Target auto-fill from the stored metadata
- The user can modify auto-filled values (to accommodate different dilutions for the same antibody)
- Clicking "Add Antibody" adds the tag to the experiment and updates the `tags` table:
  - If the antibody name already exists in the library: increment `usageCount`
  - If it's new: create a new tag entry with `category: 'antibody'`
- The inline form collapses after adding (replaced by a "+" button to add another)
- On mobile, the antibody form becomes a bottom sheet

**Antibody pill hover/tap tooltip**:
```
+---------------------------+
| anti-GFP                  |
| Host: rabbit              |
| Dilution: 1:500           |
| Target: GFP protein       |
| Used in 4 experiments     |
+---------------------------+
```

---

## 16. Sources (Expanded)

### Benchling
- [Benchling Notebook Guide](https://www.benchling.com/blog/notebook-guide)
- [Plan Experiments in the Notebook](https://help.benchling.com/hc/en-us/articles/39971013709965-Plan-experiments-and-collect-data-in-the-Notebook)
- [Benchling Notebook for Academic Users](https://help.benchling.com/hc/en-us/articles/9684268242957-Plan-experiments-and-collect-data-in-the-Notebook-for-Academic-users)
- [Tips and Tricks for the Benchling Notebook](https://www.benchling.com/blog/tips-and-tricks-for-the-benchling-notebook)
- [Configure Notebook Templates](https://help.benchling.com/hc/en-us/articles/39939099777933-Configure-Notebook-templates-and-Template-Collections)
- [Results Tables](https://help.benchling.com/hc/en-us/articles/9684255418765-Use-a-Results-table)
- [Capture Data with Results](https://help.benchling.com/hc/en-us/articles/39954660101773-Capture-data-with-Results)
- [Benchtalk 2025 Releases](https://www.benchling.com/blog/heres-everything-we-released-at-benchtalk-2025)
- [Experiment Optimization](https://help.benchling.com/hc/en-us/articles/40043945125517-Experiment-Optimization)
- [Compose Agent](https://help.benchling.com/hc/en-us/articles/39437880024717-Create-entries-and-templates-with-the-Compose-Agent)
- [Electronic Lab Notebook Best Practices](https://www.benchling.com/electronic-lab-notebook-best-practices)
- [Benchling Competitors Comparison](https://www.scispot.com/blog/top-benchling-alternatives-competitors)
- [Benchling User Reviews](https://www.benchling.com/blog/electronic-lab-notebook-reviews-what-benchling-users-have-to-say)

### ELN Tools
- [SciNote ELN](https://www.scinote.net/)
- [SciNote Product Features](https://www.scinote.net/product/)
- [SciNote Managing Work](https://www.scinote.net/product/managing-work/)
- [SciNote Protocol Loading](https://support.scinote.net/hc/en-us/articles/115001800252)
- [SciNote Mobile App](https://www.scinote.net/eln-mobile-app/)
- [SciNote Experiment Duplication](https://knowledgebase.scinote.net/en/knowledge/how-to-make-a-copy-of-an-experiment)
- [eLabFTW](https://www.elabftw.net/)
- [eLabFTW User Guide](https://doc.elabftw.net/user-guide.html)
- [eLabFTW Features](https://doc.elabftw.net/features.html)
- [RSpace ELN](https://www.researchspace.com/)
- [RSpace Features](https://www.researchspace.com/features)
- [LabArchives Copy Workflows](https://www.labarchives.com/blog/you-asked-for-copy-workflows-and-we-built-them)
- [Findings App](https://findingsapp.com/)
- [Findings App iOS](https://apps.apple.com/us/app/findings-lab-notebook/id922844272)
- [Findings App Review](https://www.apppicker.com/reviews/27357/Findings-Lab-Notebook-app-review)
- [Labfolder Go](https://labforward.io/blog/labfolder-go-app-press-release)
- [protocols.io](https://www.protocols.io/)

### Drosophila Protocols
- [Drosophila General Methods](https://conductscience.com/drosophila-general-information-and-methods-for-experiments/)
- [Day in the Life of a Drosophila Lab](https://thenode.biologists.com/a-day-in-the-life-of-a-drosophila-lab/lablife/)
- [Bloomington Fly Care](https://bdsc.indiana.edu/information/fly-culture.html)
- [Optogenetic Control of Adult Drosophila](https://pmc.ncbi.nlm.nih.gov/articles/PMC4151318/)
- [Functional Imaging and Optogenetics in Drosophila](https://pmc.ncbi.nlm.nih.gov/articles/PMC5887132/)
- [Two-Photon Calcium Imaging Protocol (STAR Protocols)](https://www.sciencedirect.com/science/article/pii/S2666166725006008)
- [One-Step Brain Dissection Protocol](https://pmc.ncbi.nlm.nih.gov/articles/PMC5226341/)
- [Dissection and Immunostaining of Imaginal Discs](https://pmc.ncbi.nlm.nih.gov/articles/PMC4542997/)
- [Wu & Luo Brain Dissection Protocol (Nature Protocols)](https://luolab.stanford.edu/sites/g/files/sbiybj20556/files/media/file/wu_and_luo_braindiss_natprot_2006.pdf)
- [FlyDisco System](https://www.researchgate.net/publication/385665972_The_Fly_Disco_Hardware_and_software_for_optogenetics_and_fine-grained_fly_behavior_analysis)
- [Drosophila VR (MPI Caesar)](https://mpinb.mpg.de/en/research-groups/groups/neural-circuits/news/virtuelle-realit%C3%A4t-f%C3%BCr-fliegen-eine-neue-methode-f%C3%BCr-messungen-am-aktiven-tier.html)
- [Fly-Ball Tracker (Janelia)](https://www.janelia.org/archive/fly-ball-tracker)
- [VR for Drosophila (Science)](https://www.science.org/content/article/fly-enters-virtual-reality-chamber-and-insect-science-may-never-be-same)
- [FlyFizz Tools (Janelia)](https://www.janelia.org/open-science/flyfizz-tools-to-study-drosophila-brain-physiology)

### Kanban for Science
- [Keeping Track of Research with Kanban](https://veronikach.com/habits-productivity/keeping-track-of-your-research-projects-with-kanban/)
- [Agile Kanban for Research Work](https://kanbantool.com/blog/agile-kanban-for-research-work)
- [Agile Project Management for Biologists](https://bitesizebio.com/85737/agile-project-management-biologists/)
- [Scientists Kanban Board Template (ClickUp)](https://clickup.com/templates/kanban-board/scientists)

### UX Patterns and Design Systems
- [Progressive Disclosure (NNGroup)](https://www.nngroup.com/articles/progressive-disclosure/)
- [Progressive Disclosure Types and Use Cases (LogRocket)](https://blog.logrocket.com/ux-design/progressive-disclosure-ux-types-use-cases/)
- [Progressive Disclosure (IxDF)](https://ixdf.org/literature/topics/progressive-disclosure)
- [Wizards Definition and Recommendations (NNGroup)](https://www.nngroup.com/articles/wizards/)
- [Empty States in Complex Applications (NNGroup)](https://www.nngroup.com/articles/empty-state-interface-design/)
- [Empty States (Toptal)](https://www.toptal.com/designers/ux/empty-state-ux-design)
- [Empty States (Carbon Design)](https://carbondesignsystem.com/patterns/empty-states-pattern/)
- [Empty States (Smashing Magazine)](https://www.smashingmagazine.com/2017/02/user-onboarding-empty-states-mobile-apps/)
- [Filter Categories and Values (NNGroup)](https://www.nngroup.com/articles/filter-categories-values/)
- [Faceted Search Best Practices (UXMatters)](https://www.uxmatters.com/mt/archives/2009/09/best-practices-for-designing-faceted-search-filters.php)
- [Faceted Search UX (Algolia)](https://www.algolia.com/blog/ux/faceted-search-and-navigation)
- [Accordions on Desktop (NNGroup)](https://www.nngroup.com/articles/accordions-on-desktop/)
- [Accordion Pattern (W3C APG)](https://www.w3.org/WAI/ARIA/apg/patterns/accordion/)
- [Auto-Save Design Pattern](https://ui-patterns.com/patterns/autosave)
- [Auto-Saving Forms Done Right](https://blog.codeminer42.com/auto-saving-forms-done-right-1-2/)
- [Saving and Feedback (GitLab Pajamas)](https://design.gitlab.com/usability/saving-and-feedback)
- [Save Patterns (GitHub Primer)](https://primer.style/ui-patterns/saving/)
- [Auto-Save Patterns in Modern Web Apps](https://medium.com/@brooklyndippo/to-save-or-to-autosave-autosaving-patterns-in-modern-web-applications-39c26061aa6b)
- [Toast Notifications Best Practices (LogRocket)](https://blog.logrocket.com/ux-design/toast-notifications/)
- [Snackbar vs Toast (Bootcamp)](https://medium.com/design-bootcamp/ux-blueprint-01-snackbar-vs-toast-decoding-the-subtle-differences-in-design-systems-8ad82ff61115)
- [Badges vs Pills vs Chips vs Tags](https://smart-interface-design-patterns.com/articles/badges-chips-tags-pills/)
- [Combobox Pattern (W3C APG)](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/)
- [Combobox vs Multiselect vs Listbox (Smashing Magazine)](https://www.smashingmagazine.com/2026/02/combobox-vs-multiselect-vs-listbox/)
- [Bottom Sheets (NNGroup)](https://www.nngroup.com/articles/bottom-sheet/)
- [Bottom Sheets (Material Design 3)](https://m3.material.io/components/bottom-sheets/guidelines)
- [Contextual Menus Guidelines (NNGroup)](https://www.nngroup.com/articles/contextual-menus-guidelines/)
- [The Enigmatic Ellipsis (UX Collective)](https://uxdesign.cc/dot-dot-dot-7ce6170bfc7f)
- [Confirmation Dialogs (NNGroup)](https://www.nngroup.com/articles/confirmation-dialog/)
- [Destructive Action Modals (UX Psychology)](https://uxpsychology.substack.com/p/how-to-design-better-destructive)
- [Delete with Additional Confirmation (Cloudscape)](https://cloudscape.design/patterns/resource-management/delete/delete-with-additional-confirmation/)
- [Date Input Form Fields (NNGroup)](https://www.nngroup.com/articles/date-input/)
- [Date and Time Picker Design (Smashing Magazine)](https://www.smashingmagazine.com/2017/07/designing-perfect-date-time-picker/)
- [Onboarding UX Patterns (Appcues)](https://www.appcues.com/blog/choosing-the-right-onboarding-ux-pattern)
- [Onboarding Tutorials vs Contextual Help (NNGroup)](https://www.nngroup.com/articles/onboarding-tutorials/)
- [Product Tour UI Patterns (Appcues)](https://www.appcues.com/blog/product-tours-ui-patterns)
- [Chip/Tag Input with Autocomplete (MUI)](https://kombai.com/mui/chip/)
- [Better Autocomplete UX (Smart Interface Design Patterns)](https://smart-interface-design-patterns.com/articles/autocomplete-ux/)
- [Audit Trail UI (C# Corner)](https://www.c-sharpcorner.com/article/implementing-an-audit-trail-ui-displaying-field-level-changes-side-by-side/)
- [Auto-Growing Textarea (CSS-Tricks)](https://css-tricks.com/the-cleanest-trick-for-autogrowing-textareas/)
- [Auto-Growing Textarea Tailwind (Cruip)](https://cruip.com/auto-growing-textarea-with-tailwind-css/)
- [Lightbox Gallery (W3Schools)](https://www.w3schools.com/howto/howto_js_lightbox.asp)

### Mobile and Bench-Side UX
- [Thumb Zone Designing for Mobile Users (Smashing Magazine)](https://www.smashingmagazine.com/2016/09/the-thumb-zone-designing-for-mobile-users/)
- [Touch Target Size (NNGroup)](https://www.nngroup.com/articles/touch-target-size/)
- [Hands-Free Data Capture at the Bench (Revvity)](https://revvitysignals.com/blog/electronic-lab-notebooks-elns-hands-free-data-capture-your-lab-bench)
- [Bridging the Gap with Mobile ELNs (Lab Manager)](https://www.labmanager.com/bridging-the-gap-with-mobile-electronic-lab-notebooks-30460)
- [Labguru Mobile (Labhandy)](https://www.labguru.com/labguru-mobile-app-labhandy)

### Accessibility
- [Color Blind Friendly Palettes (Venngage)](https://venngage.com/blog/color-blind-friendly-palette/)
- [Accessible Data Visualizations (Wisconsin)](https://it.wisc.edu/learn/make-it-accessible/accessible-data-visualizations/)
- [Keyboard Accessibility (WebAIM)](https://webaim.org/techniques/keyboard/)
- [Focus Indicators (Vispero)](https://vispero.com/resources/managing-focus-and-visible-focus-indicators-practical-accessibility-guidance-for-the-web/)
- [Keyboard Focus (web.dev)](https://web.dev/learn/accessibility/focus)
- [Skip Links (GetWCAG)](https://getwcag.com/en/accessibility-guide/skip-link)
- [WCAG 2.1.1 Keyboard (UXPin)](https://www.uxpin.com/studio/blog/wcag-211-keyboard-accessibility-explained/)
- [prefers-reduced-motion (web.dev)](https://web.dev/articles/prefers-reduced-motion)
- [prefers-reduced-motion (CSS-Tricks)](https://css-tricks.com/almanac/rules/m/media/prefers-reduced-motion/)
- [prefers-reduced-motion (MDN)](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion)

### Responsive Design and Implementation
- [Responsive Design (Tailwind CSS)](https://tailwindcss.com/docs/responsive-design)
- [PubMed Filters Interface Update (2024)](https://www.nlm.nih.gov/pubs/techbull/so24/so24_pubmed_filters_improvements.html)
- [dnd-kit Kanban Board (Plaintext Engineering)](https://plaintext-engineering.com/blog/drag-n-drop-kanban-board-react/)
- [Drag and Drop Kanban from Scratch (DEV)](https://dev.to/nasif2ahmed/drag-and-drop-kanban-board-from-scratch-with-react-1j9a)
