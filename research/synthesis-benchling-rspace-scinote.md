# Competitive Analysis: Benchling, RSpace, SciNote

## Deep Synthesis for Flobratory -- Experiment Manager for a Drosophila Lab

**Date**: 2026-03-02
**Purpose**: Extract every actionable idea from the three leading ELN/lab-management platforms to inform Flobratory's design. Flobratory is a lightweight, single-file React 18 + Tailwind web app for 3-5 users in an academic fly lab, backed by Supabase with localStorage offline-first.

**Research method**: 35+ web searches across product docs, user reviews (G2, Capterra, TrustRadius, Reddit), developer APIs, comparison articles, UX research papers, and adoption studies. All sources cited inline.

---

# 1. BENCHLING (Primary Focus -- The Gold Standard)

## 1.1 Overview

Benchling is the dominant cloud-based R&D platform for life sciences. It combines an Electronic Lab Notebook (ELN), a sample/entity Registry, an Inventory system, a Workflow engine, an analytics layer (Insights), and recently an AI suite into a single integrated product. Originally built around molecular biology tools (plasmid design, primer management, sequence alignment), it has expanded into a full lab operations platform used by biotech companies from Series A startups to Big Pharma.

**Target users**: Biotech startups, pharma, and academic molecular biology labs.
**Company**: Founded 2012, San Francisco. Raised $400M+, valued at $6.1B (2021). ~800 employees.

