# Competitive Analysis: Notion, Asana, Monday.com for Lab Experiment Management

> **Purpose**: Extract every good idea from project management tools that academic labs actually use, and distill them into actionable features for Flobratory -- a fly lab experiment lifecycle manager.
>
> **Date**: March 3, 2026
> **Revision**: 2.0 (expanded)

---

## Table of Contents

1. [Notion for Labs](#1-notion-for-labs)
2. [Asana for Research](#2-asana-for-research)
3. [Monday.com for Research](#3-mondaycom-for-research)
4. [Cross-Cutting Synthesis](#4-cross-cutting-synthesis)
5. [Feature Comparison Matrix](#5-feature-comparison-matrix)
6. [Detailed View Wireframes](#6-detailed-view-wireframes)
7. [Experiment Creation Form Design](#7-experiment-creation-form-design)
8. [Status Visualization Components](#8-status-visualization-components)
9. [Color System Specification](#9-color-system-specification)
10. [React Component Specifications](#10-react-component-specifications)
11. [Automation Rules Specification](#11-automation-rules-specification)
12. [Notion Template Structures Mapped to Flobratory](#12-notion-template-structures-mapped-to-flobratory)
13. [User Adoption Strategy](#13-user-adoption-strategy)
14. [Top 15 Features to Steal](#14-top-15-features-to-steal)
15. [Appendix: All Sources](#15-appendix-all-sources)

---

## 1. Notion for Labs

### 1.1 Overview

Notion is a free-tier cloud-based workspace that combines documents, databases, and project management in a single tool. It has become the de facto "lab notebook" for a significant number of academic labs -- particularly PhD students, postdocs, and small research groups -- because it is:

- **Free for education** (Notion for Education plan gives unlimited blocks to students and faculty)
- **Extremely flexible** -- you build your own system from primitives (databases, pages, blocks)
- **Low barrier** -- no IT department needed, anyone can sign up and start
- **Visual and modern** -- clean UI that feels more like a personal tool than enterprise software
- **Collaborative** -- real-time editing, comments, and sharing

Notion is not a purpose-built electronic lab notebook (ELN). It lacks compliance features (audit trails, electronic signatures, 21 CFR Part 11), version locking, and scientific data integrations. But for small academic labs that don't need regulatory compliance, it offers a compelling "80% solution" at zero cost.

A Nature article titled "Why I use Notion to organize my PhD research" captured the sentiment: Notion's flexibility lets researchers build exactly the system they need without being constrained by rigid templates. The author noted that Notion replaced paper notebooks, spreadsheets, and to-do apps in a single workspace.

**Sources**:
- [Notion for research and research groups - Paperpile](https://paperpile.com/blog/notion-research-groups/)
- [How to Use Notion as a Research Lab Notebook - She Sciences](https://shesciences.com/how-to-use-notion-as-a-research-lab-notebook/)
- [Tools for Scientist Workflows Part 5: Notion - AstroBetter](https://www.astrobetter.com/blog/2024/02/19/tools-for-scientist-workflows-part-5-notion-project-management/)
- [Why I use Notion to organize my PhD research - Nature](https://www.nature.com/articles/d41586-023-03323-9)

### 1.2 How Labs Actually Use It

#### She Sciences Research Lab Notebook Template ($9)
One of the most popular lab Notion templates, built by a PhD student. The template includes:

- **Homepage** with daily and weekly experiment/task trackers
- **Daily Lab Notebook database** -- each entry is a day's work, with properties for date, project, linked tasks, and a free-text body for notes
- **Research Projects Tasks and Experiments database** -- every task/experiment gets properties for: project, goals, due date, status. Tasks within one week auto-populate a "This Week's Tasks" filtered view
- **Protocols database** -- each protocol is a page with methodology, notes, and relation links to lab notebook entries
- **Literature Review database** -- properties guide reading (relevance score, read status, key findings), with file upload space and relation links to protocols and notebook entries
- **Views**: by project, by status, calendar view

The "Tasks and Experiments" property allows you to link to the associated tasks you created in the Research Projects Tasks and Experiments database, and in this column, you can link to multiple tasks and experiments in case you do multiple experiments in one day.

**Key pattern**: Everything links together via Notion's Relation property. You can reference experiments from protocols, protocols from notebook entries, and literature from protocols. This creates a web of connected knowledge, not just a flat list.

**Source**: [She Sciences Blog](https://shesciences.com/how-to-use-notion-as-a-research-lab-notebook/), [Gumroad Template](https://shesciencesblog.gumroad.com/l/researchlabnotebooknotiontemplate)

#### AstroBetter Scientist Workflow (Julio Morales, PhD Student, Astronomy, NMSU)
A free Notion template for astronomy researchers featuring:

- **Projects database** -- core hub with: title, GitHub link, authorship, priority, progress percentage, status (Active/Paused/Complete/Idea)
- **Research Diary database** -- daily logs linked to one or more projects. Entry types: code, problems, resolutions, ideas, methods. This is the most interesting pattern -- a *typed journal* rather than a flat text diary
- **Action Items** -- linked to a calendar database, connecting tasks to specific projects. Action item completion feeds back into project progress calculations, generating progress bars
- **Progress calculations** -- Notion formulas that calculate completion percentage from linked action items, displayed as a visual progress bar on the project card

**Key pattern**: The research diary as a *typed, categorized log* (not just "dear diary") is a powerful idea. Entries tagged as "problem" vs "resolution" vs "idea" create a searchable, filterable record of the research process.

**Source**: [AstroBetter Blog](https://www.astrobetter.com/blog/2024/02/19/tools-for-scientist-workflows-part-5-notion-project-management/)

#### PhD Essentials Notion Template (Lily May Toomey)
Downloaded by over 100,000 PhD students. Includes sub-pages for:
- Meeting notes, literature notes, thesis figures
- Research protocols, experiments, and papers
- Contacts CRM and career opportunities

The lab notebook portion is designed for creating daily entries like you would in a paper-and-pen lab notebook. Each entry lets you link to other databases and fill in daily goals, schedule, and results.

**Source**: [PhD Essentials Template - Pitch Science](https://www.lilymaytoomey.com/post/postgraduate-notion-template)

#### Revolting Science Resources (Multi-Template Suite)
A connected ecosystem of three templates designed to work together:

1. **Lab Notebook Template** -- daily experiment tracking
2. **Lab SOP & Protocol Template** -- connected to the notebook
3. **Project Dashboard Template** -- high-level project overview

The key insight: these templates *lose features* when used independently. The connected version auto-fills fields and links data across templates. There is also a **Lab Ordering & Inventory Template** that connects to the SOP template -- tracking what reagents a protocol needs and whether they are in stock.

**Key pattern for Flobratory**: A suite of interconnected tools (like Flomington + Flobratory + Flocroscope) is more powerful than isolated apps. Cross-linking is critical.

**Source**: [Revolting Science Resources](https://www.revoltingscienceresources.com/store/p/notion-lab-notebook-template)

#### Additional Templates on Notion Marketplace
- **Lab Notebook** by Madan Mohan -- free, basic experiment log
- **The Electronic Lab Notebook Template** -- structured ELN replacement
- **Experiment Results 2026 Template** -- track experiments along with their results, with the ability to quickly add experiments using database templates
- **Research Project Tracker** -- high-level project tracking

**Source**: [Notion Marketplace - Academic Research](https://www.notion.com/templates/category/academic-research)

#### PhDHacksLab Workflow
A PhD student's blog post describes managing their entire PhD workflow in Notion:
- Central research diary with typed entries (code, problems, resolutions, ideas, methods)
- Protocol library linked to experiments
- Literature database with relevance scoring
- Weekly review template that pulls from all databases

**Source**: [PhDHacksLab Blog](https://phdhackslab.blogspot.com/2025/04/how-i-use-notion-to-manage-my-entire.html)

### 1.3 Notion's Data Model: Relations and Rollups

Understanding Notion's relational model deeply is critical because Flobratory's cross-linking to Flomington is essentially the same pattern.

#### Relations
Notion's Relation property creates a link between two databases. When you add a Relation to Database A pointing to Database B:
- A new column appears in Database A where you can select entries from Database B
- Optionally, a reciprocal column appears in Database B showing which items in A link to it
- This is a many-to-many relationship (one experiment can link to many protocols, one protocol to many experiments)

For Flobratory, the key relation is: **Experiment -> Flomington Stock/Cross**. This is a one-to-one relation (each experiment has one source), which is simpler than Notion's many-to-many.

#### Rollups
Rollups aggregate data across a relation. Available functions:
- **Count all** -- number of related items
- **Count values / empty / not empty / unique**
- **Sum, Average, Median, Min, Max, Range** -- for number properties
- **Percent empty / not empty / checked / unchecked**
- **Show original** -- display values from the related items

Rollups update in real time whenever linked records change.

**Lab example**: A "Stocks" database with a rollup on a relation to "Experiments" can show "Total experiments using this stock: 7" and "Total flies used: 142" (sum of maleCount + femaleCount across linked experiments).

**Flobratory application**: When viewing a Flomington stock in the future, a rollup-like query could show all experiments using that stock and total fly usage. This would require either a shared Supabase query or a localStorage cross-reference.

#### Notion's Full Property Type List (via API)
- **title** -- primary identifier (Flobratory: `title`)
- **rich_text** -- formatted text (Flobratory: `protocol`, `notes`)
- **number** -- numeric values (Flobratory: `maleCount`, `femaleCount`)
- **select** -- single choice from a list (Flobratory: `type`, `status`)
- **multi_select** -- multiple choices (Flobratory: `tags`)
- **date** -- date or date range (Flobratory: `date`)
- **people** -- references to users (Flobratory: `owner`)
- **files** -- file attachments (Flobratory: `attachments`, `summaryPlots`)
- **checkbox** -- boolean
- **url** -- URL link (Flobratory: `rawDataPath`)
- **relation** -- link to another database (Flobratory: `sourceId` -> Flomington)
- **rollup** -- aggregation across a relation
- **formula** -- computed values
- **created_time**, **created_by**, **last_edited_time**, **last_edited_by** -- audit metadata (Flobratory: `createdAt`, `updatedAt`, `updatedBy`)
- **status** -- lifecycle tracking with grouped categories (Flobratory: `status`)

**Source**: [Notion API - Property Object](https://developers.notion.com/reference/property-object), [Relations & Rollups - Notion Help](https://www.notion.com/help/relations-and-rollups)

### 1.4 Notion's Formula System

Notion formulas calculate values from other properties. Key patterns for research tracking:

#### Progress Bar Formula
The `slice()` function references a Progress property to display filled/empty characters:
```
slice("██████████", 0, floor(prop("Progress") * 10)) +
slice("░░░░░░░░░░", 0, 10 - floor(prop("Progress") * 10))
```

This creates a visual text-based progress bar. Notion also has a native progress bar (released August 2022) that works with any number property, including formulas and rollups.

#### Days Since / Days Until
```
dateBetween(now(), prop("Experiment Date"), "days")
```
Useful for showing "3 days ago" or "in 5 days" on experiment cards.

#### Completeness Calculation
```
(
  (if(empty(prop("Protocol")), 0, 1) +
   if(empty(prop("Notes")), 0, 1) +
   if(empty(prop("Raw Data Path")), 0, 1) +
   if(empty(prop("Source")), 0, 1))
) / 4
```
This calculates what percentage of key fields are filled. Directly applicable to Flobratory's data completeness indicator.

**Sources**: [Notion Formulas Intro](https://www.notion.com/help/formulas), [Notion VIP Formula Examples](https://www.notion.vip/insights/simple-useful-formula-examples), [Calculate Progress - Notion VIP](https://uno.notion.vip/calculate-and-visualize-progress/)

### 1.5 View Types and Their Value

Notion offers six database views, all showing the same underlying data:

| View | How It Works | Lab Use Case | Flobratory Relevance |
|------|-------------|-------------|---------------------|
| **Table** | Spreadsheet-like grid with sortable/filterable columns | Overview of all experiments; "power user" view | HIGH -- should be the default list view |
| **Board** (Kanban) | Columns grouped by any select/status property; drag-and-drop | Columns for each status: Planned, In Progress, Complete, Abandoned | HIGH -- visual experiment lifecycle tracking |
| **Calendar** | Monthly calendar placing items by a date property | See what experiments happened on which days | MEDIUM -- useful for scheduling and retrospective |
| **Timeline** (Gantt) | Horizontal bars with start/end dates; shows overlaps | Multi-day experiments and scheduling conflicts | LOW -- experiments rarely span multiple days |
| **Gallery** | Image-heavy card grid with cover image and metadata | Show z-stack previews, summary plots as card images | HIGH -- perfect for immunostain experiments |
| **List** | Minimal compact rows, one line per item | Quick scanning of many items | MEDIUM -- good for mobile or compact views |

#### Gallery View Deep Dive (Critical for Flobratory)

Notion's Gallery view is especially relevant because Flobratory has visual experiment data (z-stacks, summary plots). Key features:

- **Card preview source**: Can be set to "Page cover", "Page content" (first image in the page body), or a "Files & Media" property
- **Card sizes**: Small, Medium, Large -- controls how many cards per row
- **Fit image toggle**: When on, the entire image fits within the card frame; when off, the image crops to fill the card
- **Property visibility**: You choose which properties show below the card image (title, type, date, status, etc.)
- **Group by**: Cards can be clustered by any property (type, status, owner)

For Flobratory, a gallery view would show:
- **Cover image**: z-stack thumbnail for immunostain, first summary plot for behavior, a type-specific icon/placeholder for others
- **Below the image**: title, type pill, date, status badge, owner
- **Group by**: experiment type

**Sources**: [Notion Gallery View Guide 2026 - Super.so](https://super.so/blog/notion-gallery-view-a-comprehensive-guide), [Gallery view - Notion Help](https://www.notion.com/help/galleries), [Gallery view databases - Notion Guide](https://www.notion.com/help/guides/gallery-view-databases)

### 1.6 UX Patterns Worth Stealing

1. **Relation-based source picker**: Click a cell, search for related items in another database. The "source picker" in Flobratory (linking to Flomington stocks/crosses) should work exactly like this -- a searchable dropdown that deep-links.

2. **Database templates with pre-filled properties**: When creating a new experiment, the template pre-sets the type, default status, and inserts a page body with protocol sections.

3. **Buttons for one-click actions**: Notion Buttons can insert blocks, add a page to a database with pre-populated properties, or edit existing pages. For Flobratory: a "Quick Experiment" button that creates a new experiment with today's date, current user, and type pre-set.

4. **Rollups for aggregated stats**: "Total flies used from this stock" (sum across all linked experiments), "Experiments this month" (count with date filter).

5. **Gallery cards with cover images**: Experiments with visual output display thumbnails on cards, making scrolling feel like browsing a photo album.

6. **Toggles for collapsible sections**: Collapsible protocol, notes, and metadata sections on the experiment detail view.

7. **Status property with grouped categories**: Notion groups status labels into "Not started", "In progress", and "Complete" buckets. This maps perfectly to experiment lifecycle.

8. **Page body as free-form canvas**: Each database row opens into a full page with blocks (text, images, embeds). The experiment detail view should have rich notes, not just a plain textarea.

9. **Linked views**: Notion can embed a filtered view of one database inside another page. A stock page in Flomington could embed a filtered list of experiments from Flobratory.

10. **Breadcrumb navigation**: Notion shows the path to the current page. Flobratory should show: Home > Experiments > "GCaMP7f optostim batch 3".

### 1.7 Template and Automation Patterns

- **Database templates**: Each experiment type could have its own template pre-filling type-specific fields and inserting a protocol skeleton
- **Button automation**: "Start Experiment" button that changes status to "in-progress" and records the timestamp
- **Recurring templates**: Some labs create weekly "lab notebook" entries from a template -- a fresh page each week
- **Formula-driven progress**: Formulas that calculate "% complete" based on which fields are filled
- **Template buttons in page body**: A button block inside a protocol template that inserts a standard set of steps

**Source**: [Notion Help - Buttons](https://www.notion.com/help/buttons)

### 1.8 What Works for Labs

- **Flexibility** -- labs love that Notion does not force a structure
- **Low cost** -- free for education
- **Multi-device** -- works on laptop, tablet, phone
- **Collaboration** -- multiple lab members edit simultaneously
- **Visual appeal** -- clean, modern UI motivates consistent use
- **Knowledge archive** -- over time becomes a searchable lab knowledge base
- **Onboarding** -- new lab members explore the workspace to learn protocols and culture

### 1.9 What's Missing for Labs

1. **No audit trail** -- basic version history (7 days free, 30 days paid) but no immutable per-field edit log. Flobratory's `editHistory` JSONB field is already better.

2. **Offline limitations** -- databases capped at 50 rows offline, sync conflicts can silently overwrite work, extended offline periods (30+ days) risk data loss. Flobratory's localStorage-first architecture is inherently better.

3. **No scientific data types** -- no concept of "antibody", "genotype", "z-stack", or "stimulus protocol". Everything is generic text/select fields.

4. **Automation is weak** -- cannot send summary emails, remind about pending reviews, or auto-archive completed experiments.

5. **Performance degrades** -- large workspaces become sluggish with complex databases and many rollups.

6. **Data export is painful** -- exports produce a mess of Markdown files and CSVs.

7. **No structured results** -- no concept of per-fly data, per-trial responses, or dose-response curves.

8. **No compliance** -- no electronic signatures, no tamper-proof records.

9. **No deep links to other tools** -- no verified bi-directional link concept.

#### Notion vs Dedicated ELNs
Generic notetaking software like Notion is often excluded from ELN comparisons due to its lack of timestamping and append-only editing. Benchling originated at MIT and targets enterprise biotech but costs 10x as much per user as simpler ELNs. LabArchives is widely used in academia but has "half-baked" widgets. The "best" ELN is the one scientists actually use -- Flobratory should aim to be so simple and useful that it becomes the one scientists choose.

**Sources**: [Notion Offline Limitations - Notion Backups](https://notionbackups.com/guides/notion-offline-mode), [ELN Comparison - Labii GitHub](https://github.com/Labii/comparison-of-best-electronic-lab-notebook), [LabArchives vs Benchling - Scispot](https://www.scispot.com/blog/labarchives-vs-benchling-vs-scispot)

### 1.10 Applicability to Flobratory

| Notion Feature | Flobratory Adoption | Notes |
|---------------|--------------------|----|
| Relation properties (stock/cross picker) | ADOPT | Already planned as sourceId picker |
| Database templates per experiment type | ADOPT | Pre-fill type-conditional fields |
| Gallery view with image thumbnails | ADOPT | Show z-stack previews and summary plots on cards |
| Board view for status tracking | ADOPT | Kanban with Planned/In Progress/Complete/Abandoned columns |
| Calendar view for experiment dates | CONSIDER | Nice-to-have, not critical for v1 |
| Buttons for quick actions | ADOPT | "New Experiment" with pre-filled defaults |
| Status with categorized groups | ADOPT | Group statuses into Not Started / Active / Done |
| Rollup calculations | DEFER | Could show "total flies from stock X" later |
| Toggle/collapsible sections | ADOPT | Collapsible protocol, notes, metadata sections |
| Formula-driven progress | ADAPT | Data completeness indicator instead of sub-task progress |
| Gallery card cover images | ADOPT | z-stack thumbnails as card covers |
| Breadcrumb navigation | ADOPT | Home > Experiments > [title] |

---

## 2. Asana for Research

### 2.1 Overview

Asana is a dedicated project management tool used by some research labs, particularly those that need structured task assignment and deadlines, have larger teams (10+ people), want reporting and dashboards, or already use Asana for other institutional projects.

Asana is fundamentally a *task manager*, not a knowledge base. Every item is a "task" with an assignee, due date, and status. This maps well to "someone needs to do something by a date" but maps poorly to "here is a record of what happened in an experiment."

A Nature article highlighted Asana alongside Trello and Jira as tools helping collaborative research teams "see the big picture." At the Broad Institute of Harvard and MIT, Anne Carpenter's cell biology group uses Trello templates that automatically pre-populate notes with standard operating procedures -- a pattern that Asana replicates with its project templates.

**Sources**:
- [Nature - Tools for researchers in collaborations](https://www.nature.com/articles/d41586-020-01918-0)
- [scientifyRESEARCH - Project management tools for researchers](https://www.scientifyresearch.org/blog/project-management-tools-for-researchers-2022/)
- [Asana - Clinical Research Management](https://asana.com/uses/clinical-research-management)

### 2.2 How Labs Actually Use It

#### Clinical Research Management
Asana markets a clinical research management use case:
- Study protocols standardized via **Templates** with custom fields and AI-generated labels
- Dependencies between studies tracked via **Timeline** view
- Study data collected via **custom fields** (text, number, date, single-select, multi-select, people, formula)
- Progress shared via **dashboards** and status updates
- Sensitive data controlled via **project-level permissions**

#### EA Forum Discussion: "Best PM software for a small research lab?"
- Asana works best when the lab's work resembles "projects with tasks"
- Notion wins when the lab needs flexibility and a knowledge base
- Asana's strength is accountability -- every task has an owner and deadline
- Asana's weakness is that experiments are not really "tasks" -- they are records

**Source**: [EA Forum](https://forum.effectivealtruism.org/posts/vEL3aZDXTbLHAe25o/best-project-management-software-for-research-projects-and)

### 2.3 Asana's Custom Field Types (Deep Dive)

Asana's custom fields are the closest analogue to Flobratory's experiment metadata. Available types:

| Field Type | Description | Flobratory Mapping |
|-----------|-------------|-------------------|
| **Text** | Free-form text, limited to 1024 chars | `protocol`, `notes` (though these need to be longer) |
| **Number** | Numeric with configurable precision (e.g., 2 decimal places) | `maleCount`, `femaleCount` |
| **Date** | Date picker | `date` |
| **Single-select (Enum)** | Dropdown with predefined options | `type`, `status` |
| **Multi-select** | Multiple choices from a list | `tags` |
| **People** | References to Asana users | `owner` |
| **Formula** | Read-only calculated field | Data completeness score |

Custom fields are scoped to a project or organization. They are accessible via the API through endpoints at `/custom_fields` and `/custom_field_settings`. The API provides metadata and data for each field, so a client application can render proper UI to display or edit values.

**Key limitation**: Custom fields require paid plans (Starter at $10.99/user/month). The free tier is extremely limited.

**Source**: [Asana Custom Fields API](https://developers.asana.com/docs/custom-fields-guide), [Asana Custom Fields Feature](https://asana.com/features/project-management/custom-fields)

### 2.4 Asana Forms: Branching Logic (Deep Dive)

Asana Forms are the closest analogue to Flobratory's "New Experiment" creation flow. Key capabilities:

- **Branching logic**: Based on a single-select answer (experiment type), different follow-up fields appear. Business and Enterprise customers get Forms branching and customization.
- **Field mapping**: Form fields map directly to task custom fields
- **External access**: Anyone can submit a form via URL without an Asana account
- **Attachment support**: Submitters can attach multiple files

**How branching works**:
1. User selects experiment type (single-select dropdown)
2. If "immunostain" -> show antibody fields, staining protocol field
3. If "optogenetics" -> show LED wavelength, pulse frequency, stimulus protocol fields
4. If "behavior" -> show arena type, stimulus description, summary plot upload

This maps directly to Flobratory's type-conditional sections. The difference: Flobratory can do this entirely client-side with React conditional rendering, while Asana needs a server-side form builder.

**Source**: [Asana Forms Branching](https://asana.com/inside-asana/forms-branching-customization), [Master Forms Branching](https://help.asana.com/s/article/how-to-use-forms-branching?language=en_US)

### 2.5 Asana's Automation Rules Engine

Asana rules follow a **Trigger -> Condition -> Action** pattern:

| Trigger | Example Conditions | Example Actions |
|---------|-------------------|-----------------|
| Task added to project | -- | Set custom field, assign to person |
| Task moved to section | Section = "Analysis" | Assign to data analyst, set due date |
| Custom field changed | Status changed to "Complete" | Notify PI, add comment |
| Due date approaching | 1 day before | Send email reminder |
| Approval status changed | Approved | Move to "Done" section |
| Task completed | -- | Create follow-up task |

Multiple actions can fire from a single trigger. Integration actions include Slack messages, Gmail, Google Calendar, Jira, and more.

**Lab-relevant automation examples**:
- When experiment status changes to "In Progress" -> set date to today
- When experiment status changes to "Complete" -> notify PI
- When experiment is created with type "immunostain" -> add default antibody checklist
- When due date approaches (fly age) -> remind researcher to prep

**Source**: [Asana Rules](https://asana.com/features/workflow-automation/rules), [Asana Rule Triggers](https://help.asana.com/s/article/rule-triggers?language=en_US)

### 2.6 Asana Dashboard Widgets

Asana dashboards are built from customizable widgets:

| Widget Type | What It Shows | Flobratory Relevance |
|------------|--------------|---------------------|
| **Bar chart** | Tasks by custom field value (e.g., experiments by type) | HIGH -- experiments by type |
| **Pie/Donut chart** | Distribution (e.g., status breakdown) | HIGH -- status distribution |
| **Line chart** | Trend over time (e.g., experiments per week) | MEDIUM -- activity trend |
| **Burndown chart** | Work remaining vs time | LOW -- not relevant |
| **Number widget** | Single metric (e.g., total experiments this month) | MEDIUM -- summary stat |
| **Task list widget** | Filtered list of tasks | HIGH -- recent experiments |

Widgets are resizable, repositionable, and show real-time data. Clicking a data point in a chart navigates to the underlying tasks.

**Key insight for Flobratory**: Rather than a separate dashboard page, embed small chart widgets inline at the top of the experiment list. A status donut + type bar chart + "12 experiments this month" number takes minimal space but gives instant overview.

**Source**: [Asana Reporting Guide](https://projectmanagers.net/asana-reporting-guide-dashboards-charts-graphs/), [Asana Chart Styles](https://help.asana.com/s/article/chart-styles?language=en_US)

### 2.7 View Types

| View | Description | Lab Relevance |
|------|------------|---------------|
| **List** | Linear task list with columns for assignee, due date, custom fields | Good for experiment checklist |
| **Board** (Kanban) | Drag-and-drop columns by status or any single-select field | Good for experiment status tracking |
| **Calendar** | Tasks on a monthly/weekly calendar by due date | Useful for experiment scheduling |
| **Timeline** (Gantt) | Horizontal bars with start/end dates, dependencies, milestones | Good for multi-step experiments |

Timeline view supports drag-and-drop scheduling and shows dependencies between tasks. Milestones appear as diamond icons. However, Timeline requires the Starter plan or above.

**Source**: [Asana Project Views](https://asana.com/features/project-management/project-views)

### 2.8 What Works for Labs

- **Accountability** -- clear task ownership and deadlines
- **Structured workflows** -- defined steps for recurring experiment types
- **Reporting** -- dashboards give PIs a high-level view
- **Integration ecosystem** -- Slack, Google Drive, Zoom
- **Milestones** -- mark checkpoints in multi-week experiments
- **Dependency tracking** -- "cannot start analysis until data collection is complete"
- **Rules engine** -- automate repetitive status updates and notifications

### 2.9 What's Missing for Labs

1. **Not a notebook** -- for "what needs to happen" not "what happened"
2. **No scientific data types** -- generic fields only
3. **Custom fields require paid plans** -- $10.99/user/month minimum
4. **Task-centric model is awkward** -- experiments are records, not tasks
5. **No image galleries or file preview** -- no z-stack viewer, no plot gallery
6. **Overkill for small teams** -- portfolios, goals, workload management for 50+ person orgs
7. **No offline mode** -- requires internet

### 2.10 Applicability to Flobratory

| Asana Feature | Flobratory Adoption | Notes |
|--------------|--------------------|----|
| Custom fields per experiment type | ADOPT | Type-conditional fields already planned |
| Forms with branching logic | ADAPT | New experiment flow conditionally shows/hides fields based on type |
| Dashboard chart widgets | ADOPT | Inline summary charts at top of experiment list |
| Milestones | SKIP | Experiments too short for milestones in this lab |
| Dependency tracking | SKIP | Not relevant for independent experiments |
| Task templates | ADOPT | Experiment type templates with pre-filled fields |
| Rules engine pattern | ADAPT | Client-side auto-fill (date, owner, path suggestion) |
| Sections for grouping | ADOPT | Group-by type/owner/status |
| Clickable chart drill-down | ADOPT | Click a chart segment to filter the experiment list |

---

## 3. Monday.com for Research

### 3.1 Overview

Monday.com is a visually-driven work management platform known for its colorful, intuitive interface and extensive customization. It differentiates through:

- **Visual appeal** -- colorful status labels, conditional row coloring, clean modern UI
- **Automation recipes** -- trigger/condition/action rules with no coding
- **Dashboard builder** -- 30+ widget types for data visualization
- **WorkForms** -- intake forms that create board items
- **200+ integrations** -- Slack, Google Drive, custom APIs
- **Column type variety** -- 36+ column types from Status to Formula to Timeline

**Sources**:
- [Monday.com for Scientists - TrustRadius](https://www.trustradius.com/reviews/monday-com-2021-03-09-04-09-33)
- [Monday.com Column Types](https://support.monday.com/hc/en-us/articles/115005310285-Available-column-types-on-monday-com)

### 3.2 How Labs Actually Use It

#### TrustRadius Review: "Monday.com for Scientists" (Research Lab, ~50 people)
A biotechnology research group uses:
- **Lab management boards**: budgets, procurement, administrative tasks
- **Experiment pipeline boards**: separate boards for "In Vivo Studies", "In Vitro Studies", "Formulation"
- **Client dashboards**: filtered views shared with industry collaborators, reducing email traffic
- **Sample tracking**: boards to acknowledge receipt and track processing status
- **Booking management**: boards for booking lab equipment and facilities
- **Automation**: automatic acknowledgment notifications when samples received, status change notifications

**Key quote**: "It has made a huge impact on efficiency and communication."
**Limitation**: Offline functionality is a major gap for bench-side use.

**Source**: [TrustRadius Review](https://www.trustradius.com/reviews/monday-com-2021-03-09-04-09-33)

#### Scispot Integration (LIMS + Monday.com)
Scispot integrates with Monday.com to:
- Link scientific protocols and SOPs directly to Monday.com boards
- Sync task status between platforms
- Create experiment IDs in Scispot when tickets are created in Monday.com
- Use standardized status labels: To-Do, In-Progress, Completed
- Apply metadata tags for FAIR data principles

This is conceptually identical to how Flobratory links to Flomington -- two specialized tools communicating via shared identifiers.

**Source**: [Scispot Blog](https://www.scispot.com/blog/connect-monday-com-with-scispot---lab-project-management)

### 3.3 Monday.com's Column Types (Deep Dive)

Monday.com offers 36+ column types. The most relevant for lab work:

| Column Type | Description | Flobratory Mapping |
|------------|-------------|-------------------|
| **Status** | Color-coded label from predefined list (up to 40 labels) | `status` -- Planned/In Progress/Complete/Abandoned |
| **Label** | Same as Status but for custom categories | `type` -- optogenetics/2p/behavior/etc. |
| **Text** | Short text field | `title` |
| **Long Text** | Rich text with formatting | `protocol`, `notes` |
| **Numbers** | Numeric with units and formatting | `maleCount`, `femaleCount` |
| **Date** | Date picker with optional time | `date` |
| **People** | Assign team members | `owner` |
| **Tags** | Multi-select tags from a shared library | `tags` |
| **Files** | File attachments with preview | `attachments`, `summaryPlots` |
| **Link** | URL with display text | `rawDataPath`, Flomington deep link |
| **Formula** | Calculated from other columns | Data completeness |
| **Rating** | Star rating (1-5 or 1-10) | Could rate experiment quality |
| **Timeline** | Date range with visual bar | Multi-day experiments |
| **Dropdown** | Single-select from custom list | `sourceType` |
| **Auto-number** | Sequential ID | Experiment numbering |
| **Creation Log** | Auto-records creator and time | `createdAt` |
| **Last Updated** | Auto-records last editor and time | `updatedAt`, `updatedBy` |
| **Mirror** | Pulls data from connected boards | `sourceName` from Flomington |
| **Connect Boards** | Links items across boards | `sourceId` -> Flomington |
| **Button** | Triggers an action on click | "Copy raw data path" |
| **Progress Tracking** | Visual progress bar from status columns | Data completeness |

**Key insight**: Monday.com's Status, Label, and Priority columns all share the same function -- labels with colors. The difference is semantic. Flobratory should similarly use color-coded pills for both `status` and `type` but with distinct color palettes so they are visually distinguishable.

**Source**: [Monday.com Column Types](https://support.monday.com/hc/en-us/articles/115005310285-Available-column-types-on-monday-com), [Column Types API Reference](https://developer.monday.com/api-reference/reference/column-types-reference)

### 3.4 Conditional Coloring (Deep Dive)

Monday.com's conditional coloring lets you highlight cells or entire rows based on column values:

- **Scope**: Apply to a specific cell or an entire row (item)
- **Column selection**: Choose which column to evaluate
- **Condition types**: equals, contains, greater than, less than, is empty, is not empty
- **Color options**: Pick from the Monday.com color palette or use custom hex
- **Multiple rules**: Stack multiple conditions (first match wins)

**Lab example rules**:
- If Status = "Abandoned" -> gray out entire row (opacity 50%)
- If Status = "In Progress" and Date < today -> highlight row amber (overdue)
- If Status = "Complete" and Raw Data Path is empty -> highlight row orange (missing data)
- If Type = "immunostain" -> left border accent purple

For Flobratory, this translates to CSS class rules applied to experiment cards/rows based on field values. The implementation is straightforward: a function that maps `(status, type, fields)` to a set of CSS classes.

**Source**: [Monday.com Conditional Coloring](https://support.monday.com/hc/en-us/articles/360015468399-Conditional-Coloring)

### 3.5 Dashboard Widgets (Deep Dive)

Monday.com offers 30+ dashboard widgets:

| Widget | Description | Flobratory Use |
|--------|------------|----------------|
| **Battery** | Progress bar showing task completion as a battery fill | Experiment completeness indicator |
| **Chart** | Bar, pie, line charts from column data | Experiments by type, by status |
| **Numbers** | Single aggregated number from a column | "Total experiments: 47" |
| **Overview** | Summarizes progress across multiple boards | Not needed (single-board app) |
| **Table** | Filtered view of board data | Recent experiments list |
| **Timeline** | Visual timeline of items | Not critical for v1 |
| **Goal** | Progress toward a target | Not relevant |
| **Workload** | Resource allocation | Not relevant for 3-5 people |

The **Battery Widget** deserves special attention. It displays progress as a battery-style bar where grey represents tasks remaining and a color represents tasks marked as Done. For Flobratory, adapt this as a "record completeness" indicator -- showing how many of the key fields (protocol, notes, raw data path, source, fly counts) are filled in for each experiment.

**Source**: [Monday.com Battery Widget](https://support.monday.com/hc/en-us/articles/360002159360-The-Battery-Widget), [Monday.com Dashboards](https://support.monday.com/hc/en-us/sections/360000754119-Dashboards)

### 3.6 Subitems and Multi-Level Boards

Monday.com supports multi-level boards with up to 5 layers of subitems:
- Parent items contain subitems that are "nested" under them
- Rollup columns automatically aggregate values from child items (sum, count, etc.)
- Subitems share a consistent column structure with parents

**Lab relevance**: An experiment could have subitems for individual trials, individual flies, or processing steps. For Flobratory v1, this is overkill -- the data model is flat (one row per experiment). But the concept of rollup columns (showing aggregated data from related items) is valuable for the Flomington cross-reference.

**Source**: [Monday.com Subitems](https://support.monday.com/hc/en-us/articles/360011905480-All-about-subitems), [Multi-Level Boards](https://support.monday.com/hc/en-us/articles/29810815287570-Multiple-levels-of-subitems-on-monday-com)

### 3.7 WorkForms (Deep Dive)

Monday.com WorkForms create board items from external form submissions:

- **Conditional logic**: Single-select, Multi-select, and True/False questions can branch to different follow-up questions
- **Pre-fill values**: Auto-populate fields for a faster submission experience
- **Custom branding**: Logo, colors, background
- **No account required**: Anyone with the link can submit
- **Question types**: Text, Long Text, Number, Date, Status, Dropdown, File Upload, Rating, Email, Phone, and more
- **AI generation**: Describe what you are collecting and AI generates the form with conditional logic

For Flobratory, the WorkForms concept translates to a "Quick Entry" mode -- a simplified form for bench-side use that creates a minimal experiment record (title, type, source, fly counts, date) which can be filled in with full details later.

**Source**: [Monday.com WorkForms](https://support.monday.com/hc/en-us/articles/360000358700-Get-started-with-WorkForms), [WorkForms Conditional Logic](https://support.monday.com/hc/en-us/articles/27989721912722-Using-conditional-logic-in-WorkForms)

### 3.8 Automation Recipes

Monday.com automations follow: **Trigger -> Condition -> Action**

| Trigger | Condition | Action | Lab Application |
|---------|-----------|--------|----------------|
| Status changes | to "Complete" | Notify person | Tell PI when experiment is done |
| Status changes | to "In Progress" | Set date to today | Auto-record start date |
| Date arrives | (experiment date) | Send reminder | Remind researcher to prep flies |
| Item created | (any) | Assign person | Auto-assign owner based on type |
| Status changes | to "Complete" | Move to group | Archive completed experiments |
| Column value changes | Raw data path filled | Change status | Auto-mark as "data captured" |
| Every time period | Monday 9am | Notify | Weekly experiment summary |

**Source**: [Monday.com Automations](https://support.monday.com/hc/en-us/articles/360001222900-Get-started-with-monday-automations)

### 3.9 What Works for Labs

- **Visual clarity** -- colors and status labels make state immediately obvious
- **Low learning curve** -- feels like a colorful spreadsheet
- **Automation saves time** -- notifications, status changes, routing
- **Dashboards for PIs** -- managers see lab activity at a glance
- **Group-by any column** -- instantly re-organize by type, owner, status, month
- **Collaboration with external partners** -- shareable dashboards

### 3.10 What's Missing for Labs

1. **Not a notebook** -- for tracking items, not detailed documentation
2. **No scientific awareness** -- no experiments, protocols, reagents, or results
3. **Expensive** -- free tier limited to 2 seats; Standard plan is $12/seat/month
4. **Offline limitations** -- major gap for bench-side use
5. **No image galleries** -- file columns exist but no z-stack viewer or plot gallery
6. **Complexity creep** -- so many features the workspace becomes overwhelming
7. **No deep linking** -- links are just URLs, no verified bi-directional references

### 3.11 Applicability to Flobratory

| Monday.com Feature | Flobratory Adoption | Notes |
|-------------------|--------------------|----|
| Color-coded status labels | ADOPT | Vibrant colors for each experiment status |
| Conditional row coloring | ADOPT | Gray out abandoned, highlight overdue/missing data |
| Status summary bar | ADOPT | Mini bar chart in experiment list header |
| Groups by type | ADOPT | Group/filter experiments by type |
| 36+ column types | INFORM | Validates the need for typed fields |
| Automation recipes | DEFER | Client-side auto-fill for v1; full automation v2 |
| WorkForms | ADAPT | Simplified "Quick Entry" mode |
| Battery/progress widget | ADOPT | Record completeness indicator |
| Mirror columns | ALREADY PLANNED | `sourceName` denormalized from Flomington |
| Group by any column | ADOPT | Allow grouping by type, owner, status, month |
| Subitems | SKIP | Flat model is sufficient for v1 |
| Auto-number | CONSIDER | Sequential experiment IDs |
| Button column | ADOPT | "Copy raw data path" button |

---

## 4. Cross-Cutting Synthesis

### 4.1 The "Views" Problem

All three tools offer multiple views of the same data. For Flobratory:

#### Recommendation: Three views for v1, one for v2

**v1 views:**

1. **List View** (default) -- Table/list sorted by date, with filter chips for type, status, owner, tags. Inspired by Notion's table + Monday.com's colored status labels.

2. **Board View** -- Kanban with columns for Planned, In Progress, Complete, Abandoned. Drag-and-drop to change status. Inspired by all three tools.

3. **Gallery View** -- Card grid showing experiment thumbnails (z-stack previews, summary plots) with metadata below. Inspired by Notion's gallery. Unique to Flobratory -- none of the three tools have a science-specific visual results browser.

**v2 view:**

4. **Calendar View** -- Monthly calendar with experiment dots/bars by date. When demand emerges.

**Why not Timeline/Gantt?** Experiments in a small fly lab are single-day events. Timeline adds complexity without proportional value.

### 4.2 Template System Design

| Tool | Template Approach | Lesson |
|------|------------------|----|
| Notion | Database templates with pre-filled properties + page body with block structure | Templates should pre-fill both metadata AND content |
| Asana | Project templates with sections, custom fields, and automation rules | Templates define which fields are visible and set defaults |
| Monday.com | Board templates with groups, columns, and automation recipes | Templates include the full "shape" of the item |

**Flobratory template design**: Each experiment type should have a template that:
1. Pre-fills the `type` field
2. Shows/hides type-specific sections
3. Pre-fills a protocol skeleton with placeholder steps
4. Sets default tags
5. Suggests raw data path format

### 4.3 Status/Workflow Tracking

All three tools use a lifecycle model. Recommended for Flobratory:

```
Planned  -->  In Progress  -->  Complete
   |                              |
   +-------> Abandoned <----------+
```

### 4.4 Dashboard Design

Keep it simple. Four metrics inline at the top of the experiment list:

1. **Experiments by Status** -- donut chart
2. **Experiments by Type** -- horizontal bar chart
3. **Recent Activity** -- last 10 experiments as dots on a date axis
4. **Experiments by Owner** -- bar chart

### 4.5 Automation Opportunities

| Automation | Priority | Implementation |
|-----------|---------|----------------|
| Auto-set date when status -> "In Progress" | HIGH | Client-side on status change |
| Auto-set updatedBy/updatedAt on save | HIGH | Already in data model |
| Pre-fill from template based on type | HIGH | Type selection triggers field show/hide |
| Auto-suggest raw data path | MEDIUM | String template from date + user + type |
| Warn if Complete but no raw data path | MEDIUM | Warning badge on status change |
| Auto-increment fly usage on Flomington | LOW | Cross-app Supabase query (v2) |

### 4.6 The Simplicity Lesson

| Tool | Wins On | Loses On |
|------|---------|----------|
| **Notion** | Flexibility, knowledge management, free-form content | Structure, automation, performance |
| **Asana** | Task structure, accountability, reporting | Flexibility, scientific awareness, cost |
| **Monday.com** | Visual appeal, automation, dashboards | Cost, complexity, offline |

Flobratory should aim for: Notion's flexibility in notes/protocol, Asana's structure in metadata, Monday.com's visual appeal in list/board views. But simpler than all three.

### 4.7 Kanban for Experiments

**Verdict: Yes.** Evidence from multiple sources:
- [KanbanTool supports a "scientific research workflow"](https://kanbantool.com/support/use-case-examples/use-case-scientific-research) with columns for Planned, Running, Analysis, Done
- [ClickUp offers a Scientists Kanban Board Template](https://clickup.com/templates/kanban-board/scientists)
- [Dr. Veronika CH uses kanban for research projects](https://veronikach.com/habits-productivity/keeping-track-of-your-research-projects-with-kanban/)
- A card on a kanban board for experiments can represent a single experiment session, with columns: Planned, Running, Analysis, Done
- "Beyond Managing" blog describes kanban for science where a lab task like "produce protein for use in assays" flows through process steps: cloning, expression, purification
- WIP (work in progress) limits help prevent starting too many experiments at once

**For Flobratory**: Board view with 4 columns. Cards show: title, type pill, date, owner, source chip, thumbnail if available. Drag to change status.

### 4.8 Calendar Integration

**Verdict: Nice-to-have, not essential for v1.** Most fly lab experiments are single-day events. The date filter in list view covers most use cases. Defer to v2.

### 4.9 What Wet Labs Actually Use

From research across Nature, scientifyRESEARCH, and ZAGENO:
- **Colabra** -- purpose-built lab project management
- **Labguru** -- cloud-based ELN + LIMS + informatics
- **SciNote** -- workflow automation with compliance
- **eLabJournal** -- ELN + inventory + protocol management
- **Benchling** -- enterprise biotech (expensive, data lock-in)
- **Trello** -- lightweight kanban (Broad Institute uses it)
- **Notion** -- flexible workspace (most popular among PhD students)
- **Grist** -- open-source spreadsheet-database hybrid with a Lab Project Management template

The common theme: no single tool manages every aspect. Most labs use a combination. Flobratory fills a specific niche (experiment lifecycle management for a Drosophila lab) that none of these fully address.

**Sources**: [Colabra](https://www.colabra.ai/project-management), [ZAGENO Lab Management Tools 2026](https://go.zageno.com/blog/top-lab-management-tools-2025), [Best PM Software for Biologists - Kosmo](https://www.joinkosmo.com/project-management-software-for-biologists/), [Agile PM for Biologists - BiteSizeBio](https://bitesizebio.com/85737/agile-project-management-biologists/)

---

## 5. Feature Comparison Matrix

### 5.1 Core Features

| Feature | Notion | Asana | Monday.com | Flobratory (Planned) |
|---------|--------|-------|-----------|---------------------|
| **Free tier** | Yes (education) | Yes (15 users, limited) | Yes (2 seats, limited) | Yes (fully free, self-hosted) |
| **Offline support** | Partial (50 rows, fragile) | None | None | Full (localStorage-first) |
| **Table/list view** | Yes | Yes (List) | Yes (Main Table) | Yes |
| **Board/kanban view** | Yes | Yes | Yes (Kanban) | Yes |
| **Gallery view** | Yes (with cover images) | No | No | Yes (with z-stack/plot thumbnails) |
| **Calendar view** | Yes | Yes | Yes | v2 |
| **Timeline/Gantt** | Yes | Yes (paid) | Yes | Not planned |
| **Custom fields** | Yes (any property type) | Yes (paid) | Yes (36+ column types) | Yes (type-conditional) |
| **Relations/links** | Yes (many-to-many) | No native | Yes (Connect Boards) | Yes (to Flomington) |
| **Rollups/aggregation** | Yes | No | Yes (Mirror columns) | v2 |
| **Formulas** | Yes | Yes (paid) | Yes | Client-side calculation |
| **Templates** | Yes (database templates) | Yes (project templates) | Yes (board templates) | Yes (per experiment type) |
| **Forms** | No native (3rd party) | Yes (paid, branching) | Yes (WorkForms, branching) | Yes (type-conditional creation) |
| **Automation rules** | Limited (buttons) | Yes (trigger/action) | Yes (recipes) | v1: auto-fill; v2: full rules |
| **Dashboard/charts** | No native | Yes (paid) | Yes (30+ widgets) | v1: inline summary; v2: dashboard |
| **Conditional formatting** | No | No | Yes (conditional coloring) | Yes (status-based row styling) |
| **Status summary bar** | No | No | Yes (column footer) | Yes |
| **File preview** | Yes (inline) | Basic (attachment) | Basic (file column) | Yes (z-stack viewer, plot gallery) |
| **Edit history** | Version history (time-limited) | Activity log | Activity log | Per-field edit log (JSONB) |
| **API** | Yes (REST) | Yes (REST) | Yes (GraphQL) | Supabase (REST + realtime) |
| **Deep links** | URL only | URL only | URL only | Verified bi-directional (Flomington) |
| **Scientific data types** | None | None | None | Yes (antibody, genotype, z-stack, stimulus) |
| **Mobile** | App (limited) | App | App | Responsive web |

### 5.2 View Comparison

| View Feature | Notion | Asana | Monday.com | Flobratory |
|-------------|--------|-------|-----------|------------|
| Drag-drop status change | Board view | Board view | Kanban view | Board view |
| Sort by any column | Yes | Yes | Yes | Yes |
| Filter by multiple criteria | Yes | Yes | Yes | Yes |
| Group by any field | Yes | Yes (Sections) | Yes | Yes |
| Saved filter presets | Yes (saved views) | Yes (saved searches) | Yes (saved views) | v2 |
| Inline editing | Yes | Yes | Yes | Yes (status, owner) |
| Card thumbnails | Gallery view | No | No | Gallery view |
| Color-coded status | Status property color | Custom field color | Status column color | Status badge + row tint |
| Summary statistics | No | Dashboard | Column footer summary | Inline summary bar |

### 5.3 Pricing Comparison

| Plan | Notion | Asana | Monday.com | Flobratory |
|------|--------|-------|-----------|------------|
| Free | Unlimited blocks (edu), 10 guests | 15 users, basic features | 2 seats, basic features | Unlimited, all features |
| Paid entry | $10/user/mo (Plus) | $10.99/user/mo (Starter) | $9/seat/mo (Basic, min 3) | N/A |
| For 5-person lab | $0-50/mo | $55/mo | $45-60/mo | $0 (+ Supabase free tier) |

---

## 6. Detailed View Wireframes

### 6.1 List View (Default Home Screen)

Inspired by: Notion's table view + Monday.com's colored status cells + Asana's filter bar.

```
+------------------------------------------------------------------+
| FLOBRATORY                                    [Flo] [user: Alex] |
+------------------------------------------------------------------+
| [Experiments]  [Settings]                                        |
+------------------------------------------------------------------+
| INLINE SUMMARY BAR (Monday.com-inspired)                         |
| [====BLUE 3====][=======AMBER 8=======][===========GREEN 24=====|
|  =========][GRAY 2]                                              |
| Planned: 3  |  In Progress: 8  |  Complete: 24  |  Abandoned: 2 |
+------------------------------------------------------------------+
| View: [List*] [Board] [Gallery]     Sort: [Date v]  [+ Filter]  |
+------------------------------------------------------------------+
| Filter chips: [Type: All v] [Status: All v] [Owner: All v]      |
|               [Date: Last 30d v] [Tags: ...]                     |
+------------------------------------------------------------------+
| GROUP: March 2026                                          (12)  |
+------------------------------------------------------------------+
| [AMBER]  GCaMP7f optostim batch 3          2p+vr    Mar 3  Alex |
| in-prog  elav-GAL4 x UAS-GCaMP7f          5m 3f    //lmb/...   |
|          [optogenetics] [calcium]                                |
+------------------------------------------------------------------+
| [GREEN]  ChR2 activation dose-response     opto     Mar 2  Flo  |
| complete UAS-ChR2 / +                      10m 10f  //lmb/...   |
|          [optogenetics] [dose-response]                          |
+------------------------------------------------------------------+
| [BLUE]   Anti-GFP / nc82 brain stain       immuno   Mar 4  Alex |
| planned  elav > GCaMP7f                    -- --                 |
|          [immunostain] [anti-GFP] [nc82]                         |
+------------------------------------------------------------------+
| GROUP: February 2026                                       (15)  |
+------------------------------------------------------------------+
| ...                                                              |
+------------------------------------------------------------------+
|                                                                  |
|                                              [+ New Experiment]  |
+------------------------------------------------------------------+
```

**Key design decisions:**
- **Status badge**: Colored pill on the far left (Monday.com pattern). Color fills the badge, not the whole row.
- **Two-line card**: Line 1 = title + type + date + owner. Line 2 = source name + fly counts + raw data path. Line 3 = tag pills.
- **Group headers**: Collapsible, with item count. Default grouping by month. Can switch to group by type, owner, or status.
- **Summary bar**: Horizontal colored bar at the top showing status distribution. Segments are proportional to count. Clicking a segment filters to that status.
- **Filter chips**: Horizontal row of dropdown chips. Active filters show as colored chips with an X to remove.
- **Conditional styling**: Abandoned experiments get opacity 50%. In-progress experiments with no raw data path after 7 days get a subtle amber left border.

### 6.2 Board View (Kanban)

Inspired by: Notion's board view + Monday.com's kanban + kanban-for-science literature.

```
+------------------------------------------------------------------+
| View: [List] [Board*] [Gallery]     Sort: [Date v]  [+ Filter]  |
+------------------------------------------------------------------+
|                                                                  |
| PLANNED (3)     IN PROGRESS (8)   COMPLETE (24)   ABANDONED (2) |
| [blue header]   [amber header]    [green header]  [gray header]  |
|                                                                  |
| +------------+ +------------+    +------------+  +------------+  |
| |GCaMP7f     | |ChR2 dose   |    |Opto batch1 |  |Failed stain|  |
| |immuno      | |opto        |    |opto        |  |immuno      |  |
| |Mar 4  Alex | |Mar 2  Flo  |    |Feb 28 Alex |  |Feb 15 Flo  |  |
| |elav>GCaMP  | |UAS-ChR2    |    |elav>ChR2   |  |elav>GFP    |  |
| |[anti-GFP]  | |10m 10f     |    |5m 5f       |  |5m 5f       |  |
| +------------+ +------------+    +------------+  +------------+  |
| +------------+ +------------+    +------------+                  |
| |VR pilot    | |Behavior 2  |    |Stain batch2|                  |
| |vr          | |behavior    |    |immuno      |                  |
| |Mar 5  Alex | |Mar 1  Flo  |    |Feb 27 Flo  |                  |
| |--          | |Canton-S    |    |[nc82][GFP] |                  |
| +------------+ +------------+    +------------+                  |
|               +------------+    ...                              |
|               |...         |                                     |
|               +------------+                                     |
+------------------------------------------------------------------+
```

**Key design decisions:**
- **Column headers**: Colored band matching status color, with item count
- **Cards**: Compact, showing title, type pill, date, owner, source name, key tags
- **Drag-and-drop**: Dragging a card to another column changes its status. Using HTML5 Drag and Drop API (no library needed for simple kanban -- see dev.to tutorial for vanilla React implementation)
- **Card thumbnail**: If the experiment has a z-stack preview or summary plot, show a small thumbnail at the top of the card (like Notion gallery cards)
- **Scrolling**: Each column scrolls independently if it has many cards
- **WIP indicators**: If "In Progress" column has more than 5 items, show a subtle amber warning (too many concurrent experiments)

### 6.3 Gallery View

Inspired by: Notion's gallery view with cover images.

```
+------------------------------------------------------------------+
| View: [List] [Board] [Gallery*]     Group: [Type v]  [+ Filter]  |
+------------------------------------------------------------------+
|                                                                  |
| IMMUNOSTAIN (7)                                                  |
| +------------------+ +------------------+ +------------------+   |
| | [z-stack image ] | | [z-stack image ] | | [z-stack image ] |   |
| | [   preview   ] | | [   preview   ] | | [   preview   ] |   |
| |                  | |                  | |                  |   |
| | Anti-GFP brain   | | nc82 whole mount | | Anti-ChAT VNC    |   |
| | Mar 4 [PLANNED]  | | Mar 1 [COMPLETE] | | Feb 28 [COMPLETE]|   |
| | Alex             | | Flo              | | Alex             |   |
| | [anti-GFP][nc82] | | [nc82]           | | [anti-ChAT]      |   |
| +------------------+ +------------------+ +------------------+   |
|                                                                  |
| BEHAVIOR (5)                                                     |
| +------------------+ +------------------+ +------------------+   |
| | [summary plot  ] | | [summary plot  ] | | [  type icon   ] |   |
| | [  ethogram   ] | | [  trajectory  ] | | [  behavior    ] |   |
| |                  | |                  | |                  |   |
| | Open field test  | | VR navigation    | | Courtship assay  |   |
| | Mar 3 [RUNNING]  | | Mar 2 [COMPLETE] | | Mar 5 [PLANNED]  |   |
| | Flo              | | Alex             | | Flo              |   |
| +------------------+ +------------------+ +------------------+   |
|                                                                  |
| OPTOGENETICS (4)                                                 |
| ...                                                              |
+------------------------------------------------------------------+
```

**Key design decisions:**
- **Card image**: If experiment has `zStackPreview` or `summaryPlots[0]`, show as cover image. Otherwise, show a large type-specific icon/illustration as placeholder.
- **Card size**: Large cards (3 per row on desktop, 2 on tablet, 1 on mobile)
- **Image fit**: Cover mode (crop to fill) for z-stacks, contain mode for plots
- **Grouping**: Default group by type in gallery view (most visually meaningful)
- **Click**: Opens experiment detail/editor
- **Empty state**: Cards with no image show a stylized placeholder with the experiment type icon at large scale and a muted background

### 6.4 Calendar View (v2)

Inspired by: Notion's calendar view + Asana's calendar.

```
+------------------------------------------------------------------+
| View: [List] [Board] [Gallery] [Calendar*]                       |
+------------------------------------------------------------------+
| < February 2026                    March 2026 >                  |
+------------------------------------------------------------------+
| Mon    | Tue    | Wed    | Thu    | Fri    | Sat    | Sun    |
+--------+--------+--------+--------+--------+--------+--------+
|        |        |        |        |        | 1      | 2      |
|        |        |        |        |        | [opto] | [opto] |
|        |        |        |        |        |        | [beh]  |
+--------+--------+--------+--------+--------+--------+--------+
| 3      | 4      | 5      | 6      | 7      | 8      | 9      |
| [2p+vr]| [imm]  | [vr]   |        |        |        |        |
| [beh]  |        |        |        |        |        |        |
+--------+--------+--------+--------+--------+--------+--------+
```

**Key design decisions:**
- Each experiment is a small colored pill in the day cell, color matching the type
- Clicking a pill opens the experiment detail
- Days with many experiments show "+3 more" link
- Month navigation with arrows
- Current day highlighted

---

## 7. Experiment Creation Form Design

Inspired by: Asana's branching forms + Monday.com's WorkForms + Notion's database templates.

### 7.1 Full Creation Flow

The "New Experiment" flow should feel like filling out a well-designed form, not navigating a complex editor. The key insight from Asana: **branching logic** based on experiment type.

```
STEP 1: BASICS (always visible)
+------------------------------------------------------------------+
| New Experiment                                             [X]   |
+------------------------------------------------------------------+
| Title:    [GCaMP7f optostim batch 3                         ]    |
|                                                                  |
| Type:     [optogenetics v]  Status: [planned v]                  |
|                                                                  |
| Date:     [2026-03-03]      Owner:  [Alex v]                     |
+------------------------------------------------------------------+

STEP 2: FLY SOURCE (always visible)
+------------------------------------------------------------------+
| Source:   ( ) Stock  (*) Cross                                   |
|                                                                  |
| Search:   [elav-GAL4 x UAS-GCaMP7f            ] [magnifying]    |
|           +------------------------------------+                 |
|           | elav-GAL4 x UAS-GCaMP7f   (cross)  | <- autocomplete|
|           | elav-GAL4 x UAS-ChR2      (cross)  |                |
|           | UAS-GCaMP7f / CyO         (stock)  |                |
|           +------------------------------------+                 |
|                                                                  |
| Males: [5]     Females: [3]                                      |
+------------------------------------------------------------------+

STEP 3: TYPE-CONDITIONAL FIELDS
+------------------------------------------------------------------+
| --- Shown when type = immunostain or dissection ---              |
|                                                                  |
| Antibodies:                                                      |
| [anti-GFP (rabbit, 1:500, GFP)] [X]                            |
| [nc82 (mouse, 1:50, Brp)] [X]                                  |
| [+ Add antibody...]                                             |
|                                                                  |
| Stain Protocol:                                                  |
| [Fix in 4% PFA 20min, wash 3x PBS, block 1hr BSA...       ]    |
+------------------------------------------------------------------+
| --- Shown when type = optogenetics ---                           |
|                                                                  |
| (Protocol textarea with optogenetics-specific placeholder)       |
| [1. Mount flies in holder                                   ]    |
| [2. Set LED wavelength to ___nm                             ]    |
| [3. Run stimulation protocol: ___ pulses at ___Hz           ]    |
+------------------------------------------------------------------+
| --- Shown when type = behavior | vr | 2p+vr | flydisco ---      |
|                                                                  |
| (Protocol textarea with behavior-specific placeholder)           |
| Summary Plots: [+ Upload or paste URL]                           |
+------------------------------------------------------------------+

STEP 4: ALWAYS VISIBLE
+------------------------------------------------------------------+
| Protocol:                                                        |
| [                                                           ]    |
| [Free-text protocol steps...                                ]    |
|                                                                  |
| Notes:                                                           |
| [                                                           ]    |
| [Observations, issues, results...                           ]    |
|                                                                  |
| Raw Data Path:                                                   |
| [//lmb-server/data/alex/2026-03-03/optogenetics/       ] [copy] |
| (auto-suggested based on date + user + type)                     |
|                                                                  |
| Tags:                                                            |
| [calcium] [X]  [optogenetics] [X]  [+ Add tag...]              |
|                                                                  |
|                           [Cancel]  [Save Experiment]            |
+------------------------------------------------------------------+
```

### 7.2 Quick Entry Mode (Bench-Side)

Inspired by Monday.com WorkForms. A minimal form for rapid logging when standing at the bench:

```
+----------------------------------+
| Quick Log                   [X]  |
+----------------------------------+
| Title:  [                     ]  |
| Type:   [optogenetics v]        |
| Source: [search...            ]  |
| Males:  [5]   Females: [3]      |
| Date:   [today]  Owner: [Alex]  |
|                                  |
|        [Save & Add Details Later]|
+----------------------------------+
```

This creates a minimal experiment record with status "planned" that can be filled in with protocol, notes, and data references later.

### 7.3 Source Picker Component

Inspired by Notion's relation property picker:

```
+--------------------------------------------+
| Source: Stock/Cross from Flomington         |
| [Search by name or genotype...         ]   |
| +----------------------------------------+ |
| | RECENT                                 | |
| | elav-GAL4 x UAS-GCaMP7f    (cross)   | |
| | UAS-ChR2 / CyO              (stock)   | |
| | Canton-S                     (stock)   | |
| |                                        | |
| | ALL STOCKS                             | |
| | elav-GAL4                    (stock)   | |
| | UAS-GCaMP7f / CyO           (stock)   | |
| | UAS-ChR2 / CyO              (stock)   | |
| | Canton-S                     (stock)   | |
| |                                        | |
| | ALL CROSSES                            | |
| | elav-GAL4 x UAS-GCaMP7f     (cross)   | |
| | elav-GAL4 x UAS-ChR2        (cross)   | |
| +----------------------------------------+ |
| [Open in Flomington ->]                    |
+--------------------------------------------+
```

- Searches across both stocks and crosses from Flomington's localStorage/Supabase data
- Shows "Recent" section with most recently used sources
- Each item shows name and type (stock/cross)
- Selecting an item fills `sourceId`, `sourceType`, and `sourceName`
- Footer link opens Flomington in a new tab

### 7.4 Antibody Tag Input Component

Inspired by Notion's multi-select + chip/autocomplete UX patterns:

```
+--------------------------------------------+
| Antibodies:                                |
| [anti-GFP (rabbit, 1:500)] [X]            |
| [nc82 (mouse, 1:50)]       [X]            |
|                                            |
| [Type antibody name...                 ]   |
| +----------------------------------------+ |
| | SUGGESTIONS (by usage frequency)       | |
| | anti-GFP     rabbit   1:500   GFP     | |
| | nc82         mouse    1:50    Brp      | |
| | anti-ChAT    goat     1:200   ChAT    | |
| | + Create new antibody...               | |
| +----------------------------------------+ |
+--------------------------------------------+
```

When creating a new antibody:
```
+--------------------------------------------+
| New Antibody                               |
| Name:     [anti-Repo               ]      |
| Host:     [rabbit v]                       |
| Dilution: [1:500                   ]      |
| Target:   [Repo                    ]      |
|                    [Cancel]  [Add]         |
+--------------------------------------------+
```

- Autocomplete suggestions ranked by `usageCount` from the `tags` table
- Chips display name + abbreviated metadata (host, dilution)
- Tooltip on hover shows full metadata
- Creating a new antibody saves to the shared `tags` table
- Maximum of 10 suggestions shown at once (UX best practice)

---

## 8. Status Visualization Components

Inspired by Monday.com's status column, summary footer, and conditional coloring.

### 8.1 Status Badge Component

Each experiment status gets a colored pill badge:

```
[  Planned  ]  -- bg-blue-500/10 text-blue-600 border-blue-500/30
[In Progress]  -- bg-amber-500/10 text-amber-600 border-amber-500/30
[ Complete  ]  -- bg-emerald-500/10 text-emerald-600 border-emerald-500/30
[ Abandoned ]  -- bg-zinc-400/10 text-zinc-500 border-zinc-400/30
```

Badge is pill-shaped (rounded-full), with a subtle tinted background, colored text, and a thin border. Approximately 24px tall, font-size 12px, padding 2px 10px.

### 8.2 Status Summary Bar

Displayed at the top of the experiment list, above the filter row. A horizontal bar divided into colored segments proportional to experiment count:

```
+------------------------------------------------------------------+
| [========BLUE========][===============AMBER===============]      |
| [=========================GREEN=========================]        |
| [====GRAY====]                                                   |
|                                                                  |
| * Planned: 3    * In Progress: 8    * Complete: 24   * Aband: 2  |
+------------------------------------------------------------------+
```

Implementation: A flex container with 4 child divs. Each child's `flex-grow` is set to the count of experiments in that status. Minimum width of 4px so empty statuses are invisible but statuses with 1 item are still visible. Below the bar: a legend row with colored dots and counts.

Clicking a segment filters the list to that status (like Asana's clickable chart drill-down).

### 8.3 Conditional Row Styling

Based on Monday.com's conditional coloring:

| Condition | Visual Treatment | CSS |
|-----------|-----------------|-----|
| status = "abandoned" | Entire card at 50% opacity | `opacity-50` |
| status = "in-progress" AND date < 7 days ago AND no rawDataPath | Subtle amber left border | `border-l-4 border-amber-400` |
| status = "complete" AND no rawDataPath | Subtle orange left border | `border-l-4 border-orange-400` |
| status = "in-progress" | Normal display | (default) |
| status = "complete" | Normal display | (default) |
| status = "planned" AND date < today | Subtle red left border (past-due) | `border-l-4 border-red-400` |

### 8.4 Type Pill Component

Each experiment type gets a colored pill, distinct from status colors:

```
[optogenetics]  -- bg-red-500/10 text-red-700
[2p]            -- bg-violet-500/10 text-violet-700
[2p+vr]         -- bg-purple-500/10 text-purple-700
[behavior]      -- bg-cyan-500/10 text-cyan-700
[flydisco]      -- bg-teal-500/10 text-teal-700
[vr]            -- bg-indigo-500/10 text-indigo-700
[dissection]    -- bg-pink-500/10 text-pink-700
[immunostain]   -- bg-fuchsia-500/10 text-fuchsia-700
[other]         -- bg-zinc-500/10 text-zinc-700
```

### 8.5 Data Completeness Indicator

Inspired by Monday.com's Battery Widget and the Completeness Meter UX pattern.

A small circular progress indicator (16px diameter) on each experiment card showing how "complete" the record is:

**Fields checked** (each worth 1 point):
1. `protocol` is not empty
2. `notes` is not empty
3. `rawDataPath` is not empty
4. `sourceId` is not empty
5. `maleCount` or `femaleCount` > 0
6. `tags` array is not empty

**Score**: 0-6, displayed as a ring progress indicator.
- 0-2: Red ring (very incomplete)
- 3-4: Amber ring (partially complete)
- 5-6: Green ring (nearly/fully complete)

On the experiment detail page, show which fields are missing with subtle hints:
```
Protocol:  [                               ]  * Required for complete record
Notes:     [Your observations here...      ]
Raw Data:  [                               ]  * Missing -- add when available
```

**Source**: [Completeness Meter - UI Patterns](https://ui-patterns.com/patterns/CompletenessMeter), [Monday.com Battery Widget](https://support.monday.com/hc/en-us/articles/360002159360-The-Battery-Widget)

---

## 9. Color System Specification

### 9.1 Design Principles

Using Tailwind CSS v3 color palette. All colors reference the standard Tailwind palette for consistency.

- **Status colors**: Blue / Amber / Green / Gray (primary semantic meaning)
- **Type colors**: Red through Fuchsia spectrum (categorical, not semantic)
- **UI chrome**: Zinc palette (backgrounds, borders, text)
- **Accent**: Violet-500 (#8b5cf6) -- matches Flobratory's StatiCrypt theme color

### 9.2 Status Colors

| Status | Background | Text | Border | Tailwind Classes | Hex |
|--------|-----------|------|--------|-----------------|-----|
| Planned | blue-500/10 | blue-600 | blue-500/30 | `bg-blue-500/10 text-blue-600 border-blue-500/30` | #3b82f6 |
| In Progress | amber-500/10 | amber-600 | amber-500/30 | `bg-amber-500/10 text-amber-600 border-amber-500/30` | #f59e0b |
| Complete | emerald-500/10 | emerald-600 | emerald-500/30 | `bg-emerald-500/10 text-emerald-600 border-emerald-500/30` | #10b981 |
| Abandoned | zinc-400/10 | zinc-500 | zinc-400/30 | `bg-zinc-400/10 text-zinc-500 border-zinc-400/30` | #a1a1aa |

**Summary bar segment colors** (solid, not tinted):
- Planned: `bg-blue-500` (#3b82f6)
- In Progress: `bg-amber-500` (#f59e0b)
- Complete: `bg-emerald-500` (#10b981)
- Abandoned: `bg-zinc-400` (#a1a1aa)

### 9.3 Experiment Type Colors

| Type | Pill BG | Pill Text | Hex Base |
|------|---------|-----------|----------|
| optogenetics | red-500/10 | red-700 | #ef4444 |
| 2p | violet-500/10 | violet-700 | #8b5cf6 |
| 2p+vr | purple-500/10 | purple-700 | #a855f7 |
| behavior | cyan-500/10 | cyan-700 | #06b6d4 |
| flydisco | teal-500/10 | teal-700 | #14b8a6 |
| vr | indigo-500/10 | indigo-700 | #6366f1 |
| dissection | pink-500/10 | pink-700 | #ec4899 |
| immunostain | fuchsia-500/10 | fuchsia-700 | #d946ef |
| other | zinc-500/10 | zinc-700 | #71717a |

### 9.4 UI Chrome Colors

| Element | Tailwind | Notes |
|---------|----------|-------|
| Page background | zinc-950 (#09090b) | Dark mode, matches Flomington |
| Card background | zinc-900 (#18181b) | Slightly lighter than page |
| Card border | zinc-800 (#27272a) | Subtle border |
| Primary text | zinc-100 (#f4f4f5) | High contrast on dark |
| Secondary text | zinc-400 (#a1a1aa) | Metadata, timestamps |
| Accent | violet-500 (#8b5cf6) | Links, active states, primary buttons |
| Accent hover | violet-400 (#a78bfa) | Hover state for accent elements |
| Destructive | red-500 (#ef4444) | Delete buttons, error states |
| Success | emerald-500 (#10b981) | Save confirmation, sync success |
| Warning | amber-500 (#f59e0b) | Incomplete data, overdue |

### 9.5 Tag Colors

Tags from the `tags` table have user-assigned colors. Default palette for auto-assignment:

```
const TAG_COLORS = [
  '#3b82f6', // blue
  '#8b5cf6', // violet
  '#ec4899', // pink
  '#ef4444', // red
  '#f59e0b', // amber
  '#10b981', // emerald
  '#06b6d4', // cyan
  '#6366f1', // indigo
  '#14b8a6', // teal
  '#f97316', // orange
];
```

New tags get the next color in the rotation. Users can change a tag's color in settings.

---

## 10. React Component Specifications

All components are inline in a single `index.html` file using React 18 + Tailwind CSS via CDN, consistent with Flomington's architecture. No build step, no npm dependencies.

### 10.1 StatusBadge

```jsx
// Props: { status: 'planned' | 'in-progress' | 'complete' | 'abandoned' }
const STATUS_STYLES = {
  planned:       'bg-blue-500/10 text-blue-400 border border-blue-500/30',
  'in-progress': 'bg-amber-500/10 text-amber-400 border border-amber-500/30',
  complete:      'bg-emerald-500/10 text-emerald-400 border border-emerald-500/30',
  abandoned:     'bg-zinc-500/10 text-zinc-500 border border-zinc-500/30',
};
const STATUS_LABELS = {
  planned: 'Planned', 'in-progress': 'In Progress',
  complete: 'Complete', abandoned: 'Abandoned',
};

function StatusBadge({ status }) {
  return React.createElement('span', {
    className: `inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium ${STATUS_STYLES[status]}`
  }, STATUS_LABELS[status]);
}
```

### 10.2 TypePill

```jsx
const TYPE_STYLES = {
  optogenetics: 'bg-red-500/10 text-red-400',
  '2p':         'bg-violet-500/10 text-violet-400',
  '2p+vr':      'bg-purple-500/10 text-purple-400',
  behavior:     'bg-cyan-500/10 text-cyan-400',
  flydisco:     'bg-teal-500/10 text-teal-400',
  vr:           'bg-indigo-500/10 text-indigo-400',
  dissection:   'bg-pink-500/10 text-pink-400',
  immunostain:  'bg-fuchsia-500/10 text-fuchsia-400',
  other:        'bg-zinc-500/10 text-zinc-400',
};

function TypePill({ type }) {
  return React.createElement('span', {
    className: `inline-flex items-center px-2 py-0.5 rounded text-xs font-medium ${TYPE_STYLES[type]}`
  }, type);
}
```

### 10.3 StatusSummaryBar

```jsx
// Props: { experiments: Array }
function StatusSummaryBar({ experiments }) {
  const counts = { planned: 0, 'in-progress': 0, complete: 0, abandoned: 0 };
  experiments.forEach(e => { counts[e.status] = (counts[e.status] || 0) + 1; });
  const total = experiments.length || 1;

  const SEGMENT_COLORS = {
    planned: 'bg-blue-500', 'in-progress': 'bg-amber-500',
    complete: 'bg-emerald-500', abandoned: 'bg-zinc-500',
  };

  return React.createElement('div', { className: 'space-y-1' },
    // Bar
    React.createElement('div', { className: 'flex h-2 rounded-full overflow-hidden bg-zinc-800' },
      Object.entries(counts).filter(([,c]) => c > 0).map(([status, count]) =>
        React.createElement('div', {
          key: status,
          className: `${SEGMENT_COLORS[status]} cursor-pointer hover:opacity-80 transition`,
          style: { flexGrow: count },
          title: `${STATUS_LABELS[status]}: ${count}`,
        })
      )
    ),
    // Legend
    React.createElement('div', { className: 'flex gap-4 text-xs text-zinc-400' },
      Object.entries(counts).map(([status, count]) =>
        React.createElement('span', { key: status, className: 'flex items-center gap-1' },
          React.createElement('span', {
            className: `w-2 h-2 rounded-full ${SEGMENT_COLORS[status]}`
          }),
          `${STATUS_LABELS[status]}: ${count}`
        )
      )
    )
  );
}
```

### 10.4 ExperimentCard (List View)

```jsx
// Props: { experiment, onClick }
function ExperimentCard({ experiment: e, onClick }) {
  const rowClass = e.status === 'abandoned' ? 'opacity-50' : '';
  const borderClass =
    e.status === 'in-progress' && !e.rawDataPath &&
    daysSince(e.date) > 7 ? 'border-l-4 border-amber-400' :
    e.status === 'complete' && !e.rawDataPath ? 'border-l-4 border-orange-400' : '';

  return React.createElement('div', {
    className: `bg-zinc-900 border border-zinc-800 rounded-lg p-3 cursor-pointer
                hover:border-zinc-700 transition ${rowClass} ${borderClass}`,
    onClick,
  },
    // Row 1: Status badge, title, type pill, date, owner
    React.createElement('div', { className: 'flex items-center gap-2 flex-wrap' },
      React.createElement(StatusBadge, { status: e.status }),
      React.createElement('span', { className: 'font-medium text-zinc-100 truncate' }, e.title),
      React.createElement(TypePill, { type: e.type }),
      React.createElement('span', { className: 'text-zinc-500 text-sm ml-auto' }, formatDate(e.date)),
      React.createElement('span', { className: 'text-zinc-500 text-sm' }, e.owner),
    ),
    // Row 2: Source, fly counts, raw data path
    React.createElement('div', { className: 'flex items-center gap-3 mt-1 text-sm text-zinc-400' },
      e.sourceName && React.createElement('span', {
        className: 'text-violet-400 hover:underline cursor-pointer',
      }, e.sourceName),
      (e.maleCount || e.femaleCount) && React.createElement('span', {},
        `${e.maleCount || 0}m ${e.femaleCount || 0}f`),
      e.rawDataPath && React.createElement('span', {
        className: 'font-mono text-xs truncate max-w-48',
      }, e.rawDataPath),
    ),
    // Row 3: Tags
    e.tags?.length > 0 && React.createElement('div', { className: 'flex gap-1 mt-1.5 flex-wrap' },
      e.tags.map(tag => React.createElement('span', {
        key: tag,
        className: 'px-1.5 py-0.5 rounded text-xs bg-zinc-800 text-zinc-400',
      }, tag))
    ),
  );
}
```

### 10.5 KanbanBoard

```jsx
// Uses HTML5 Drag and Drop API -- no library needed
// Based on: https://dev.to/nasif2ahmed/drag-and-drop-kanban-board-from-scratch-with-react-1j9a

function KanbanBoard({ experiments, onStatusChange }) {
  const [draggedId, setDraggedId] = React.useState(null);

  const columns = ['planned', 'in-progress', 'complete', 'abandoned'];

  const handleDragStart = (e, id) => { setDraggedId(id); };
  const handleDragOver = (e) => { e.preventDefault(); };
  const handleDrop = (e, newStatus) => {
    e.preventDefault();
    if (draggedId) { onStatusChange(draggedId, newStatus); setDraggedId(null); }
  };

  return React.createElement('div', { className: 'grid grid-cols-4 gap-3' },
    columns.map(status => {
      const items = experiments.filter(e => e.status === status);
      return React.createElement('div', {
        key: status,
        className: 'space-y-2',
        onDragOver: handleDragOver,
        onDrop: (e) => handleDrop(e, status),
      },
        // Column header
        React.createElement('div', {
          className: `rounded-lg p-2 text-sm font-medium text-center ${
            status === 'planned' ? 'bg-blue-500/20 text-blue-400' :
            status === 'in-progress' ? 'bg-amber-500/20 text-amber-400' :
            status === 'complete' ? 'bg-emerald-500/20 text-emerald-400' :
            'bg-zinc-500/20 text-zinc-400'
          }`,
        }, `${STATUS_LABELS[status]} (${items.length})`),
        // Cards
        ...items.map(exp =>
          React.createElement('div', {
            key: exp.id,
            draggable: true,
            onDragStart: (e) => handleDragStart(e, exp.id),
            className: 'bg-zinc-900 border border-zinc-800 rounded-lg p-2.5 cursor-grab ' +
                       'hover:border-zinc-700 active:cursor-grabbing text-sm',
          },
            React.createElement('div', { className: 'font-medium text-zinc-200 truncate' }, exp.title),
            React.createElement('div', { className: 'flex items-center gap-1.5 mt-1' },
              React.createElement(TypePill, { type: exp.type }),
              React.createElement('span', { className: 'text-zinc-500 text-xs' }, formatDate(exp.date)),
            ),
            React.createElement('div', { className: 'text-zinc-500 text-xs mt-1' },
              exp.sourceName || 'No source'),
          )
        ),
      );
    })
  );
}
```

### 10.6 CompletenessRing

```jsx
// Props: { experiment }
function CompletenessRing({ experiment: e }) {
  const fields = [
    !!e.protocol, !!e.notes, !!e.rawDataPath,
    !!e.sourceId, (e.maleCount > 0 || e.femaleCount > 0),
    e.tags?.length > 0,
  ];
  const filled = fields.filter(Boolean).length;
  const total = fields.length;
  const pct = filled / total;
  const color = pct < 0.4 ? '#ef4444' : pct < 0.8 ? '#f59e0b' : '#10b981';
  const r = 7; const circ = 2 * Math.PI * r;
  const offset = circ * (1 - pct);

  return React.createElement('svg', {
    width: 20, height: 20, className: 'inline-block',
    title: `${filled}/${total} fields complete`,
  },
    React.createElement('circle', {
      cx: 10, cy: 10, r, fill: 'none', stroke: '#27272a', strokeWidth: 2.5,
    }),
    React.createElement('circle', {
      cx: 10, cy: 10, r, fill: 'none', stroke: color, strokeWidth: 2.5,
      strokeDasharray: circ, strokeDashoffset: offset,
      strokeLinecap: 'round',
      transform: 'rotate(-90 10 10)',
    }),
  );
}
```

### 10.7 TagAutocomplete

```jsx
// Props: { tags, allTags, onChange }
// allTags: sorted by usageCount descending
function TagAutocomplete({ tags, allTags, onChange }) {
  const [input, setInput] = React.useState('');
  const [showSuggestions, setShowSuggestions] = React.useState(false);

  const suggestions = allTags
    .filter(t => t.name.toLowerCase().includes(input.toLowerCase()))
    .filter(t => !tags.includes(t.name))
    .slice(0, 10); // Max 10 suggestions (UX best practice)

  const addTag = (name) => {
    onChange([...tags, name]);
    setInput('');
    setShowSuggestions(false);
  };

  const removeTag = (name) => onChange(tags.filter(t => t !== name));

  return React.createElement('div', { className: 'space-y-1' },
    // Existing tags as chips
    React.createElement('div', { className: 'flex flex-wrap gap-1' },
      tags.map(tag => React.createElement('span', {
        key: tag,
        className: 'inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-xs ' +
                   'bg-violet-500/10 text-violet-400 border border-violet-500/20',
      },
        tag,
        React.createElement('button', {
          onClick: () => removeTag(tag),
          className: 'hover:text-violet-200',
        }, '\u00d7'),
      )),
    ),
    // Input with autocomplete
    React.createElement('div', { className: 'relative' },
      React.createElement('input', {
        type: 'text', value: input,
        onChange: (e) => { setInput(e.target.value); setShowSuggestions(true); },
        onFocus: () => setShowSuggestions(true),
        onKeyDown: (e) => {
          if (e.key === 'Enter' && input.trim()) {
            addTag(input.trim()); e.preventDefault();
          }
        },
        placeholder: 'Add tag...',
        className: 'w-full bg-zinc-800 border border-zinc-700 rounded px-2 py-1 text-sm text-zinc-200',
      }),
      showSuggestions && suggestions.length > 0 && React.createElement('div', {
        className: 'absolute z-10 mt-1 w-full bg-zinc-800 border border-zinc-700 rounded shadow-lg max-h-48 overflow-y-auto',
      },
        suggestions.map(s => React.createElement('button', {
          key: s.name,
          onClick: () => addTag(s.name),
          className: 'w-full text-left px-2 py-1.5 text-sm text-zinc-300 hover:bg-zinc-700 flex justify-between',
        },
          React.createElement('span', {}, s.name),
          React.createElement('span', { className: 'text-zinc-500 text-xs' }, `used ${s.usageCount}x`),
        )),
      ),
    ),
  );
}
```

### 10.8 ViewSwitcher

```jsx
function ViewSwitcher({ view, onViewChange }) {
  const views = [
    { id: 'list', label: 'List', icon: '\u2630' },
    { id: 'board', label: 'Board', icon: '\u25a6' },
    { id: 'gallery', label: 'Gallery', icon: '\u25a3' },
  ];
  return React.createElement('div', {
    className: 'inline-flex bg-zinc-800 rounded-lg p-0.5',
  },
    views.map(v => React.createElement('button', {
      key: v.id,
      onClick: () => onViewChange(v.id),
      className: `px-3 py-1 rounded-md text-sm transition ${
        view === v.id ? 'bg-zinc-700 text-zinc-100' : 'text-zinc-400 hover:text-zinc-200'
      }`,
    }, `${v.icon} ${v.label}`)),
  );
}
```

### 10.9 GroupBySelector

```jsx
function GroupBySelector({ groupBy, onGroupByChange }) {
  const options = [
    { value: 'month', label: 'Month' },
    { value: 'type', label: 'Type' },
    { value: 'owner', label: 'Owner' },
    { value: 'status', label: 'Status' },
    { value: 'none', label: 'None' },
  ];
  return React.createElement('select', {
    value: groupBy,
    onChange: (e) => onGroupByChange(e.target.value),
    className: 'bg-zinc-800 border border-zinc-700 rounded px-2 py-1 text-sm text-zinc-300',
  },
    options.map(o => React.createElement('option', { key: o.value, value: o.value }, o.label))
  );
}
```

### 10.10 FilterChips

```jsx
function FilterChips({ filters, onFilterChange }) {
  // filters: { type: string|null, status: string|null, owner: string|null, dateRange: string }
  const chips = [
    { key: 'type', label: 'Type', options: ['optogenetics','2p','2p+vr','behavior','flydisco','vr','dissection','immunostain','other'] },
    { key: 'status', label: 'Status', options: ['planned','in-progress','complete','abandoned'] },
    { key: 'owner', label: 'Owner', options: [] }, // populated dynamically
  ];

  return React.createElement('div', { className: 'flex flex-wrap gap-2' },
    chips.map(chip =>
      React.createElement('select', {
        key: chip.key,
        value: filters[chip.key] || '',
        onChange: (e) => onFilterChange(chip.key, e.target.value || null),
        className: `bg-zinc-800 border rounded px-2 py-1 text-sm ${
          filters[chip.key]
            ? 'border-violet-500/50 text-violet-400'
            : 'border-zinc-700 text-zinc-400'
        }`,
      },
        React.createElement('option', { value: '' }, `${chip.label}: All`),
        chip.options.map(o => React.createElement('option', { key: o, value: o }, o)),
      )
    )
  );
}
```

---

## 11. Automation Rules Specification

Inspired by Monday.com's trigger/condition/action recipes and Asana's rules engine. These are client-side automations implemented in the React save/update logic -- not server-side workflows.

### 11.1 Rule Format

```
WHEN <trigger>
  IF <condition>
  THEN <action>
```

### 11.2 v1 Rules (Ship at Launch)

| # | Trigger | Condition | Action | Implementation |
|---|---------|-----------|--------|----------------|
| R1 | Status changes | to "in-progress" | Set `date` to today if date is empty | In status change handler |
| R2 | Any field saved | (always) | Set `updatedAt` = now, `updatedBy` = current user | In save handler |
| R3 | Any field saved | Field value changed | Append to `editHistory` array | In save handler, compare old vs new |
| R4 | Experiment created | (always) | Set `status` = "planned", `date` = today, `owner` = current user | In creation handler defaults |
| R5 | Type changed | (always) | Show/hide type-conditional sections | React conditional rendering |
| R6 | Experiment created | `type` is set | Auto-suggest `rawDataPath` pattern | String template: `//lmb-server/data/{owner}/{date}/{type}/` |
| R7 | Source selected | Source found in Flomington | Auto-fill `sourceName`, `sourceType` from Flomington data | Source picker onChange handler |

### 11.3 v2 Rules (Post-Launch)

| # | Trigger | Condition | Action | Implementation |
|---|---------|-----------|--------|----------------|
| R8 | Status changes | to "complete" | Validate: warn if `rawDataPath` is empty | Toast warning: "No raw data path -- add one?" |
| R9 | Status changes | to "complete" | Validate: warn if `protocol` is empty | Toast warning |
| R10 | Experiment viewed | Status = "planned" AND date < today | Show banner: "This experiment is past its planned date" | Conditional banner in detail view |
| R11 | Any experiment saved | `editHistory` length > 50 | Trim oldest entries to keep 50 | Array slice in save handler |
| R12 | Tag added to experiment | Tag not in `tags` table | Create new tag with `usageCount: 1` | Save to tags table |
| R13 | Tag added to experiment | Tag exists in `tags` table | Increment `usageCount` | Update tags table |

### 11.4 Pseudo-Code for Core Rule Engine

```jsx
function applyRules(oldExperiment, newExperiment, currentUser) {
  const changes = {};
  const warnings = [];

  // R1: Auto-set date on status change to in-progress
  if (newExperiment.status === 'in-progress' &&
      oldExperiment.status !== 'in-progress' && !newExperiment.date) {
    changes.date = new Date().toISOString().split('T')[0];
  }

  // R2: Always update metadata
  changes.updatedAt = new Date().toISOString();
  changes.updatedBy = currentUser;

  // R3: Track field changes in editHistory
  const trackedFields = ['title','type','status','date','owner','sourceId',
    'maleCount','femaleCount','protocol','notes','rawDataPath','tags'];
  const edits = [];
  for (const field of trackedFields) {
    if (JSON.stringify(oldExperiment[field]) !== JSON.stringify(newExperiment[field])) {
      edits.push({
        user: currentUser, field,
        oldValue: oldExperiment[field],
        newValue: newExperiment[field],
        timestamp: new Date().toISOString(),
      });
    }
  }
  if (edits.length > 0) {
    changes.editHistory = [...(oldExperiment.editHistory || []), ...edits].slice(-50);
  }

  // R6: Auto-suggest raw data path on creation
  if (!oldExperiment.id && newExperiment.type && !newExperiment.rawDataPath) {
    const dateStr = (newExperiment.date || new Date().toISOString().split('T')[0]);
    changes.rawDataPath = `//lmb-server/data/${currentUser.toLowerCase()}/${dateStr}/${newExperiment.type}/`;
  }

  // R8: Warn on complete without raw data
  if (newExperiment.status === 'complete' && !newExperiment.rawDataPath) {
    warnings.push('Experiment marked complete but has no raw data path.');
  }

  return { changes, warnings };
}
```

---

## 12. Notion Template Structures Mapped to Flobratory

This section maps the database structures found in popular Notion lab templates to Flobratory's data model, showing how Flobratory consolidates multiple Notion databases into a single, purpose-built schema.

### 12.1 She Sciences Template -> Flobratory Mapping

| She Sciences Database | She Sciences Properties | Flobratory Field | Notes |
|----------------------|------------------------|-----------------|-------|
| **Daily Lab Notebook** | Date | `date` | Direct mapping |
| | Project (relation) | N/A | Flobratory is the project |
| | Tasks & Experiments (relation) | `id` (self) | The experiment IS the entry |
| | Goals | `notes` (prefix) | Could be a section within notes |
| | Schedule | N/A | Not tracked; use date |
| | Results | `notes` (suffix) | Could be a section within notes |
| | Page body (free-text) | `protocol` + `notes` | Split into two fields |
| **Research Projects Tasks** | Project | N/A | Single project (fly lab) |
| | Goals | `protocol` | What you plan to do |
| | Due Date | `date` | Direct mapping |
| | Status | `status` | Direct mapping |
| **Protocols** | Methodology | `protocol` | Direct mapping |
| | Notes | `notes` | Direct mapping |
| | Related experiments (relation) | `id` (implicit) | Protocol is inline, not a separate entity |

**Key insight**: Notion uses separate databases for notebooks, tasks, and protocols that link together via relations. Flobratory collapses all of this into a single `experiments` table where protocol and notes are fields on the experiment record. This is simpler but less flexible.

**Trade-off**: Flobratory cannot share a protocol across multiple experiments (Notion can via relations). If this becomes a need, a separate `protocols` table could be added in v2.

### 12.2 AstroBetter Template -> Flobratory Mapping

| AstroBetter Database | AstroBetter Properties | Flobratory Field | Notes |
|---------------------|----------------------|-----------------|-------|
| **Projects** | Title | `title` | Direct mapping |
| | GitHub Link | N/A | Not relevant for fly lab |
| | Priority | N/A | Could add priority field later |
| | Progress % | Computed from completeness | Data completeness indicator |
| | Status | `status` | Direct mapping |
| **Research Diary** | Date | `date` | Direct mapping |
| | Entry Type (code/problem/resolution/idea) | `tags` | Use tags to categorize entries |
| | Linked Projects (relation) | N/A | Single context |
| | Page body | `notes` | Free-text observations |
| **Action Items** | Task description | N/A | Not tracked as separate items |
| | Due date | N/A | -- |
| | Linked project | N/A | -- |

**Key insight**: AstroBetter's "typed research diary" (entries categorized as code/problem/resolution/idea) is a powerful pattern. Flobratory could adopt this via tags: `[problem]`, `[resolution]`, `[idea]`, `[method-change]` tags on experiments to categorize the nature of the entry.

### 12.3 Experiment Type Templates

Each Flobratory experiment type maps to a Notion-style database template with pre-filled properties:

#### Optogenetics Template
```
type:        "optogenetics"
status:      "planned"
date:        today
owner:       current user
protocol:    "1. Mount flies in holder\n2. Set LED wavelength to ___nm\n
              3. Set pulse frequency: ___Hz, duty cycle: ___%\n
              4. Run stimulation protocol for ___min\n
              5. Record response\n6. Return flies to vial"
rawDataPath: "//lmb-server/data/{owner}/{date}/optogenetics/"
tags:        ["optogenetics"]
```

#### Immunostain Template
```
type:        "immunostain"
status:      "planned"
date:        today
owner:       current user
protocol:    "1. Dissect brains in PBS\n2. Fix in 4% PFA for 20min at RT\n
              3. Wash 3x5min in PBT (0.3% Triton)\n
              4. Block in 5% NGS/PBT for 1hr\n
              5. Primary antibody: ___ at ___ dilution, overnight 4C\n
              6. Wash 3x15min PBT\n7. Secondary antibody: ___ at ___ dilution, 2hr RT\n
              8. Wash 3x15min PBT\n9. Mount in Vectashield"
rawDataPath: "//lmb-server/data/{owner}/{date}/immunostain/"
tags:        ["immunostain"]
antibodies:  []  // empty, user fills in
```

#### Behavior Template
```
type:        "behavior"
status:      "planned"
date:        today
owner:       current user
protocol:    "1. Prepare arena/chamber\n2. Load flies (genotype: ___, age: ___d)\n
              3. Acclimate for ___min\n4. Start recording\n
              5. Run protocol for ___min\n6. Stop recording\n
              7. Score/analyze behavior"
rawDataPath: "//lmb-server/data/{owner}/{date}/behavior/"
tags:        ["behavior"]
```

#### 2-Photon (2p) Template
```
type:        "2p"
status:      "planned"
date:        today
owner:       current user
protocol:    "1. Anesthetize fly on cold plate\n2. Mount under 2p microscope\n
              3. Locate ROI\n4. Set imaging parameters: ___x___ px, ___Hz\n
              5. Record baseline ___s\n6. Deliver stimulus\n
              7. Record response ___s\n8. Save .tif stack"
rawDataPath: "//lmb-server/data/{owner}/{date}/2p/"
tags:        ["2-photon", "calcium-imaging"]
```

---

## 13. User Adoption Strategy

Based on research into what makes lab software sticky, combined with lessons from why labs adopt Notion/Asana/Monday.com.

### 13.1 Why Scientists Adopt Tools

From the research:
1. **Zero friction to start** -- Notion wins because it is free and requires no IT approval. Flobratory should have the same: open URL, enter password, start using.
2. **Immediate value** -- the tool must be useful on day one, not after weeks of configuration. Demo data shows what is possible.
3. **Low learning curve** -- feels familiar (spreadsheet, form, card). No training needed.
4. **Solves a real pain** -- "I cannot find my experiment data" is the pain. Flobratory directly addresses it.
5. **Social proof** -- if one lab member uses it and shares useful links, others follow.

### 13.2 Adoption Playbook for Flobratory

#### Phase 1: Seed (Week 1)
- Deploy with StatiCrypt password (same as Flomington -- already known)
- Load demo data (6-8 realistic experiments covering each type)
- Demo data should use realistic names, dates, protocols, and LMB paths
- Allow users to dismiss all demo data with a single click (UX best practice from onboarding research)
- Share the URL in lab Slack/email: "Flobratory is live -- track your experiments here"

#### Phase 2: Anchor (Weeks 2-4)
- The lab PI (Flo) creates 2-3 real experiments to normalize usage
- Cross-link from Flomington: when viewing a stock's exp bank, show "View in Flobratory" links
- This creates a pull from the existing tool (Flomington) to the new one (Flobratory)
- Encourage "Quick Log" mode for bench-side use during experiments

#### Phase 3: Habit (Months 2-3)
- Track adoption via Supabase query: experiments per user per week
- If adoption stalls, identify friction: too many fields? slow loading? missing feature?
- Add features based on actual usage patterns, not speculation
- The edit history feature creates accountability: "Alex last edited 3 days ago"

### 13.3 Sticky Features (What Keeps Users Coming Back)

| Feature | Why It Is Sticky | Source Inspiration |
|---------|-----------------|-------------------|
| **Cross-links to Flomington** | Users already in Flomington get pulled to Flobratory | Notion relations |
| **Raw data path with copy button** | "Where is my data?" is the most common question | Monday.com link column |
| **Source picker showing Flomington stocks** | Saves typing and ensures accuracy | Notion relation picker |
| **Status board view** | Visual, satisfying to drag experiments to "Complete" | All three tools |
| **Gallery view with z-stack thumbnails** | Visually browsing past immunostains is compelling | Notion gallery |
| **Tag autocomplete** | Builds a shared vocabulary over time | Notion multi-select |
| **Edit history** | "Who changed this?" is answered instantly | All three tools |
| **Type-conditional fields** | Only see relevant fields; no clutter | Asana branching forms |

### 13.4 Anti-Patterns to Avoid

1. **Do not require all fields** -- let users save incomplete experiments (Quick Log mode)
2. **Do not require training** -- the UI should be self-explanatory
3. **Do not add features before they are needed** -- start minimal, add based on feedback
4. **Do not break the Flomington workflow** -- Flobratory should enhance it, not replace it
5. **Do not require internet** -- localStorage-first means it works at the bench even with no WiFi

---

## 14. Top 15 Features to Steal

Prioritized by impact, with implementation difficulty and React component specification.

| # | Feature | Source | Description | Difficulty | Priority | Component |
|---|---------|--------|-------------|-----------|----------|-----------|
| 1 | **Color-coded status badges** | Monday.com | Vibrant colors for each status as pill badges | EASY | P0 | `StatusBadge` |
| 2 | **Board/kanban view** | All three | Drag-and-drop columns for experiment statuses | MEDIUM | P0 | `KanbanBoard` |
| 3 | **Type-conditional fields** | Asana forms | Show/hide sections based on experiment type | EASY | P0 | Conditional rendering in editor |
| 4 | **Searchable source picker** | Notion relations | Search Flomington stocks/crosses with autocomplete | MEDIUM | P0 | `SourcePicker` |
| 5 | **Tag autocomplete** | Notion multi-select | Suggestions ranked by usage frequency | EASY | P0 | `TagAutocomplete` |
| 6 | **Gallery view with thumbnails** | Notion gallery | Card grid with z-stack/plot images | MEDIUM | P1 | `GalleryView` |
| 7 | **Status summary bar** | Monday.com | Colored proportional bar at list top | EASY | P1 | `StatusSummaryBar` |
| 8 | **Experiment type templates** | All three | One-click creation with pre-filled fields | MEDIUM | P1 | Template definitions + creation handler |
| 9 | **Quick-entry mode** | Monday.com WorkForms | Minimal bench-side form | EASY | P1 | `QuickLogForm` |
| 10 | **Group-by controls** | Monday.com | Group list by type, owner, status, month | MEDIUM | P1 | `GroupBySelector` + grouping logic |
| 11 | **Edit history UI** | Notion version history | Expandable section showing field-level changes | EASY | P1 | `EditHistory` |
| 12 | **Auto-suggest raw data path** | Original | Generate path from date + user + type | EASY | P1 | String template in creation handler |
| 13 | **Data completeness indicator** | Monday.com battery | Ring showing % of fields filled | EASY | P2 | `CompletenessRing` |
| 14 | **Collapsible sections** | Notion toggles | Expandable protocol/notes/metadata sections | EASY | P2 | Toggle/accordion in editor |
| 15 | **Inline chart summary** | Monday.com dashboards | Small status/type charts at list top | MEDIUM | P2 | SVG donut + bar chart |

### Implementation Roadmap

**Phase 1 (v1 launch)** -- P0 items (#1-5):
- StatusBadge, TypePill, ViewSwitcher
- KanbanBoard with HTML5 drag-and-drop
- Type-conditional field rendering in experiment editor
- SourcePicker reading from Flomington localStorage/Supabase
- TagAutocomplete with usageCount ranking

**Phase 2 (v1.1)** -- P1 items (#6-12):
- GalleryView with cover images
- StatusSummaryBar
- Experiment type template definitions
- QuickLogForm modal
- GroupBySelector + grouping logic
- EditHistory expandable section
- rawDataPath auto-suggestion

**Phase 3 (v2)** -- P2 items (#13-15):
- CompletenessRing SVG component
- Collapsible sections with toggle
- Inline donut/bar charts (pure SVG, no chart library)

---

## 15. Appendix: All Sources

### Notion Lab Templates
- [Lab Notebook Template by Madan Mohan - Notion Marketplace](https://www.notion.com/templates/lab-notebook)
- [Research Lab Notebook Template - Notion Marketplace](https://www.notion.com/templates/research-lab-notebook)
- [Academic Research Lab Manager - Notion Marketplace](https://www.notion.com/templates/academic-research-lab-manager)
- [She Sciences Research Lab Notebook - Gumroad](https://shesciencesblog.gumroad.com/l/researchlabnotebooknotiontemplate)
- [Revolting Science Resources - Lab Notebook](https://www.revoltingscienceresources.com/store/p/notion-lab-notebook-template)
- [The Electronic Lab Notebook Template - Notion Marketplace](https://www.notion.com/templates/the-electronic-lab-notebook)
- [Experiment Results 2026 Template - Notion Marketplace](https://www.notion.com/templates/experiment-results)
- [Research Project Tracker - Notion Marketplace](https://www.notion.com/templates/research-project-tracker)
- [PhD Essentials Template - Pitch Science](https://www.lilymaytoomey.com/post/postgraduate-notion-template)
- [Free Academic Research Templates - Notion](https://www.notion.com/templates/category/free-academic-research-templates)

### Blog Posts and Guides
- [How to Use Notion as a Research Lab Notebook - She Sciences](https://shesciences.com/how-to-use-notion-as-a-research-lab-notebook/)
- [Notion for Research Groups - Paperpile](https://paperpile.com/blog/notion-research-groups/)
- [Tools for Scientist Workflows Part 5: Notion - AstroBetter](https://www.astrobetter.com/blog/2024/02/19/tools-for-scientist-workflows-part-5-notion-project-management/)
- [Why I use Notion for my PhD - Nature](https://www.nature.com/articles/d41586-023-03323-9)
- [Academic Research with Notion 2025 - NotionHighlights](https://www.notionhighlights.com/blog/Academic-Research-with-Notion-Complete-System-for-Researchers-in-2025)
- [Notion for Academic Research - Girl Knows Tech](https://girlknowstech.com/academic-research-notion/)
- [PhDHacksLab - Notion PhD Workflow](https://phdhackslab.blogspot.com/2025/04/how-to-use-notion-to-manage-my-entire.html)
- [Organizing PhD with Notion + Zotero - Medium](https://medium.com/@sanat.thukral/organising-your-phd-using-notion-zotero-175dfebc0206)
- [Notion for Research Note-Taking - Medium](https://medium.com/swlh/how-to-use-notion-for-research-6003ed8cc07b)
- [Agile PM for Biologists - BiteSizeBio](https://bitesizebio.com/85737/agile-project-management-biologists/)
- [Best PM Software for Biologists - Kosmo](https://www.joinkosmo.com/project-management-software-for-biologists/)
- [Scispot + Monday.com Integration](https://www.scispot.com/blog/connect-monday-com-with-scispot---lab-project-management)

### Notion Technical Documentation
- [Relations & Rollups - Notion Help](https://www.notion.com/help/relations-and-rollups)
- [Using Relation & Rollup Properties - Notion Guide](https://www.notion.com/help/guides/using-relation-and-rollup-properties)
- [Gallery View - Notion Help](https://www.notion.com/help/galleries)
- [Gallery View Guide 2026 - Super.so](https://super.so/blog/notion-gallery-view-a-comprehensive-guide)
- [Timeline View - Notion Help](https://www.notion.com/help/timelines)
- [When to Use Each Database View - Notion](https://www.notion.com/help/guides/when-to-use-each-type-of-database-view)
- [Notion VIP: Compare Database Formats](https://www.notion.vip/insights/compare-and-configure-notion-s-database-formats-tables-lists-galleries-boards-and-timelines)
- [Notion API - Property Object](https://developers.notion.com/reference/property-object)
- [Notion Formulas Intro](https://www.notion.com/help/formulas)
- [Notion VIP: Formula Examples](https://www.notion.vip/insights/simple-useful-formula-examples)
- [Calculate Progress - Notion VIP](https://uno.notion.vip/calculate-and-visualize-progress/)
- [Notion Buttons](https://www.notion.com/help/buttons)
- [Notion Offline Limitations - Notion Backups](https://notionbackups.com/guides/notion-offline-mode)

### Asana Documentation
- [Asana Custom Fields](https://asana.com/features/project-management/custom-fields)
- [Asana Custom Fields API](https://developers.asana.com/docs/custom-fields-guide)
- [Asana Formula Custom Fields](https://help.asana.com/hc/en-us/articles/15956483311259-Formula-custom-fields)
- [Asana Forms Branching](https://asana.com/inside-asana/forms-branching-customization)
- [Asana Forms Branching Help](https://help.asana.com/s/article/how-to-use-forms-branching?language=en_US)
- [Asana Rules](https://asana.com/features/workflow-automation/rules)
- [Asana Rule Triggers](https://help.asana.com/s/article/rule-triggers?language=en_US)
- [Asana Project Views](https://asana.com/features/project-management/project-views)
- [Asana Milestones](https://blog.asana.com/2019/02/new-milestones-visualize-project-progress/)
- [Asana Templates](https://asana.com/features/workflow-automation/project-task-templates)
- [Asana Reporting Guide](https://projectmanagers.net/asana-reporting-guide-dashboards-charts-graphs/)
- [Asana Chart Styles](https://help.asana.com/s/article/chart-styles?language=en_US)
- [Asana vs Monday.com - Tech.co](https://tech.co/project-management-software/asana-vs-monday)
- [Asana vs Monday.com - Monday.com Blog](https://monday.com/blog/reviews/asana-vs-monday-com-which-to-choose/)
- [Asana Clinical Research Management](https://asana.com/uses/clinical-research-management)

### Monday.com Documentation
- [Monday.com Column Types](https://support.monday.com/hc/en-us/articles/115005310285-Available-column-types-on-monday-com)
- [Monday.com Column Types API](https://developer.monday.com/api-reference/reference/column-types-reference)
- [Monday.com Status Column](https://support.monday.com/hc/en-us/articles/360001269685-The-Status-Column)
- [Monday.com Conditional Coloring](https://support.monday.com/hc/en-us/articles/360015468399-Conditional-Coloring)
- [Monday.com Automations](https://support.monday.com/hc/en-us/articles/360001222900-Get-started-with-monday-automations)
- [Monday.com WorkForms](https://support.monday.com/hc/en-us/articles/360000358700-Get-started-with-WorkForms)
- [Monday.com WorkForms Conditional Logic](https://support.monday.com/hc/en-us/articles/27989721912722-Using-conditional-logic-in-WorkForms)
- [Monday.com WorkForms Question Types](https://support.monday.com/hc/en-us/articles/22630036771986-WorkForms-question-types)
- [Monday.com Battery Widget](https://support.monday.com/hc/en-us/articles/360002159360-The-Battery-Widget)
- [Monday.com Dashboards](https://support.monday.com/hc/en-us/sections/360000754119-Dashboards)
- [Monday.com Group By](https://support.monday.com/hc/en-us/articles/4452237638546-Group-your-board-by-anything)
- [Monday.com Subitems](https://support.monday.com/hc/en-us/articles/360011905480-All-about-subitems)
- [Monday.com Multi-Level Boards](https://support.monday.com/hc/en-us/articles/29810815287570-Multiple-levels-of-subitems-on-monday-com)
- [Monday.com for Scientists - TrustRadius](https://www.trustradius.com/reviews/monday-com-2021-03-09-04-09-33)
- [Monday.com for Research Projects - TrustRadius](https://www.trustradius.com/reviews/monday-com-2023-08-14-08-58-58)

### Kanban for Research
- [Scientific Research Workflow - KanbanTool](https://kanbantool.com/support/use-case-examples/use-case-scientific-research)
- [Scientists Kanban Board Template - ClickUp](https://clickup.com/templates/kanban-board/scientists)
- [Kanban for Research Projects - Dr Veronika CH](https://veronikach.com/habits-productivity/keeping-track-of-your-research-projects-with-kanban/)
- [Kanban for Science Part 1 - Beyond Managing](http://beyondmanaging.com/2014/10/kanban-science-part-1-many/)
- [Using a Kanban Board - Time Mgmt for Scientists](https://krother.gitbooks.io/time-management-for-scientists/content/kanban.html)
- [Lean Laboratory: Kanban](http://lablean.blogspot.com/2015/03/kanban-smart-way-to-organise-work-flow.html)
- [Kanban in Research Management - TeamHub](https://teamhub.com/blog/how-to-implement-kanban-in-research-management/)

### ELN and Lab Informatics
- [ELN Comparison - Labii GitHub](https://github.com/Labii/comparison-of-best-electronic-lab-notebook)
- [LabArchives vs Benchling vs Scispot](https://www.scispot.com/blog/labarchives-vs-benchling-vs-scispot)
- [ELN Recommendations - ResearchGate](https://www.researchgate.net/post/Does_anyone_have_recommendations_for_electronic_lab_notebooks_ELN_Our_institution_is_interested_in_switching_to_an_ELN_system)
- [Top Lab Management Tools 2026 - ZAGENO](https://go.zageno.com/blog/top-lab-management-tools-2025)
- [Lab Software Every Scientist Should Know - Scispot](https://www.scispot.com/blog/essential-lab-software-for-every-lab)
- [Colabra - Lab Project Management](https://www.colabra.ai/project-management)

### UX Patterns and Design
- [Data Table UX Patterns - Pencil & Paper](https://www.pencilandpaper.io/articles/ux-pattern-analysis-enterprise-data-tables)
- [Dashboard UX Patterns - Pencil & Paper](https://www.pencilandpaper.io/articles/ux-pattern-analysis-data-dashboards)
- [Filter UX Patterns - Pencil & Paper](https://www.pencilandpaper.io/articles/ux-pattern-analysis-enterprise-filtering)
- [Completeness Meter - UI Patterns](https://ui-patterns.com/patterns/CompletenessMeter)
- [Status Indicator Pattern - Carbon Design](https://carbondesignsystem.com/patterns/status-indicator-pattern/)
- [Autocomplete UX - Smart Interface Design Patterns](https://smart-interface-design-patterns.com/articles/autocomplete-ux/)
- [Chips UX Anatomy - DesignSystems.surf](https://designsystems.surf/blueprints/chip)
- [Enterprise Table UX - Denovers](https://www.denovers.com/blog/enterprise-table-ux-design)
- [Filter and Sort - Goldman Sachs Design](https://design.gs.com/patterns/filter-and-sort)
- [Data Table UX Rules - MannHowie](https://mannhowie.com/data-table-ux)

### React Implementation References
- [Drag-and-Drop Kanban from Scratch with React - DEV.to](https://dev.to/nasif2ahmed/drag-and-drop-kanban-board-from-scratch-with-react-1j9a)
- [dnd-kit Kanban Board - PlainText Engineering](https://plaintext-engineering.com/blog/drag-n-drop-kanban-board-react/)
- [dnd-kit + Tailwind + shadcn Kanban - GitHub](https://github.com/Georgegriff/react-dnd-kit-tailwind-shadcn-ui)
- [Top 5 Drag-and-Drop Libraries for React 2026 - Puck](https://puckeditor.com/blog/top-5-drag-and-drop-libraries-for-react)

### Tailwind CSS Colors
- [Tailwind CSS Colors](https://tailwindcss.com/docs/colors)
- [Customizing Colors - Tailwind v3](https://v3.tailwindcss.com/docs/customizing-colors)
- [Tailwind Colors in Every Format - shadcn/ui](https://ui.shadcn.com/colors)

### User Adoption
- [Software Adoption Strategy - StriveCloud](https://www.strivecloud.io/blog/software-adoption-strategy-template)
- [Feature Adoption Strategies - UserGuiding](https://userguiding.com/blog/feature-adoption-strategies)
- [User Onboarding Best Practices 2026 - Formbricks](https://formbricks.com/blog/user-onboarding-best-practices)
- [Drive Feature Adoption - Userpilot](https://userpilot.com/blog/drive-feature-adoption/)

### Community Discussions
- [Best PM Software for Research Lab - EA Forum](https://forum.effectivealtruism.org/posts/vEL3aZDXTbLHAe25o/best-project-management-software-for-research-projects-and)
- [Nature - Tools for Collaborative Researchers](https://www.nature.com/articles/d41586-020-01918-0)
- [PM Tools for Researchers - scientifyRESEARCH](https://www.scientifyresearch.org/blog/project-management-tools-for-researchers-2022/)
- [Lab Project Management Template - Grist](https://www.getgrist.com/templates/lab-project-management-template/)
