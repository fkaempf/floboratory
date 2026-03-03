# Competitive Analysis: LabArchives, Quartzy, and SnapGene
## Comprehensive Synthesis for Flobratory -- Fly Lab Experiment Manager

**Date**: 2026-03-02
**Research depth**: 35+ web searches, 50+ sources analyzed
**Purpose**: Extract every actionable idea from three leading lab software tools to inform the design and development of Flobratory, the experiment lifecycle manager in the Flomington/Flobratory/Flocroscope suite.

---

## Table of Contents

1. [LabArchives -- Electronic Lab Notebook](#1-labarchives--electronic-lab-notebook)
2. [Quartzy -- Lab Management Platform](#2-quartzy--lab-management-platform)
3. [SnapGene -- Molecular Biology Software](#3-snapgene--molecular-biology-software)
4. [Feature-by-Feature Comparison Table](#4-feature-by-feature-comparison-table)
5. [Cross-Cutting Synthesis](#5-cross-cutting-synthesis)
6. [Widget and Component Specifications for Flobratory](#6-widget-and-component-specifications-for-flobratory)
7. [Adoption Strategy](#7-adoption-strategy)
8. [PWA and Offline Architecture](#8-pwa-and-offline-architecture)
9. [Prioritized Recommendations](#9-prioritized-recommendations-for-flobratory)
10. [Appendix: All Source URLs](#10-appendix-all-source-urls)

---

## 1. LabArchives -- Electronic Lab Notebook

### 1.1 Overview

**What it is**: LabArchives is a cloud-based Electronic Lab Notebook (ELN) for recording, organizing, and sharing research data. It is the most widely adopted ELN in academia, with over 750,000 scientists across thousands of institutions.

**Target audience**: Academic researchers, graduate students (education edition), and regulated industries (pharma, biotech requiring 21 CFR Part 11 compliance).

**Pricing**:
- **Free tier**: 2 notebooks, 1 GB storage, 25 MB file size limit
- **Professional**: $330/year academic, $575/year corporate -- 100 GB per user, 250 MB file limit
- **Enterprise**: Custom pricing -- unlimited storage, 16 GB file limit, advanced compliance features
- Many universities (MIT, Duke, Oxford, Columbia, Northwestern, Pittsburgh, Utah, George Washington, UAB) provide institutional site licenses at no cost to researchers

**Parent company**: Dotmatics (acquired by Siemens in July 2025 for $5.1B), which also owns SnapGene, GraphPad Prism, Geneious Prime, FCS Express, and nQuery. This means LabArchives and SnapGene are siblings under the same corporate umbrella, which explains their tight integrations.

**Sources**:
- [LabArchives Home](https://www.labarchives.com/)
- [LabArchives Pricing](https://www.labarchives.com/pricing)
- [LabArchives Pricing Guide (SciSpot)](https://www.scispot.com/blog/labarchives-pricing-guide-plans-costs-features-explained)

### 1.2 Key Features -- Deep Dive

#### 1.2.1 Hierarchical Notebook Structure

LabArchives uses a deeply nested hierarchy: **Notebooks > Folders > Subfolders > Pages > Entries**. This mirrors the physical lab notebook but adds digital organization capabilities.

**Organization patterns observed in university guides**:
- **Project-based**: One notebook per project/grant. Folders for experiment types, pages for individual runs. Recommended by University of Michigan as best practice.
- **Researcher-based**: One notebook per lab member, customized to individual workflows. Good for small labs (3-5 people).
- **Lab-based**: Single notebook for the whole lab, divided by folders/subfolders. Easiest to get started but can become unwieldy.

**Best practices from Indiana University ELN Toolkit**:
- Standardize folder and page naming conventions across the team
- Use the Clone/Copy from Another Notebook feature to replicate standard structures
- Include folders for: Protocols, Sample Registries, Project Management, and individual experiment types

**Text-based wireframe of LabArchives notebook structure**:
```
+----------------------------------------------------------+
| NOTEBOOK: "Kampf Lab 2026"                               |
+----------------------------------------------------------+
| [+] Protocols/                                           |
|     [+] Optogenetics/                                    |
|         [ ] Standard CsChrimson protocol                 |
|         [ ] GCaMP7f imaging setup                        |
|     [+] Immunostaining/                                  |
|         [ ] Anti-GFP staining v3                         |
| [+] Experiments/                                         |
|     [+] 2026-Q1/                                         |
|         [ ] 2026-01-15 CsChrimson batch 1   <-- PAGE     |
|         [ ] 2026-01-22 GCaMP7f x elav run 3             |
|     [+] 2026-Q2/                                         |
| [+] Inventory/                                           |
|     [ ] Antibody stocks                                  |
|     [ ] Fly food recipes                                 |
+----------------------------------------------------------+
```

Each **Page** contains multiple **Entries** stacked vertically. An entry can be:
- Rich Text (formatted notes, embedded images)
- Attachment (files up to 250 MB)
- Widget (interactive form/tool)
- Form (structured data collection)
- Heading (section divider)
- Inventory List (linked to inventory module)

**Source**: [Adding Folders and Pages](https://help.labarchives.com/hc/en-us/articles/11728979873684-Adding-Folders-and-Pages), [Organizing Notebook (U Michigan)](https://guides.lib.umich.edu/c.php?g=739306&p=5286408), [IU ELN Toolkit](https://iu.libguides.com/IUSMELNToolkit/OrganizingNotebook)

#### 1.2.2 Widget System -- Detailed Technical Analysis

LabArchives has **24+ built-in widgets** and a **Widget Manager** for creating custom ones. The Widget Manager is only available to Enterprise and Premium plan customers.

**Built-in widgets include**:
- **Chemical Sketcher**: Draw chemical structures inline
- **Database Widget**: Spreadsheet-like structured data entry with rows/columns, toolbar for add/edit/delete/copy/search, export to CSV/PDF/Excel
- **Freezer Box Widget**: Visual grid layout (configurable dimensions, e.g. 9x9 or custom). Each cell stores: Name, Sample Type, Color, ID, Creation/Freeze Date, Concentration, Description. Can import from CSV
- **Plasmid Database**: Specialized database for tracking plasmid collections

**Custom widget creation process**:
1. Open Widget Manager from the triple-dot menu
2. Click "New" under Available Widgets
3. Give it a clear, descriptive title
4. Build using the widget editor -- supports:
   - Rich text labels, instructions, notes
   - Interactive form elements: text boxes, radio buttons, dropdown menus, tables, checkboxes
   - **Critical**: Every interactive element must have a `name` attribute in lowercase, or data won't save
5. For advanced widgets, add JavaScript for logic and calculations
6. Share widgets by copying source code to colleagues

**Widget Library**: A curated collection of pre-built widgets that can be customized. Users browse, preview, and add widgets from the library.

**Sharing widgets**: Custom widgets can be shared by copying the HTML/JS source code. Recipients paste it into their Widget Manager to replicate the widget.

**Text-based wireframe of Freezer Box Widget**:
```
+---------------------------------------------------+
| FREEZER BOX: "Anti-GFP aliquots"                  |
| Location: Lab Freezer A, Shelf 2, Rack 3          |
| Size: 9x9                                         |
+---+---+---+---+---+---+---+---+---+               |
|   | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9           |
+---+---+---+---+---+---+---+---+---+               |
| A |[G]|[G]|[G]|[ ]|[ ]|[ ]|[ ]|[ ]|[ ]           |
| B |[R]|[R]|[ ]|[ ]|[ ]|[ ]|[ ]|[ ]|[ ]           |
| C |[ ]|[ ]|[ ]|[ ]|[ ]|[ ]|[ ]|[ ]|[ ]           |
| ...                                               |
+---------------------------------------------------+
| [G] = Anti-GFP (chicken, 1:1000)                  |
| [R] = Anti-RFP (rabbit, 1:500)                    |
| [ ] = Empty                                       |
| Hover on cell for details. Click to edit.         |
+---------------------------------------------------+
```

**Source**: [Introduction to Widgets](https://help.labarchives.com/hc/en-us/articles/11732040270484-Introduction-to-Widgets), [Widget Building Basics](https://help.labarchives.com/hc/en-us/articles/11732380824340-Widget-Building-Basics), [Freezer Box Widget](https://help.labarchives.com/hc/en-us/articles/11732281372692-Freezer-Box-Widget), [Database Widget](https://help.labarchives.com/hc/en-us/articles/11732308204436-Freezer-box-and-Database-Widgets), [Widget Manager Blog](https://www.labarchives.com/blog/discover-the-labarchives-widget-manager-and-library-a-new-era-of-eln), [Getting Started with Widgets (Medium)](https://gibson-amandag.medium.com/getting-started-with-labarchives-widgets-a5c8187566c0)

#### 1.2.3 Forms System

Forms are a newer entry type designed for standardized data collection. Different from widgets in that form data can be **aggregated from multiple entries into a single CSV export**.

**Form Builder capabilities**:
- Text input fields
- Number fields
- Single-select radio buttons
- Multi-select checkboxes
- Dropdown select fields

**Key advantage over widgets**: Form data is structured and exportable. You can collect the same form across dozens of experiments and then export all responses to CSV for batch analysis.

**Source**: [Introduction to Forms](https://help.labarchives.com/hc/en-us/articles/36389574491668-Introduction-to-Forms)

#### 1.2.4 Version History and Audit Trail

Every action in LabArchives is timestamped using **NIST-standard time sources** (National Institute of Standards and Technology). The system provides two levels of revision history:

- **Page-level**: All changes across all entries on a page
- **Entry-level**: Changes to a specific entry

Each revision records:
- Timestamp (NIST-sourced)
- Action type (created, edited, deleted, moved, copied)
- User name
- User IP address

Previous versions can be viewed and **reverted to**. Deleted entries can be **undeleted**.

**Limitation**: Comments, tags, and links are NOT saved in revision history. This is a deliberate trade-off for performance.

**Source**: [Revision History and Timestamps](https://help.labarchives.com/hc/en-us/articles/11729323222036-Revision-History-and-Timestamps)

#### 1.2.5 Electronic Signatures and 21 CFR Part 11 Compliance

The signature workflow has three distinct stages:

**Stage 1 -- Page Signing**:
- Authorized member clicks "Sign Page"
- All entries on the page become read-only (locked)
- Signer designates a witness (e.g., PI, supervisor)
- Timestamp recorded for the signing event

**Stage 2 -- Witness Review**:
- Designated witness receives notification
- Witness reviews all content on the page
- Two options:
  - **Reject**: Unlocks the page for further editing. Signer can make corrections and re-sign
  - **Witness/Countersign**: Permanently freezes the page

**Stage 3 -- Permanent Lock**:
- Once witnessed, the page displays timestamps for both signer and witness
- Page is permanently locked -- no further changes possible
- Revision history remains accessible
- Pages can still be printed, shared, and commented on

**Enabling signatures**: Page Signing and Witnessing is enabled at the individual notebook level by the Notebook Owner, not globally.

**Source**: [Signing and Witnessing](https://help.labarchives.com/hc/en-us/articles/11778411173652-Signing-and-Witnessing-a-Notebook-Page), [Sign a Page](https://labarchives.kayako.com/knowledgebase/article/View/373), [Witness a Page](https://labarchives.kayako.com/knowledgebase/article/View/374)

#### 1.2.6 Integration Ecosystem

LabArchives integrates with a growing list of tools, primarily within the Dotmatics family:

| Integration | Type | Details |
|-------------|------|---------|
| **GraphPad Prism** | Native (Dotmatics sibling) | Export Prism files directly into notebook. Edit and re-save with version history preserved |
| **SnapGene** | Native (Dotmatics sibling) | View and manage sequence files within notebook entries |
| **Geneious Prime** | Native (Dotmatics sibling) | Bioinformatics sequence analysis integration |
| **Jupyter Notebooks** | Plugin | Embed and run Jupyter notebooks within LabArchives entries |
| **REDCap** | Plugin | Clinical research data capture integration |
| **Protocols.io** | Plugin | Import published protocols directly into notebook pages |
| **Qeios** | Plugin | Academic publishing integration |
| **SciSpace** | Plugin | Research discovery and reading integration |
| **Vernier Logger Pro** | Plugin | Lab instrument data capture |
| **Canvas LMS** | Education | LMS integration for classroom edition |
| **Blackboard/Moodle** | Education | Additional LMS integrations |

**API**: LabArchives has a REST API at `https://api.labarchives.com/api` (AU: `https://auapi.labarchives.com/api`). The API documentation is **not public** -- developers must contact support@labarchives.com to receive API docs and an API key. A Python wrapper exists: [labarchives-py on GitHub](https://github.com/mcmero/labarchives-py). The API supports Site Reports (usage, notebook reports, PDF generation).

**Source**: [Integrations](https://help.labarchives.com/hc/en-us/sections/11732611360660-Integrations), [GraphPad Prism Integration](https://help.labarchives.com/hc/en-us/articles/11780457243668-GraphPad-Prism-Integration), [LabArchives API](https://mynotebook.labarchives.com/share/LabArchives%20API/NS4yfDI3LzQvVHJlZU5vZGUvMTF8MTMuMg), [labarchives-py](https://github.com/mcmero/labarchives-py)

#### 1.2.7 Export and Archival -- The Export Problem

LabArchives has two export formats, each with significant trade-offs:

**PDF Export**:
- Can export entire notebook, specific folders, or single pages
- Includes: text entries, image thumbnails, widget snapshots, annotations, timestamps, user attribution
- Does NOT include: attached files (only download links), version history, comments
- Attached file links require logging into LabArchives to download -- making the PDF non-self-contained
- Quality: Essentially a snapshot/print view. Lossy for complex content

**Offline HTML Export**:
- High-fidelity export that preserves notebook structure
- Includes attachments up to 250 MB per file
- Files >250 MB must be downloaded individually
- Browsable offline in any web browser
- Considered the "gold standard" export for backup/archival

**The fundamental problem**: Neither format perfectly preserves the full notebook experience. PDF loses attachments and history. HTML is large and complex. Neither captures the interactive widget behavior.

**Source**: [Download to PDF](https://help.labarchives.com/hc/en-us/articles/11778414125076-Downloading-a-Notebook-to-PDF), [Creating Offline Notebook](https://help.labarchives.com/hc/en-us/articles/11778416826004-Creating-an-Offline-Notebook), [Oxford FAQ](https://help.it.ox.ac.uk/labarchives-frequently-asked-questions)

#### 1.2.8 Education/Classroom Edition

LabArchives ELN for Education is purpose-built for teaching lab courses. Features relevant to Flobratory onboarding:

- **Course setup**: Instructors create courses, students join via link or email invitation. The Course Notebook is waiting for students after account creation -- zero friction
- **Template distribution**: Instructors create template pages/notebooks that auto-populate for each student
- **Real-time monitoring**: Instructors see each student's progress 24/7, with early detection of inactivity
- **Feedback/grading**: Inline feedback directly on student entries. Grading rubrics integrated
- **LMS integration**: Canvas, Blackboard, Moodle, TurnItIn
- **Content library**: 340+ curated lab activities used by ~13,500 students

**Onboarding pattern worth stealing**: The "course notebook waiting after signup" model. Flobratory could pre-populate a demo experiment that's ready to explore immediately after first login.

**Source**: [ELN for Education](https://www.labarchives.com/products/eln-for-education), [Student Quick Start Guide](https://help.labarchives.com/hc/en-us/articles/11785800201108-Quick-Start-Guide-for-Students-Using-Education-Edition), [Instructor Course Setup](https://help.labarchives.com/hc/en-us/articles/11727627966740-Instructors-How-do-I-setup-my-course)

#### 1.2.9 Rich Text Editor -- Known Issues (Cornell's Documented List)

Cornell University's Center for Teaching Innovation maintains a public list of known LabArchives issues:

- **Cursor jump bug**: Pressing Enter at the end of a line sometimes jumps cursor to the beginning of the entry instead of creating a new line
- **Cursor disappearing**: Cursor sometimes vanishes during editing. Workaround: save entry and re-edit
- **Block-level formatting quirks**: Some formatting tools (paragraphs, images, lists, divs) require SHIFT+ENTER to create line breaks properly
- **Safari scrolling failure**: Mac touchpad scrolling fails in Rich Text entries on Safari 9.0.3 / OS X 10.11. Workaround: use different browser or external mouse
- **Copy-paste from Word**: Pasting formatted text from Microsoft Word produces garbled formatting. Users must "Paste without formatting" and reformat manually

**Source**: [Known Issues (Cornell)](https://teaching.cornell.edu/resource/known-issues-labarchives), [Rich Text Editor](https://help.labarchives.com/hc/en-us/articles/11731713455508-Rich-Text-Editor)

### 1.3 LabArchives vs Benchling -- Detailed Comparison

| Dimension | LabArchives | Benchling |
|-----------|-------------|-----------|
| **Primary focus** | General-purpose ELN for any research discipline | Molecular biology-focused platform |
| **Pricing** | $330/yr academic, free tier available | $5,000-$7,000/user/year (!) |
| **Molecular bio tools** | Basic (via SnapGene integration) | Advanced: Plasmid Editor, CRISPR guide-RNA design, bulk cloning |
| **Interface** | Dated, functional | Modern, intuitive |
| **Compliance** | 21 CFR Part 11, GLP | 21 CFR Part 11, GxP |
| **Collaboration** | Sharing with permissions, comments | Real-time co-editing, tagging |
| **Data portability** | PDF/HTML export, API (gated) | Difficult data migration ("data lock-in" reported by users) |
| **Ideal for** | Small-to-mid academic labs, multi-disciplinary | Well-funded biotech, molecular biology teams |
| **Mobile** | Limited | Better mobile experience |
| **Inventory** | Separate module | Integrated registry system |

**Key insight for Flobratory**: LabArchives wins on cost and generality but loses on modern UX. Benchling wins on molecular biology but is prohibitively expensive ($5K+/user/year) and creates data lock-in. Flobratory should aim for LabArchives' affordability (free!) with a more modern interface.

**Source**: [LabArchives vs Benchling vs SciSpot](https://www.scispot.com/blog/labarchives-vs-benchling-vs-scispot), [GxP ELN Comparison (IntuitionLabs)](https://intuitionlabs.ai/articles/gxp-eln-comparison-benchling-idbs-labarchives)

### 1.4 What Users Actually Say -- Verbatim Quotes and Survey Data

#### Duke University User Survey (2020, 93 respondents)

73.1% of respondents rated their experience "extremely or moderately good." Tasks that were "somewhat or much easier" with LabArchives:
- Sharing data with collaborators: **76.5%**
- Finding data in another person's notebook: **75.3%**
- Tracking who contributed content: **73.4%**
- Finding one's own data sets: **70.6%**
- Attaching data files: **66.1%**
- Keeping track of data for publications: **64.4%**
- Exporting notes and data: **60.8%**
- Entering daily notes: **54.4%**

Challenges noted: LabArchives "would not fit their needs" for users who write computer programs or prefer desktop-syncing tools. Storing/transferring large or numerous files (>250 MB) is "slower and less manageable."

**Source**: [Duke LabArchives Survey](https://dosi.duke.edu/integrity-insights/survey-results-are-duke-user-feedback-labarchives-electronic-notebook)

#### G2 and Community Feedback Themes

**Positive themes**:
- "Being able to see what team members are doing from anywhere"
- "A lot of widgets for users and you can also create them"
- "Powerful search -- scan across the entire research hierarchy"
- "Redundant cloud storage is safer than local computers"

**Negative themes**:
- "Automatically logs off after 10-15 minutes of inactivity" -- *the single most common complaint*
- "Buggy rich text editor -- can't paste text from Word Documents"
- "Interface appears outdated and less intuitive"
- "Jack of all trades, master of none -- many widgets that offer half-baked support"
- "Limited customization capabilities can pose challenges for labs with specialized workflows"
- "Lack of robust third-party integrations restricts automation opportunities"
- "Support emails hardly receiving responses"

**Source**: [G2 Reviews](https://www.g2.com/products/labarchives-research-notebook/reviews), [Electronic vs Paper Notebooks Review](https://medschoolbeast.com/2018/06/08/electronic-vs-paper-lab-notebooks-should-you-switch-labarchives-review/), [ResearchGate ELN Discussion](https://www.researchgate.net/post/Does_anyone_have_recommendations_for_electronic_lab_notebooks_ELN_Our_institution_is_interested_in_switching_to_an_ELN_system)

### 1.5 UX Patterns Worth Stealing for Flobratory

| Pattern | How LabArchives Does It | Flobratory Adaptation |
|---------|------------------------|----------------------|
| **Entries-on-a-page** | Multiple entry types stacked vertically on one page | Experiment detail view has stackable sections (protocol, notes, data, plots) as discrete collapsible entries |
| **Template duplication** | "Copy existing page" creates a reusable template | "Duplicate experiment" button; experiment type templates with pre-filled protocol skeletons |
| **Database Widget** | Spreadsheet-like structured data with toolbar (add/edit/delete/search/export) | Antibody tag table with structured columns (name, host, dilution, target) and CSV export |
| **Freezer Box visual grid** | Interactive grid where each cell stores structured metadata, with hover-to-edit | Z-stack slice selector could use a similar grid concept; experiment calendar could show experiment density per day |
| **Form data aggregation** | Collect same form across entries, export all to single CSV | Export filtered experiments to CSV with all metadata columns |
| **Page signing/locking** | Finalize entry with signature, optionally with witness | "Mark as Complete" lock that disables editing; admin PIN to unlock |
| **Full-text search with Boolean** | AND/OR/NOT operators, exact-match quotes, filter by user/date/type | Global search with type/status/owner/date filters, substring matching (avoid LabArchives' complexity, keep it simple) |
| **Revision revert** | View any previous version, restore it | Allow reverting individual field changes from editHistory |

### 1.6 Data Model Insights

- **Hierarchical containment**: Notebook > Folder > Page > Entry. Each level has its own metadata and permissions
- **Entry polymorphism**: Rich text, attachment, widget, form, heading -- all coexist on the same page
- **Immutable audit trail**: Every modification creates a revision with timestamp, user, IP. Append-only
- **Tags as metadata**: Searchable but NOT versioned (deliberate trade-off)
- **Separate modules**: Inventory and Scheduler are separate products with own data models, linked via notebook entries

**Flobratory comparison**: The PLAN.md `editHistory` JSONB array (capped at 50 entries) is a pragmatic lightweight version of LabArchives' per-entry revision system. The key improvement Flobratory should make: allow reverting to previous values, not just viewing the log.

---

## 2. Quartzy -- Lab Management Platform

### 2.1 Overview

**What it is**: Quartzy is a lab management platform focused on inventory tracking, supply ordering, and equipment scheduling. It is the most popular free lab management software for academic labs worldwide.

**Target audience**: Academic and biotech labs, particularly small-to-mid-sized teams (3-20 people) that need inventory and procurement management without enterprise complexity.

**Pricing evolution** (important context for Flobratory's free model):
- **Originally**: Entirely free for all users. Revenue from lab supply distribution (reselling supplies at markup)
- **2023 pivot**: When supply distribution couldn't sustain software development, moved to subscription pricing for commercial labs
- **Current model**:
  - Free for academic/non-profit labs (the "Quartzy Academic Package")
  - Starter: $15/mo (3 users)
  - Growth: $39/mo (5 users)
  - Scale: $59/mo (10 users)
  - Equipment scheduling: recently moved to premium -- $149/mo for up to 10 users

**Key lesson for Flobratory**: Quartzy proved that free-for-academic is a viable strategy for adoption, but relying on adjacent revenue (supply sales) wasn't sustainable. Flobratory avoids this entirely by being open-source on GitHub Pages with no revenue model needed.

**Sources**:
- [Quartzy Home](https://www.quartzy.com)
- [Quartzy Pricing](https://www.quartzy.com/pricing)
- [Changes at Quartzy Blog](https://blog.quartzy.com/changes-at-quartzy-new-subscription-structure)

### 2.2 Key Features -- Deep Dive

#### 2.2.1 Inventory Management

Quartzy's inventory system is its core strength and the feature most praised in user reviews.

**Item tracking capabilities**:
- Track any item type: commercial chemicals, lab-made materials (plasmids, cell lines, oligos), equipment, consumables
- Each item has: name, catalog number, vendor, quantity, unit, price, CAS number, SDS link
- **Item instances**: Track individual batches/lot numbers with separate expiration dates and locations. A single "item" (e.g., "Anti-GFP antibody") can have multiple instances with different lot numbers, each in a different location

**Location hierarchy** (expanding in 2025):
```
Room > Equipment (freezer/cabinet) > Shelf > Rack > Box > Well position
```

**Interactive Freezer Box Maps**:
- Visual grid interface showing occupied/empty wells
- Letter-Number nomenclature (A1, B3, etc.)
- Color-coded by sample type
- Import from Excel spreadsheets
- Print box maps to physically paste on freezer/box lids
- Hover for item details

**Text-based wireframe of Quartzy Freezer Box**:
```
+--------------------------------------------------+
| FREEZER BOX: "Primary Antibodies"                |
| Location: -20C Freezer > Shelf 2 > Rack A       |
+----+----+----+----+----+----+----+----+----+     |
|    | 1  | 2  | 3  | 4  | 5  | 6  | 7  | 8  |   |
+----+----+----+----+----+----+----+----+----+     |
| A  |[ab]|[ab]|[ab]|    |    |    |    |    |     |
| B  |[ab]|    |    |    |    |    |    |    |     |
| C  |    |    |    |    |    |    |    |    |     |
+----+----+----+----+----+----+----+----+----+     |
| [ab] = Anti-GFP chicken 1:1000 | Lot: 23456     |
|        Expires: 2026-09-15 | Qty: 50 uL         |
| [ Print Box Map ] [ Import from Excel ]          |
+--------------------------------------------------+
```

**Alerts and automation**:
- Expiration date alerts (configurable lead time)
- Low-quantity alerts
- Barcode generation, printing, and scanning (via mobile app)
- Bulk import from Excel/CSV spreadsheets

**Source**: [Inventory Tour](https://www.quartzy.com/tour/inventory), [Freezer Boxes](https://support.quartzy.com/hc/en-us/articles/234673427-Manage-Inventory-items-within-freezer-boxes), [Item Instances](https://support.quartzy.com/hc/en-us/articles/32846540627995-Tracking-multiple-locations-lot-numbers-expiration-dates-with-item-instances), [Import Freezer Inventory](https://support.quartzy.com/hc/en-us/articles/234451328-Import-Freezer-Inventory-to-Quartzy-interactive-freezer-boxes-via-Excel)

#### 2.2.2 Supply Request and Ordering Workflow

Quartzy's request system is the second most praised feature. It provides a clear lifecycle:

```
[ New Request ] --> [ Pending Approval ] --> [ Approved ] --> [ Ordered ] --> [ Received ]
                          |                                                      |
                    [ Denied ] <---                               [ Add to Inventory ]
```

**Workflow configuration options**:

1. **No approval**: Request goes directly from New to Ordered (for trusted small teams)
2. **Single approval**: PI or lab manager reviews before ordering
3. **Multi-step approval**: Budget-based routing (different approvers per grant/account)
4. **Price threshold**: Auto-approve requests below a dollar amount (e.g., <$50)
5. **Hazardous item review**: Route items flagged as hazardous to EHS officer

**Notification system**: Approvers receive email with subject "New Approval Requests in Quartzy" when requests need review.

**Receiving flow**: When items arrive, mark as received. Optionally:
- Upload photo of packing slip
- Record lot number and expiration date
- Auto-add to inventory with location
- On mobile: scan barcode to match delivery to order

**Text-based wireframe of Request Workflow**:
```
+----------------------------------------------------------+
| REQUESTS                                    [ + New ]     |
+----------------------------------------------------------+
| Status    | Item              | Qty | Vendor    | Price   |
|-----------|-------------------|-----|-----------|---------|
| [PENDING] | Anti-GFP (chicken)| 1   | Abcam     | $350    |
| [APPROVED]| DAPI stain        | 2   | Thermo    | $42     |
| [ORDERED] | Coverslips 22mm   | 5pk | VWR       | $28     |
| [RECEIVED]| PBS 10x           | 3   | Sigma     | $15     |
+----------------------------------------------------------+
| Filter: [All] [Pending] [Approved] [Ordered] [Received]  |
+----------------------------------------------------------+
```

**Source**: [Order Requests Tour](https://www.quartzy.com/tour/order-requests), [Setting Up Approvals](https://support.quartzy.com/hc/en-us/articles/4411829390875-Setting-Up-Request-Approvals), [Custom Approval Workflows](https://support.quartzy.com/hc/en-us/articles/4412319302939-Custom-Approvals-How-to-set-up-common-approval-workflows), [Approval Threshold](https://support.quartzy.com/hc/en-us/articles/360003022614-Set-Approval-Threshold-for-Requests)

#### 2.2.3 Onboarding Flow -- Detailed UX Analysis

Quartzy's onboarding is extensively documented by UX analysts (Appcues featured it as a best practice case study). Key design decisions:

**Step 1 -- Personalizing questions**:
- "What's the name of your lab?"
- "How many people are in your lab?" (dropdown)
- Each question explains WHY it's being asked: "Get what you need, avoid duplicate orders"
- Questions never feel tedious because context is provided

**Step 2 -- Conditional field display**:
- If user says "I do the ordering" -- done, move on
- If user says "someone else orders" -- optional field appears to enter colleague's email
- The UI makes clear that only relevant questions are shown

**Step 3 -- Team invitations**:
- Add team member emails
- Each email gets a colorful petri dish avatar icon (delightful lab-themed touch)
- Preview of what the invitation email looks like

**Step 4 -- Communication preferences**:
- Choose which follow-up emails to receive
- Options based on onboarding needs (getting started tips, feature announcements, etc.)

**Step 5 -- Product tour (post-signup)**:
- Pulsing hotspot on each of 3 main tabs (Requests, Inventory, Shop)
- High-contrast tooltip with: simple header explaining what the tab does, smaller copy highlighting a specific useful detail
- Tour is brief (3 steps total) -- doesn't overwhelm

**Post-tour onboarding**:
- Contextual and triggered based on user actions
- When user first visits Requests tab, a contextual guide appears
- Avoids overwhelming upfront -- help appears when needed

**Source**: [Quartzy's Thoughtful Onboarding (Appcues)](https://goodux.appcues.com/blog/quartzy-user-onboarding-flow), [Quartzy x Chameleon](https://www.chameleon.io/customers/quartzy)

#### 2.2.4 Organization and Roles

**Two-level hierarchy**:
- **Organization** = institution/company (billing, global settings)
- **Lab** = specific team/group (most common unit of work)

**Role structure**:
| Role | Scope | Capabilities |
|------|-------|-------------|
| Org Admin | Organization | Manage members, subscription, billing, integrations |
| Org Member | Organization | Standard access, see organization-level settings |
| Lab Admin | Lab | Full control within a lab: manage members, approvals, inventory, settings |
| Lab Member | Lab | Request supplies, update inventory, view orders |

Lab data is **siloed**: each lab's inventory, requests, and equipment are private to its members. Users can belong to multiple labs.

**Source**: [Lab Admin vs Member](https://support.quartzy.com/hc/en-us/articles/115000426253-Lab-Admin-vs-Lab-Member-privileges-explained), [Org Admin vs Member](https://support.quartzy.com/hc/en-us/articles/14740305537947-Organization-Admin-vs-Organization-Member-privileges-explained)

#### 2.2.5 Mobile App

Quartzy's mobile app is primarily a **barcode scanning and quick-update tool**, not a full replacement for the desktop interface.

**Core mobile features**:
- **Barcode scanner**: Scan Quartzy-generated barcodes to find items, deduct quantities, create requests
- **Inventory updates**: Update stock counts while walking through the stockroom
- **Request creation**: Submit requests during stockroom walkthroughs
- **Receive items**: Mark deliveries as received, photograph packing slips
- **Receiving flow captures**: Lot number, expiration date, CAS number; auto-updates item instances

**Design philosophy**: The mobile app doesn't try to replicate the full desktop experience. It focuses on the tasks scientists do away from their desk: scanning, counting, receiving.

**Source**: [Mobile App Overview](https://support.quartzy.com/hc/en-us/articles/8296297587355-Quartzy-Mobile-App-Overview), [Barcode Scanner](https://support.quartzy.com/hc/en-us/articles/6180409022747-Use-the-mobile-app-barcode-scanner-to-update-inventory-items), [Receive on Mobile](https://support.quartzy.com/hc/en-us/articles/10072531139483-Use-the-mobile-app-to-receive-requests)

### 2.3 Quartzy vs Benchling -- Inventory Comparison

| Dimension | Quartzy | Benchling |
|-----------|---------|-----------|
| **Focus** | Procurement + inventory | R&D lifecycle + registry |
| **Inventory tracking** | Commercial supplies, lab-made items, equipment | Reagents, samples, consumables, biological materials |
| **Visual tools** | Interactive freezer boxes | Customizable storage locations |
| **Procurement** | Full request-to-delivery workflow, 14M+ products | Not a procurement tool |
| **Pricing** | Free for academic | $5,000-$7,000/user/year |
| **Collaboration** | Shared lab workspace | Real-time collaboration |
| **Best for** | Lab operations and purchasing | Collaborative R&D and biological data |
| **Data lock-in** | Low (CSV export) | High (users report migration difficulties) |

**Source**: [Benchling vs Quartzy (SourceForge)](https://sourceforge.net/software/compare/Benchling-vs-Quartzy/), [Quartzy Review (Nerdisa)](https://nerdisa.com/quartzy/)

### 2.4 What Users Actually Say -- Verbatim Quotes

#### From Capterra Reviews (verified users)

**Positive**:
- "Their platform is so easy to use and makes tracking lab staff's order requests, approvals, funding allocations and shipment tracking so easy and organized in one place."
- "Software is VERY easy to use and explore. Makes tracking purchases and bill paying very easy."
- "The ordering process is simple and has very less or no place to make mistake."
- "It's as simple as 'request again' which saves time not having to re-input all the product information each time."
- "Quartzy provides a simple solution for coordinating purchases and managing inventory in our laboratory."
- "Quartzy is easy to use and allows coordination of purchasing lab material by all members of the lab."

**Negative**:
- "The search option cannot search for 'word fragments' -- if looking for chemicals with phenyl in their name, it will only show chemicals beginning with phenyl"
- "The interface can become cumbersome when managing a high volume of orders"
- "Some users have outgrown the software's abilities and cannot keep up with the manual entry required"
- "Challenges with transparency regarding backorders and shipping delays"
- "Does not connect to some ERP systems, requiring manual work"

**Source**: [Quartzy Capterra Reviews](https://www.capterra.com/p/189585/Quartzy/reviews/), [Quartzy Software Advice Reviews](https://www.softwareadvice.com/medical-lab/quartzy-profile/reviews/), [Quartzy GetApp Reviews](https://www.getapp.com/healthcare-pharmaceuticals-software/a/quartzy/reviews/)

### 2.5 UX Patterns Worth Stealing for Flobratory

| Pattern | How Quartzy Does It | Flobratory Adaptation |
|---------|--------------------|-----------------------|
| **Onboarding wizard** | Personalizing questions with context ("we ask this because...") | First-launch: "What experiment types does your lab run?" "Who are your lab members?" with explanations |
| **Conditional field display** | Show colleague email field only if someone else orders | Already doing this: show antibody fields only for immunostain, plots only for behavior, etc. |
| **Status pipeline** | Clear visual progression with colored badges | `planned` (gray) > `in-progress` (blue) > `complete` (green) > `abandoned` (red) |
| **"Request again" shortcut** | One-click to re-create a previous request | "Duplicate experiment" button that copies protocol, source, type |
| **Petri dish avatars** | Lab-themed delightful details during onboarding | Use fruit fly silhouettes or wing patterns as user avatars |
| **Contextual help** | Pulsing hotspots that appear on first visit to each section | Tooltip help on first visit to experiment editor sections |
| **Triggered guides** | Help appears when user performs specific actions, not upfront | Show z-stack preview tutorial only when user first adds a z-stack URL |
| **Print-friendly views** | Freezer box maps can be printed and physically posted | Experiment summary card printable for bench reference |
| **Barcode/mobile focus** | Mobile app does one thing well (scanning) not everything | Mobile-responsive experiment list for status updates from rig room |
| **Stale item alerts** | Expiration notifications | Flag experiments stuck in "planned" past their date |

### 2.6 Data Model Insights

- **Item-centric**: Everything revolves around "items" with metadata. Items have "instances" (specific lots/batches)
- **Location hierarchy**: Room > Equipment > Shelf > Rack > Box > Well. Each level is a separate entity with its own metadata
- **Request lifecycle**: Request is a first-class entity with status progression, linked to items and approvers
- **Organization > Lab isolation**: Data compartmentalized at lab level. Cross-lab visibility requires org-admin role
- **Vendor catalog**: External data source (14M+ products) linked to requests

**Flobratory parallel**: An experiment in Flobratory is like an "item" in Quartzy -- a first-class entity with its own lifecycle (status progression), metadata, and relationships (to stocks, crosses, data paths). The location hierarchy pattern could inspire raw data path parsing (server > user-folder > date-folder > session).

---

## 3. SnapGene -- Molecular Biology Software

### 3.1 Overview

**What it is**: SnapGene is a desktop application for planning, visualizing, and documenting DNA cloning, PCR, and molecular biology procedures. It is the gold standard for plasmid visualization, used in virtually every major research institution worldwide.

**Target audience**: Molecular biologists, geneticists, cloning specialists -- anyone working with DNA/RNA/protein sequences.

**Pricing**:
- **SnapGene Viewer**: Free -- view, annotate, share. Full visualization, no editing/simulation
- **SnapGene (full)**:
  - Student: ~$149/year
  - Academic single user: ~$350/year
  - Academic 5-user team: ~$1,625/year ($325/user)
  - Academic 10-user team: ~$3,000/year ($300/user)
  - Corporate single user: ~$1,495/year (427% markup over academic!)
- **Critical business model detail**: When subscription expires, the app **gracefully degrades to Viewer mode**. No data is locked. All files remain accessible. This is the most scientist-friendly licensing model in the industry

**Parent company**: Dotmatics (same as LabArchives). Siemens acquisition in 2025.

**Sources**:
- [SnapGene Home](https://www.snapgene.com/)
- [SnapGene Pricing](https://www.snapgene.com/pricing)
- [SnapGene Pricing Guide (SciSpot)](https://www.scispot.com/blog/snapgene-pricing-guide-is-it-worth-your-labs-investment)

### 3.2 Key Features -- Deep Dive

#### 3.2.1 Multi-View Visualization System

SnapGene provides three primary views of the same data, switchable with one click:

**Map View (Circular)**:
```
        ___________
       /           \
      / amp^R       \
     |     ___       |
     |    / ori \    |
     |    \_____/    |
      \   GFP      /
       \___________/
        pGFP-N1
        4733 bp
```
- Circular plasmid map showing features as colored arcs
- Enzyme sites as tick marks around the circle
- Feature labels with customizable visibility
- Color coding per feature type

**Map View (Linear)**:
```
|--[amp^R]--|--[ori]--|--[MCS]--|--[CMV]--|--[GFP]--|--[SV40]--|
0          1000      2000      3000      4000      4733
```
- Same data displayed as horizontal linear map
- Toggle between circular and linear with one click
- Useful for seeing relative positions and distances

**Sequence View**:
```
2041  ATGGTGAGCAAGGGCGAGGAGCTGTTCACCGGGGTGGTGCCCAT
      M  V  S  K  G  E  E  L  F  T  G  V  V  P  I
      |||||||||||||||||||||||||||||||||||||||||||||
2086  CCTGGTCGAGCTGGACGGCGACGTAAACGGCCACAAGTTCAGCGT
```
- Base-pair level with translation
- Features overlaid as colored bars above/below sequence
- Minimap at top for orientation within long sequences

**Side toolbar toggle system** (key UX pattern):
Each annotation layer has an independent show/hide toggle on the sidebar:
```
[ ] Show Enzymes        [v]
    |-- Enzyme Set: [Common ▼]
[ ] Show Features       [v]
[ ] Show Primers        [v]
[ ] Show Translations   [v]
[ ] Show ORFs           [ ]
[ ] Show Minimap        [v]
```
Hover on any sidebar button shows a tooltip. Click for a dropdown with further options.

**Source**: [Set View Options](https://support.snapgene.com/hc/en-us/articles/10383749614612-Set-View-Options-for-DNA-and-RNA-Sequences-in-Map-and-Sequence-views), [Display Circular as Linear](https://support.snapgene.com/hc/en-us/articles/10383772948884-Display-a-Circular-Plasmid-as-a-Linear-Horizontal-Map), [Display Minimap](https://support.snapgene.com/hc/en-us/articles/10383750957716-Display-a-DNA-Sequence-Minimap), [Show/Hide Enzymes](https://support.snapgene.com/hc/en-us/articles/10383860475924-Show-or-Hide-Individual-Enzymes)

#### 3.2.2 Automatic Feature Detection (Auto-Annotation)

SnapGene's auto-annotation is one of its most valuable features. Here's how it works:

**The database**: Built from a collection of popular plasmid sequences containing features like antibiotic resistance markers and replication origins. Accounts for genetic drift and codon optimization.

**The algorithm**:
- Requires at least 96% sequence identity to detect a reference feature
- Tolerates occasional mismatches or indels
- Can detect perfect protein matches even when DNA sequence differs (handles codon-optimized variants)
- Nearly 3x more features than competing mapping software
- Fewer false positives (extraneous ORFs) than competitors

**How it works in practice**:
1. Paste a raw sequence or import a file
2. SnapGene automatically runs detection
3. Known features appear as colored annotations
4. Users can manually invoke: Features > Detect Common Features
5. Custom features can be added to the detection database

**Custom feature detection**:
- Create a feature file for SnapGene Server
- Define name, sequence, and detection parameters
- Share custom feature databases across the team via Collections

**Source**: [Feature Database (Addgene Blog)](https://blog.addgene.org/identifying-sequence-elements-with-snapgenes-feature-database), [Detect Custom Features](https://support.snapgene.com/hc/en-us/articles/10383940108052-Detect-Custom-Features), [Create Feature File for Server](https://support.snapgene.com/hc/en-us/articles/10387370895124-Create-a-Feature-File-for-Automatic-Feature-Detection-on-SnapGene-Server)

#### 3.2.3 Automatic History Tracking (Graphical Cloning History)

This is SnapGene's most distinctive feature and the most relevant to Flobratory.

**How it works**:
- Every sequence edit and cloning procedure performed via the Actions menu is automatically logged
- History is viewed via the "History View" tab
- Each operation (cloning, PCR, linearization, mutagenesis) creates a history node
- **All ancestor constructs are embedded in the final file** and can be recovered
- Click any "file" link in History to open the embedded ancestral file as a standalone document

**What this means practically**:
- When a lab member leaves, the history of how every construct was made remains in the file
- No manual documentation needed -- the documentation IS the workflow
- History entries double as experimental protocols (they describe what was done)
- The final .dna file is a complete self-contained record of the construct's entire lineage

**Text-based wireframe of History View**:
```
+----------------------------------------------------------+
| HISTORY VIEW                                              |
+----------------------------------------------------------+
|                                                          |
|  [pUC19.dna] -----> [Digest with EcoRI+BamHI]           |
|       |                    |                              |
|       v                    v                              |
|  [GFP_insert.dna] --> [Ligate into pUC19]                |
|                            |                              |
|                            v                              |
|                    [pUC19-GFP.dna] --> [Site-directed     |
|                            |           mutagenesis K->R]  |
|                            v                              |
|                    [pUC19-GFP-K45R.dna]  <-- CURRENT      |
|                                                          |
| Click any [file.dna] to open embedded ancestral file     |
+----------------------------------------------------------+
```

**Source**: [SnapGene History View](https://support.snapgene.com/hc/en-us/articles/10384024862612-What-is-SnapGene-History-View), [SnapGene Features](https://www.snapgene.com/features), [Introduction to SnapGene](https://www.snapgene.com/guides/introduction-to-snapgene)

#### 3.2.4 File Format and Self-Contained Documents

The .dna file format is a binary format that stores:
- DNA/RNA/protein sequence
- All annotations (features, enzymes, primers)
- Complete cloning history with embedded ancestor files
- Metadata (author, description, comments)
- Color and display preferences
- XML metadata sections

**Key design principles**:
- **Self-contained**: One file = everything about this construct. No external dependencies
- **Backward compatible**: Old files open in new versions
- **Viewer accessible**: Free Viewer can open any .dna file
- **Export versatile**: Can export to GenBank, FASTA, EMBL, DDBJ, plain text, and other formats
- **Extended GenBank**: "GenBank-SnapGene" format preserves SnapGene-specific metadata (colors, primers, history) in standard GenBank syntax

**Community tooling**: The format has been reverse-engineered. Python library `snapgene-reader` can parse .dna files into dictionaries or Biopython SeqRecords. Format specification documented at incenp.org.

**Source**: [File Extensions Supported](https://support.snapgene.com/hc/en-us/articles/10242726896020-What-File-Extensions-does-SnapGene-support), [GenBank-SnapGene Format](https://support.snapgene.com/hc/en-us/articles/10242682237588-What-is-Genbank-SnapGene-Format), [Convert File Formats](https://www.snapgene.com/features/convert-file-formats)

#### 3.2.5 Collections (Sequence Database Organization)

Collections are SnapGene's way of organizing sequence libraries for teams.

**Structure**:
```
Collection: "Kampf Lab Constructs"
├── DNA Files/
│   ├── Expression Vectors/
│   │   ├── pUAS-CsChrimson.dna
│   │   ├── pUAS-GCaMP7f.dna
│   │   └── pUAS-mCherry.dna
│   └── Cloning Intermediates/
│       ├── pUC19-insert1.dna
│       └── pCR-TOPO-fragment.dna
├── RNA Files/
├── Protein Files/
└── Miscellaneous/
```

**Sharing model**:
- Store collection on network drive or cloud storage (Dropbox, Google Drive)
- Multiple users can access the same collection
- **Single-user editing**: Files can only be edited by one user at a time (file-level locking)
- No concurrent editing (deliberate simplicity)
- Box not supported (doesn't support hidden files required for Collection operation)

**Each collection has metadata**: Description and authors fields.

**Source**: [Organize Sequences in Collection](https://support.snapgene.com/hc/en-us/articles/10384211542548-Organize-Sequences-in-a-Collection), [Collection Areas](https://support.snapgene.com/hc/en-us/articles/10384210542740-Collection-Areas), [Network/Cloud Drive](https://support.snapgene.com/hc/en-us/articles/4402296805012-Can-I-use-store-use-share-a-SnapGene-Collection-on-a-network-or-Cloud-drive-)

#### 3.2.6 Viewer vs Editor (Freemium Model)

From SnapGene 8.0 onward, there is **one application** that runs in two modes:

**Viewer Mode (free, no license)**:
- View plasmid maps (circular and linear)
- View sequence with annotations
- Annotate features manually
- View restriction sites
- Design primers
- Share sequences with colleagues
- View cloning history
- Full visualization capabilities

**Editor Mode (subscription required)**:
- Everything in Viewer, plus:
- Simulate cloning procedures
- Simulate PCR
- Site-directed mutagenesis
- Validate sequenced constructs
- Edit sequences
- Perform alignments

**Visual indicator**: In Viewer mode, padlock icons appear on menus/buttons for features that require a subscription.

**Graceful degradation**: When subscription expires, app silently switches to Viewer mode. No pop-ups, no data loss, no lock-out. Files remain fully accessible for viewing.

**Source**: [SnapGene Viewer](https://www.snapgene.com/snapgene-viewer), [Viewer Mode](https://support.snapgene.com/hc/en-us/articles/30921331709076-SnapGene-Viewer-Mode)

#### 3.2.7 Keyboard Shortcuts and Power User Features

SnapGene provides extensive keyboard shortcuts accessible via Help > Keyboard Shortcuts (with Print button).

**Notable shortcuts**:
- Cmd+1, Cmd+2, Cmd+3: Switch between tabs/views
- Cmd+Shift+K: Set DNA/Protein color
- Standard shortcuts: Cmd+Z (undo), Cmd+S (save), Cmd+F (find)

**Hidden advanced features**: Hold Option (Mac) or Alt (Windows) and click on menus to reveal advanced options, such as "Delete Bases and Skip Warnings."

**Power user tip from Cornelison Lab guide**: "Advanced SnapGene users love keyboard shortcuts and often use them for everything rather than clicking."

**Source**: [Keyboard Shortcuts](https://support.snapgene.com/hc/en-us/articles/10384383146516-Keyboard-and-Gesture-Shortcuts), [Advanced Menu Options](https://support.snapgene.com/hc/en-us/articles/41479039011860-Advanced-Menu-Options), [10 Tips for Mastering SnapGene](https://cornelisonlab.missouri.edu/10-tips-for-mastering-snapgene-the-ultimate-guide-to-efficient-molecular-biology)

### 3.3 SnapGene vs Benchling Comparison

| Dimension | SnapGene | Benchling |
|-----------|----------|-----------|
| **Architecture** | Desktop-first (installed app) | Cloud-first (web browser) |
| **Collaboration** | File-level sharing via network/cloud drives | Real-time co-editing, tagging, commenting |
| **Visualization** | Gold standard -- detailed, precise plasmid maps | Good but not as detailed |
| **Cloning simulation** | Comprehensive in silico cloning + PCR | Similar capabilities plus CRISPR tools |
| **History tracking** | Automatic graphical history embedded in files | Manual documentation in ELN |
| **Pricing** | $350/yr academic | $5,000-$7,000/user/year |
| **Offline** | Full offline support (desktop app) | Requires internet |
| **Scope** | Molecular biology only | Full R&D platform (ELN + LIMS + registry) |
| **Data portability** | Excellent (many export formats, free viewer) | Poor (data lock-in reported) |
| **Integration** | Limited (file format compatibility) | API-based but constrained |

**Source**: [Benchling vs SnapGene vs SciSpot](https://www.scispot.com/blog/benchling-vs-snapgene-vs-scispot), [SnapGene vs Benchling (OneBrowsing)](https://onebrowsing.com/compare/benchling-vs-snapgene/)

### 3.4 What Users Actually Say -- Verbatim Quotes

**From SnapGene Customers page and reviews**:
- "SnapGene is the most versatile molecular biology software I have ever used. It has saved me countless time, money, and frustration."
- "I LOVE SnapGene. It has dramatically altered the research that my lab does, giving us the confidence to take on difficult cloning with minimal effort!"
- "It has the most amazing UI I have ever used with any molecular biology software. The features for creating plasmid maps are awesome. I have more than 300 plasmids to keep track of, and with SnapGene Viewer I can create new plasmid maps in minutes."
- "SnapGene is the most intuitive, easy to use cloning program I have ever been able to get my hands on. Using SnapGene, I can test out complicated cloning projects before ordering a single primer."

**Common criticisms**:
- "Integration capabilities represent a limitation -- forcing researchers to maintain separate systems"
- "No real-time co-editing. Files are desktop-first with manual sharing"
- "Corporate pricing is 427% more than academic for identical functionality"
- "Only useful for molecular biology -- labs doing other work need additional tools"

**Source**: [SnapGene Customers](https://www.snapgene.com/customers), [SnapGene Review (SoftwareRadius)](https://www.softwareradius.com/snapgene-review/), [SnapGene Reviews (SourceForge)](https://sourceforge.net/software/product/SnapGene/), [SnapGene Alternatives (SciSpot)](https://www.scispot.com/blog/top-snapgene-alternatives-and-competitors)

### 3.5 UX Patterns Worth Stealing for Flobratory

| Pattern | How SnapGene Does It | Flobratory Adaptation |
|---------|---------------------|-----------------------|
| **Multi-view toggle** | Circular/linear/sequence with one click | Card view / table view / timeline view for experiment list |
| **Sidebar visibility toggles** | Checkboxes for each annotation layer | Toggle experiment sections: protocol, notes, antibodies, plots, data paths |
| **Auto-documentation** | Every edit auto-logged in History View | `editHistory` already planned. Enhance: show as graphical timeline, not just a log |
| **Self-contained files** | .dna file has everything: data + annotations + history + ancestors | JSON export includes: experiment + tags + source genotype + edit history + plot metadata |
| **Graceful degradation** | Subscription expires -> Viewer mode, no data loss | Supabase down -> full functionality from localStorage, zero-error offline |
| **Padlock icons on locked features** | Visual indicator of what requires paid access | Could use for admin-only features (delete, bulk actions) -- show lock icon without PIN |
| **Tooltips with rich context** | Hover on any annotation for name, position, details | Hover on source chip for genotype. Hover on antibody tag for dilution/target/host |
| **Color consistency** | Every feature type has a standard color across all views | Fixed color palette for experiment types, used consistently in cards, badges, filters |
| **Minimap for orientation** | Small overview bar at top of sequence view | Experiment editor outline showing which sections have content vs. are empty |
| **Keyboard shortcuts for power users** | Cmd+1/2/3 for view switching | K keyboard shortcuts: Cmd+N (new), Cmd+/ (search), arrow keys for list navigation |
| **Feature detection** | Auto-detect known features on new sequences | Auto-suggest tags based on experiment type and protocol text |
| **Embedded ancestors** | Final file contains all parent constructs | Experiment links back to Flomington source -- embed source genotype name so it works even if Flomington is offline |

---

## 4. Feature-by-Feature Comparison Table

| Feature | LabArchives | Quartzy | SnapGene | Flobratory (Planned) |
|---------|-------------|---------|----------|---------------------|
| **Primary purpose** | Record & share research notes | Track inventory & orders | Visualize & edit DNA | Track experiment lifecycle |
| **Pricing** | Free tier + $330/yr | Free for academic | Free viewer + $350/yr | Free (open source) |
| **Architecture** | Cloud web app | Cloud web app | Desktop app | Single-file web app + Supabase |
| **Offline support** | No (auto-logout!) | No | Full (desktop) | Yes (localStorage-first) |
| **Data model** | Notebooks > folders > pages > entries | Organizations > labs > items/requests | Collections > files | Experiments (flat list) + tags |
| **Version history** | Per-entry, NIST timestamps | Per-request status log | Graphical cloning history | editHistory JSONB array |
| **Collaboration** | Shared notebooks, permissions, comments | Shared lab workspace, approval workflow | File-level sharing on network drives | Shared Supabase, user selector |
| **Search** | Full-text, Boolean, cross-notebook | Prefix-only (!) | Per-collection file search | Full-text, substring, filters |
| **Export** | PDF (lossy), HTML (high-fidelity) | CSV | Many formats (.dna, GenBank, FASTA) | JSON (full), CSV (flat) |
| **Mobile** | Limited, weak | Good mobile app (barcode scanner) | None (desktop only) | Responsive web (Tailwind) |
| **Compliance** | 21 CFR Part 11, signatures | None | None | Lightweight audit trail |
| **Templates** | Duplicate pages/notebooks | Recurring requests | Custom feature databases | Experiment type templates |
| **Integrations** | GraphPad, SnapGene, REDCap, Jupyter | Suppliers (14M products) | GenBank, Addgene, file formats | Flomington, Flocroscope, LMB server |
| **User roles** | Owner/Admin/User/Guest | Org Admin/Member, Lab Admin/Member | Single user + shared licenses | Admin (PIN) + members |
| **Onboarding** | Training videos, Quick Start Guides | Best-in-class wizard with personalization | User guide, tutorials | TBD (should learn from Quartzy) |
| **Locking/signing** | Page signing + witness countersign | N/A | N/A | Mark as Complete (planned) |
| **Rich text editing** | Built-in (buggy) | N/A | N/A | Plain textarea (intentional) |
| **Visualization** | Widgets (freezer box, database, sketcher) | Freezer box maps | Plasmid maps (gold standard) | Z-stack slider, plot gallery |
| **API** | REST (gated, documentation by request) | None documented | Command-line tools | Supabase direct access |

---

## 5. Cross-Cutting Synthesis

### 5.1 Simplicity Lessons from Quartzy

Quartzy's success with academic labs comes from **relentless simplicity**. Key lessons for Flobratory:

**1. Don't build for the 10% use case.** If only 1 in 10 experiments needs a feature, make it optional/collapsible, not mandatory. Flobratory's type-conditional field visibility (antibody fields only for immunostain, z-stack for immunostain, plots for behavior) already follows this principle. Extend it: show raw data path only when filled, show Flocroscope ref only when filled.

**2. Two roles are enough.** Quartzy's Lab Admin / Lab Member split covers virtually all academic needs. Flobratory's PIN-gated admin + regular user is already perfect. Do NOT add more role complexity.

**3. Status should be obvious and visual.** Quartzy's request lifecycle uses colored badges visible at every level. Flobratory must make experiment status equally prominent:
```
[ planned ]     -- gray-400 bg, gray-700 text
[ in-progress ] -- blue-100 bg, blue-700 text
[ complete ]    -- green-100 bg, green-700 text
[ abandoned ]   -- red-100 bg, red-700 text
```

**4. Onboarding reduces friction dramatically.** Quartzy asks 4-5 personalizing questions at signup and explains why. Flobratory first-run wizard should:
- Ask which experiment types the lab commonly runs (checkboxes)
- Import the user list from Flomington (if shared Supabase)
- Offer to load demo data
- Set default Supabase connection
- Show 3-step product tour with pulsing hotspots

**5. Search MUST be substring/fuzzy.** Quartzy's biggest UX complaint is prefix-only search. Flobratory must support substring matching. Use `.toLowerCase().includes()` at minimum, or a fuzzy library like Fuse.js.

**6. The mobile experience must work for quick updates.** Even if Flobratory is primarily desktop, the experiment list and status updates should work on a phone for updates from the rig room. Use Tailwind responsive classes: `grid-cols-1 md:grid-cols-2 lg:grid-cols-3`.

**7. Make the empty state actionable and encouraging.** Instead of a blank screen, show a card with:
```
+--------------------------------------------------+
|  No experiments yet!                             |
|                                                  |
|  [+] Create your first experiment                |
|  [>] Load demo data to explore                   |
|  [?] Learn what Flobratory tracks                |
+--------------------------------------------------+
```

### 5.2 Scientific Data Display Lessons from SnapGene

SnapGene excels at rendering complex molecular data in a clean, layered UI. Applicable lessons for z-stacks, plots, and experiment data:

**1. Layer visibility toggles.** SnapGene lets you show/hide enzymes, features, primers independently. Flobratory should let users collapse/expand experiment sections. For z-stacks: toggle individual channels (DAPI, GFP, RFP, merge). For the editor: collapse protocol/notes/data sections.

**2. Color is information, not decoration.** SnapGene uses color consistently and meaningfully. Flobratory should establish a fixed color palette and use it everywhere:
```javascript
const TYPE_COLORS = {
  optogenetics: { bg: 'bg-indigo-100', text: 'text-indigo-700', dot: 'bg-indigo-500' },
  '2p':         { bg: 'bg-cyan-100',   text: 'text-cyan-700',   dot: 'bg-cyan-500' },
  '2p+vr':      { bg: 'bg-teal-100',   text: 'text-teal-700',   dot: 'bg-teal-500' },
  behavior:     { bg: 'bg-amber-100',   text: 'text-amber-700',  dot: 'bg-amber-500' },
  flydisco:     { bg: 'bg-orange-100',  text: 'text-orange-700', dot: 'bg-orange-500' },
  vr:           { bg: 'bg-purple-100',  text: 'text-purple-700', dot: 'bg-purple-500' },
  dissection:   { bg: 'bg-pink-100',    text: 'text-pink-700',   dot: 'bg-pink-500' },
  immunostain:  { bg: 'bg-emerald-100', text: 'text-emerald-700',dot: 'bg-emerald-500' },
  other:        { bg: 'bg-gray-100',    text: 'text-gray-700',   dot: 'bg-gray-500' },
};
```

**3. Tooltips for density.** Rather than showing all information upfront, show summaries and reveal details on hover. Critical for experiment cards in list view:
- **Visible**: Title, type pill, date, status badge
- **On hover**: Full genotype, fly counts, tag list, last editor
- **On click**: Full experiment detail view

**4. Multiple representation modes.** SnapGene shows the same sequence as circular map, linear map, and raw text. Flobratory should show experiments as:
- **Cards**: Visual overview with key metadata (default)
- **Table**: Compact sortable rows for scanning many experiments
- **Timeline**: Chronological view showing experiment density over time

**5. Minimap for orientation.** When editing a long experiment form, show a sidebar outline:
```
+------------------+
| SECTIONS         |
| [*] Header       |
| [*] Source        |
| [*] Protocol     |
| [ ] Notes        |  <-- empty
| [*] Antibodies   |
| [ ] Z-Stack      |  <-- empty
| [*] Plots        |
| [*] Data Path    |
| [ ] Flocroscope  |  <-- empty
| [*] Tags         |
| [v] Edit History |
+------------------+
[*] = has content
[ ] = empty
[v] = collapsed
```

**6. Image gallery with lightbox.** For z-stacks and summary plots, use thumbnails in a grid with click-to-expand. Include:
- Caption per image
- Arrow key navigation between images
- Channel/slice metadata overlay
- Plot type labels (trajectory, ethogram, response curve)

Libraries to consider:
- **lightGallery** (lightgalleryjs.com): Full-featured, supports thumbnails, zoom, touch, keyboard nav. 12KB gzipped
- **ImageViewer.js**: Lightweight Web Component with gallery, zoom, pan
- **OpenSeadragon**: For high-resolution zoomable images (overkill for Flobratory)

### 5.3 Compliance/Audit Trail Lessons from LabArchives

LabArchives' 21 CFR Part 11 compliance is overkill for a small Drosophila lab. But the underlying principles inform good data hygiene:

**What Flobratory SHOULD do (lightweight audit)**:
1. Auto-record every field change with who, what, when. Already planned in `editHistory`
2. Append-only log -- never edit or delete history entries
3. User attribution on every save (tracked by `updatedBy`)
4. Lock completed experiments from accidental edits (PIN override for corrections)
5. Include edit history in JSON exports

**What Flobratory should SKIP**:
- NIST timestamps (JavaScript `Date.now()` is fine)
- IP address logging
- Witness countersigning
- Digital signatures
- Formal page signing workflow
- Separate audit log table

**Recommended audit level**: "Git-like" -- track who changed what and when, with the ability to see previous values. The `editHistory` JSONB array with a 50-entry cap is exactly right for a 3-5 person academic lab.

### 5.4 Data Portability Lessons

| Tool | Export Strength | Export Weakness | Lesson |
|------|----------------|-----------------|--------|
| LabArchives | HTML export is high-fidelity | PDF loses attachments; neither captures widget interactivity | Offer JSON (full-fidelity) as primary export |
| Quartzy | CSV export works well for tabular data | No structured export of full request history | Support CSV for spreadsheet users |
| SnapGene | .dna is self-contained with full history | Proprietary binary format (though reverse-engineered) | Use open format (JSON) with clear schema |

**Flobratory export recommendation**:
- **Primary**: JSON -- one experiment or all experiments, complete with editHistory, tags with full metadata, source stock/cross genotype, all attachment URLs. Well-documented schema
- **Secondary**: CSV -- flat table of experiment metadata for opening in Excel/Google Sheets
- **Import**: JSON (from another Flobratory instance), CSV (from spreadsheets for migration)
- **Deep links**: Shareable URLs to specific experiments (`?exp=<id>`)

---

## 6. Widget and Component Specifications for Flobratory

Based on patterns from all three tools, here are detailed specifications for Flobratory's interactive elements:

### 6.1 Status Pipeline Component

**Inspired by**: Quartzy request lifecycle

**Description**: Horizontal status bar showing experiment lifecycle with clickable transitions.

**Text-based wireframe**:
```
+----------------------------------------------------------+
|  [  planned  ] --> [  in-progress  ] --> [  complete  ]  |
|      (gray)            (blue)             (green)        |
|                                                          |
|  Current: [ in-progress ]    [ Mark Abandoned ]          |
+----------------------------------------------------------+
```

**Behavior**:
- Click next status to advance (planned -> in-progress -> complete)
- Click "Mark Abandoned" for the abandoned path
- Status change auto-records in editHistory
- Reversible: can go backward (complete -> in-progress) with admin PIN
- Visual: current status is filled/solid, others are outlined/faded

**Code concept** (React component):
```jsx
const STATUS_FLOW = ['planned', 'in-progress', 'complete'];
const STATUS_COLORS = {
  'planned':     'bg-gray-100 text-gray-700 border-gray-300',
  'in-progress': 'bg-blue-100 text-blue-700 border-blue-300',
  'complete':    'bg-green-100 text-green-700 border-green-300',
  'abandoned':   'bg-red-100 text-red-700 border-red-300',
};

function StatusPipeline({ current, onChange }) {
  return (
    <div className="flex items-center gap-2">
      {STATUS_FLOW.map((s, i) => (
        <React.Fragment key={s}>
          {i > 0 && <span className="text-gray-300">--></span>}
          <button
            onClick={() => onChange(s)}
            className={`px-3 py-1 rounded-full text-sm font-medium border
              ${current === s ? STATUS_COLORS[s] : 'bg-white text-gray-400 border-gray-200'}`}
          >
            {s}
          </button>
        </React.Fragment>
      ))}
    </div>
  );
}
```

### 6.2 Experiment Type Selector with Color Pills

**Inspired by**: SnapGene annotation colors

**Text-based wireframe**:
```
Type: [ optogenetics ▼ ]

Dropdown:
+----------------------------+
| [*] optogenetics           |  indigo dot
| [ ] 2-photon              |  cyan dot
| [ ] 2p + VR               |  teal dot
| [ ] behavior              |  amber dot
| [ ] FlyDisco              |  orange dot
| [ ] VR                    |  purple dot
| [ ] dissection            |  pink dot
| [ ] immunostain           |  emerald dot
| [ ] other                 |  gray dot
+----------------------------+
```

### 6.3 Antibody Tag Builder Widget

**Inspired by**: LabArchives widget system, Quartzy item tracking

**Text-based wireframe**:
```
+----------------------------------------------------------+
| ANTIBODIES                                                |
+----------------------------------------------------------+
| [Anti-GFP] [Anti-nc82] [Anti-Brp]     [ + Add ]         |
|  chicken     mouse      mouse                             |
|  1:1000      1:100      1:200                             |
+----------------------------------------------------------+
| Adding new antibody:                                      |
| Name:     [________________]  (autocomplete from tags)    |
| Host:     [chicken ▼]                                     |
| Dilution: [1:____]                                        |
| Target:   [________________]                              |
|                           [ Cancel ] [ Add Antibody ]     |
+----------------------------------------------------------+
```

**Behavior**:
- Antibody name autocompletes from the shared `tags` table (category='antibody')
- When a known antibody is selected, host/dilution/target pre-fill from tag metadata
- New antibodies create a new tag entry with full metadata
- Tags display as colored pills; hover reveals full details
- Tags are removable with an X button
- Stored as JSONB array on the experiment

### 6.4 Z-Stack Preview Widget

**Inspired by**: SnapGene multi-view display, OMERO.iviewer web viewer

**Text-based wireframe**:
```
+----------------------------------------------------------+
| Z-STACK PREVIEW                                          |
+----------------------------------------------------------+
| +--------------------------------------+                 |
| |                                      |                 |
| |         [microscopy image]           |                 |
| |          slice 12 of 30              |                 |
| |                                      |                 |
| +--------------------------------------+                 |
|                                                          |
| Z: [====|================] 12/30                         |
|                                                          |
| Channels: [DAPI] [GFP] [RFP] [Merge]                   |
|            (on)  (on)  (off)  (off)                      |
|                                                          |
| URL: [https://...____________] [Paste] [Clear]          |
+----------------------------------------------------------+
```

**Implementation approach**:
- Input: URL to a z-stack image or a series of slice URLs
- Slider: HTML `<input type="range">` for z-position
- Channel toggles: Button group, each channel independently togglable
- Image display: Simple `<img>` tag with src swapped based on slider position
- For multi-channel: If separate channel images are available, overlay with CSS mix-blend-mode or show individual channels
- Lightweight: NOT a full microscopy viewer. Just a preview with basic navigation

### 6.5 Summary Plot Gallery

**Inspired by**: SnapGene display options, lightGallery

**Text-based wireframe**:
```
+----------------------------------------------------------+
| SUMMARY PLOTS                              [ + Add Plot ] |
+----------------------------------------------------------+
| +----------+ +----------+ +----------+                    |
| |          | |          | |          |                    |
| | [thumb1] | | [thumb2] | | [thumb3] |                    |
| |          | |          | |          |                    |
| +----------+ +----------+ +----------+                    |
| trajectory   ethogram    response                         |
| "CsChrimson   "30min      "GCaMP7f                       |
|  activation"   trial"      dF/F"                          |
+----------------------------------------------------------+
```

**Lightbox behavior** (click on thumbnail):
```
+----------------------------------------------------------+
| [X]                                     [<] 1/3 [>]      |
|                                                          |
|  +----------------------------------------------+        |
|  |                                              |        |
|  |            [full-size plot image]             |        |
|  |                                              |        |
|  +----------------------------------------------+        |
|                                                          |
|  Caption: "CsChrimson activation response curve"         |
|  Type: trajectory | Added: 2026-03-01 | By: Flo          |
+----------------------------------------------------------+
```

### 6.6 Edit History Timeline

**Inspired by**: SnapGene graphical history

**Text-based wireframe**:
```
+----------------------------------------------------------+
| EDIT HISTORY                              [Expand All]    |
+----------------------------------------------------------+
| Mar 2, 10:45  Flo                                        |
|   status: "planned" --> "in-progress"                    |
|                                                          |
| Mar 1, 14:22  Felix                                      |
|   title: "GCaMP7f batch 2" --> "GCaMP7f x elav batch 3" |
|   maleCount: 5 --> 8                                     |
|   protocol: [Show diff...]                               |
|                                                          |
| Mar 1, 09:00  Flo                                        |
|   Created experiment                                      |
+----------------------------------------------------------+
```

### 6.7 Source Chip with Hover

**Inspired by**: SnapGene tooltips

**Text-based wireframe**:
```
Source: [ CsChrimson x elav-GAL4  --> ]
            ^
            |  HOVER TOOLTIP:
            +-----------------------------+
            | Cross: CsChrimson x elav    |
            | Genotype: w; UAS-CsChrimson |
            |   /CyO; elav-GAL4/TM3      |
            | Males: 8 | Females: 12      |
            | View in Flomington -->      |
            +-----------------------------+
```

### 6.8 Filter Panel

**Inspired by**: SnapGene sidebar toggles, Quartzy request filtering

**Text-based wireframe**:
```
+----------------------------------------------------------+
| FILTERS                                     [ Clear All ] |
+----------------------------------------------------------+
| Type:   [x] optogenetics  [x] 2p  [ ] behavior  ...     |
| Status: [x] planned  [x] in-progress  [ ] complete      |
| Owner:  [ All ▼ ]                                        |
| Date:   [ 2026-01-01 ] to [ 2026-03-02 ]               |
| Tags:   [ type to filter... ]                            |
| Search: [ _________________________ ]                    |
+----------------------------------------------------------+
```

---

## 7. Adoption Strategy

### 7.1 Why Scientists Resist New Tools

Research from multiple sources identifies key barriers:

1. **Perceived complexity**: Scientists fear new software will require extensive learning. The Technology Acceptance Model (TAM) shows that "perceived usefulness plays a more important role" than ease of use, but ease of use is the gate to even trying
2. **Workflow disruption**: "Researchers consider note taking to be very personal -- making them adhere to a structured approach is often unappealing"
3. **Keyboard barrier**: "Having to type in information while conducting experiments is very intrusive" -- especially at the bench or rig
4. **Data format concerns**: "Many programs use different proprietary formats that are often hard to convert"
5. **Cost and infrastructure**: Budget-conscious academic labs resist paid tools
6. **Support deficit**: Scientists try to learn independently but "are usually unable to translate those lessons into applications in their own research"

**Source**: [6 ELN Adoption Barriers (Scisure)](https://www.scisure.com/blog/eln-adoption-barriers), [ELN Adoption in Research (The Aliquot)](https://thealiquot.substack.com/p/eln-adoption-in-research-labs), [Lab Software Adoption (Lab Manager)](https://www.labmanager.com/five-ways-to-encourage-scientists-to-adopt-advanced-technology-2355), [Overcoming Barriers (European Pharmaceutical Review)](https://www.europeanpharmaceuticalreview.com/article/179996/overcoming-barriers-to-capturing-data-in-a-laboratory/)

### 7.2 Flobratory Adoption Recommendations

Based on the research, here's a strategy tailored to a 3-5 person Drosophila lab:

**Phase 1: "Just try it" (Week 1)**
- Load demo data automatically on first visit. No signup, no configuration needed
- Demo includes 6-8 realistic experiments of different types
- User can explore, filter, edit, and delete demo data risk-free
- Matches Quartzy pattern: "signup flow asks personalizing questions" -- but even simpler: no signup needed
- Matches LabArchives education pattern: "course notebook waiting after account creation"

**Phase 2: "It's already useful" (Week 1-2)**
- PI (Flo) creates 2-3 real experiments during a lab meeting
- Show how experiments link to Flomington stocks/crosses
- Demonstrate the edit history ("see, it tracks who changed what")
- Key pitch: "It takes 30 seconds to log an experiment. Then you can always find it"
- Matches the ELN adoption research: "users can be incentivized via added efficiency to their work"

**Phase 3: "It's the lab standard" (Week 2-4)**
- Establish rule: every experiment gets a Flobratory entry
- Weekly lab meeting: 5 minutes reviewing recent experiments in Flobratory
- Matches Scisure's recommendation: "established weekly social hour for lab workers to collectively update and share ELNs"
- PI leads by example -- creates entries for their own experiments

**Phase 4: "We can't go back" (Month 2+)**
- Lab members discover they can find old experiments instantly
- Cross-links to Flomington become indispensable
- Raw data paths eliminate "where did I save that?" questions
- Edit history settles disagreements about what was done

### 7.3 Minimizing Adoption Friction

| Barrier | How Flobratory Addresses It |
|---------|---------------------------|
| Complex setup | Zero setup -- load from GitHub Pages, enter password, done |
| Learning curve | Quartzy-inspired onboarding wizard, demo data |
| Cost | Completely free (GitHub Pages + shared Supabase) |
| Data lock-in | Full JSON export, open format, self-hosted option |
| Offline unavailability | localStorage-first, works without internet |
| Typing at the bench | Mobile-responsive quick status update from phone |
| Proprietary formats | JSON + CSV export, standard web technologies |
| No support | Open source, PI can customize, source code is readable |

---

## 8. PWA and Offline Architecture

### 8.1 Why Flobratory Should Be a PWA

A Progressive Web App would let Flobratory:
- Be installed on the home screen of phones/tablets (for rig-side use)
- Work offline when the lab's WiFi is spotty
- Cache the application shell for instant loading
- Show as a standalone app (no browser chrome)

### 8.2 Implementation Plan for PWA

**Step 1: Web App Manifest** (add to `<head>`):
```json
{
  "name": "Flobratory",
  "short_name": "Flobratory",
  "description": "Fly lab experiment manager",
  "start_url": "/flobratory/",
  "display": "standalone",
  "background_color": "#09090b",
  "theme_color": "#8b5cf6",
  "icons": [
    { "src": "icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "icon-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

**Step 2: Service Worker** (cache app shell):
```javascript
// sw.js -- minimal service worker for offline cache
const CACHE_NAME = 'flobratory-v1';
const ASSETS = ['/', '/index.html'];

self.addEventListener('install', e => {
  e.waitUntil(caches.open(CACHE_NAME).then(c => c.addAll(ASSETS)));
});

self.addEventListener('fetch', e => {
  e.respondWith(
    caches.match(e.request).then(r => r || fetch(e.request))
  );
});
```

**Step 3: Offline sync architecture** (already matching PLAN.md pattern):
```
User Action --> Update localStorage (immediate)
            --> Queue change for Supabase sync
            --> When online: push queued changes
            --> Pull remote changes, merge by timestamp
            --> Conflict resolution: last-write-wins (simple, sufficient for 3-5 users)
```

**Key considerations from offline-first research**:
- **Local-first**: UI always reads from localStorage, never directly from Supabase API
- **Background sync**: Changes queue when offline, batch-push when reconnected
- **Soft delete**: Never hard-delete rows in Supabase -- use a `deleted` boolean so offline clients can pull deletions
- **Last-write-wins**: For 3-5 users with autosave, timestamp-based conflict resolution is sufficient. No need for CRDTs or operational transforms
- **Status indicator**: Show a small icon (not an error) when offline. "Synced" vs "Syncing..." vs "Offline -- changes saved locally"

**Source**: [Offline-First Architecture (Medium)](https://medium.com/@jusuftopic/offline-first-architecture-designing-for-reality-not-just-the-cloud-e5fd18e50a79), [Building Offline-First Apps 2025 (LogRocket)](https://blog.logrocket.com/offline-first-frontend-apps-2025-indexeddb-sqlite/), [Supabase Offline Discussion](https://github.com/orgs/supabase/discussions/357), [PowerSync + Supabase](https://www.powersync.com/blog/bringing-offline-first-to-supabase)

### 8.3 Flobratory vs eLabFTW (Open-Source ELN Comparison)

eLabFTW is the most popular open-source ELN, used by many academic labs. Understanding it helps position Flobratory:

| Dimension | eLabFTW | Flobratory |
|-----------|---------|------------|
| **Scope** | General-purpose ELN | Drosophila experiment lifecycle manager |
| **Architecture** | Self-hosted PHP/MySQL (Docker) | Single-file React, CDN-loaded, GitHub Pages |
| **Setup** | Server installation required (~half day) | Zero setup (open URL, enter password) |
| **Sections** | Experiments + Database (any type) | Experiments with type-specific fields |
| **Templates** | Shared team templates | Type-based experiment templates |
| **Scheduler** | Equipment booking calendar | Not needed (delegated to Flocroscope) |
| **License** | AGPLv3 | TBD (likely MIT) |
| **Offline** | No (server-dependent) | Yes (localStorage-first) |
| **Deployment** | Requires sysadmin | GitHub Pages, zero maintenance |
| **Users** | Any research group | Specifically designed for fly labs |

**Key lesson**: eLabFTW requires server setup and sysadmin skills. Flobratory's zero-infrastructure approach (single HTML file on GitHub Pages) eliminates the biggest barrier to adoption for small academic labs.

**Source**: [eLabFTW](https://www.elabftw.net/), [eLabFTW GitHub](https://github.com/elabftw/elabftw), [eLabFTW PMC Article](https://pmc.ncbi.nlm.nih.gov/articles/PMC8323070/)

---

## 9. Prioritized Recommendations for Flobratory

### Priority 0 -- Must Have in v1.0

| # | Recommendation | Source Inspiration | Implementation Notes |
|---|---------------|-------------------|---------------------|
| 1 | **Color-coded experiment type pills** | SnapGene annotation colors | Fixed TYPE_COLORS palette. Use consistently in cards, filters, detail header |
| 2 | **Status badges with pipeline feel** | Quartzy request lifecycle | Gray/blue/green/red badges. Clickable to advance status |
| 3 | **Tag autocomplete with substring matching** | LabArchives tags + SnapGene feature detection | Use `.includes()` not `.startsWith()`. Sort by usageCount. Show recent first |
| 4 | **Source chip with hover tooltip** | SnapGene rich tooltips | Chip shows stock/cross name. Hover: genotype + counts. Click: Flomington link |
| 5 | **Automatic edit history** | SnapGene auto-documentation | Record field changes on every save. No user action needed. Show inline timeline |
| 6 | **Full-text search** | LabArchives advanced search | Search title, protocol, notes, tags, source name. Substring matching. Fuse.js optional |
| 7 | **Type-conditional sections** | LabArchives widget system | Show antibodies for immunostain/dissection, z-stack for immunostain, plots for behavior/vr/2p+vr/flydisco |
| 8 | **Empty state with CTA + demo data** | Quartzy onboarding, LabArchives education | "Create your first experiment" card. "Load demo data" button. 6-8 realistic demo experiments |
| 9 | **Copy-to-clipboard data path** | LabArchives file referencing | Monospace + copy button. Format hint. Flash green on copy success |
| 10 | **JSON import/export** | SnapGene self-contained files | Export = full experiment with all metadata, tags, edit history. Import = reverse |
| 11 | **Plain textarea for protocol/notes** | Anti-pattern from LabArchives RTE bugs | Do NOT build a rich text editor. Plain textarea avoids cursor bugs, paste issues, formatting headaches. Markdown support optional in Phase 2 |
| 12 | **Mobile-responsive layout** | Quartzy mobile app philosophy | Tailwind responsive: `grid-cols-1 md:grid-cols-2 lg:grid-cols-3`. Test on phone |

### Priority 1 -- Build into v1.1

| # | Recommendation | Source Inspiration | Implementation Notes |
|---|---------------|-------------------|---------------------|
| 13 | **Experiment templates by type** | LabArchives template notebooks | "New optogenetics experiment" pre-fills protocol skeleton, shows relevant fields |
| 14 | **Multiple list views** | SnapGene circular/linear/sequence toggle | Card view (default) + Table view (compact rows) + Timeline view (by date) |
| 15 | **Z-stack slider with channel toggles** | SnapGene layer visibility, OMERO.iviewer | Range slider + channel buttons. Simple <img> swap. Not a full viewer |
| 16 | **Plot gallery with lightbox** | SnapGene, lightGallery pattern | Thumbnail grid + click-to-expand. Arrow key nav. Caption overlay |
| 17 | **Stale experiment alerts** | Quartzy expiration notifications | Toast/badge for planned experiments past their date. "Did you mean to start this?" |
| 18 | **CSV export** | Quartzy/LabArchives export | Flat table: one row per experiment, all metadata as columns |
| 19 | **Quick status update from list** | Quartzy mobile quick-update | Click status badge on card to cycle status without opening editor |
| 20 | **Edit history visual timeline** | SnapGene graphical history | Render editHistory as timeline with user avatars, field diffs |
| 21 | **Onboarding wizard** | Quartzy onboarding flow (Appcues case study) | 4-5 steps: experiment types, users, Supabase config, demo data, product tour |
| 22 | **Keyboard shortcuts** | SnapGene power-user shortcuts | Cmd+N (new), Cmd+/ (search), Escape (close detail), arrow keys (navigate list) |

### Priority 2 -- Future Phases

| # | Recommendation | Source Inspiration | Implementation Notes |
|---|---------------|-------------------|---------------------|
| 23 | **Lock/complete mechanism** | LabArchives page signing | Status=complete disables editing. Admin PIN to unlock for corrections |
| 24 | **Experiment duplication** | Quartzy "request again" + LabArchives page copy | "Duplicate" creates copy with same protocol/source/type, new date, status=planned |
| 25 | **Comments thread** | LabArchives comments | Per-experiment discussion thread. Separate from protocol/notes fields |
| 26 | **Bulk actions** | Quartzy bulk operations | Multi-select experiments, batch: change status, add tags, export, delete |
| 27 | **Dashboard/stats** | LabArchives notebook dashboard | Cards: experiments by type, by status, by month, active experiments count |
| 28 | **Protocol library** | LabArchives templates + SnapGene feature database | Shared protocols reusable across experiments. Versioned |
| 29 | **PWA with service worker** | PWA research, SnapGene offline philosophy | manifest.json + sw.js for installable offline-capable app |
| 30 | **Sync status indicator** | Offline-first architecture patterns | "Synced" / "Syncing..." / "Offline -- saved locally" in header |
| 31 | **Soft delete** | Supabase offline sync patterns | Mark deleted experiments with `deleted: true` instead of hard delete, for sync safety |
| 32 | **Markdown support in protocol/notes** | General ELN best practices | Render markdown in view mode, edit as plain text. Simple: headers, bold, lists, links |

---

## 10. Appendix: All Source URLs

### LabArchives Sources
- [LabArchives Home](https://www.labarchives.com/)
- [Pricing](https://www.labarchives.com/pricing)
- [Quick Start Guide](https://www.labarchives.com/guides/quick-start-eln)
- [Adding Folders and Pages](https://help.labarchives.com/hc/en-us/articles/11728979873684-Adding-Folders-and-Pages)
- [Introduction to Widgets](https://help.labarchives.com/hc/en-us/articles/11732040270484-Introduction-to-Widgets)
- [Widget Building Basics](https://help.labarchives.com/hc/en-us/articles/11732380824340-Widget-Building-Basics)
- [The Widget Manager](https://help.labarchives.com/hc/en-us/articles/11732367965460-The-Widget-Manager)
- [Widget Library](https://help.labarchives.com/hc/en-us/articles/23989694774676-What-is-the-Widget-Library)
- [Freezer Box Widget](https://help.labarchives.com/hc/en-us/articles/11732281372692-Freezer-Box-Widget)
- [Database Widget](https://help.labarchives.com/hc/en-us/articles/11732308204436-Freezer-box-and-Database-Widgets)
- [Introduction to Forms](https://help.labarchives.com/hc/en-us/articles/36389574491668-Introduction-to-Forms)
- [Rich Text Editor](https://help.labarchives.com/hc/en-us/articles/11731713455508-Rich-Text-Editor)
- [Known Issues (Cornell)](https://teaching.cornell.edu/resource/known-issues-labarchives)
- [Revision History and Timestamps](https://help.labarchives.com/hc/en-us/articles/11729323222036-Revision-History-and-Timestamps)
- [Signing and Witnessing](https://help.labarchives.com/hc/en-us/articles/11778411173652-Signing-and-Witnessing-a-Notebook-Page)
- [Sign a Page (Kayako)](https://labarchives.kayako.com/knowledgebase/article/View/373)
- [Witness a Page (Kayako)](https://labarchives.kayako.com/knowledgebase/article/View/374)
- [Sharing Overview](https://help.labarchives.com/hc/en-us/articles/11732710294548-Sharing-Overview)
- [Advanced Search](https://help.labarchives.com/hc/en-us/articles/11778233103508-Using-the-Advanced-Search-to-Locate-Notebook-Data)
- [Download to PDF](https://help.labarchives.com/hc/en-us/articles/11778414125076-Downloading-a-Notebook-to-PDF)
- [Offline Notebook](https://help.labarchives.com/hc/en-us/articles/11778416826004-Creating-an-Offline-Notebook)
- [ELN for Education](https://www.labarchives.com/products/eln-for-education)
- [Student Quick Start](https://help.labarchives.com/hc/en-us/articles/11785800201108-Quick-Start-Guide-for-Students-Using-Education-Edition)
- [Templates](https://help.labarchives.com/hc/en-us/articles/26641314818196-Can-I-create-templates-in-LabArchives)
- [Templates (Pitt HSLS)](https://www.hsls.pitt.edu/labarchives-creating-templates-standardize-collection-and-management-data/5629)
- [Inventory Module](https://www.labarchives.com/products/inventory)
- [Scheduler Module](https://www.labarchives.com/products/scheduler)
- [Integrations](https://help.labarchives.com/hc/en-us/sections/11732611360660-Integrations)
- [GraphPad Prism Integration](https://help.labarchives.com/hc/en-us/articles/11780457243668-GraphPad-Prism-Integration)
- [LabArchives API](https://mynotebook.labarchives.com/share/LabArchives%20API/NS4yfDI3LzQvVHJlZU5vZGUvMTF8MTMuMg)
- [labarchives-py (GitHub)](https://github.com/mcmero/labarchives-py)
- [Notebook Organization (U Michigan)](https://guides.lib.umich.edu/c.php?g=739306&p=5286408)
- [ELN Toolkit (Indiana U)](https://iu.libguides.com/IUSMELNToolkit/OrganizingNotebook)
- [Notebook Setup (LabArchives)](https://help.labarchives.com/hc/en-us/articles/11728363691028-Set-up-your-Lab-Members-Notebooks)
- [Example Experiment Page](https://help.labarchives.com/hc/en-us/articles/34329886396820-Example-Notebook-Page-Recording-an-Experiment)
- [Getting Started Tips](https://help.labarchives.com/hc/en-us/articles/15055571465236-Tips-for-Getting-Started-with-LabArchives)
- [Getting Started (Cornell)](https://teaching.cornell.edu/resource/getting-started-labarchives)
- [Oxford FAQ](https://help.it.ox.ac.uk/labarchives-frequently-asked-questions)
- [MIT FAQ](https://kb.mit.edu/confluence/display/istcontrib/LabArchives+Frequently+Asked+Questions+(FAQ))
- [Columbia FAQ](https://labnotebooks.columbia.edu/content/faq)
- [Duke Survey Results](https://dosi.duke.edu/integrity-insights/survey-results-are-duke-user-feedback-labarchives-electronic-notebook)
- [G2 Reviews](https://www.g2.com/products/labarchives-research-notebook/reviews)
- [LabArchives vs Benchling vs SciSpot](https://www.scispot.com/blog/labarchives-vs-benchling-vs-scispot)
- [GxP ELN Comparison (IntuitionLabs)](https://intuitionlabs.ai/articles/gxp-eln-comparison-benchling-idbs-labarchives)
- [Widget Manager Blog](https://www.labarchives.com/blog/discover-the-labarchives-widget-manager-and-library-a-new-era-of-eln)
- [Getting Started with Widgets (Medium)](https://gibson-amandag.medium.com/getting-started-with-labarchives-widgets-a5c8187566c0)
- [Onboarding Videos](https://help.labarchives.com/hc/en-us/sections/11732614268180-Onboarding-Training-Videos-and-Quick-Start-Guides)
- [2024 Feature Releases](https://help.labarchives.com/hc/en-us/articles/25050537425684-2024-Feature-Releases)

### Quartzy Sources
- [Quartzy Home](https://www.quartzy.com)
- [Pricing](https://www.quartzy.com/pricing)
- [Inventory Tour](https://www.quartzy.com/tour/inventory)
- [Order Requests Tour](https://www.quartzy.com/tour/order-requests)
- [Overview Tour](https://www.quartzy.com/tour/overview)
- [Academic Solutions](https://www.quartzy.com/sector/academic-lab-supply-management-software)
- [Product Roadmap 2025](https://www.quartzy.com/product-roadmap)
- [Freezer Boxes](https://support.quartzy.com/hc/en-us/articles/234673427-Manage-Inventory-items-within-freezer-boxes)
- [Import Freezer Inventory](https://support.quartzy.com/hc/en-us/articles/234451328-Import-Freezer-Inventory-to-Quartzy-interactive-freezer-boxes-via-Excel)
- [Print Freezer Box](https://support.quartzy.com/hc/en-us/articles/202097833-Print-the-details-of-your-interactive-freezer-box)
- [Item Instances](https://support.quartzy.com/hc/en-us/articles/32846540627995-Tracking-multiple-locations-lot-numbers-expiration-dates-with-item-instances)
- [Setting Up Approvals](https://support.quartzy.com/hc/en-us/articles/4411829390875-Setting-Up-Request-Approvals)
- [Custom Approval Workflows](https://support.quartzy.com/hc/en-us/articles/4412319302939-Custom-Approvals-How-to-set-up-common-approval-workflows)
- [Approval Threshold](https://support.quartzy.com/hc/en-us/articles/360003022614-Set-Approval-Threshold-for-Requests)
- [Add Approval Step](https://support.quartzy.com/hc/en-us/articles/115003115987-Add-an-approval-step-to-the-Requests-workflow)
- [Lab Admin vs Member](https://support.quartzy.com/hc/en-us/articles/115000426253-Lab-Admin-vs-Lab-Member-privileges-explained)
- [Org Admin vs Member](https://support.quartzy.com/hc/en-us/articles/14740305537947-Organization-Admin-vs-Organization-Member-privileges-explained)
- [Create a Lab](https://support.quartzy.com/hc/en-us/articles/233420727-Create-a-Lab)
- [Locations](https://support.quartzy.com/hc/en-us/articles/234451288-Manage-Labs-Locations)
- [Mobile App Overview](https://support.quartzy.com/hc/en-us/articles/8296297587355-Quartzy-Mobile-App-Overview)
- [Barcode Scanner](https://support.quartzy.com/hc/en-us/articles/6180409022747-Use-the-mobile-app-barcode-scanner-to-update-inventory-items)
- [Receive on Mobile](https://support.quartzy.com/hc/en-us/articles/10072531139483-Use-the-mobile-app-to-receive-requests)
- [Mobile App Blog](https://blog.quartzy.com/mobile-app-launch)
- [Barcode FAQs](https://support.quartzy.com/hc/en-us/articles/4401782987163-Barcodes-FAQs)
- [Onboarding Flow (Appcues)](https://goodux.appcues.com/blog/quartzy-user-onboarding-flow)
- [Quartzy x Chameleon](https://www.chameleon.io/customers/quartzy)
- [Streamlining Supply Requests Blog](https://blog.quartzy.com/upleveled-lab-management-streamlining-supply-requests)
- [Changes at Quartzy Blog](https://blog.quartzy.com/changes-at-quartzy-new-subscription-structure)
- [Lab Manager Guide](https://info.quartzy.com/lab-manager-guide)
- [Quartzy Resources](https://www.quartzy.com/quartzy-resources)
- [Capterra Reviews](https://www.capterra.com/p/189585/Quartzy/reviews/)
- [GetApp Reviews](https://www.getapp.com/healthcare-pharmaceuticals-software/a/quartzy/reviews/)
- [Software Advice Reviews](https://www.softwareadvice.com/medical-lab/quartzy-profile/reviews/)
- [Quartzy Wikipedia](https://en.wikipedia.org/wiki/Quartzy)
- [Quartzy vs Benchling (SourceForge)](https://sourceforge.net/software/compare/Benchling-vs-Quartzy/)
- [Quartzy Review (Nerdisa)](https://nerdisa.com/quartzy/)

### SnapGene Sources
- [SnapGene Home](https://www.snapgene.com/)
- [Features](https://www.snapgene.com/features)
- [Pricing](https://www.snapgene.com/pricing)
- [SnapGene Viewer](https://www.snapgene.com/snapgene-viewer)
- [Viewer Mode](https://support.snapgene.com/hc/en-us/articles/30921331709076-SnapGene-Viewer-Mode)
- [Introduction](https://www.snapgene.com/guides/introduction-to-snapgene)
- [Annotate and Visualize](https://www.snapgene.com/series/annotate)
- [Set View Options](https://support.snapgene.com/hc/en-us/articles/10383749614612-Set-View-Options-for-DNA-and-RNA-Sequences-in-Map-and-Sequence-views)
- [Display Preferences](https://support.snapgene.com/hc/en-us/articles/10383709978772-Set-the-Display-Preferences-for-New-and-Imported-DNA-Sequences)
- [Circular to Linear](https://support.snapgene.com/hc/en-us/articles/10383772948884-Display-a-Circular-Plasmid-as-a-Linear-Horizontal-Map)
- [Show/Hide Enzymes](https://support.snapgene.com/hc/en-us/articles/10383860475924-Show-or-Hide-Individual-Enzymes)
- [Minimap](https://support.snapgene.com/hc/en-us/articles/10383750957716-Display-a-DNA-Sequence-Minimap)
- [SnapGene 8.0 Changes](https://support.snapgene.com/hc/en-us/articles/34768892944916-Changes-to-Map-and-Sequence-Views-in-SnapGene-8-0)
- [History View](https://support.snapgene.com/hc/en-us/articles/10384024862612-What-is-SnapGene-History-View)
- [Feature Database (Addgene Blog)](https://blog.addgene.org/identifying-sequence-elements-with-snapgenes-feature-database)
- [Detect Custom Features](https://support.snapgene.com/hc/en-us/articles/10383940108052-Detect-Custom-Features)
- [Feature File for Server](https://support.snapgene.com/hc/en-us/articles/10387370895124-Create-a-Feature-File-for-Automatic-Feature-Detection-on-SnapGene-Server)
- [Manage Enzyme Sets](https://support.snapgene.com/hc/en-us/articles/10383866546964-Manage-Enzyme-Sets)
- [Collections](https://support.snapgene.com/hc/en-us/articles/10384211542548-Organize-Sequences-in-a-Collection)
- [Collection Areas](https://support.snapgene.com/hc/en-us/articles/10384210542740-Collection-Areas)
- [Make New Collection](https://support.snapgene.com/hc/en-us/articles/10384221055508-Make-a-New-Collection)
- [Network/Cloud Drive](https://support.snapgene.com/hc/en-us/articles/4402296805012-Can-I-use-store-use-share-a-SnapGene-Collection-on-a-network-or-Cloud-drive-)
- [File Extensions Supported](https://support.snapgene.com/hc/en-us/articles/10242726896020-What-File-Extensions-does-SnapGene-support)
- [GenBank-SnapGene Format](https://support.snapgene.com/hc/en-us/articles/10242682237588-What-is-Genbank-SnapGene-Format)
- [Convert File Formats](https://www.snapgene.com/features/convert-file-formats)
- [Keyboard Shortcuts](https://support.snapgene.com/hc/en-us/articles/10384383146516-Keyboard-and-Gesture-Shortcuts)
- [Advanced Menu Options](https://support.snapgene.com/hc/en-us/articles/41479039011860-Advanced-Menu-Options)
- [Customers](https://www.snapgene.com/customers)
- [Plasmid Files](https://www.snapgene.com/resources/plasmid-files/)
- [Benchling vs SnapGene vs SciSpot](https://www.scispot.com/blog/benchling-vs-snapgene-vs-scispot)
- [SnapGene Alternatives (SciSpot)](https://www.scispot.com/blog/top-snapgene-alternatives-and-competitors)
- [SnapGene Pricing Guide (SciSpot)](https://www.scispot.com/blog/snapgene-pricing-guide-is-it-worth-your-labs-investment)
- [SnapGene Review (SoftwareRadius)](https://www.softwareradius.com/snapgene-review/)
- [SnapGene Reviews (SourceForge)](https://sourceforge.net/software/product/SnapGene/)
- [10 Tips for Mastering SnapGene](https://cornelisonlab.missouri.edu/10-tips-for-mastering-snapgene-the-ultimate-guide-to-efficient-molecular-biology)
- [Addgene Plasmid Maps (Blog)](https://blog.addgene.org/improved-plasmid-maps-powered-by-snapgene)

### Cross-Cutting Sources
- [Ten Simple Rules for ELNs (PLOS)](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1012170)
- [Ten Simple Rules for ELNs (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11189195/)
- [ELN Adoption Barriers (Scisure)](https://www.scisure.com/blog/eln-adoption-barriers)
- [ELN Adoption in Research (The Aliquot)](https://thealiquot.substack.com/p/eln-adoption-in-research-labs)
- [5 Strategies for ELN Adoption (ACRP)](https://acrpnet.org/2022/10/18/electronic-lab-notebook-adoption-in-clinical-research-5-strategies-for-success)
- [Institutional ELN Implementation (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC9014952/)
- [Bridging ELN Adoption Gap (SRDSN)](https://researchdatasupport.ch/node/231)
- [Lab Software Adoption (Lab Manager)](https://www.labmanager.com/five-ways-to-encourage-scientists-to-adopt-advanced-technology-2355)
- [Overcoming Barriers (European Pharma Review)](https://www.europeanpharmaceuticalreview.com/article/179996/overcoming-barriers-to-capturing-data-in-a-laboratory/)
- [Lab Software UX (MDDI)](https://www.mddionline.com/software/improve-scientific-software-with-these-ux-design-best-practices)
- [Lab Software UX (Loft Design)](https://www.loft.design/insights/developing-the-right-ux-for-laboratory-science---panel-discussion)
- [STRUDEL Project (Berkeley Lab)](https://crd.lbl.gov/news-and-publications/news/2024/berkeley-labs-strudel-project-brings-uxui-methods-to-scientific-software-design/)
- [Scientific Software UX (BSSw)](https://bssw.io/blog_posts/framing-user-experience-ux-across-the-scientific-software-lifecycle)
- [Technology Acceptance Model](https://taylorandfrancis.com/knowledge/Engineering_and_technology/Computer_science/Unified_theory_of_acceptance_and_use_of_technology)
- [Research Software Investment (Frontiers)](https://www.frontiersin.org/journals/bioinformatics/articles/10.3389/fbinf.2023.1255159/full)
- [Data Visualization Best Practices (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC7733875/)
- [Data Visualization Guide (Scientificdiscovery.dev)](https://www.scientificdiscovery.dev/p/salonis-guide-to-data-visualization)
- [Scientific Data Visualization Guide (Plotivy)](https://plotivy.app/blog/complete-guide-scientific-data-visualization)
- [ColorBrewer for Palettes](https://colorbrewer2.org/)
- [eLabFTW](https://www.elabftw.net/)
- [eLabFTW GitHub](https://github.com/elabftw/elabftw)
- [eLabFTW (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8323070/)
- [LabInform ELN (ChemRxiv)](https://chemrxiv.org/engage/api-gateway/chemrxiv/assets/orp/resource/item/64458f4cdf78ec5015479533/original/lab-inform-eln-a-lightweight-and-flexible-electronic-laboratory-notebook-for-academic-research-based-on-the-open-source-software-doku-wiki.pdf)
- [Offline-First Architecture (Medium)](https://medium.com/@jusuftopic/offline-first-architecture-designing-for-reality-not-just-the-cloud-e5fd18e50a79)
- [Offline-First 2025 (LogRocket)](https://blog.logrocket.com/offline-first-frontend-apps-2025-indexeddb-sqlite/)
- [Supabase Offline Discussion](https://github.com/orgs/supabase/discussions/357)
- [PowerSync + Supabase](https://www.powersync.com/blog/bringing-offline-first-to-supabase)
- [RxDB Supabase Plugin](https://rxdb.info/replication-supabase.html)
- [PWA Guide (MDN)](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps)
- [PWA with React (DEV)](https://dev.to/alexgurr/turning-a-react-app-into-a-pwa-with-offline-detection-service-workers-and-theming-142i)
- [OMERO.iviewer](https://www.openmicroscopy.org/omero/iviewer/)
- [lightGallery](https://www.lightgalleryjs.com/)
- [ImageViewer.js](https://www.cssscript.com/gallery-lightbox-imageviewer/)
- [Top 15 ELN Vendors (SciSpot)](https://www.scispot.com/blog/top-eln-vendors-based-on-real-user-reviews)
- [FreeLIMS](https://freelims.org/)
- [Free Lab Software Tools (LabLynx)](https://www.lablynx.com/resources/articles/free-software-research-labs/)