**Pricing model**:
- **Academic plan**: Free -- includes Notebook and Molecular Biology Suite, but excludes Registry, Inventory, and Workflows. Explicitly stated: "Inventory and Registry products were built for industry requirements and much of their functionality assumes users will be operating in a structured, consistent, and private environment, compared to how academic users shift frequently, change data formats often, and require unstructured external collaboration." ([Benchling Academic](https://www.benchling.com/academic))
- **Professional/Startup**: ~$5,000-7,000 per user annually, with minimum seat requirements. ([Scispot Benchling Pricing Guide](https://www.scispot.com/blog/the-complete-guide-to-benchling-pricing-plans-costs-and-alternatives-for-biotech-research))
- **Enterprise**: Custom pricing, quote-based. Includes Insights, advanced compliance, SSO.

**Key documentation**: [Help Center](https://help.benchling.com) | [Developer Platform](https://docs.benchling.com)

**Key insight for Flobratory**: The free academic plan gives us access to the Notebook and Molecular Biology features but not Registry/Inventory/Workflows. This tells us what Benchling considers "core" vs. "premium" -- and the core notebook is what we should study most carefully.

---

## 1.2 Key Features -- Screen-by-Screen Walkthrough

### 1.2.1 Navigation and Layout

Benchling's UI follows a persistent left sidebar + content area pattern:

```
+---+------------------------------------------+
| H | [Content Area]                            |
| O |                                           |
| M | Project Name > Folder > Entry             |
| E | ______________________________________    |
|   |                                           |
| P | [Rich text editor / structured table /    |
| R |  sequence viewer / registry table]        |
| O |                                           |
| J | [Formatting toolbar above entry]          |
|   |                                           |
| + | [Table of Contents auto-generated from    |
|   |  headers in right panel]                  |
| C |                                           |
| O |                                           |
| N |                                           |
+---+------------------------------------------+
```

**Left sidebar icons** (top to bottom):
1. **Home (Benchling logo)**: Opens recent files panel. Quick access to last-opened entries, sequences, entities.
2. **Projects (briefcase)**: Tree navigation of Projects > Folders > Entries. This is the primary organizational axis.
3. **Global Create (+)**: Creates any object type from anywhere: projects, notebook entries, protocols, sequences, oligos, CRISPR guides, entities.
4. **Connections (folder)**: External data sources (Box, Dropbox, OneDrive, Google Drive).
5. **Registry**: Entity management (if available on plan).
6. **Inventory**: Sample/container management (if available on plan).
7. **Insights**: Analytics dashboards (Enterprise only).

**Key UX details**:
- Each icon shows its name on hover (tooltip).
- The sidebar can expand to show text labels or collapse to icon-only.
- Right-click context menus throughout bring up relevant sub-menus depending on cursor position and file type.
- Breadcrumb navigation at the top of the content area: `Project > Folder > Entry`.

Sources: [The Basics of Benchling](https://help.benchling.com/hc/en-us/articles/9684234496013) | [Navigate your Benchling account](https://help.benchling.com/hc/en-us/articles/9684267691021)

### 1.2.2 Creating an Experiment Entry -- Step by Step

Here is the exact workflow for creating a new experiment in Benchling:

**Step 1**: Click Global Create (+) in the left nav, or Cmd+N.
**Step 2**: Select "Entry" from the dropdown. Choose:
  - Blank entry (empty workspace), or
  - Entry from template (pre-configured by admin)
**Step 3**: Fill out entry attributes:
  - **Title**: Descriptive name (e.g., "GCaMP7f x elav optostim batch 3")
  - **Project**: Assign to a project (required)
  - **Folder**: Assign to a folder within the project (optional)
**Step 4**: The entry opens in the rich text editor. Add content:
  - Type directly for narrative text
  - Use the **Insert** menu or **slash commands (/)** to add structured elements
  - Insert date markers for multi-day experiments
  - Add file attachments via drag-and-drop or Insert menu
**Step 5**: Add metadata:
  - Click the **Metadata tab** in the entry sidebar
  - Add authors (yourself + collaborators)
  - Add tags for categorization
  - Link related entries via @-mention
**Step 6**: The entry auto-saves continuously. No manual save button.

Sources: [Plan experiments in the Notebook](https://help.benchling.com/hc/en-us/articles/39971013709965) | [Plan experiments for Academic users](https://help.benchling.com/hc/en-us/articles/9684268242957)

### 1.2.3 The Notebook Editor -- Rich Text + Structured Data Hybrid

This is Benchling's killer feature. The notebook entry is a rich-text document that can contain both narrative prose AND structured data tables, seamlessly interleaved:

**Rich text capabilities**:
- Typographical: Bold, italic, underline, strikethrough
- Text: Superscripts, subscripts, symbols, colored text, highlighting
- Organization: Headers (H1-H3), bulleted lists, numbered lists, checkboxes
- Code: Inline code and code blocks
- Tables: Basic formatting tables (not the same as structured Result tables)
- Attachments: Inline images, PDFs (as chips), drag-and-drop files
- Entity references: @-mention any registered entity (plasmid, cell line, etc.)

**Slash commands**: Type `/` anywhere in the entry to open an insert menu:
- `/table` -- insert a basic table
- `/results` -- insert a structured Results table
- `/attachment` -- insert a file
- `/code` -- insert a code block
- `/section` -- insert a collapsible section

**Day inserts**: Date markers that organize the entry chronologically. The Table of Contents auto-generates from these + headers + tables + attachments.

**Collapsible sections**: Long entries use collapsible sections. Best practice from Benchling: "collapse large tables when not actively using them, use sections to organize content logically."

**Keyboard shortcuts**:
- `Cmd+Z` / `Ctrl+Z`: Undo
- `Cmd+Y` / `Ctrl+Y`: Redo
- `Cmd+Shift+9`: Switch to previous tab
- `Cmd+Shift+0`: Switch to next tab
- `Cmd+.`: Toggle superscript
- `/`: Open insert menu
- `@`: Open entity/entry reference menu
- `Cmd+.` / `Ctrl+.` (in Insights): Expand/collapse sidebar

Sources: [Tips and Tricks for the Benchling Notebook](https://www.benchling.com/blog/tips-and-tricks-for-the-benchling-notebook) | [Keyboard shortcuts](https://help.benchling.com/hc/en-us/articles/9684260570381) | [Faster Benchling Admin Access with Keyboard Shortcuts](https://medium.com/benchling-bistro/power-tool-for-busy-benchling-admins-and-devs-03c8035e6e43)

### 1.2.4 Templates -- Three Layers of Reuse

Benchling has a sophisticated three-layer template system:

**Layer 1: Entry Templates**
- Pre-formatted notebook entries with content pre-configured by an admin.
- Can include pre-written text, empty tables, safety reminders, standard procedures.
- User creates "Entry from template" and fills in the specifics.

**Layer 2: Fill-in Templates**
- A locked structure where only specific fields are editable (text boxes, checkboxes, specific table cells, file placeholders).
- Everything else is read-only. The user cannot accidentally delete protocol steps or safety warnings.
- Designed for compliance/GxP, but the UX pattern is brilliant for standardization.

**Layer 3: Sub-Templates**
- Reusable content blocks that can be inserted into multiple templates or entries.
- "Sub-templates let you maintain consistent blocks of content -- like headers, safety reminders, or shared tables -- across many templates or Notebook entries. By centralizing reusable content, they save time and promote consistency."
- Example use case: A sub-template for "Material Withdrawal" contains an Inventory table for transferring material from a master lot to an aliquot. Any template can embed this sub-template.
- **Table mapping in sub-templates**: Sub-templates can include Result table configurations, ensuring the same structured data capture across different experiment types.

**Template Collections**: Folders that organize templates by experiment type or team. Admins curate collections so scientists can quickly find the right template.

**Best practices from Benchling's official guide**:
- Use sub-templates to break out reusable sections
- Minimize the number of structured tables per entry (performance)
- Use collapsible sections to manage length
- Distinguish between sub-templates, fill-in-only templates, and regular templates
- Consider who is best equipped to translate lab processes into templates

Sources: [Configure Notebook templates](https://help.benchling.com/hc/en-us/articles/39939099777933) | [Template Best Practices](https://help.benchling.com/hc/en-us/articles/15635136914541) | [Behind the build: table mapping in sub-templates](https://www.benchling.com/blog/launching-table-mapping-in-sub-templates-blog) | [Convert a Sub-Template into a Template](https://help.benchling.com/hc/en-us/articles/38394259768205) | [Fill-in templates](https://help.benchling.com/hc/en-us/articles/9684255286797)

### 1.2.5 Results Tables -- Structured Data Capture

Results tables are distinct from regular formatting tables. They are schema-driven:

**Configuration (admin-level)**:
- Define a Result Schema with typed columns: text, number, entity link, dropdown, date, etc.
- Set validation rules: required fields, data type enforcement, dropdown options.
- Configure unit-aware fields (concentration, temperature, volume) with a central Unit Dictionary.

**Usage (scientist-level)**:
- Insert a Results table into any notebook entry via `/results` or the Insert menu.
- Select the appropriate Result Schema.
- Fill in rows. Each row represents one measurement/observation/sample.
- Entity link columns auto-resolve to registered entities (e.g., a plasmid or sample).
- Formulas: SUM, AVERAGE, IF, XLOOKUP -- spreadsheet-style calculations across and within tables.

**Data flow**:
- Results tables capture data in notebook entries.
- Data syncs to Benchling's data warehouse for analytics.
- Results can be queried in Insights dashboards via SQL.
- Results link back to registered entities, closing the loop between experiment and sample.

**AI Data Entry Agent** (new 2024-2025):
- Automates manual data entry in structured tables.
- Reads uploaded files (instrument output, CSVs) and populates Result table cells.
- User reviews and confirms before submission.

Sources: [Capture data with Results](https://help.benchling.com/hc/en-us/articles/39954660101773) | [Standardize data capture with structured tables](https://help.benchling.com/hc/en-us/articles/39940813149709) | [Configure Result schemas](https://help.benchling.com/hc/en-us/articles/39954802087949) | [Data Entry Agent](https://help.benchling.com/hc/en-us/articles/34900709662989)

### 1.2.6 Entity Registration (Registry)

The Registry is Benchling's centralized system for biological entities:

**Schema-based entity types**:
- DNA Sequence (with sequence editor, primer tools, cloning visualization)
- Protein
- Custom Entity (cell lines, supernatants, multi-chain proteins, antibodies)
- Mixtures (media, buffers, formulations with ingredient tracking)
- Oligos

**Schema configuration**:
- Each schema has a unique name and prefix (e.g., `PL-` for plasmids, `CL-` for cell lines).
- Fields are configurable: text, number, dropdown, date, entity link, unit-aware (with Unit Dictionary).
- Fields can be: required, optional, multi-select, parent-link (defining parent-child relationships).
- "Containable Type" setting determines if entities can be stored in physical Inventory containers.

**Entity relationships**:
- Parent-child: A plasmid (parent) can have multiple preparations (children).
- Entity links in schema fields: A cell line can link to the plasmid it was transfected with.
- These relationships form an entity graph that Benchling traverses for lineage tracking.

**Register from Notebook**: Entities can be registered directly from within a notebook entry -- no context switching. This bridges the gap between narrative documentation and structured data.

**Naming conventions**: Auto-generated systematic names ensure consistency (e.g., `PL-0001` for the first registered plasmid).

Sources: [What is the Registry?](https://help.benchling.com/hc/en-us/articles/9684259067917) | [Configure Registry schemas](https://help.benchling.com/hc/en-us/articles/39935326052493) | [Registering Entities (Developer)](https://docs.benchling.com/docs/registering-entities)

### 1.2.7 Inventory

Benchling Inventory mirrors your lab's physical storage:

**Hierarchical locations**: Building > Room > Freezer > Shelf > Drawer > Rack. Each level has a configurable Location Schema with custom fields.

**Containers**: Digital twins of physical vessels (cryovials, tubes, wells). Track:
- Contents (which entity is inside)
- Volume/quantity remaining
- Location (where in the hierarchy)
- Status (active, depleted, discarded)
- Movement history (every transfer logged)

**Boxes and plates**: Grid-based container organization. Boxes are NxM grids where each cell holds one container. Plates mirror 96/384-well plates.

**Lab Manager Dashboard**: Pre-built SQL queries for inventory oversight:
- "How many samples are expiring this week?"
- "Which freezers have available space?"
- "What containers were moved in the last 7 days?"

**Barcode/instrument integration**: Connect barcode scanners, label printers, plate readers, sequencing machines for automated data entry.

Sources: [Create and track samples](https://help.benchling.com/hc/en-us/articles/39943809066637) | [Inventory Best Practices](https://community.benchling.com/benchling-best-practice-guides-14/best-practice-guides-inventory-99) | [Inventory Location Schemas](https://help.benchling.com/hc/en-us/articles/9684264186125) | [Inventory Lab Manager Dashboard Queries](https://help.benchling.com/hc/en-us/articles/25115623443469)

### 1.2.8 Workflows

Benchling Workflows manage multi-step scientific processes:

**Flowchart schemas**: Visual directed graph of nodes (process steps) connected by edges (data flow). Admins configure the workflow topology; scientists execute task instances within it.

**Task lifecycle**: Each task progresses through configurable statuses (Pending > In Progress > Complete). Tasks can be assigned to users, have scheduled dates, and carry custom metadata fields.

**Task groups and requests**: Related tasks can be grouped. External teams can submit requests that spawn workflow task instances.

**Real-time visualization**: A flowchart view shows the status of all tasks across the entire workflow, color-coded by status.

Sources: [Create and execute a Workflow](https://help.benchling.com/hc/en-us/articles/39934550724877) | [R&D Workflow & Process Management](https://www.benchling.com/workflows)

### 1.2.9 Insights (Analytics)

Benchling Insights is a built-in BI tool (Enterprise/Industry plans only):

**Architecture**: SQL queries > Blocks > Dashboards.
- A **Block** is a single query + visualization.
- A **Dashboard** is a collection of blocks.

**Query methods**:
1. **Block templates (no-code)**: Pre-built queries for common patterns.
2. **Custom SQL**: Write PostgreSQL queries against Benchling's data warehouse.
3. **SQL Writer (AI)**: Natural language to SQL. Use `--!` comments: `--! Show me all experiments from last month with results above threshold`.

**Visualization types**: Bar charts, line graphs, scatter plots, heatmaps, pie charts, raw tables. Regression/interpolation models (4PL, linear, quadratic).

**Benchling Analysis** (new 2024): No-code data transformation and charting. Clean, reshape, and visualize datasets without SQL. Curve fitting, dose-response modeling.

Sources: [Benchling Insights](https://www.benchling.com/insights) | [SQL Writer](https://help.benchling.com/hc/en-us/articles/30901318550157) | [Benchling Analysis](https://help.benchling.com/hc/en-us/articles/36096516002317)

### 1.2.10 Compose AI Agent

Benchling's AI agent for notebook entry and template creation:

**How it works**: Users type a natural language prompt in a chat-style side panel and optionally attach files (PDFs, CSVs, images). Compose generates a structured notebook entry or template draft.

**Use cases**:
- Turn a handwritten protocol scan into a structured entry.
- Convert a PDF SOP into a fill-in template.
- Organize experimental data from uploaded instrument files.

**Post-generation editing**: The draft appears in a side panel. Users can edit directly or provide follow-up prompts to refine.

**Critical caveat**: "As with any AI tool, Compose may make mistakes, so it is critical to verify the results."

Sources: [Create entries and templates with the Compose Agent](https://help.benchling.com/hc/en-us/articles/39437880024717) | [AI tools for the modern lab](https://www.benchling.com/blog/ai-tools-for-the-modern-lab) | [Everything released at Benchtalk 2025](https://www.benchling.com/blog/heres-everything-we-released-at-benchtalk-2025)

### 1.2.11 Search and Filtering

**Global search**: Search across all content types (entries, entities, containers, workflows). Accessible from the top bar.

**Quick filters**: Context-sensitive pre-built filters near the search bar. Change based on what you're viewing (entities vs. entries vs. containers).

**Custom filters**: Filter by schema fields, entity type, creator, date range, tags, and even nucleotide sequences.

**Saved searches**: Persist filter combinations as named searches. Share with team. "Shared searches show only results the viewer can access" -- permission-aware.

**AI-assisted search**: Natural language queries that interpret intent.

Sources: [Search for data](https://help.benchling.com/hc/en-us/articles/39947872229005) | [Applying search filters](https://help.benchling.com/hc/en-us/articles/9684226195597)

### 1.2.12 API and Developer Platform

**REST API**: Full CRUD on entries, entities, inventory, workflows, results.
**Python SDK**: Officially supported, auto-generated from OpenAPI spec. Classes and methods for all API resources. Works with user API keys or OAuth app credentials.
**Webhooks**: Real-time event delivery via HTTP or Amazon EventBridge (entity registration, workflow task updates, container transfers).
**Benchling Apps**: Custom applications with unique credentials and permissions, enabling integrations with external tools.

**Key endpoints**: Entries, entities, containers, results, tasks, assay results, runs.

Sources: [Developer Platform Overview](https://docs.benchling.com/docs/developer-platform-overview) | [Getting Started with SDK](https://docs.benchling.com/docs/getting-started-with-the-sdk) | [Common SDK Interactions](https://docs.benchling.com/docs/common-sdk-interactions-and-examples)

---

## 1.3 What Users Love -- Detailed Review Analysis

### From G2 (Benchling rated ~4.3/5):
- "This is a great way to have a collaborative electronic lab notebook among a lab. Easy to share protocols and lab notes."
- "Easy to use, great for everyday notes and protocol design... easy to search for keywords throughout all the notebooks, never lose data."
- "Using Benchling constantly as a molecular biologist has made me a better scientist."

### From Capterra (4.9/5 based on 20 reviews):
- "I honestly love benchling. Its so useful when it comes to cloning and helps visualize the plasmids so easily."
- "The primer creation and alignment tool are my favorite parts. They have been so easy to make! Especially since benchling remembers the primers I make, and logs them by name and location on the plasmid."
- "The user-friendly electronic lab notebook is easy to complete and audit, making it an ideal choice for academic labs planning to adopt an ELN."

### From TrustRadius:
- "The implementation of subtemplates has been highly appreciated... makes writing templates for similar methodologies much easier."
- "Large amounts of data and experiments can be connected across different teams using Benchling's intuitive features."
- Recommendation: "Take the time to learn all that Benchling has to offer."

### Common themes in praise:
1. **Molecular biology tools are best-in-class**: Sequence editing, primer design, cloning visualization. This is Benchling's moat.
2. **Collaboration**: Sharing protocols, tagging colleagues, linking entries.
3. **Searchability**: Full-text search across all notebooks.
4. **Templates**: Admins can curate thoughtful templates that guide scientists.
5. **Cloud-based**: Access from anywhere, no installation.
6. **Auto-save**: Never lose work.

Sources: [G2 Reviews](https://www.g2.com/products/benchling/reviews) | [Capterra Reviews](https://www.capterra.com/p/182464/Benchling/reviews/) | [TrustRadius Reviews](https://www.trustradius.com/products/benchling/reviews) | [Software Advice Reviews](https://www.softwareadvice.com/electronic-lab-notebook/benchling-profile/reviews/)

---

## 1.4 What Users Hate -- Detailed Pain Points

### From G2/Capterra user quotes:
- **File management**: "The worst thing about Benchling by far is the file management. It is tedious to move and duplicate files, challenging to search for files, copying and pasting files is very clunky."
- **Image handling**: "Adding figures/images to the entries takes up a lot of space in the notebook, since text and other images/tables/figures cannot wrap around each other. If you're including many images, your entry will be very long."
- **Performance**: "Sometimes it can be slow, especially when uploading files to the notebook pages."
- **Learning curve**: "It is not intuitive for first time users and takes some practice to learn all the features."
- **Feature instability**: "There are some features we've gotten used to using and rely on, but then they will disappear. We understand Benchling is constantly changing, but some changes come out of nowhere and mess some of our plans up."
- **Permission rigidity**: "Projects shared by other people in the lab only allow viewing, not editing. There should be a tool to easily take a project someone shares and edit it and save it to your own files."

### From broader analysis (Scispot, community forums):
- **Pricing**: "$5,000 to $7,000 per user annually, making it inaccessible for smaller laboratories and startups."
- **Data lock-in**: "Users frequently report 'data lock-in,' finding it difficult to migrate their information to alternative platforms."
- **Implementation complexity**: "The system's complexity often necessitates extensive onboarding and training, particularly challenging for smaller labs with limited IT support."
- **SQL requirement**: "It requires users to understand the data model and be familiar with SQL coding to configure experiment templates" (for advanced features).
- **Federal compliance gap**: "Benchling does not meet Federal security requirements and the vendor has not expressed interest in working toward that goal."

### Benchling's NPS: -16 (54% detractors)
This is a remarkably negative NPS for a market leader, suggesting that while scientists use Benchling because it's the best available, many are frustrated by the complexity vs. what they actually need.

Sources: [G2 Pros and Cons](https://www.g2.com/products/benchling/reviews?qs=pros-and-cons) | [TrustRadius Pros and Cons](https://www.trustradius.com/products/benchling/reviews?qs=pros-and-cons) | [Scispot Benchling Comparison](https://www.scispot.com/blog/labarchives-vs-benchling-vs-scispot)

---

## 1.5 UX Patterns Worth Stealing

| # | Pattern | How Benchling Does It | Flobratory Adaptation | React Component Idea |
|---|---------|----------------------|----------------------|---------------------|
| 1 | **Slash commands** | `/` in any text field opens insert menu | Add `/` menu in protocol/notes fields to insert timestamps, checklists, links to stocks | `<SlashMenu>` component: listens for `/` keypress, shows dropdown overlay with options |
| 2 | **Auto-generated TOC** | Headers + dates auto-create navigable outline | Auto-generate TOC from protocol step headers | `<TableOfContents>` derived from protocol steps array |
| 3 | **Collapsible sections** | Click to expand/collapse content blocks | Make protocol steps, notes, history collapsible | `<CollapsibleSection title="Protocol">` wrapper with toggle state |
| 4 | **Day inserts** | Date markers for multi-day experiments | "Add session" button for multi-day experiments | `<SessionDivider date={date}>` component |
| 5 | **Fill-in templates** | Locked structure + editable fields only | Type-specific templates where type selects visible fields | `typeConfig[type].fields` determines which `<FormField>` components render |
| 6 | **Global Create (+)** | Floating button creates any object | Floating `+` creates new experiment | `<FloatingCreateButton>` fixed bottom-right |
| 7 | **Quick filter pills** | Horizontal chips above content list | Filter pills above experiment list | `<FilterBar>` with `<FilterPill type="type" values={[...]}/>` |
| 8 | **Saved searches** | Named filter combos, shareable | Save filter presets to localStorage | `<SavedFilters>` dropdown reading from `localStorage` |
| 9 | **Inline entity linking** | `@` mention to reference entities | `@` to link Flomington stocks/crosses | `<EntityMention>` overlay triggered by `@` keypress |
| 10 | **Save indicator** | "Saving..." / "Saved" in header | Auto-save with visual feedback | `<SyncStatus>` component: "Saving..." / "Saved 5s ago" / "Offline" |

---

## 1.6 Data Model Insights

1. **Schema-driven entities**: Every entity type has a configurable schema with typed fields, validations, and relationships. Same UI + storage engine handles DNA, antibodies, cell lines, etc. **For Flobratory**: Our `type` field already acts as a mini-schema selector. We should formalize this into a `typeConfig` object that defines which fields are visible/required per type.

2. **Registry + Notebook separation**: The Registry holds the canonical entity. The Notebook holds the narrative. Entries *reference* entities via @-mention or entity link columns. **For Flobratory**: Experiments should *reference* Flomington stocks/crosses (the "Registry") via `sourceId`, not duplicate them. We already do this -- good.

3. **Structured tables within free text**: The hybrid of rich narrative + embedded structured tables is Benchling's most powerful pattern. **For Flobratory**: We could allow embedding simple data tables (trial results, stimulus parameters) within the notes field using Markdown tables or a lightweight table widget.

4. **Results as first-class objects**: Results tables have their own schemas, separate from notebook entries. They bridge the gap between narrative and queryable data. **For Flobratory**: Our planned `experiment_results` table (phase 2) should have a simple schema per experiment type -- not a generic blob.

5. **Entity relationships form a graph**: Parent-child, entity links, lineage tracking. **For Flobratory**: We should support experiment-to-experiment links (related, follow-up, replicate-of) in addition to experiment-to-stock/cross links.

---

## 1.7 Anti-Patterns from Benchling That Flobratory Must Avoid

1. **Feature creep that hurts core UX**: Benchling's -16 NPS suggests that piling on features (Registry, Inventory, Workflows, Insights, AI) has created complexity that frustrates many users. **Lesson**: Flobratory should do 5 things perfectly, not 20 things adequately.

2. **Image handling as an afterthought**: "Photos display one per line" and "text cannot wrap around images" are deal-breakers for a lab tool. **Lesson**: Design image display as a gallery grid from day one, not an afterthought.

3. **File management buried under features**: "The worst thing about Benchling is file management." **Lesson**: Keep file references (raw data paths, Flocroscope links) front and center, not hidden in sub-menus.

4. **Breaking changes without warning**: "Features we rely on disappear." **Lesson**: For a 3-5 person lab, stability > novelty. Never remove a feature without an explicit migration path.

5. **Pricing that excludes small labs**: $5K-7K/user/year is absurd for academic labs. **Lesson**: Flobratory is free (GitHub Pages + Supabase free tier). This is our biggest competitive advantage.

6. **Data lock-in**: Difficult export. **Lesson**: Always support full JSON export. Add PDF export for individual experiments.

---

# 2. RSPACE

## 2.1 Overview

RSpace (ResearchSpace) is an open-source electronic lab notebook designed for academic research environments. As of June 2024, it is fully open-source under AGPL 3.0. RSpace emphasizes interoperability, data portability, and integration with institutional infrastructure. Its philosophy is "connect to what labs already use" rather than "replace everything with our platform."

**Target users**: University research labs, institutional deployments, PIs managing lab groups.
**Company**: ResearchSpace, Edinburgh, UK. Small team, funded by grants and institutional contracts.
**Open source**: https://github.com/rspace-os/rspace-web (Java/Spring backend)

**Pricing model**:
- **Community edition**: Free, cloud-hosted at community.researchspace.com. Anyone can sign up. ([RSpace Editions](https://documentation.researchspace.com/article/8fzrfsbc5e-rspace-editions))
- **Team edition**: ~$120/user/year for private cloud hosting.
- **Enterprise**: ~$200/seat/year + $1,500 installation fee. Self-hosted or managed.
- **Education servers**: Free, no limits for teaching.

**Key documentation**: [Help Center](https://documentation.researchspace.com) | [GitHub](https://github.com/rspace-os) | [API Docs](https://community.researchspace.com/public/apiDocs)

**Key institutional adopters**: Harvard University, UCL, Leiden University.

Sources: [RSpace Pricing](https://www.researchspace.com/pricing) | [2025 Year in Review](https://www.researchspace.com/blog/2025-a-year-to-remember-for-rspace) | [RSpace Open Source](https://www.researchspace.com/blog/research-space-embraces-open-source-to-empower-fair-data-workflows)

---

## 2.2 Key Features -- Screen-by-Screen Walkthrough

### 2.2.1 Workspace and Navigation

RSpace uses a file-system metaphor:

```
+--------------------------------------------------+
| [Home] [Create] [Gallery] [Inventory] [Search]   |
|--------------------------------------------------|
| Workspace                                        |
|  > My Notebooks/                                 |
|    > Lab Notebook 2026/                           |
|      - Entry: Mar 1 - Optostim experiment         |
|      - Entry: Mar 2 - Dissection prep             |
|  > My Folders/                                   |
|    > Shared Protocols/                            |
|    > Images/                                      |
|  > Shared with me/                                |
|    > PI's Group Notebook/                         |
|--------------------------------------------------|
| [Right panel: file info, versions, sharing]      |
+--------------------------------------------------+
```

**Key navigation elements**:
- **Workspace**: The root. Contains your folders, notebooks, and shared content.
- **Notebooks**: Simplified folders that contain only documents (no subfolders). Linear, chronological -- mimicking a physical lab notebook.
- **Folders**: Standard hierarchical folders for non-linear organization.
- **Gallery**: Centralized file store for images, videos, documents, chemical structures. Files uploaded once, referenced across documents.
- **Create button**: New Basic Document, new Structured Document, from Template, from Form, import from Protocols.io, import from Word.

Sources: [The Workspace](https://documentation.researchspace.com/article/bzgr8ea9e3-the-workspace) | [Notebooks](https://documentation.researchspace.com/article/ptqn8pr7xw-notebooks) | [Folders](https://documentation.researchspace.com/article/3s3w0o8g41-folders)

### 2.2.2 Documents -- Basic and Structured

RSpace has two document types:

**Basic Documents**: Free-form rich text. Like a Google Doc or Word document. Supports text, images, tables, embedded files, chemical structures, sketches, annotations. Office365 round-trip editing: edit Word documents within RSpace, changes sync back.

**Structured Documents**: Based on Forms (see below). The Form defines a sequence of typed fields; the document fills them in. Fields can be: Text (rich text), Number, Date, Time, Radio buttons. Text fields are the most flexible -- they serve as containers for any rich content.

**Version history**: Every save creates a new version. No version is ever deleted or overwritten. Full history is always accessible. This is RSpace's strongest data integrity feature.

Sources: [Basic and Structured Documents](https://documentation.researchspace.com/article/6ya3bmhdeq-creating-documents) | [RSpace for Researchers](https://www.researchspace.com/for-researchers)

### 2.2.3 Forms and Templates -- Two-Layer Abstraction

This is RSpace's smartest design pattern:

**Forms** define *structure*:
- A form is a sequence of named, typed fields.
- Field types: Text, Number, Date, Time, Radio buttons.
- Fields can be marked as required.
- Forms are reusable: create one "Optogenetics Experiment" form, use it for every optogenetics experiment.
- Forms can be shared between RSpace servers.

**Templates** define *content*:
- A template is created from a form-based document.
- It has the form's structure PLUS pre-filled content.
- Example: "Standard Optostim Protocol" template has the "Optogenetics" form's fields pre-filled with the lab's standard protocol steps.

**This two-layer system means**:
- The form ("Optogenetics Experiment") defines WHAT to capture.
- The template ("Standard Optostim Protocol") defines HOW to fill it in by default.
- Scientists can create new documents from the form (blank) or the template (pre-filled).

**For Flobratory**: This maps directly to our experiment types. Each type is a "form" defining which fields are visible. Saved protocols are "templates" pre-filling those fields.

Sources: [Forms](https://documentation.researchspace.com/article/rozak8tlwr-forms) | [Templates](https://documentation.researchspace.com/article/wxfk9gf0a0-templates) | [RSpace: forms and templates (blog)](https://researchnotebooks.wordpress.com/2019/10/22/rspace-forms-and-templates/)

### 2.2.4 Gallery -- Centralized File Management

The Gallery is RSpace's answer to Benchling's file management complaints:

- Files are uploaded once and stored centrally.
- Organized automatically by file type (images, multimedia, documents, chemistry, misc).
- Files can be referenced across multiple documents without duplication.
- "Insert > from Gallery" to add the SAME file to any number of documents.
- Search by name or Global ID.
- Right panel shows file metadata + which documents link to this file.

**Key insight**: "Attachments added to documents are added automatically to the gallery and thus become available for use in your other documents. You do not have to upload multiple copies of the same file."

**For Flobratory**: We should store attachment URLs centrally (in Supabase) and allow referencing the same attachment across multiple experiments.

Sources: [The Gallery](https://documentation.researchspace.com/article/sl6mo1i9do-the-gallery) | [Inserting File Attachments](https://documentation.researchspace.com/article/piq66pxpcr-inserting-attachments)

### 2.2.5 Collaboration -- Academic Power Dynamics

RSpace's collaboration model is designed for academic labs with clear PI hierarchy:

**LabGroups**: The PI has visibility over all group members' work by default. Members share within the group easily. The PI can always see what's shared and with whom.

**Collaboration Groups**: Formal inter-lab collaboration. Requires PIs from both labs to approve. This matches the reality of academic inter-lab projects.

**Project Groups**: Ad-hoc sharing between individual users without PI involvement.

**Sharing permissions**: Per document/notebook, Read or Read/Write.

**For Flobratory**: With 3-5 users in one lab, we don't need this complexity. But the principle of "PI sees everything by default" is naturally achieved by our shared Supabase + `owner` field.

Sources: [LabGroups](https://documentation.researchspace.com/article/05aztanmaq-lab-groups-and-group-sharing) | [Collaboration between labs](https://documentation.researchspace.com/article/l72tg5rzze-collaboration-between-labs) | [RSpace for PIs](https://www.researchspace.com/for-pis-and-lab-admins)

### 2.2.6 Integration Ecosystem

RSpace's strategy is "connect to everything":

**Cloud storage**: Dropbox, Google Drive, OneDrive -- access and link files from within documents.
**Institutional filestores**: iRODS, shared drives, dedicated servers.
**Protocols**: Import from Protocols.io.
**Collaboration**: Slack, Microsoft 365 (with round-trip editing).
**Computation**: Galaxy integration for linking documentation to bioinformatics analysis.
**Data management**: DMPTool integration (Data Management Plans).
**Repositories**: Export to Dataverse, Zenodo, Figshare, Dryad. Bundle RSpace documents + external files together for deposit.
**ORCID**: Integrates researcher identity. ORCID ID appears in exports, directory listings, and profile pages. Included in metadata for all repository deposits.

**Repository export is particularly well-designed**: "RSpace enables researchers to send data from their ELN to repositories such as Figshare, Dataverse and DSpace." Open-sourced their Java SDKs for Figshare and Dataverse integration.

Sources: [Integrations](https://www.researchspace.com/integrations) | [Zenodo Integration](https://documentation.researchspace.com/article/8i37k8kjqz-zenodo) | [Dataverse Integration](https://documentation.researchspace.com/article/h14qd5tvjj-dataverse-integration) | [ORCID Integration](https://documentation.researchspace.com/article/yhkbtnj61a-orcid-integration) | [File Store Integration](https://documentation.researchspace.com/article/22ntii8vzc-file-store-integration-for-enterprise)

### 2.2.7 Inventory Module (RSINV)

RSpace Inventory provides:
- **Samples and subsamples** with custom metadata fields.
- **Containers**: Nested hierarchy (list, card, tree, grid, visual views).
- **Visual containers**: Visual representation of storage layouts.
- **CSV import** for bulk data.
- **Global IDs**: RRIDs, IGSNs, or RSpace IDs.
- **ELN integration**: Access inventory from within notebook documents. Decrement sample volumes as used.
- **API access**: Programmatic inventory management.

Sources: [RSpace Inventory](https://www.researchspace.com/inventory) | [Getting Started with Inventory](https://documentation.researchspace.com/article/tffkwcpizj-get-started-with-inventory)

### 2.2.8 Audit Trail and Compliance

- **Audit trail**: Logs actions (Create, Delete, Download, Sign, Witness).
- **Signing**: Mark document as completed and locked. Non-editable but viewable.
- **Witnessing**: Verification by another group member.
- **SHA-256 checksums**: Verify integrity of signed exports.
- **Export formats**: Word, PDF, HTML, XML -- at any granularity.

Sources: [Audit Trail](https://documentation.researchspace.com/article/fsdpd22qpo-view-and-search-the-audit-trail) | [Export Options](https://documentation.researchspace.com/article/25mt56kamf-export-options)

### 2.2.9 API

- **RESTful API**: Search, create, share, export content. Create/edit forms.
- **Languages**: Python, Java, Groovy, Bash client examples.
- **Authentication**: API keys set in user profile.
- **CLI**: Open-source command-line interface.
- **Data model**: Simplified API model: Folders, Notebooks, Documents.

Sources: [API Introduction](https://documentation.researchspace.com/article/v0dxtfvj7u-rspace-api-introduction) | [API Data Model](https://documentation.researchspace.com/article/gvnduz7um5-api-data-model) | [API Tutorial (GitHub)](https://github.com/rspace-os/api-tutorial)

---

## 2.3 What Users Love

- **Academic-friendly pricing**: $120-200/seat/year vs. Benchling's $5K+.
- **Data portability**: Export everything in open formats. No vendor lock-in.
- **Open source**: Full code transparency. Customizable. Community contributions.
- **PI visibility model**: Matches academic lab power structures naturally.
- **Interoperability**: Connects to Dropbox, Slack, Dataverse, Zenodo, Galaxy, Protocols.io.
- **Version history**: Never lose anything. Complete immutable history.
- **Simple metaphor**: Replicates paper notebook experience without overcomplicating.
- **Institutional trust**: Harvard, UCL, Leiden University deployments.
- "Easy to use, yet fully featured" (Mass Innovation Labs review).

Sources: [RSpace for PIs](https://www.researchspace.com/for-pis-and-lab-admins) | [RSpace for Researchers](https://www.researchspace.com/for-researchers) | [Harvard RSpace Guide](https://docs.rc.fas.harvard.edu/kb/rspace/)

---

## 2.4 What Users Hate

- **Less polished UI than Benchling**: Has an academic software feel.
- **Fewer built-in molecular biology tools**: No sequence editor, primer design, or cloning visualization.
- **Smaller user community**: Fewer shared templates and resources.
- **Setup complexity for Enterprise**: Installation fee + server management.
- **Limited native analytics**: No built-in dashboards or BI.
- **Slower iteration speed**: As open-source with a small team, features ship slower than VC-backed competitors.

Sources: [RSpace Reviews (Slashdot)](https://slashdot.org/software/p/RSpace/) | [Berkeley ELN Comparison](https://guides.lib.berkeley.edu/ERN/typesofERNs)

---

## 2.5 UX Patterns Worth Stealing

| # | Pattern | How RSpace Does It | Flobratory Adaptation | React Component Idea |
|---|---------|-------------------|----------------------|---------------------|
| 1 | **Form + Template two-layer** | Forms define structure; templates define content | Experiment types as forms, saved protocols as templates | `typeConfig` + `savedProtocols` in localStorage |
| 2 | **Gallery (centralized files)** | Files stored once, referenced across docs | Store attachment URLs centrally, reuse across experiments | `<AttachmentLibrary>` component with search |
| 3 | **Multiple container views** | List, card, tree, grid, visual | Toggle between card and table views for experiment list | `<ViewToggle mode="cards|table">` |
| 4 | **Version history always accessible** | Every save creates immutable version | Already doing `editHistory` JSONB -- ensure it's always visible | `<EditTimeline entries={editHistory}>` |
| 5 | **Export at any granularity** | Single doc to entire lab's work | Export single experiment as PDF, all as JSON | `<ExportButton format="pdf|json">` |
| 6 | **CSV bulk import** | Quick import for inventory | CSV import for bulk experiment creation | `<CSVImporter fieldMap={...}>` |
| 7 | **Protocols.io import** | Import protocols from protocols.io | "Paste protocol from URL" in protocol field | `<ProtocolImport>` parsing pasted text |
| 8 | **PI oversight by default** | Lab lead sees all work automatically | Natural via shared Supabase | Already achieved |

---

## 2.6 Anti-Patterns from RSpace That Flobratory Must Avoid

1. **Over-reliance on file-system metaphor**: Folders > Notebooks > Documents is familiar but creates nesting overhead. **Lesson**: Flobratory should keep experiments flat with powerful filtering, not nested folders.

2. **Structured documents require Form creation first**: Scientists must create a Form before they can create a Structured Document. **Lesson**: Flobratory's type-specific fields should be automatic -- select "optogenetics" and the right fields appear. No separate form-creation step.

3. **Academic software aesthetic**: Functional but not delightful. **Lesson**: Invest in visual polish. Tailwind makes this easy.

4. **Complex collaboration model**: LabGroups, Collaboration Groups, Project Groups -- three different sharing mechanisms. **Lesson**: With 3-5 users, skip all this. Everyone sees everything.

---

# 3. SCINOTE

## 3.1 Overview

SciNote is an open-source ELN with a distinctive task-based workflow model. Where Benchling is entity-centric and RSpace is document-centric, SciNote is project/task-centric. It organizes work as Projects > Experiments > Tasks, with a visual "canvas" for workflow design.

**Target users**: Life science labs (academic and industry), particularly those needing task tracking and protocol management.
**Company**: BioSistemika USA, LLC.
**Open source**: [GitHub: scinote-eln/scinote-web](https://github.com/scinote-eln/scinote-web) (Ruby on Rails, MPL 2.0 license)
**Claimed users**: 100,000+ scientific professionals in 100+ countries.

**Technical stack** (from source code):
- **Language**: Ruby on Rails 4.2.3 (older version, though likely updated in premium builds)
- **Database**: PostgreSQL 9.4+
- **Frontend**: Bootstrap 3, jQuery
- **Deployment**: Docker containers (web, database, job worker, file storage)
- **Storage**: Local filesystem or cloud (configurable)

**Pricing model**:
- **Free plan**: Available with limited features ([SciNote Open Source](https://www.scinote.net/open-source-code/))
- **Essential**: For managing research (paid, contact for quote)
- **Validated**: For compliance needs
- **Platinum**: For QA
- **Academic plans**: Discounted/free for classroom use

Sources: [SciNote Technical Specifications](https://www.scinote.net/scinotes-technical-specifications/) | [Build & Run (GitHub Wiki)](https://github.com/scinote-eln/scinote-web/wiki/Build-&-run) | [SciNote Premium](https://www.scinote.net/premium/)

---

## 3.2 Key Features -- Screen-by-Screen Walkthrough

### 3.2.1 Three-Tier Hierarchy: Projects > Experiments > Tasks

This is SciNote's most distinctive and influential design choice:

```
+--------------------------------------------------+
| Dashboard                                        |
|  +-- Project: GCaMP7f Imaging                    |
|  |   +-- Experiment: Batch 1 Optostim            |
|  |   |   +-- Task: Prepare flies          [Done] |
|  |   |   +-- Task: Run imaging session    [IP]   |
|  |   |   +-- Task: Analyze z-stacks    [Planned] |
|  |   |                                           |
|  |   +-- Experiment: Batch 2 Controls             |
|  |       +-- Task: Prepare controls      [Done]  |
|  |       +-- Task: Run imaging session [Planned]  |
|  |                                               |
|  +-- Project: Optostim Protocol Dev               |
|      +-- Experiment: Light intensity testing      |
|          +-- Task: 10ms pulse test        [Done]  |
|          +-- Task: 50ms pulse test        [Done]  |
|          +-- Task: 100ms pulse test      [IP]     |
+--------------------------------------------------+
```

**Projects**: Top-level containers. The broadest category of work.
**Experiments**: Sub-containers within projects. Represent a workflow, batch, time period, or process version. Each has a unique, immutable Experiment ID.
**Tasks**: The atomic work unit. ALL data entry happens at the task level. Each task has:
- Title
- Status (Not started, In progress, Done)
- Due date
- Assigned user(s)
- Protocol (with ordered steps)
- Results (text, tables, files)
- Comments
- Linked inventory items
- Unique, immutable Task ID

**Key insight**: This three-tier model maps naturally to how scientists think: "I'm working on the **GCaMP project**, doing the **optostim experiment series**, and today's **task** is to image batch 3."

Sources: [What is SciNote's Structure?](https://knowledgebase.scinote.net/en/knowledge/what-is-scinotes-structure) | [How and where can I enter my data?](https://knowledgebase.scinote.net/en/knowledge/how-and-where-can-i-enter-my-data-in-scinote)

### 3.2.2 Visual Workflow Canvas

Once you create an experiment, you're redirected to a blank canvas:

```
+--------------------------------------------------+
| Experiment: Batch 1 Optostim    [Edit Workflow]  |
|                                                  |
|  [Prepare flies] ---> [Run imaging] ---> [Analyze]|
|     (Done)             (In Progress)    (Planned) |
|                                                  |
| [Table View] [Canvas View]                       |
+--------------------------------------------------+
```

**Canvas view**: Drag-and-drop workflow designer. Tasks are cards/nodes. Draw connections (arrows) between them to show flow/dependencies.

**How to create a workflow**:
1. Click "Edit Workflow" in the top left.
2. Click and hold on one task card.
3. Drag to the task you want to connect to.
4. Release to create a connection arrow.

**Linear and non-linear**: Workflows can be simple sequences (A > B > C) or branching/parallel (A > B, A > C, then B+C > D).

**Table view**: Alternative to canvas. Shows tasks in a traditional sortable list/table.

**Status visualization**: Task cards are color-coded by status on the canvas.

Sources: [How to Create Tasks and Workflows](https://knowledgebase.scinote.net/en/knowledge/how-to-create-tasks-and-workflows) | [How to Edit Workflows](https://knowledgebase.scinote.net/en/knowledge/how-to-edit-workflows) | [Updated experiment canvas view](https://www.scinote.net/blog/updated-experiment-view/) | [Managing Work](https://www.scinote.net/product/managing-work/)

### 3.2.3 Protocol Management -- Detailed

SciNote's protocol system is deeply integrated:

**Protocol steps** within tasks:
- Protocols are structured as ordered, numbered steps.
- Each step can have: description text, file attachments, tables, comments.
- Steps can be marked as completed (checkbox).
- Steps support rich text formatting.

**Protocol repository**:
- **My Protocols**: Private to the user.
- **Team Protocols**: Shared with the team.
- Both support versioning: "Update repository version" (in-place update) or "Copy to Protocol Repository" (create new version).

**Protocols.io integration**:
- Click "Import" > "From Protocols.io".
- Search by keyword. Results sorted alphabetically or by publication date.
- Click "Convert for SciNote" to import. Preview window shows the protocol structured into SciNote steps.
- Import as private or team protocol.

**AI-assisted import** (premium):
- Upload a protocol document (PDF, Word).
- AI parses it into structured SciNote steps.
- User reviews and confirms.

**SciNote Forms** (premium):
- Structured data capture forms with typed fields (text, numeric, date/time, dropdowns, inventory item links).
- Embedded directly in protocol steps -- linking data to specific procedure phases.
- Ensures consistent data capture regardless of who enters data.

Sources: [Protocol & SOP Management](https://www.scinote.net/product/protocol-sop-management/) | [Protocols.io Integration](https://www.scinote.net/blog/scinote-now-integrated-protocols-io/) | [Import Protocol Templates](https://knowledgebase.scinote.net/en/knowledge/can-i-import-protocols-into-scinote) | [Protocol Versioning](https://support.scinote.net/hc/en-us/articles/115001484791) | [SciNote Forms](https://www.scinote.net/blog/scinote-forms-standardize-your-data-capture/) | [AI Import](https://www.scinote.net/blog/import-with-ai/)

### 3.2.4 Inventory Module -- Detailed

**Custom inventories**: Create any number of inventories for different item types.
**Custom columns**: Editable column types include: text, dropdown, file, date, time interval, barcode/QR code, number, URL, email, phone.
**Stock management**: Consumed stocks in experiment tasks are automatically deducted. Low-stock alerts.
**QR codes**: Every inventory item gets a unique QR code. Compatible with most 2D scanners. Supports Zebra and Fluics label printers.
**Linking to tasks**: Items linked to tasks in two modes:
  - **Live view**: Shows current state (quantity, status). Updates in real-time.
  - **Snapshot**: Frozen-in-time record of what was used at experiment time. Critical for reproducibility.
**Sharing**: Inventories can be shared between teams.
**Scanning**: "To record consumption of reagents, you can create a central repository that includes stock, re-order details, SKUs, MSDS documents, recipes, location, lot or batch info."

Sources: [Laboratory Inventory Management](https://www.scinote.net/product/inventory-management/) | [How to Scan Inventory Labels](https://knowledgebase.scinote.net/en/knowledge/how-to-scan-labels) | [Barcodes and Label Printing](https://www.scinote.net/blog/labels-and-barcodes/) | [Connecting inventory items to tasks](https://www.scinote.net/blog/connecting-inventory-items-to-your-tasks/)

### 3.2.5 Project Insights Dashboard

SciNote's dashboard provides four interactive widgets:

1. **Status Overview**: Pie chart showing distribution of experiments/tasks across statuses (Not started, In progress, Done).
2. **Team Workload**: Bar chart showing task distribution among team members. Who has too many tasks? Who's underloaded?
3. **Tasks Due**: Focused view on upcoming and overdue tasks. Calendar-style.
4. **Bottlenecks**: Highlights tasks with no recent activity. Identifies stalled work.

"The structured overview of task statuses and due dates is valuable for ensuring timelines are met and for preparing audits or reports."

Sources: [Project Insights Dashboard](https://www.scinote.net/product/scientific-project-management/) | [New Project Insights Dashboard (blog)](https://www.scinote.net/blog/scinote-new-project-insights-dashboard/)

### 3.2.6 Reporting and Export

**Report generation**:
- Select elements to include: task protocol steps, files, tables, comments, inventories.
- Order results alphabetically or chronologically.
- Include MS Office and PDF attachments as full-page attachments.
- Export formats: HTML (editable in Word), PDF, DOCX, Excel (for inventories).
- Reports do NOT auto-update -- must manually regenerate.

**Full project export**: Premium customers can export an entire project (all attachments, protocols, results) with one click.

**Audit trail**: Time-stamped, uneditable log of all actions. Export as CSV. Filter by record type and time period.

Sources: [How to Export Project Data](https://knowledgebase.scinote.net/en/knowledge/how-to-export-your-projects-data) | [Export All Data](https://www.scinote.net/blog/export-all-your-data/) | [Audit Trail Export](https://knowledgebase.scinote.net/en/knowledge/how-do-i-access-and-export-audit-trail) | [Upgraded Reports](https://www.scinote.net/blog/upgraded-scinote-reports/)

### 3.2.7 Team Management and Collaboration

- **Task assignment**: Assign tasks to specific team members.
- **Due dates and alerts**: Set deadlines, receive notifications when tasks are overdue.
- **Comments and tagging**: Post comments on tasks, @-tag team members.
- **Activity tracking**: Who did what and when.
- **Roles and permissions**: Configurable per team.

Sources: [Collaboration & Team Management](https://www.scinote.net/product/team-management/)

### 3.2.8 API

- **RESTful API**: CRUD on tasks, protocols, samples, results.
- **Bidirectional**: External apps can push data into SciNote and pull data out.
- **Auth**: Bearer token in Authorization header.
- **Documentation**: [scinote-eln.github.io/scinote-api-docs](https://scinote-eln.github.io/scinote-api-docs/)
- **Integrations**: MS Office, ChemAxon Marvin JS, Protocols.io, custom LIMS/ERP connections.
- **Automation example**: "Inventory systems can be automatically parsed and directly transmitted to dedicated systems using Python servers and SciNote's API."

Sources: [Integrations and API](https://www.scinote.net/product/integrations-and-api/) | [API Reference (GitHub)](https://github.com/scinote-eln/scinote-api-docs) | [Automation blog post](https://www.scinote.net/blog/streamlining-workflow-with-scinote-through-automation-and-api-integration/)

---

## 3.3 What Users Love

### From G2:
- "Organized note-keeping format, easy team information sharing, data preservation."
- "The ability to create hyperlinks to other tasks/experiments for easy reference of past work."
- "User-friendly interface with efficient task management features."
- "Ease of use in simple inventory management, quick information access."
- "Responsive customer support team."

### From Capterra:
- "Makes recording lab data easy."
- "Compliance and collaboration features appeal to academic and government laboratories."
- "Traceability and clear project structure for complex research."

### Common themes:
1. **Organization**: The Projects > Experiments > Tasks structure resonates with how scientists work.
2. **Hyperlinks between tasks**: Cross-referencing past work is highly valued.
3. **Inventory simplicity**: Not as complex as Benchling's, but covers basic needs well.
4. **Training resources**: Good onboarding videos and documentation.
5. **Open source core**: No vendor lock-in.

Sources: [G2 Reviews](https://www.g2.com/products/scinote/reviews) | [G2 Pros and Cons](https://www.g2.com/products/scinote/reviews?qs=pros-and-cons) | [Capterra Reviews](https://www.capterra.com/p/156310/sciNote-Electronic-Lab-Notebook/reviews/)

---

## 3.4 What Users Hate

### From G2/Capterra:
- "Limited functionality lacking essential lab management features."
- "Navigation issues with frustrating experience due to zoom/routing limitations."
- "Difficulties locating files between mobile/desktop versions."
- "Cumbersome scrolling."
- "Frequent updates that often don't seem to make substantial improvements, making navigation frustrating."
- "Time-consuming folder navigation."
- "Difficulty copying experiment steps between projects."
- "Problematic drop-down menu searches."
- "Per-user licensing makes it expensive, especially for small enterprises."
- "The system can feel overly structured, which may limit flexibility in certain workflows."
- "SciNote lacks specific lab notebook features, making it less efficient and less preferred over physical notebooks."

### From comparison analysis:
- "Limitations in advanced automation and integrations."
- "Constraints in data analytics and integration options compared to platforms with API-first architectures."

Sources: [G2 Pros and Cons](https://www.g2.com/products/scinote/reviews?qs=pros-and-cons) | [Capterra Reviews](https://www.capterra.com/p/156310/sciNote-Electronic-Lab-Notebook/reviews/) | [SciNote vs Benchling comparison](https://onebrowsing.com/compare/scinote-vs-benchling/)

---

## 3.5 UX Patterns Worth Stealing

| # | Pattern | How SciNote Does It | Flobratory Adaptation | React Component Idea |
|---|---------|-------------------|----------------------|---------------------|
| 1 | **3-tier hierarchy** | Projects > Experiments > Tasks | Add optional "project" or "series" grouping field | `<ProjectFilter>` + `experiment.project` text field |
| 2 | **Task due dates** | Calendar-style date with overdue alerts | Optional `dueDate` for planned experiments | `<DueDatePicker>` with overdue indicator |
| 3 | **Status pie chart** | Dashboard widget | Summary bar: N planned, N in-progress, N complete | `<StatusSummary>` with counts + optional mini SVG pie |
| 4 | **Team workload** | Bar chart: tasks per person | "Experiments by owner" view | `<OwnerBreakdown>` filter preset |
| 5 | **Inventory snapshot vs. live** | Freeze what was used at experiment time | Snapshot source genotype at creation | `sourceGenotype` field on experiment |
| 6 | **Comments thread** | Inline comments per task | Per-experiment comments | `<CommentThread comments={experiment.comments}>` |
| 7 | **Hyperlinks between tasks** | Cross-reference other experiments | Related experiments field | `<RelatedExperiments ids={experiment.related}>` |
| 8 | **Protocol steps as ordered list** | Numbered, checkable, with attachments | Replace protocol textarea with step list | `<ProtocolSteps steps={experiment.protocol}>` |
| 9 | **Workflow canvas** (simplified) | Drag-and-drop flowchart | Experiment timeline/connection view | `<ExperimentTimeline>` (vertical, not canvas) |
| 10 | **Copying experiments** | Duplicate with all content | "Duplicate experiment" button | `duplicateExperiment(id)` function |

---

## 3.6 Anti-Patterns from SciNote That Flobratory Must Avoid

1. **Over-structured hierarchy**: The rigid Projects > Experiments > Tasks hierarchy forces organization even for simple, one-off experiments. **Lesson**: Make the "project/series" grouping optional, not required.

2. **Frequent UI changes that don't add value**: Users complain about changes that "don't seem to make substantial improvements." **Lesson**: Change the UI only when there's a clear user benefit.

3. **File navigation between mobile and desktop**: Inconsistent experiences across devices. **Lesson**: Since we're a single-file React app, ensure it works well on tablets (likely used near the rig) as well as desktop.

4. **Difficulty copying between projects**: Users want to clone experiments easily. **Lesson**: Add a "Duplicate experiment" action from day one.

5. **Drop-down search issues**: "Problematic drop-down menu searches." **Lesson**: Use a proper fuzzy-search input (not just dropdown) for all picker fields.

---

# 4. FEATURE COMPARISON MATRIX

| Feature | Benchling | RSpace | SciNote | Flobratory (Planned) |
|---------|-----------|--------|---------|---------------------|
| **Rich text editing** | Full WYSIWYG + slash commands | WYSIWYG + Office round-trip | Basic rich text in steps | Markdown in notes (Phase 2) |
| **Structured tables** | Schema-driven Result tables | Form fields with typed data | Forms in protocol steps | JSONB protocol steps (Phase 1) |
| **Templates** | 3-layer (entry + fill-in + sub) | 2-layer (form + template) | Protocol templates | Type-specific field configs |
| **Entity registration** | Full Registry with schemas | Basic inventory with custom fields | Custom inventories | Via Flomington cross-link |
| **Inventory** | Hierarchical locations + containers | Samples + containers + visual | Stock + QR + deduction | rawDataPath text field |
| **Workflows** | Flowchart schemas + status lifecycle | N/A | Visual canvas + task status | Simple status field (4 states) |
| **Search** | Global + faceted + saved + AI | Full-text + filters | Full-text + filters | Filter pills + text search |
| **Analytics** | SQL dashboards + no-code charts | N/A | Project Insights (4 widgets) | Status summary bar |
| **AI features** | Compose Agent + Data Entry Agent + SQL Writer | N/A | AI protocol import | N/A (future) |
| **Collaboration** | Sharing + permissions + teams | LabGroups + Collaboration Groups | Teams + roles + comments | Shared Supabase (all see all) |
| **File management** | Inline attachments (weak) | Centralized Gallery (strong) | Inline attachments | URL-based (paths + uploads) |
| **Export** | Limited (data lock-in criticism) | Word, PDF, HTML, XML, repository deposit | HTML, PDF, Excel, CSV audit | JSON + PDF (Phase 2) |
| **API** | REST + Python SDK + webhooks | REST + Python/Java/Groovy | REST + bearer token | Supabase direct (RLS) |
| **Offline** | No | No | No | localStorage-first |
| **Open source** | No | Yes (AGPL 3.0) | Yes (MPL 2.0) | Yes (GitHub Pages) |
| **Pricing** | Free academic; $5K+/user industry | Free community; $120-200/user | Free tier; paid premium | Free (forever) |
| **Mobile** | Web (no native app) | Web + responsive | Native mobile app | Responsive web (tablet focus) |
| **Version history** | Per-entry versions | Per-document, immutable | Audit trail | editHistory JSONB array |
| **Keyboard shortcuts** | Extensive (/, @, Cmd+Z, etc.) | Standard | Standard | Planned (Phase 2) |
| **Protocol management** | Templates + sub-templates | Forms + templates | Versioned protocol repo + Protocols.io | JSONB steps per experiment |
| **Entity linking** | @-mention in text, entity columns | Document links | Hyperlinks between tasks | Related experiments + Flomington links |
| **Compliance** | GxP, 21 CFR Part 11 (paid) | Signing + witnessing | FDA, GLP, GMP (paid) | N/A (academic) |

---

# 5. CROSS-CUTTING SYNTHESIS

## 5.1 Top 10 Features We MUST Have

### 1. Type-Driven Dynamic Forms
**Consensus**: All three tools use some form of type/schema-driven field configuration.
**Implementation for Flobratory**:
```javascript
const typeConfig = {
  optogenetics: {
    fields: ['source', 'protocol', 'notes', 'rawDataPath', 'flocroscopeRef', 'summaryPlots', 'tags'],
    required: ['source', 'protocol'],
    defaultProtocol: null // can link to saved template
  },
  immunostain: {
    fields: ['source', 'protocol', 'antibodies', 'stainProtocol', 'zStackPreview', 'notes', 'tags'],
    required: ['source', 'antibodies'],
    defaultProtocol: null
  },
  // ... etc for each type
};
```
React component: When `type` changes in the editor, re-render only the fields defined in `typeConfig[type].fields`.

### 2. Structured Protocol Steps (Not Just Free Text)
**Consensus**: Benchling uses numbered checkboxes + tables, RSpace uses form fields, SciNote uses ordered steps with attachments. All agree: protocols should be structured, not a single textarea.
**Implementation**:
```javascript
// Change protocol from text to JSONB array:
protocol: [
  { step: 1, text: "Anesthetize flies on CO2 pad", completed: false },
  { step: 2, text: "Select 5 males, 3-5 days old", completed: false },
  { step: 3, text: "Mount in imaging chamber", completed: false },
  { step: 4, text: "Run optostim protocol at 10Hz", completed: false }
]
```
React component:
```
<ProtocolSteps>
  <Step number={1} text="..." completed={false}>
    [checkbox] [editable text] [drag handle] [delete]
  </Step>
  <Step number={2} .../>
  [+ Add step]
</ProtocolSteps>
```

### 3. Rich Notes with Markdown
**Consensus**: All three tools provide rich text. Benchling is the richest; RSpace and SciNote are adequate.
**Implementation**: Use `marked.js` (CDN) to render Markdown. Store raw Markdown in `notes` field. Toggle between edit and preview modes.
```
<NotesEditor>
  [Edit | Preview] tabs
  Edit: <textarea> with Markdown syntax
  Preview: rendered HTML via marked()
</NotesEditor>
```
Support: **bold**, *italic*, `code`, - bullets, ## headers, [links](url), tables (`|---|`).

### 4. Filter Pills + Saved Presets
**Consensus**: All three tools put filters front-and-center above content lists.
**Implementation**:
```
<FilterBar>
  <FilterPill label="Type" options={experimentTypes} multi />
  <FilterPill label="Status" options={statuses} multi />
  <FilterPill label="Owner" options={users} multi />
  <DateRangeFilter />
  <TagFilter tags={allTags} />
  <SavedPresetDropdown presets={savedPresets} />
  [Save current filters]
</FilterBar>
[Active: Type=optogenetics | Status=in-progress]  [x clear all]
```
Store saved presets in localStorage: `{ name: "My active optogenetics", filters: {...} }`.

### 5. Auto-Save with Visual Feedback
**Consensus**: All three tools auto-save. No manual save button.
**Implementation**: Already using Flomington's debounced save pattern. Add UI indicator:
```
<SyncStatus>
  state="saving"   -> "Saving..."  (spinner)
  state="saved"    -> "Saved 5s ago"  (checkmark)
  state="offline"  -> "Offline (cached locally)"  (cloud-off icon)
  state="error"    -> "Sync error"  (warning icon)
</SyncStatus>
```
Position: top-right of editor, near the experiment title.

### 6. Edit History Timeline
**Consensus**: Benchling has per-entry versions, RSpace has immutable version history, SciNote has audit trails. All track who changed what.
**Implementation**: Already planned via `editHistory` JSONB. Display as an expandable timeline:
```
<EditTimeline>
  <Entry who="Flo" when="Mar 2, 14:30" what="Changed status to in-progress" />
  <Entry who="Max" when="Mar 2, 16:15" what="Updated protocol step 3" />
  <Entry who="Flo" when="Mar 3, 09:00" what="Added summary plot" />
</EditTimeline>
```

### 7. Related Experiments (Cross-Linking)
**Consensus**: Benchling uses @-mention, RSpace uses document links, SciNote uses task hyperlinks. All agree: experiments should reference each other.
**Implementation**: Add `relatedExperiments` JSONB field:
```javascript
relatedExperiments: [
  { id: "uuid-1", title: "GCaMP7f batch 1 optostim", relation: "predecessor" },
  { id: "uuid-2", title: "GCaMP7f batch 3 control", relation: "related" }
]
```
Display as clickable chips. Clicking navigates to that experiment.

### 8. Tags with Autocomplete
**Consensus**: All three tools support tagging. Benchling and SciNote have typed/categorized tags; RSpace uses basic tags.
**Implementation**: Already planned with `tags` table. Ensure:
- Autocomplete from shared tag library (sorted by `usageCount`)
- Colored pills on experiment cards
- Filterable in experiment list
- New tags auto-created and saved to `tags` table

### 9. Export Capability
**Consensus**: RSpace is strongest (Word, PDF, HTML, XML, repository deposit). SciNote is adequate. Benchling is weakest (data lock-in criticism).
**Implementation**:
- **Phase 1**: "Export all as JSON" in settings (full data dump).
- **Phase 2**: "Export as PDF" per experiment using `html2pdf.js` (CDN) or `window.print()` with print CSS.
- Include: all fields, protocol steps, images, notes, source info, edit history.

### 10. Image Gallery with Lightbox
**Consensus**: All three handle images, though Benchling is criticized for its image layout.
**Implementation**: Already planned for z-stack preview and summary plots. Ensure:
```
<ImageGallery>
  <ImageCard src={url} caption="Response curve, 10Hz" />
  <ImageCard src={url} caption="Ethogram, fly #3" />
  [+ Add image]
</ImageGallery>
```
Click opens `<Lightbox>` with full-size image, caption, and prev/next navigation.

---

## 5.2 Top 5 Features We Should NOT Copy

### 1. Full Entity Registry with Custom Schemas
Benchling's schema system is powerful but requires admin configuration, SQL knowledge, and ongoing maintenance. Flomington already handles stocks/crosses. We just reference them by ID.

### 2. Visual Workflow Flowcharts
SciNote's canvas and Benchling's flowchart schemas require drag-and-drop UX that's complex to build and complex to use. With 3-5 users doing sequential experiments, a simple status field suffices. If we want to show relationships, a vertical timeline is simpler.

### 3. SQL-Based Dashboard Builder
Benchling Insights requires PostgreSQL knowledge. Our users are bench scientists, not data analysts. A simple status summary bar (N planned, N in-progress, N complete, N abandoned) covers our needs.

### 4. Complex Permission/Sharing Models
Benchling's project sharing, RSpace's LabGroups/Collaboration Groups/Project Groups, SciNote's team roles -- all overkill for 3-5 users in one lab. Everyone sees everything.

### 5. Compliance Features (E-signatures, GxP, 21 CFR Part 11)
These are for pharma/biotech regulatory requirements. An academic Drosophila lab has no need for them. Our edit history provides sufficient accountability.

---

## 5.3 UX Patterns Consensus -- What All Three Tools Agree On

These patterns appear in Benchling AND RSpace AND SciNote:

1. **Persistent navigation** (sidebar or top bar) with core features always accessible.
2. **Cards or tiles** for browsing experiments (not just text lists).
3. **Status badges/pills** with color coding (green=done, yellow=in-progress, gray=planned, red=abandoned).
4. **Filter bar** above content lists with dismissible filter chips.
5. **Auto-save** with no manual save button.
6. **Rich text editing** (at minimum: bold, italic, lists, headers).
7. **Templates/forms** as the primary standardization mechanism.
8. **Tags/labels** for flexible cross-cutting categorization.
9. **Date-based organization** as the primary chronological axis.
10. **Attachments inline** in the document flow (not a separate file manager).
11. **Global search** with real-time results across all content.
12. **Version/edit history** -- changes tracked, nothing permanently lost.
13. **Export** to standard formats (PDF universally needed).
14. **Responsive design** -- works on desktop and tablet.
15. **Undo/redo** (Cmd+Z / Cmd+Y).

---

## 5.4 Unique Innovations from Each Tool

### From Benchling:
- **Slash commands (/)**: Quick-insert structured elements in any text field. Delightful micro-interaction borrowed from Notion/Slack.
- **Structured tables within free text**: The hybrid narrative + data approach. No other ELN does this as well.
- **Sub-templates**: Reusable content blocks that can be embedded across multiple templates. Centralizes shared content.
- **AI Compose Agent**: Turn unstructured input (handwritten notes, PDFs) into structured entries. The future of lab documentation.
- **Data Entry Agent**: AI reads instrument output and populates structured table cells.
- **Unit-aware fields**: Fields that know about concentrations, temperatures, volumes, with a central Unit Dictionary.

### From RSpace:
- **Form + Template two-layer system**: Separates structure from content for maximum reuse.
- **Gallery (centralized file management)**: Upload once, reference everywhere. Solves Benchling's biggest complaint.
- **"Never delete" version history**: Complete immutability of all past document states.
- **Integration-first philosophy**: Connect to what labs already use rather than building everything.
- **ORCID integration**: Links researcher identity to all exports and repository deposits.
- **Repository deposit workflow**: One-click export to Dataverse, Zenodo, Figshare with bundled files and metadata.

### From SciNote:
- **Visual workflow canvas**: Spatial representation of experiment task dependencies. Unique among ELNs.
- **Inventory snapshot vs. live view**: Freeze what was used at experiment time vs. show current state. Critical for reproducibility.
- **Project Insights dashboard widgets**: Simple, actionable operational views (status pie, workload bars, bottlenecks).
- **QR codes per inventory item**: Physical-digital bridge. Every item gets a scannable identity.
- **Protocols.io import with auto-structuring**: Browse, search, and import protocols directly from the community repository.

---

# 6. THE SIMPLICITY ADVANTAGE -- Design Principles for Flobratory

## 6.1 Why Simplicity Wins

### The adoption data is clear

**Over 90% of academic scientists still use paper lab notebooks** despite decades of ELN availability. ([SciNote ELN Perception Study](https://www.scinote.net/blog/electronic-lab-notebook-perception-study/))

The barriers are not about features:
1. **Cost** ($5K+/user for Benchling is laughable for academic budgets)
2. **Learning curve** ("It takes practice to learn all the features" -- every Benchling review)
3. **Rigidity** ("Digital notebooks are more rigid, more complex, less portable, and more difficult to use" -- [Journal of Cheminformatics](https://jcheminf.biomedcentral.com/articles/10.1186/s13321-017-0221-3))
4. **Resistance to change** ("People already had a method that worked and would be unwilling to change it")
5. **Environmental constraints** ("Some lab environments are hostile to technology")

**Benchling's NPS is -16**. More than half their users are detractors. The gold standard ELN makes most scientists unhappy.

Sources: [6 ELN Adoption Barriers](https://www.scisure.com/blog/eln-adoption-barriers) | [Barriers to ELN adoption (Jeltsch)](https://jeltsch.org/barriers_to_ELN_adoption) | [Ten simple rules for implementing ELNs](https://pmc.ncbi.nlm.nih.gov/articles/PMC11189195/)

### What this means for Flobratory

"The best ELN is the one that your scientists will actually use." ([Splice Bio](https://splice-bio.com/best-eln-review-for-your-lab/))

Flobratory's advantage: It is custom-built for ONE specific lab. It doesn't need to serve 10,000 different organizations. It doesn't need compliance. It doesn't need a sales team. It needs to do one thing: **make it faster to record an experiment than to not record it**.

## 6.2 Concrete Design Principles

### Principle 1: "30-Second Experiment Creation"
A scientist should be able to create a new experiment record in 30 seconds or less. This means:
- One click to start (floating + button)
- Type selection auto-configures the form
- Source picker with fuzzy search (not dropdown scrolling)
- Protocol steps pre-fillable from saved templates
- Auto-save from the first keystroke

If recording an experiment takes longer than jotting a note on paper, adoption fails.

### Principle 2: "Zero Training Required"
Every field should be self-explanatory. No onboarding needed beyond "here's the URL and password."
- Placeholder text in every field explains what goes there
- Tooltips on non-obvious controls
- No hidden features -- everything visible or one click away
- Same UX patterns as Flomington (consistency within the suite)

**ELN onboarding data**: "On average, a person needs 1 week (56 hours) to become a proficient user" for tools like SciNote. ([SciNote onboarding](https://email.scinote.net/hubfs/Website%20Download%20PDFs/Every%20Lab%20Is%20Unique%20and%20Your%20ELN%20Solutions%20and%20Onboarding%20Should%20Be%20as%20Well.pdf)) Flobratory should target proficiency in 10 minutes.

### Principle 3: "Offline-First is Not Optional"
Not one of the three competitors (Benchling, RSpace, SciNote) works offline. Scientists frequently work in areas with poor connectivity (imaging rooms, fly rooms, cold rooms). localStorage-first with background Supabase sync is a genuine competitive advantage.

### Principle 4: "Structured Where It Matters, Free Where It Doesn't"
The ELN structured vs. unstructured debate is a false binary. The answer is:
- **Structured**: Source (stock/cross), type, status, date, owner, fly counts, antibodies, raw data path. These MUST be queryable fields.
- **Free-form**: Protocol details, notes, observations. These should support Markdown but not force rigid structure.

"Unstructured data within the ELN is not easy to search or analyze. Yet observations and ideas don't always fit neatly into a predefined template." ([IDBS](https://www.idbs.com/what-is-an-eln/))

**Our solution**: Structured metadata (type, status, source, tags) + structured protocol steps (JSONB array) + free-form notes (Markdown). Three layers of decreasing structure.

### Principle 5: "Data Portability is Trust"
Scientists don't trust tools they can't leave. Benchling's biggest complaint is data lock-in. RSpace's biggest selling point is export to open formats.
- **Always**: Full JSON export of all data.
- **Phase 2**: PDF export of individual experiments.
- **Architecture**: Data lives in Supabase (PostgreSQL) + localStorage. Standard, portable, no proprietary formats.

### Principle 6: "The Lab Comes First, the Software Second"
From UX research on scientific software: "Scientific tools often prioritize technical functionality, creating barriers to adoption and workflow integration." ([ACM PASC 2025](https://dl.acm.org/doi/10.1145/3732775.3733576))

Flobratory should fit INTO the lab's existing workflow, not demand the workflow change. This means:
- Deep links to/from Flomington (existing tool)
- Raw data path references to the LMB server (existing infrastructure)
- Flocroscope session links (existing tool)
- Same user list, same password, same visual language as Flomington

---

# 7. ADOPTION STRATEGY: Getting 3-5 People to Use This Daily

## 7.1 Research on ELN Adoption in Small Labs

"Start with a single, meaningful use case: something high-friction but high-impact." ([Scisure](https://www.scisure.com/blog/eln-adoption-barriers))

"Choose one person from your team who will be your internal ELN specialist (Super user) -- an organized, dedicated, tech savvy and enthusiastic member of your team who will be ready to help the others." ([SciNote](https://www.scinote.net/blog/eln-adoption-issues/))

"Buy-in to the proposed changes is absolutely required. Resistance most often stems from comfort with the current system, regardless of its flaws." ([SciNote](https://www.scinote.net/blog/overcoming-common-challenges-in-eln-implementation/))

"Through a 2-3 week period of working with support teams, your team will be largely up to speed. By the 4th week, your team will be confident. On average, a person needs 1 week (56 hours) to become a proficient user." ([SciNote/LabManager](https://www.labmanager.com/every-lab-is-unique-your-eln-solutions-and-onboarding-should-be-as-well-29151))

## 7.2 Flobratory-Specific Adoption Plan

### Phase 0: Seed (Before Launch)
- Load 6-8 demo experiments covering each type with realistic data.
- Ensure the app looks like a living tool, not an empty shell.
- Make it visually appealing (grainient background, Tailwind polish).

### Phase 1: Single Use Case (Week 1)
- **Identify the highest-friction activity**: Which experiment type is most commonly run and most often poorly documented?
- Start with that ONE type. Ask one or two people to record their next experiment in Flobratory instead of (or in addition to) paper.
- The bar: "Did recording this experiment in Flobratory take less than 5 minutes?"

### Phase 2: Team Adoption (Weeks 2-3)
- Once the first users are comfortable, demonstrate the value: "Look, I can search for all optogenetics experiments from last month and see exactly which flies were used."
- Add the second and third most common experiment types.
- Enable cross-referencing: "This experiment is a follow-up to that one."

### Phase 3: Full Integration (Weeks 4+)
- Enable Flomington cross-links.
- Wire up Flocroscope references.
- Make it the default: "Every experiment session gets a Flobratory entry."
- The ultimate test: someone asks "what flies did we use for that experiment last month?" and the answer comes from Flobratory in under 10 seconds.

### Key Adoption Tactics
1. **Paper + digital in parallel**: "Testing the ELN in parallel with a physical lab notebook can prevent data loss and determine the extent to which real workflows can be implemented." ([NIH ELN Best Practices](https://oir.nih.gov/system/files/media/file/2024-07/best_practices-keeping_eln-trainee_0.pdf))
2. **Champion user**: One person (probably Flo) drives adoption.
3. **Visible value early**: The filter/search system should show its value within the first week.
4. **No punishment for non-use**: If someone forgets to log an experiment, a gentle reminder, not a process mandate.
5. **Iterate based on feedback**: If a field is always left empty, consider removing it or making it auto-filled.

---

# 8. SPECIFIC RECOMMENDATIONS FOR FLOBRATORY

## 8.1 Priority 1 -- Core (Implement in Initial Build)

### R1. Type-Driven Dynamic Forms
When user selects experiment type, the editor dynamically shows/hides sections.
```javascript
// typeConfig.js
const TYPE_CONFIGS = {
  optogenetics: {
    label: 'Optogenetics',
    icon: '...',
    sections: ['source', 'protocol', 'notes', 'rawDataPath', 'flocroscopeRef', 'summaryPlots', 'tags'],
    requiredFields: ['sourceId', 'protocol'],
  },
  immunostain: {
    label: 'Immunostain',
    icon: '...',
    sections: ['source', 'protocol', 'stainProtocol', 'antibodies', 'zStackPreview', 'notes', 'tags'],
    requiredFields: ['sourceId', 'antibodies'],
  },
  // ...
};
```

### R2. Structured Protocol Steps
Replace single `protocol` textarea with ordered steps.
- **Data model change**: `protocol` from `text` to `jsonb` -- array of `{ step, text, completed }`.
- **UI**: Numbered list with checkboxes. "Add step" button. Drag to reorder (nice-to-have).
- **Saved templates**: Users can save a set of steps as a named template (in localStorage).

### R3. Filter Pills on Experiment List
Horizontal bar above card grid: Type (multi-select), Status (multi-select), Owner (multi-select), Date range, Tags.
- Active filters as dismissible chips.
- URL query params for shareable filtered views: `?type=optogenetics&status=in-progress`.

### R4. Auto-Save Indicator
Visual feedback near the title: "Saving..." | "Saved Ns ago" | "Offline (cached)" | "Sync error".

### R5. Related Experiments
`relatedExperiments` JSONB field. Display as clickable chips. Picker: search existing experiments by title.

### R6. Snapshot Source Genotype
When linking to a Flomington stock/cross, snapshot the full genotype string into `sourceGenotype`. Ensures reproducibility even if Flomington data changes later.

## 8.2 Priority 2 -- Polish (Implement After Core)

### R7. Export as PDF
Generate clean PDF of a single experiment. Use `html2pdf.js` (CDN). Include all fields, steps, images, source info, history.

### R8. Saved Filter Presets
Save named filter combos to localStorage. Quick-access dropdown.

### R9. Status Dashboard Widget
Compact summary bar above experiment list: `4 planned | 3 in-progress | 12 complete | 1 abandoned`.
Optional mini SVG pie chart (pure CSS/SVG, no charting library).

### R10. Markdown in Notes
Use `marked.js` (CDN) to render Markdown. Edit/Preview toggle.

### R11. Table/Card View Toggle
Switch between card view (visual) and compact table view (sortable columns) for the experiment list.

### R12. Comments Thread
`comments` JSONB array: `[{ user, text, timestamp }]`. Simple inline thread below experiment editor.

### R13. Duplicate Experiment
"Duplicate" button on any experiment. Copies all fields except id, date, status (set to "planned"), editHistory.

## 8.3 Priority 3 -- Future (Consider for Later Phases)

### R14. Project/Series Grouping
Optional `project` text field. Autocomplete from existing values. Filter by project.

### R15. Due Date and Overdue Indicators
Optional `dueDate` field. Visual indicator on cards for overdue planned experiments.

### R16. Slash Commands
Type `/` in protocol/notes to insert: timestamp, checklist, link to Flomington entity, table.

### R17. Experiment Timeline View
Vertical timeline showing all experiments chronologically. Lines connecting related experiments.

### R18. CSV Bulk Import
Import multiple experiments from CSV for historical data entry.

### R19. Multi-Session Experiments
"Add session" button that inserts a date divider and new notes section within one experiment. Inspired by Benchling's day inserts.

### R20. Protocol Template Library
Save/load protocol step templates per experiment type. Stored in localStorage, synced via Supabase.

---

# 9. APPENDIX: Complete Source URLs

## Benchling
- Product: https://www.benchling.com
- Notebook: https://www.benchling.com/notebook
- Help Center: https://help.benchling.com
- Developer Platform: https://docs.benchling.com
- Academic Plan: https://www.benchling.com/academic
- Pricing: https://www.benchling.com/pricing
- Demos: https://www.benchling.com/demos
- Content Library: https://www.benchling.com/content-library
- Reviews (G2): https://www.g2.com/products/benchling/reviews
- Pros and Cons (G2): https://www.g2.com/products/benchling/reviews?qs=pros-and-cons
- Reviews (Capterra): https://www.capterra.com/p/182464/Benchling/reviews/
- Reviews (TrustRadius): https://www.trustradius.com/products/benchling/reviews
- Pros and Cons (TrustRadius): https://www.trustradius.com/products/benchling/reviews?qs=pros-and-cons
- Reviews (Software Advice): https://www.softwareadvice.com/electronic-lab-notebook/benchling-profile/reviews/
- Notebook Guide: https://www.benchling.com/blog/notebook-guide
- Tips and Tricks: https://www.benchling.com/blog/tips-and-tricks-for-the-benchling-notebook
- Template Best Practices: https://help.benchling.com/hc/en-us/articles/15635136914541
- Template Configuration: https://help.benchling.com/hc/en-us/articles/39939099777933
- Fill-in Templates: https://help.benchling.com/hc/en-us/articles/9684255286797
- Sub-template Table Mapping: https://www.benchling.com/blog/launching-table-mapping-in-sub-templates-blog
- Keyboard Shortcuts: https://help.benchling.com/hc/en-us/articles/9684260570381
- Admin Keyboard Shortcuts (Medium): https://medium.com/benchling-bistro/power-tool-for-busy-benchling-admins-and-devs-03c8035e6e43
- Structured Tables: https://help.benchling.com/hc/en-us/articles/39940813149709
- Result Schemas: https://help.benchling.com/hc/en-us/articles/39954802087949
- Results: https://help.benchling.com/hc/en-us/articles/39954660101773
- Data Entry Agent: https://help.benchling.com/hc/en-us/articles/34900709662989
- Compose Agent: https://help.benchling.com/hc/en-us/articles/39437880024717
- Registry: https://help.benchling.com/hc/en-us/articles/9684259067917
- Registry Schemas: https://help.benchling.com/hc/en-us/articles/39935326052493
- Inventory: https://help.benchling.com/hc/en-us/articles/39943809066637
- Inventory Best Practices: https://community.benchling.com/benchling-best-practice-guides-14/best-practice-guides-inventory-99
- Inventory Locations: https://help.benchling.com/hc/en-us/articles/9684264186125
- Inventory Lab Manager Queries: https://help.benchling.com/hc/en-us/articles/25115623443469
- Workflows: https://help.benchling.com/hc/en-us/articles/39934550724877
- Insights: https://www.benchling.com/insights
- SQL Writer: https://help.benchling.com/hc/en-us/articles/30901318550157
- Benchling Analysis: https://help.benchling.com/hc/en-us/articles/36096516002317
- Search: https://help.benchling.com/hc/en-us/articles/39947872229005
- Saved Searches: https://help.benchling.com/hc/en-us/articles/9684226195597
- Developer Overview: https://docs.benchling.com/docs/developer-platform-overview
- SDK Getting Started: https://docs.benchling.com/docs/getting-started-with-the-sdk
- SDK Examples: https://docs.benchling.com/docs/common-sdk-interactions-and-examples
- Schemas (Developer): https://docs.benchling.com/docs/schemas
- Registering Entities (Developer): https://docs.benchling.com/docs/registering-entities
- Benchtalk 2025: https://www.benchling.com/blog/heres-everything-we-released-at-benchtalk-2025
- 2024 Year in Review: https://www.benchling.com/blog/2024-year-in-review
- Pricing Guide (Scispot): https://www.scispot.com/blog/the-complete-guide-to-benchling-pricing-plans-costs-and-alternatives-for-biotech-research
- Benchling vs alternatives (Scispot): https://www.scispot.com/blog/labarchives-vs-benchling-vs-scispot

## RSpace
- Product: https://www.researchspace.com
- Features: https://www.researchspace.com/features
- Help Center: https://documentation.researchspace.com
- GitHub: https://github.com/rspace-os
- GitHub (main repo): https://github.com/rspace-os/rspace-web
- API Tutorial: https://github.com/rspace-os/api-tutorial
- Pricing: https://www.researchspace.com/pricing
- Community Edition: https://www.researchspace.com/community
- Editions: https://documentation.researchspace.com/article/8fzrfsbc5e-rspace-editions
- Integrations: https://www.researchspace.com/integrations
- Inventory: https://www.researchspace.com/inventory
- For PIs: https://www.researchspace.com/for-pis-and-lab-admins
- For Researchers: https://www.researchspace.com/for-researchers
- API Introduction: https://documentation.researchspace.com/article/v0dxtfvj7u-rspace-api-introduction
- API Data Model: https://documentation.researchspace.com/article/gvnduz7um5-api-data-model
- API Docs (Swagger): https://community.researchspace.com/public/apiDocs
- Workspace: https://documentation.researchspace.com/article/bzgr8ea9e3-the-workspace
- Notebooks: https://documentation.researchspace.com/article/ptqn8pr7xw-notebooks
- Folders: https://documentation.researchspace.com/article/3s3w0o8g41-folders
- Documents: https://documentation.researchspace.com/article/6ya3bmhdeq-creating-documents
- Forms: https://documentation.researchspace.com/article/rozak8tlwr-forms
- Templates: https://documentation.researchspace.com/article/wxfk9gf0a0-templates
- Gallery: https://documentation.researchspace.com/article/sl6mo1i9do-the-gallery
- Attachments: https://documentation.researchspace.com/article/piq66pxpcr-inserting-attachments
- LabGroups: https://documentation.researchspace.com/article/05aztanmaq-lab-groups-and-group-sharing
- Collaboration: https://documentation.researchspace.com/article/l72tg5rzze-collaboration-between-labs
- Sharing: https://documentation.researchspace.com/article/opwahs2j07-share-content-documents-folders-notebooks
- ORCID: https://documentation.researchspace.com/article/yhkbtnj61a-orcid-integration
- Zenodo: https://documentation.researchspace.com/article/8i37k8kjqz-zenodo
- Dataverse: https://documentation.researchspace.com/article/h14qd5tvjj-dataverse-integration
- DMPTool: https://documentation.researchspace.com/l/en/article/o0wlhlgxnr-dmptool-integration
- File Store: https://documentation.researchspace.com/article/22ntii8vzc-file-store-integration-for-enterprise
- Export Options: https://documentation.researchspace.com/article/25mt56kamf-export-options
- Audit Trail: https://documentation.researchspace.com/article/fsdpd22qpo-view-and-search-the-audit-trail
- Open Source announcement: https://www.researchspace.com/blog/research-space-embraces-open-source-to-empower-fair-data-workflows
- 2025 Year in Review: https://www.researchspace.com/blog/2025-a-year-to-remember-for-rspace
- Forms and Templates blog: https://researchnotebooks.wordpress.com/2019/10/22/rspace-forms-and-templates/
- Harvard RSpace Guide: https://docs.rc.fas.harvard.edu/kb/rspace/
- Harvard Library Guide: https://guides.library.harvard.edu/rspace-guide
- Galaxy Integration: https://www.researchspace.com/blog/rspace-galaxy-filesource-integration

## SciNote
- Product: https://www.scinote.net
- Features: https://www.scinote.net/product/
- GitHub: https://github.com/scinote-eln/scinote-web
- GitHub (org): https://github.com/scinote-eln
- Open Source: https://www.scinote.net/open-source-code/
- Technical Specifications: https://www.scinote.net/scinotes-technical-specifications/
- Build & Run Wiki: https://github.com/scinote-eln/scinote-web/wiki/Build-&-run
- Pricing: https://www.scinote.net/premium/
- Academic Plans: https://www.scinote.net/premium/academia/
- Knowledge Base: https://knowledgebase.scinote.net
- API Reference: https://scinote-eln.github.io/scinote-api-docs/
- API Docs (GitHub): https://github.com/scinote-eln/scinote-api-docs
- Structure Guide: https://knowledgebase.scinote.net/en/knowledge/what-is-scinotes-structure
- Data Entry Guide: https://knowledgebase.scinote.net/en/knowledge/how-and-where-can-i-enter-my-data-in-scinote
- Create Tasks/Workflows: https://knowledgebase.scinote.net/en/knowledge/how-to-create-tasks-and-workflows
- Edit Workflows: https://knowledgebase.scinote.net/en/knowledge/how-to-edit-workflows
- Copy Experiments: https://knowledgebase.scinote.net/en/knowledge/how-to-make-a-copy-of-an-experiment
- Protocol Management: https://www.scinote.net/product/protocol-sop-management/
- Protocol Versioning: https://support.scinote.net/hc/en-us/articles/115001484791
- Protocols.io Integration: https://www.scinote.net/blog/scinote-now-integrated-protocols-io/
- Protocols.io Blog: https://www.scinote.net/blog/protocols-io-integration/
- Import Protocols: https://knowledgebase.scinote.net/en/knowledge/can-i-import-protocols-into-scinote
- AI Import: https://www.scinote.net/blog/import-with-ai/
- Inventory Management: https://www.scinote.net/product/inventory-management/
- Scanning Labels: https://knowledgebase.scinote.net/en/knowledge/how-to-scan-labels
- Barcodes/Labels: https://www.scinote.net/blog/labels-and-barcodes/
- Inventory Items to Tasks: https://www.scinote.net/blog/connecting-inventory-items-to-your-tasks/
- SciNote Forms: https://www.scinote.net/blog/scinote-forms-standardize-your-data-capture/
- Managing Work: https://www.scinote.net/product/managing-work/
- Canvas View Update: https://www.scinote.net/blog/updated-experiment-view/
- Project Insights: https://www.scinote.net/product/scientific-project-management/
- Insights Dashboard Blog: https://www.scinote.net/blog/scinote-new-project-insights-dashboard/
- Export Data: https://knowledgebase.scinote.net/en/knowledge/how-to-export-your-projects-data
- Export All Data Blog: https://www.scinote.net/blog/export-all-your-data/
- Audit Trail: https://knowledgebase.scinote.net/en/knowledge/how-do-i-access-and-export-audit-trail
- Upgraded Reports: https://www.scinote.net/blog/upgraded-scinote-reports/
- Team Management: https://www.scinote.net/product/team-management/
- Integrations: https://www.scinote.net/product/integrations-and-api/
- API Automation: https://www.scinote.net/blog/streamlining-workflow-with-scinote-through-automation-and-api-integration/
- Tutorials: https://www.scinote.net/tutorials/
- Reviews (G2): https://www.g2.com/products/scinote/reviews
- Pros and Cons (G2): https://www.g2.com/products/scinote/reviews?qs=pros-and-cons
- Reviews (Capterra): https://www.capterra.com/p/156310/sciNote-Electronic-Lab-Notebook/reviews/
- SciNote vs Benchling (G2): https://www.g2.com/compare/benchling-vs-scinote
- SciNote vs Benchling (detailed): https://onebrowsing.com/compare/scinote-vs-benchling/
- SciNote vs Benchling (Capterra): https://www.capterra.com/compare/156310-182464/sciNote-Electronic-Lab-Notebook-vs-Benchling
- 2025 Release Notes: https://www.scinote.net/release-notes/2025-release-notes/
- ELN Adoption Issues: https://www.scinote.net/blog/eln-adoption-issues/
- ELN Implementation Challenges: https://www.scinote.net/blog/overcoming-common-challenges-in-eln-implementation/
- ELN Perception Study: https://www.scinote.net/blog/electronic-lab-notebook-perception-study/

## General ELN Resources
- NIH ELN Best Practices: https://oir.nih.gov/system/files/media/file/2024-07/best_practices-keeping_eln-trainee_0.pdf
- Ten Simple Rules for ELNs (PMC): https://pmc.ncbi.nlm.nih.gov/articles/PMC11189195/
- ELN Market Report (FMI): https://www.futuremarketinsights.com/reports/electronic-lab-notebook-eln-market
- ELN Market Report (Grand View): https://www.grandviewresearch.com/industry-analysis/electronic-lab-notebook-eln-market
- Institution-wide ELN Implementation (PMC): https://pmc.ncbi.nlm.nih.gov/articles/PMC9014952/
- ELN Adoption in Clinical Research (ACRP): https://acrpnet.org/2022/10/18/electronic-lab-notebook-adoption-in-clinical-research-5-strategies-for-success
- ELN Adoption Barriers (Scisure): https://www.scisure.com/blog/eln-adoption-barriers
- Barriers to ELN Adoption (Jeltsch): https://jeltsch.org/barriers_to_ELN_adoption
- ELN Adoption (Revvity): https://revvitysignals.com/blog/how-overcome-barriers-eln-adoption
- Structured vs Unstructured Data (Journal of Cheminformatics): https://jcheminf.biomedcentral.com/articles/10.1186/s13321-017-0221-3
- LabIMotion Standardization (PMC): https://pmc.ncbi.nlm.nih.gov/articles/PMC12080067/
- UX in Scientific Software (ACM PASC): https://dl.acm.org/doi/10.1145/3732775.3733576
- Berkeley ELN Types Guide: https://guides.lib.berkeley.edu/ERN/typesofERNs
- Harvard ELN Guide: https://datamanagement.hms.harvard.edu/collect-analyze/electronic-lab-notebooks
- ELN Breakdown (Mantle Bio): https://blog.mantlebio.com/p/eln-breakdown-scale-scope-and-science
- Best ELN Review (Splice Bio): https://splice-bio.com/best-eln-review-for-your-lab/
- Best ELN 2025 (Sapio): https://www.sapiosciences.com/blog/best-electronic-lab-notebook/
- Best ELN Software (Research.com): https://research.com/software/best-eln-software
- Top ELN Vendors (Scispot): https://www.scispot.com/blog/top-eln-vendors-based-on-real-user-reviews
- ELN Comparison (GitHub/Labii): https://github.com/Labii/comparison-of-best-electronic-lab-notebook
- ELN Best Practices (Sapio): https://www.sapiosciences.com/blog/eln-best-practices/
- Every Lab Is Unique (LabManager): https://www.labmanager.com/every-lab-is-unique-your-eln-solutions-and-onboarding-should-be-as-well-29151
- Digital Lab Transformation (Scisure): https://www.scisure.com/blog/digital-lab-transformation-done-right
- Ingenza ELN Case Study (SciNote): https://www.scinote.net/blog/ingenza-case-study/
- ELN Review Criteria (Benchling Bistro): https://medium.com/benchling-bistro/effective-eln-review-criteria-33dc54a6e974
- What is ELN (IDBS): https://www.idbs.com/what-is-an-eln/
- eLabFTW (free open-source ELN): https://www.elabftw.net/
- ResearchGate ELN Discussion: https://www.researchgate.net/post/What_Electronic_Lab_Notebook_ELN_do_you_recommend
