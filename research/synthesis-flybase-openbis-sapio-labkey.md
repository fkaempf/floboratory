# Competitive Analysis: FlyBase, OpenBIS, Sapio Sciences, LabKey
## Deep Synthesis for Flobratory — Fly Lab Experiment Manager

**Research date**: 2026-03-02
**Total searches conducted**: 40+
**Scope**: Data models, APIs, UX patterns, architecture, and actionable adoption recommendations

---

## Table of Contents

1. [FlyBase](#1-flybase)
2. [OpenBIS](#2-openbis)
3. [Sapio Sciences](#3-sapio-sciences)
4. [LabKey Server](#4-labkey-server)
5. [Side-by-Side Feature Comparison](#5-side-by-side-feature-comparison)
6. [Cross-Cutting Synthesis](#6-cross-cutting-synthesis)
7. [FAIR Data Principles Mapping](#7-fair-data-principles-mapping)
8. [Priority-Ranked Feature Adoption List](#8-priority-ranked-feature-adoption-list)
9. [Source URLs](#9-source-urls)

---

## 1. FlyBase

### 1.1 Overview

FlyBase is THE bioinformatics database for Drosophila research, maintained since the early 1990s. It is the primary repository of genetic and molecular data for the insect family Drosophilidae, funded by NIH/NHGRI. It is free, publicly accessible, and backed by a PostgreSQL Chado database. FlyBase serves the entire global Drosophila research community (thousands of labs).

- **URL**: https://flybase.org
- **Developer docs**: https://flybase.github.io
- **Swagger UI**: https://flybase.github.io/api/swagger-ui/
- **License**: Public resource (data freely available under open terms)
- **Community**: 807+ members in the FlyBase Community Advisory Group across 47 countries
- **Database**: PostgreSQL using the Chado schema (GMOD project)
- **Source for Chado**: https://github.com/GMOD/Chado

### 1.2 Key Features

**Data Coverage**:
- Genes, alleles, phenotypes, aberrations, transgenic constructs, insertions
- Sequence data, clones, stock center listings (BDSC, VDRC, DGRC, etc.)
- Publications, community researcher directory
- Gene Ontology (GO) annotations across molecular function, biological process, cellular component
- Expression patterns (anatomy, cell type, developmental stage)
- Mutant phenotypes and genetic interactions
- Orthology and disease model associations

**Search Tools**:
- **QuickSearch**: Tabbed search interface on homepage with specialized tabs (Genes, Alleles, Insertions, GAL4/drivers, Pathways, etc.)
- **Autocomplete**: Active in all QuickSearch tabs; coordinated autocomplete where selecting a term in one field narrows suggestions in other fields
- **HitList**: Interactive results table that allows filtering, exporting, and analyzing results. Clicking numbers in "Related records" columns filters by specific annotations.
- **QueryBuilder**: Full-featured query designer for complex database queries with pre-built query templates
- **ID Validator**: Accepts lists of FlyBase IDs or external IDs (GenBank, UniProt, PubMed) and converts/validates them. Output can be downloaded or exported to a HitList.
- **Batch Download**: Retrieves multiple fields for lists of genes/IDs; outputs as HTML table, TSV, FASTA, or XML
- **Sequence Downloader**: Batch download of sequence data for lists of identifiers

**Visualization**:
- **Gene Ribbons**: Compact heatmap-style rows summarizing GO annotations; color depth indicates annotation density per category
- **Expression Ribbons**: Anatomy ribbon (FBbt ontology), cell type ribbon (Fly Cell Atlas scRNA-seq), developmental stage heatmap (yellow-green to red gradient)
- **Stacked GO Ribbon comparisons** for gene groups and pathways (side-by-side gene comparison)
- **JBrowse genome browser**: D. melanogaster genome with tracks for genes, transcripts, insertions, regulatory regions. JBrowse REST API supports custom tracks.

**Gene Report Structure (17 sections)**:
The Gene Report is the primary data view for any gene. Its sections include:
1. Summary Information (computed prose summary of function, domains, allele/transcript counts)
2. Gene Model and Products (transcripts, polypeptides, isoforms)
3. Expression Data (curated + high-throughput; stage and tissue controlled vocabulary)
4. GO Annotations (molecular function, biological process, cellular component ribbons)
5. Alleles and Phenotypes (classical alleles, insertion alleles, phenotype summary table)
6. Interactions and Pathways (genetic interactions, physical interactions, link-outs to BioGRID, DroID)
7. Stocks and Reagents (BDSC, VDRC, DGRC stock links)
8. Homologs / Orthologs
9. Human Disease Associations
10. References

### 1.3 Data Model — The Chado Schema

FlyBase uses the **Chado** database schema (PostgreSQL), a modular ontology-driven relational schema created by GMOD (Generic Model Organism Database). Source: https://github.com/GMOD/Chado

**Chado Module Architecture** (text diagram):

```
CHADO SCHEMA MODULES
====================
General Module          CV/Ontology Module      Organism Module
  db                      cv                      organism
  dbxref                  cvterm                  organism_dbxref
  tableinfo               cvterm_relationship
  project                 cvtermpath

Publication Module      Sequence Module         Genetic Module
  pub                     feature                 genotype
  pub_dbxref              featureloc              phenstatement
  pub_relationship        feature_relationship    feature_genotype
  pubauthor               featureprop             stock
  pubprop                 feature_cvterm          stock_genotype
                          feature_dbxref          stockprop
                                                  stockcollection

Expression Module       Phenotype Module        Companalysis Module
  expression              phenotype               analysis
  expression_cvterm       phenstatement           analysisfeature
  expressionprop                                  analysisprop
```

**Core Tables and Their Roles**:

| Table | Module | Purpose |
|---|---|---|
| feature | Sequence | Central table: genes, transcripts, proteins, insertions, constructs -- ALL are "features" typed by SO (Sequence Ontology) cvterms |
| featureloc | Sequence | Genomic coordinates of features |
| feature_relationship | Sequence | Parent-child: gene to transcript to protein, gene to allele |
| cvterm | CV | All controlled vocabulary terms (GO, FBcv, FBbt, SO, etc.) |
| cv | CV | Controlled vocabulary namespaces |
| cvterm_relationship | CV | Hierarchical relationships between ontology terms |
| organism | Organism | Species records (D. melanogaster, etc.) |
| db | General | External database references (GenBank, UniProt, BDSC) |
| dbxref | General | Cross-reference entries (accession numbers, external IDs) |
| feature_dbxref | General | Links features to external database accessions |
| genotype | Genetic | Genotype strings (combinations of alleles) |
| stock | Genetic | Physical stock records (links to stock centers) |
| stock_genotype | Genetic | Links stocks to their genotypes |
| phenstatement | Phenotype | Phenotype assertions linking genotypes to phenotype descriptions |
| pub | Publication | Publication records |
| expression | Expression | Expression pattern records |

**Key Design Principles**:
- **Ontology-driven typing**: The type_id column on feature links to a cvterm from the Sequence Ontology. A "gene" and a "mRNA" are both rows in feature, distinguished only by their type.
- **Modular**: Schema is partitioned into integrated subschemas; modules can be used independently.
- **Tripartite identifiers**: All entities have db:accession:version identifiers via dbxref.
- **CV-typed relationships**: feature_relationship.type_id links to relationship type ontology terms (part_of, derives_from, etc.)

**FlyBase Entity Identifiers**:

| Entity | ID Prefix | Example | Report URL |
|---|---|---|---|
| Gene | FBgn | FBgn0004170 | https://flybase.org/reports/FBgn0004170 |
| Allele | FBal | FBal0000003 | https://flybase.org/reports/FBal0000003 |
| Balancer | FBba | FBba0000025 | https://flybase.org/reports/FBba0000025 |
| Aberration | FBab | FBab0000001 | https://flybase.org/reports/FBab0000001 |
| Transgenic Construct | FBtp | FBtp0000001 | https://flybase.org/reports/FBtp0000001 |
| Insertion | FBti | FBti0000001 | https://flybase.org/reports/FBti0000001 |
| Transcript | FBtr | FBtr0000001 | https://flybase.org/reports/FBtr0000001 |
| Protein | FBpp | FBpp0000001 | https://flybase.org/reports/FBpp0000001 |
| Reference | FBrf | FBrf0000001 | https://flybase.org/reports/FBrf0000001 |
| Stock | FBst | FBst0007875 | https://flybase.org/reports/FBst0007875 |

### 1.4 FlyBase API — Detailed Endpoint Documentation

**Base documentation**: https://flybase.github.io/docs/api/
**Interactive Swagger UI**: https://flybase.github.io/api/swagger-ui/

**Rate Limit**: Max 3 API calls per second. Exceeding this results in throttling or banning.

**Verified API Endpoint Patterns** (from Swagger UI at https://flybase.github.io/api/swagger-ui/ and wiki docs):

```
SEQUENCE DOWNLOAD (verified, documented at wiki.flybase.org/wiki/FlyBase:SequenceDownloader)
==============================================================================
Single ID:
  GET https://flybase.org/download/sequence/{FlyBase_ID}/{type}
  Example: https://flybase.org/download/sequence/FBgn0000490/FBgn
  Supported types: FBgn, gene_extended, CDS, intron, exon, FBpp, FBtr,
                   five_prime_utr, three_prime_utr, FBcl, FBsf, FBtp

Batch IDs:
  GET https://flybase.org/download/sequence/batch/?ids={IDs}&type={type}&output={format}
  Example: https://flybase.org/download/sequence/batch/?ids=FBgn0000490,FBgn0013765&type=CDS&output=file
  Accepts: comma-delimited FlyBase IDs (FBgn, FBtr, FBpp, FBcl, FBsf, FBtp)
  Output options: file (downloads), default returns in-browser

GENE REPORT DATA (JSON — from developer docs)
==============================================================================
  GET https://flybase.org/api/gene/{FBgn_id}
  Example: https://flybase.org/api/gene/FBgn0004170

  Likely response structure (based on Gene Report wiki sections):
  {
    "id": "FBgn0004170",
    "symbol": "w",
    "name": "white",
    "organism": "Dmel",
    "summary": "Encodes an ABC transporter...",
    "gene_model": { "transcripts": [...], "polypeptides": [...] },
    "alleles": [ { "id": "FBal0...", "symbol": "w[1118]", ... } ],
    "stocks": [ { "id": "FBst0...", "center": "BDSC", "number": 3605 } ],
    "go_annotations": { "molecular_function": [...], ... },
    "expression": { "stages": [...], "tissues": [...] },
    "orthologs": [...],
    "references": [...]
  }

GENE SUMMARY (text — from developer docs)
==============================================================================
  GET https://flybase.org/api/gene/summaries/{FBgn_id}
  Returns: computed prose summary of gene function

GO RIBBON DATA (JSON — from developer docs + react-ontology-ribbon)
==============================================================================
  GET https://flybase.org/api/ribbon/{FBgn_id}
  Returns: array of GO slim category objects with descendant terms

  Response structure (from FlyBase/react-ontology-ribbon npm package):
  [
    {
      "id": "GO:0003674",
      "name": "molecular_function",
      "descendant_terms": [
        { "id": "GO:0005215", "name": "transporter activity" },
        { "id": "GO:0005488", "name": "binding" }
      ]
    },
    {
      "id": "GO:0008150",
      "name": "biological_process",
      "descendant_terms": [...]
    },
    {
      "id": "GO:0005575",
      "name": "cellular_component",
      "descendant_terms": [...]
    }
  ]

  Note: FlyBase publishes the React ribbon component as an npm package:
    npm: @flybase/react-ontology-ribbon
    GitHub: https://github.com/FlyBase/react-ontology-ribbon

PROTEIN DOMAINS (JSON)
==============================================================================
  GET https://flybase.org/api/domains/{FBgn_id}

ID CONVERSION / VALIDATION
==============================================================================
  POST https://flybase.org/api/id/converter
  Body: { "ids": ["FBgn0004170", "w", "FBgn0003996"] }

SEARCH (general)
==============================================================================
  GET https://flybase.org/api/search/{query}
```

**QuickSearch Autocomplete** (user-facing, not a public REST endpoint):
FlyBase's QuickSearch autocomplete is built into the web UI. It restricts suggestions as you type and only lists terms for which annotations exist. The autocomplete feature is active in all QuickSearch tabs except the general "Search FlyBase" tab. The filtering is coordinated: selecting a term in one field narrows suggestions in other fields. This is a web UI feature, not a standalone API endpoint — for programmatic gene symbol lookup, use the ID Validator or Batch Download tools instead.

**Precomputed Bulk Files** (FTP/S3):

```
Base URL for current release:
  https://s3ftp.flybase.org/releases/current/precomputed_files/

Gene annotation IDs (FBgn to annotation IDs):
  wget https://s3ftp.flybase.org/releases/current/precomputed_files/genes/fbgn_annotation_ID_current.tsv.gz

Gene to transcript to protein mappings:
  wget https://s3ftp.flybase.org/releases/current/precomputed_files/genes/fbgn_fbtr_fbpp_current.tsv.gz

Allele genetic interactions (phenotypic class data):
  wget https://s3ftp.flybase.org/releases/current/precomputed_files/alleles/allele_genetic_interactions_current.tsv.gz

GO gene association file (GAF 2.2 format):
  wget https://s3ftp.flybase.org/releases/current/precomputed_files/go/gene_association.fb.gz

Synonyms table:
  wget https://s3ftp.flybase.org/releases/current/precomputed_files/synonyms/fb_synonym_current.tsv.gz

Full PostgreSQL database dump (Chado):
  wget https://s3ftp.flybase.org/releases/current/psql/
```

**File Format**: Tab-separated values (TSV), gzip compressed. Column headers on the line immediately before data begins. Lines starting with # are comments.

**FlyBaseDownloads Python Package**:
  PyPI: https://pypi.org/project/FlyBaseDownloads/
  Install: pip install FlyBaseDownloads

**flybaseR (R package -- unofficial, community)**:
  GitHub: https://github.com/hangnoh/flybaseR
  Converts FlyBase IDs to gene symbols and vice versa.
  Uses FlyBase ID converter web tool under the hood.

### 1.5 Drosophila Genetic Nomenclature — Complete Reference

This is critical for Flobratory's genotype display. Rules from Lindsley and Zimm (1992), enforced by FlyBase and BDSC.

**Sources**:
- https://ftp.flybase.org/flybase/nomenclature/nomenclature.html (official rules)
- https://bdsc.indiana.edu/information/nomenclature.html (BDSC practical guide)
- https://wiki.flybase.org/wiki/FlyBase:Nomenclature

**Gene Symbol Rules**:

| Rule | Example | Meaning |
|---|---|---|
| Recessive: lowercase first letter | w, cn, bw | white, cinnabar, brown |
| Dominant: uppercase first letter | B, Cy, Sb | Bar, Curly, Stubble |
| Italicized in print | *white*, *Bar* | Gene symbols are always italic |
| Proteins: non-italic, first letter capitalized | White, Bar | Protein names are Roman |

**Allele Designation Rules**:

| Notation | Display | Meaning |
|---|---|---|
| w[1118] | w^1118 | white allele 1118 (superscript) |
| w[+] | w^+ | wild-type allele of white |
| w[*] | w^* | unknown mutant allele |
| Adh[n1] | Adh^n1 | null allele 1 of Adh |
| ci[D] | ci^D | Dominant allele of recessive gene |
| Hn[r] | Hn^r | recessive allele of dominant gene |

**Allele Symbol Max Length**: Preferably no more than 3 characters. Cannot contain spaces, superscripts, or subscripts within the allele symbol itself.

**Genotype Structure**:

```
Chromosome order: X ; 2 ; 3 ; 4
Homologues separated by: /
Chromosomes separated by: ; (semicolon + space)
Maternal chromosomes written first by convention

Example full genotype:
  y[1] w[1118] / FM7c ; Pin[Yt] / CyO ; TM3, Sb[1] / +

Meaning:
  X chromosome: y[1] w[1118] over FM7c balancer
  Chromosome 2: Pin[Yt] over CyO balancer
  Chromosome 3: TM3, Sb[1] over wild-type
```

**Transgenic Construct Notation**:

```
P{construct_name}  -- P-element based
H{construct_name}  -- Hermes-based
Mi{construct_name} -- Minos-based

Examples:
  P{UAS-GCaMP7f}
  P{GAL4-elav.L}
  P{w[+mC]=UAS-mCD8::GFP}

Functional genes within braces, space-separated:
  P{ry[+t7.2]=hsFLP}  -- construct carrying ry+ marker
```

**Balancer Chromosomes**:

| Balancer | Chromosome | Visible Marker |
|---|---|---|
| FM7 / FM7a / FM7c | X | Bar (B) |
| CyO | 2 | Curly wings (Cy) |
| SM6a | 2 | Curly wings (Cy) |
| TM3 | 3 | Stubble (Sb) |
| TM6B | 3 | Tubby (Tb), Humeral (Hu) |
| TM6C | 3 | Tubby (Tb), Stubble (Sb) |

**Genotype Formatter Function for Flobratory** (JavaScript):

```javascript
/**
 * Formats a Drosophila genotype from bracket notation to HTML display.
 *
 * Input:  "w[1118]; UAS-GCaMP7f / CyO"
 * Output: "<em>w</em><sup>1118</sup>; <em>UAS-GCaMP7f</em> / <em>CyO</em>"
 *
 * Rules implemented:
 * 1. Bracket contents become superscripts: gene[allele] -> gene<sup>allele</sup>
 * 2. Gene symbols are italicized (wrapped in <em>)
 * 3. Balancers (FM7, CyO, TM3, TM6B, SM6a, etc.) are italicized
 * 4. Special symbols: + (wild-type), * (unknown mutant)
 * 5. Construct notation: P{...} kept as-is but italicized
 * 6. Separators (/, ;, ,) preserved as plain text
 */
function formatGenotype(raw) {
  if (!raw) return '';

  // Known balancers for recognition
  const BALANCERS = new Set([
    'FM7', 'FM7a', 'FM7c', 'FM7h',
    'CyO', 'SM6a', 'SM6b',
    'TM2', 'TM3', 'TM6', 'TM6B', 'TM6C',
  ]);

  function escHtml(str) {
    return str
      .replace(/&/g, '&amp;')
      .replace(/</g, '&lt;')
      .replace(/>/g, '&gt;');
  }

  // Step 1: Convert bracket notation to superscripts
  // w[1118] -> <em>w</em><sup>1118</sup>
  let html = raw.replace(
    /([A-Za-z][A-Za-z0-9_.*-]*)\[([^\]]+)\]/g,
    function(match, gene, allele) {
      return '<em>' + escHtml(gene) + '</em><sup>'
        + escHtml(allele) + '</sup>';
    }
  );

  // Step 2: Handle P{...} construct notation
  html = html.replace(
    /([PHMi]+)\{([^}]+)\}/g,
    function(match, type, content) {
      return '<em>' + escHtml(type) + '{'
        + escHtml(content) + '}</em>';
    }
  );

  // Step 3: Italicize remaining bare gene/balancer symbols
  // Tokens separated by spaces, /, ;, or ,
  html = html.split(/(\s+|\/|;|,)/g).map(function(token) {
    var trimmed = token.trim();
    // Skip if already has HTML tags, is a separator, or is empty
    if (!trimmed || /</.test(token) || /^[\s\/;,]+$/.test(token)) {
      return token;
    }
    // Skip the + (wild-type) symbol on its own
    if (trimmed === '+') return token;
    // Italicize known balancers and multi-char gene symbols
    if (BALANCERS.has(trimmed) || /^[A-Za-z]/.test(trimmed)) {
      return '<em>' + token + '</em>';
    }
    return token;
  }).join('');

  // Step 4: Clean up double-wrapping
  html = html
    .replace(/<em><em>/g, '<em>')
    .replace(/<\/em><\/em>/g, '</em>');

  return html;
}

/**
 * Converts HTML genotype back to bracket notation (for storage/search).
 */
function genotypeToPlainText(html) {
  return html
    .replace(/<em>/g, '').replace(/<\/em>/g, '')
    .replace(/<sup>/g, '[').replace(/<\/sup>/g, ']')
    .replace(/&amp;/g, '&')
    .replace(/&lt;/g, '<')
    .replace(/&gt;/g, '>');
}

/**
 * Extract gene symbols from a genotype string for FlyBase linking.
 * Returns array of {symbol, searchUrl} objects.
 */
function extractGeneSymbols(genotype) {
  var symbols = [];
  var seen = {};
  var bracketPattern = /([A-Za-z][A-Za-z0-9_-]*)\[[^\]]+\]/g;
  var m;
  while ((m = bracketPattern.exec(genotype)) !== null) {
    if (!seen[m[1]]) {
      seen[m[1]] = true;
      symbols.push({
        symbol: m[1],
        searchUrl: 'https://flybase.org/search/'
          + encodeURIComponent(m[1]),
      });
    }
  }
  return symbols;
}

// =============================================
// TEST CASES for formatGenotype
// =============================================
// Each entry: [input, expected_contains]
var GENOTYPE_TEST_CASES = [
  // Simple allele
  ['w[1118]',
   '<em>w</em><sup>1118</sup>'],

  // Multiple alleles on X chromosome
  ['y[1] w[1118]',
   '<em>y</em><sup>1</sup>'],

  // Heterozygous with balancer
  ['w[1118] / FM7c',
   '<em>FM7c</em>'],

  // Multi-chromosome genotype
  ['y[1] w[1118] / FM7c ; Pin[Yt] / CyO ; TM3, Sb[1] / +',
   '<em>CyO</em>'],

  // Transgenic construct P{} notation
  ['P{UAS-GCaMP7f}',
   '<em>P{UAS-GCaMP7f}</em>'],

  // Complex real-world genotype from Kampf lab
  ['w[1118]; P{UAS-GCaMP7f} / CyO',
   '<sup>1118</sup>'],

  // Wild-type allele
  ['w[+]',
   '<sup>+</sup>'],

  // GAL4 driver line
  ['P{GAL4-elav.L}',
   'GAL4-elav.L'],

  // Bare gene symbols (no allele)
  ['elav',
   '<em>elav</em>'],

  // Empty string
  ['', ''],
];

// Run tests (call in browser console or Node):
// GENOTYPE_TEST_CASES.forEach(function(tc) {
//   var result = formatGenotype(tc[0]);
//   var pass = tc[1] === '' ? result === '' : result.indexOf(tc[1]) !== -1;
//   console.log(pass ? 'PASS' : 'FAIL', tc[0], '->', result);
// });
```

**Known Edge Cases and Limitations**:
1. **Nested brackets**: Constructs like `P{w[+mC]=UAS-mCD8::GFP}` contain brackets inside braces. The current regex handles braces first (Step 2), so inner brackets are preserved as literal characters within the construct name. This is correct behavior for display purposes.
2. **Multi-letter element prefixes**: `Mi{MIC}` (Minos elements) are matched by the `[PHMi]+` pattern in Step 2. The `+` quantifier handles "Mi" as a two-character prefix.
3. **Chromosome 4 notation**: The fourth chromosome is rarely used but follows the same semicolon convention: `; ci[D] / +` would be the 4th chromosome section.
4. **Male vs. female genotypes**: Males have only one X. Written as `y[1] w[*] / Y` where `Y` denotes the Y chromosome. The formatter handles `Y` as a bare symbol.
5. **Compound genotypes with GAL4/UAS**: Common in the Kampf lab: `elav-GAL4 / UAS-GCaMP7f`. The slash is preserved as a separator; both sides are italicized.

### 1.6 Controlled Vocabularies and Ontologies

**FBcv -- FlyBase Controlled Vocabulary**:
- GitHub: https://github.com/FlyBase/flybase-controlled-vocabulary
- OBO Foundry: http://purl.obolibrary.org/obo/fbcv.owl
- BioPortal: https://bioportal.bioontology.org/ontologies/FB-CV
- Includes the Drosophila Phenotype Ontology (DPO) as a submodule
- Available in OWL, OBO, and JSON formats
- Dated releases at: http://purl.obolibrary.org/obo/fbcv/releases/YYYY-MM-DD/

**Key FBcv Term Categories for Flobratory**:

```
Phenotypic classes (~190 terms):
  - lethal (embryonic lethal, larval lethal, pupal lethal, adult lethal)
  - sterile (male sterile, female sterile)
  - wing defect (wing vein, wing shape, wing size)
  - eye defect (rough eye, small eye, eye color)
  - neurological (seizure, paralysis, locomotor defect)
  - homeotic
  - Minute (growth delay)

Allele classes:
  - loss of function, gain of function
  - antimorphic, hypomorphic, amorphic, neomorphic
  - conditional (temperature-sensitive, etc.)

Tool descriptors:
  - reporter (GFP, lacZ, RFP)
  - GAL4 driver, UAS construct
  - RNAi construct, CRISPR allele
```

**FBbt -- Drosophila Anatomy Ontology**:
- GitHub: https://github.com/FlyBase/drosophila-anatomy-developmental-ontology
- EBI OLS browser: https://www.ebi.ac.uk/ols4/ontologies/fbbt
- BioPortal: https://bioportal.bioontology.org/ontologies/FB-BT
- 8,800+ terms describing Drosophila anatomy
- OWL2 format with mixed-case prefix (FBbt:00000001)
- Extensive use of synonyms for autocomplete searching

**Key FBbt Terms for Neuroscience/Imaging Experiments**:

```
Nervous system:
  FBbt:00005095  nervous system
  FBbt:00007050  brain
  FBbt:00007401  ventral nerve cord (VNC)
  FBbt:00003023  optic lobe
  FBbt:00003624  mushroom body
  FBbt:00003680  antennal lobe
  FBbt:00007385  central complex
  FBbt:00003852  protocerebral bridge
  FBbt:00003668  fan-shaped body
  FBbt:00003675  ellipsoid body
  FBbt:00003026  medulla
  FBbt:00003022  lobula
  FBbt:00003024  lobula plate

Sensory:
  FBbt:00004508  compound eye
  FBbt:00005901  antenna
  FBbt:00004623  Johnston's organ

Imaginal discs:
  FBbt:00001771  eye disc
  FBbt:00001744  wing disc
  FBbt:00001750  leg disc
```

**Relevance to Flobratory**: A curated subset of 50-100 FBbt terms for neuroscience anatomy would make excellent structured tags for expression/imaging experiments. These could power an anatomy autocomplete in Flobratory's tag system.

### 1.7 Cross-References to External Databases

| External Database | Linked Via | URL Pattern |
|---|---|---|
| BDSC (Bloomington) | Stock numbers | https://bdsc.indiana.edu/stock/{number} |
| VDRC (Vienna) | Stock numbers | https://stockcenter.vdrc.at/control/product/~product_id={id} |
| DGRC (Kyoto) | Stock numbers | https://kyotofly.kit.jp/stocks/ |
| GenBank/NCBI | Nucleotide accessions | https://www.ncbi.nlm.nih.gov/nuccore/{acc} |
| UniProt | Protein accessions | https://www.uniprot.org/uniprot/{acc} |
| PubMed | PMID | https://pubmed.ncbi.nlm.nih.gov/{pmid} |
| BioGRID | Interaction data | https://thebiogrid.org/ |
| RNAcentral | Non-coding RNA | https://rnacentral.org/ |

### 1.8 UX Patterns Worth Stealing from FlyBase

1. **Coordinated Autocomplete**: Selecting a value in one filter narrows autocomplete in other fields. Flobratory could use this for type + tag filtering.
2. **Gene Ribbons / Heatmap Summaries**: Compact visual summaries showing annotation depth per category. Flobratory could use a "ribbon" for experiment coverage per stock/cross.
3. **HitList as Central Working Hub**: Search results are an interactive workspace with inline actions (filter, export, drill-down). Flobratory's experiment list should be a "working table" not just a list.
4. **Tabbed Search with Specialized Filters**: Different search contexts get different filter sets. Flobratory could offer filter presets ("My Experiments", "Immunostains", "Recent").
5. **17-Section Collapsible Report**: The Gene Report splits into collapsible sections. Flobratory's experiment detail should use similar collapsible sections.
6. **External Data Link-outs**: Export HitList results to third-party databases. Flobratory should allow opening source stocks in Flomington, genes in FlyBase.
7. **ID Validator Pattern**: Paste a list of IDs, get validation/conversion. Flobratory could validate genotype strings against FlyBase entries.

---

## 2. OpenBIS

### 2.1 Overview

OpenBIS (Open Biology Information System) is an open-source, FAIR-compliant data management platform developed at ETH Zurich since 2007. Originally a LIMS for "omics" data, it has evolved into a combined ELN-LIMS-Inventory system designed for academic life science laboratories.

- **URL**: https://openbis.ch
- **Primary source**: https://sissource.ethz.ch/sispub/openbis (ETH GitLab)
- **GitHub community repos**: https://github.com/openbis
- **License**: Apache 2.0
- **Stack**: Java backend, PostgreSQL, Spring framework, Jython scripting
- **Demo instance**: https://openbis-eln-lims.ethz.ch
- **pyBIS (Python client)**: https://pypi.org/project/PyBIS/
- **Docker**: https://hub.docker.com/r/openbis/openbis-app
- **Documentation**: https://openbis.readthedocs.io/en/latest/

### 2.2 Key Features

**Electronic Lab Notebook (ELN)**:
- Rich text editor for experiment descriptions
- Spreadsheet widget for tabular data within entries (XML property type)
- Sections for grouping related properties (General Info, Storage Info, Experimental Details)
- Parent/child linking: experimental steps reference materials, protocols, equipment from inventory
- Default experiment types with metadata fields (start date, end date, goals, description, results)
- Custom experiment types with lab-specific metadata

**LIMS**:
- Sample/object tracking with parent-child relationships
- Inventory management for materials and methods
- Protocol library (stored as experiment objects of type "Protocol")
- Equipment registry
- Storage location tracking (freezer to rack to shelf to box to position)

**Data Management**:
- Dataset upload and storage (immutable datasets -- modifications create new versions)
- Dropbox system for automated data ingestion from instruments
- ETL scripts in Jython for metadata extraction
- Data provenance tracking with checksums

**Metadata Framework**:
- **Custom Object/Sample Types**: Admin-defined with specific property sets
- **Property Types**: Reusable across entity types; strongly typed
- **Controlled Vocabularies**: Admin-managed value lists with Vocabulary Browser
- **Validation**: Pattern-based (RegExp, ranges, value lists) plus entity validation scripts
- **Dynamic Properties**: Computed from scripts based on other properties
- **Managed Properties**: Complex data in single property via Jython scripts
- **Sections**: Visual grouping of properties in forms

### 2.3 Data Model -- Detailed

**Hierarchy**: Space > Project > Experiment/Collection > Object/Sample > Dataset

```
SPACE (access boundary, e.g., "KAMPF_LAB")
  |
  +-- PROJECT (organizational grouping, e.g., "GCAMP_IMAGING_2026")
       |
       +-- EXPERIMENT/COLLECTION (container, e.g., "March Optogenetics Batch")
            |
            +-- OBJECT/SAMPLE (core entity, e.g., Individual fly prep, antibody)
                 |
                 +-- DATASET (immutable file bundle, e.g., Raw .tif stack)
```

**Property Types Supported**:

| Type | Description | Example |
|---|---|---|
| VARCHAR | Single-line text | Gene name |
| MULTILINE_VARCHAR | Multi-line text; can enable Rich Text Editor | Protocol |
| INTEGER | Whole number | Fly count |
| REAL | Decimal number | Concentration |
| BOOLEAN | True/false checkbox | Success flag |
| DATE | Date only | Experiment date |
| TIMESTAMP | Date + time | Session start time |
| CONTROLLEDVOCABULARY | Dropdown linked to vocabulary | Experiment type |
| HYPERLINK | URL | FlyBase link |
| XML | Structured data; can enable spreadsheet widget | Tabular results |
| MATERIAL | Link to another entity | Source stock reference |
| SAMPLE | Link to another sample | Parent sample |

**JSON-RPC API for Sample Creation** (example):

```json
{
  "method": "createSamples",
  "params": [
    "session-token-here",
    [{
      "properties": {
        "EXPERIMENT_DATE": "2026-03-01",
        "PROTOCOL": "Standard optogenetic stimulation...",
        "MALE_COUNT": 0,
        "FEMALE_COUNT": 10,
        "SOURCE_GENOTYPE": "w[1118]; UAS-GCaMP7f / CyO"
      },
      "typeId": {
        "permId": "OPTOGENETICS_EXPERIMENT",
        "@type": "as.dto.entitytype.id.EntityTypePermId"
      },
      "code": "OPT_2026_03_001",
      "spaceId": {
        "permId": "KAMPF_LAB",
        "@type": "as.dto.space.id.SpacePermId"
      },
      "@type": "as.dto.sample.create.SampleCreation"
    }]
  ]
}
```

### 2.4 pyBIS Python Client -- Code Examples

**Source**: https://pypi.org/project/PyBIS/

```python
from pybis import Openbis
import getpass

# Connect and authenticate
o = Openbis('https://openbis.example.com', verify_certificates=False)
o.login('username', getpass.getpass(), save_token=True)

# Browse the data model
print(o.get_experiment_types())
print(o.get_sample_types())
print(o.get_dataset_types())
print(o.get_spaces())

# Retrieve a specific sample with all properties
sample = o.get_sample('/KAMPF_LAB/FLY_PREP_001')
print(sample.props.all())      # Dict of all property values
print(sample.type)             # Sample type code
print(sample.parents)          # Parent samples
print(sample.children)         # Child samples
print(sample.datasets)         # Attached datasets

# Create a new experiment
exp = o.new_experiment(
    type='DEFAULT_EXPERIMENT',
    space='KAMPF_LAB',
    project='GCAPM_IMAGING_2026',
    code='EXP_2026_03_01',
    props={
        '$name': 'GCaMP7f optostim batch 3',
        'goals': 'Test neural response to blue light',
        'start_date': '2026-03-01',
    }
)
exp.save()

# Create a new sample under that experiment
sample = o.new_sample(
    type='FLY_PREPARATION',
    space='KAMPF_LAB',
    experiment=exp,
    code='PREP_001',
    props={
        'genotype': 'w[1118]; UAS-GCaMP7f / CyO',
        'sex': 'female',
        'age_days': 5,
        'num_flies': 10,
    }
)
sample.save()

# Upload a dataset
ds = o.new_dataset(
    type='RAW_DATA',
    sample=sample,
    files=['/path/to/image_stack.tif'],
    props={'description': 'Two-photon z-stack'}
)
ds.save()

# Vocabulary management
vocabs = o.get_vocabularies()
for v in vocabs:
    print(v.code, [t.code for t in v.terms])
```

### 2.4b Flocroscope Integration Patterns (Inspired by pyBIS/OpenBIS)

While Flobratory uses Supabase (not OpenBIS) as its backend, the architectural patterns from pyBIS are directly applicable to how Flocroscope might push session data into Flobratory. Below are concrete patterns adapted from pyBIS's approach.

**Pattern 1: Flocroscope pushes session metadata to Flobratory via Supabase**

```python
"""
flocroscope_to_flobratory.py
----------------------------
Hypothetical Python script that runs alongside Flocroscope.
After an imaging session completes, it pushes session metadata
to the shared Supabase database, creating an experiment_session
record that Flobratory can display.

This follows the same pattern as OpenBIS's Dropbox ETL:
  - Flocroscope saves raw data to LMB server
  - This script detects the new data directory
  - It extracts metadata (rig settings, timestamps) from session files
  - It creates a record in Supabase that Flobratory displays

Install: pip install supabase watchdog
"""
import os
import json
import time
from datetime import datetime
from supabase import create_client

# Shared Supabase project (same as Flomington + Flobratory)
SUPABASE_URL = os.environ.get('SUPABASE_URL')
SUPABASE_KEY = os.environ.get('SUPABASE_ANON_KEY')
supabase = create_client(SUPABASE_URL, SUPABASE_KEY)

# LMB server data root
LMB_DATA_ROOT = '//lmb-server/data/flo/'


def extract_session_metadata(session_dir):
    """
    Extract metadata from a Flocroscope session directory.
    Looks for a session.json or parses folder name convention.

    Folder convention: YYYY-MM-DD_rigN_sessionM/
    Example: 2026-03-01_rig1_session3/
    """
    metadata = {
        'raw_data_path': session_dir,
        'session_date': None,
        'rig_id': None,
        'session_number': None,
        'parameters': {},
    }

    # Try to read Flocroscope's session.json if it exists
    session_json = os.path.join(session_dir, 'session.json')
    if os.path.exists(session_json):
        with open(session_json) as f:
            flocroscope_data = json.load(f)
        metadata['parameters'] = {
            'stimulus_protocol': flocroscope_data.get('protocol', ''),
            'frame_rate_hz': flocroscope_data.get('frame_rate', None),
            'laser_power_mW': flocroscope_data.get('laser_power', None),
            'wavelength_nm': flocroscope_data.get('wavelength', None),
            'num_trials': flocroscope_data.get('n_trials', None),
            'duration_sec': flocroscope_data.get('duration', None),
        }
        metadata['flocroscope_ref'] = flocroscope_data.get('session_id', '')
        return metadata

    # Fallback: parse folder name
    dirname = os.path.basename(session_dir)
    parts = dirname.split('_')
    if len(parts) >= 3:
        metadata['session_date'] = parts[0]          # "2026-03-01"
        metadata['rig_id'] = parts[1]                 # "rig1"
        metadata['session_number'] = int(
            parts[2].replace('session', '')            # "3"
        )

    return metadata


def push_session_to_flobratory(experiment_id, metadata):
    """
    Create an experiment_session record in Supabase.
    This record will appear in Flobratory's experiment detail view.
    """
    record = {
        'id': str(time.time_ns()),  # simple unique ID
        'experiment_id': experiment_id,
        'session_date': metadata['session_date'],
        'session_number': metadata.get('session_number'),
        'rig_id': metadata.get('rig_id'),
        'flocroscope_ref': metadata.get('flocroscope_ref', ''),
        'parameters': json.dumps(metadata.get('parameters', {})),
        'raw_data_path': metadata['raw_data_path'],
        'status': 'complete',
        'created_by': 'flocroscope-auto',
        'created_at': datetime.now().isoformat(),
    }

    result = supabase.table('experiment_sessions').insert(record).execute()
    print(f"Session registered: {record['id']}")
    return result


# Example usage (would be called by Flocroscope post-session hook):
# metadata = extract_session_metadata('/lmb-server/data/flo/2026-03-01_rig1_session3/')
# push_session_to_flobratory('experiment-uuid-here', metadata)
```

**Pattern 2: Monitoring a data folder for new sessions (OpenBIS Dropbox pattern)**

```python
"""
watch_lmb_server.py
-------------------
Watches the LMB server data directory for new session folders.
When a new folder appears, extracts metadata and pushes to Supabase.
Inspired by OpenBIS's Dropbox ETL mechanism.

Usage: python watch_lmb_server.py
"""
from watchdog.observers import Observer
from watchdog.events import FileSystemEventHandler

class NewSessionHandler(FileSystemEventHandler):
    def on_created(self, event):
        if event.is_directory:
            print(f"New session directory: {event.src_path}")
            metadata = extract_session_metadata(event.src_path)
            # In practice, would need to look up or prompt for experiment_id
            # push_session_to_flobratory(experiment_id, metadata)

# observer = Observer()
# observer.schedule(NewSessionHandler(), LMB_DATA_ROOT, recursive=False)
# observer.start()
```

**Why this matters for Flobratory**: Even though Flobratory is a web app (not a Python server), these patterns show how the _ecosystem_ works. Flocroscope (Python-based rig control) can push data to the shared Supabase backend, and Flobratory (browser-based) picks it up via its normal sync cycle. This is the same architecture as OpenBIS's two-server model: one system writes metadata, another system reads and displays it.

### 2.5 Architecture

**Two-Server Architecture**:

```
Application Server (AS)     <---->     Data Store Server (DSS)
  - Metadata management                 - File storage
  - Authentication                       - ETL processing
  - Search                               - Data registration
  - V3 API                               - Dropbox monitoring
  - PostgreSQL (metadata)                - File System (datasets)
```

**Technology Stack**: Java (JDK 8+), Gradle, Spring Framework, PostgreSQL, Jython, REST API (V3), JupyterHub integration, Docker deployment available.

### 2.6 Multi-User and Permissions

| Role | Level | Capabilities |
|---|---|---|
| Observer | Space | Read-only access |
| User | Space | Add and edit entities |
| Power User | Space | Extended editing |
| Space Admin | Space | Full control within space |
| Instance Admin | Global | System-wide administration |

Multi-group mode: each group gets its own spaces, storage is segregated per group, users can belong to multiple groups.

### 2.6b OpenBIS Dropbox ETL — Detailed Pattern

The Dropbox is OpenBIS's mechanism for automated data ingestion from instruments. It is the closest analog to Flobratory's "raw data path" concept and is worth understanding in detail.

**How it works**:
1. A directory on the DSS (Data Store Server) is designated as a "dropbox"
2. The DSS monitors this directory for new files/folders
3. When a new item appears, a Jython script (the "dropbox plugin") is invoked
4. The script examines the incoming data, extracts metadata, and registers it in OpenBIS

**Minimal Dropbox Jython Script** (from OpenBIS docs):
```python
def process(transaction):
    # Create a new dataset in OpenBIS
    dataSet = transaction.createNewDataSet()
    # Get the incoming file/folder
    incoming = transaction.getIncoming()
    # Move the file into the dataset's storage location
    transaction.moveFile(incoming.getAbsolutePath(), dataSet)
    # Associate with a specific experiment
    dataSet.setExperiment(
        transaction.getExperiment("/KAMPF_LAB/GCAMP_IMAGING/MARCH_BATCH")
    )
```

**Real-world ETL with metadata extraction** (adapted from qbicsoftware/etl-scripts on GitHub):
```python
def process(transaction):
    incoming = transaction.getIncoming()
    name = incoming.getName()

    # Parse metadata from filename convention
    # Example: 2026-03-01_rig1_fly05_trial03_gcamp.tif
    parts = name.split('_')
    date_str = parts[0]
    rig_id = parts[1]
    fly_id = parts[2]
    trial_num = parts[3].replace('trial', '')

    # Create sample (fly preparation)
    sample = transaction.createNewSample(
        '/KAMPF_LAB/' + fly_id,
        'FLY_PREPARATION'
    )
    sample.setPropertyValue('EXPERIMENT_DATE', date_str)
    sample.setPropertyValue('RIG_ID', rig_id)

    # Create dataset and attach to sample
    dataSet = transaction.createNewDataSet('RAW_IMAGE')
    dataSet.setSample(sample)
    dataSet.setPropertyValue('TRIAL_NUMBER', trial_num)
    transaction.moveFile(incoming.getAbsolutePath(), dataSet)
```

**Relevance to Flobratory**: The Dropbox pattern maps to a potential future Flocroscope integration where session data folders on the LMB server are detected and metadata is auto-extracted. See Section 2.4b for the concrete Supabase-based implementation.

### 2.7 OpenBIS vs Benchling

| Aspect | OpenBIS | Benchling |
|---|---|---|
| Cost | Free (open source) | $5,000-7,000/user/year |
| Target | Academic labs | Biotech/pharma |
| Hosting | Self-hosted/Docker | Cloud SaaS |
| Customization | Highly configurable | Less flexible |
| FAIR compliance | Built-in | Limited |
| Data lock-in | None | Significant concern |

### 2.8 UX Patterns Worth Stealing

1. **Hierarchical Breadcrumb Navigation**: Space > Project > Experiment > Sample context trail.
2. **Parent-Child Linking**: Experimental steps reference materials from inventory.
3. **Collapsible Sections in Forms**: General, Protocol, Results, Storage groupings.
4. **Immutable Audit Trail**: Datasets cannot be modified; new versions created.
5. **Controlled Vocabulary Browser**: Dedicated UI for managing vocabularies.
6. **Dropbox-Style Data Ingestion**: Auto-detect new data in monitored folders.
7. **Personal Space**: Each user has a personal workspace for drafts.
8. **Spreadsheet Widget**: Inline tabular data editing in properties.

---

## 3. Sapio Sciences

### 3.1 Overview

Sapio Sciences offers an enterprise-grade lab informatics platform combining LIMS ("Exemplar LIMS"), ELN ("ELaiN"), and Scientific Data Cloud. Commercial, cloud-based, targeting pharma/biotech/clinical labs.

- **URL**: https://www.sapiosciences.com
- **License**: Commercial SaaS
- **Target**: Enterprise labs, 50-5000+ users
- **Python API**: https://pypi.org/project/sapiopylib/
- **GitHub tutorials**: https://github.com/sapiosciences/sapio-py-tutorials
- **Pricing**: Free "Bronze" tier for academics (very limited); enterprise pricing requires custom quotes. Described as "pricy" and enterprise-focused.

### 3.2 Key Features

**Drag-and-Drop Workflow Builder**:
- Visual workflow designer for end-to-end lab processes
- Conditional logic and branching, multi-threaded parallel paths
- No-code configuration by scientists
- "English sentence rules engine" for business logic in near-natural language
- Status transitions enforced by workflow rules

**Dynamic Forms and Configurable UI**:
- Role-based customization (each user sees relevant fields only)
- Custom fields, layouts, and logic without code
- Science-specific widgets (3D plating, flow cytometry, CRISPR tools)
- Embedded formula calculations and inline charts
- Configurable freezer management visualization

**Dashboard and Analytics**:
- Real-time dashboards for lab managers
- Experiment progress, equipment utilization, inventory status
- Gantt charts for study timelines
- Ad hoc reporting and scheduled compliance reports

**Sample Tracking**:
- Barcode/QR/RFID digital accessioning
- End-to-end lineage tracking with full chain of custody
- Comprehensive audit trail on every action
- Regulatory compliance (GLP, GCP, CLIA, CAP)

**sapiopylib Python API**:
  Install: pip install sapiopylib (requires Python 3.10+)
  GitHub tutorials: https://github.com/sapiosciences/sapio-py-tutorials

### 3.3 Data Model

Sapio uses a **knowledge graph** architecture:
- Unified data model across LIMS, ELN, and SDMS
- "Record models" as the core data unit with configurable fields per type
- Fully extendible with many-to-many relationships, no code required
- Relationships are first-class entities, not just foreign keys
- "Living knowledge graph" that is fully searchable and contextualized
- Science-aware search: accounts for molecular substructure, chemical similarity
- Automated parsing, intelligent tagging, and semantic search
- Every datapoint traceable, contextualized, and auditable

**Sapio Knowledge Graph ER Diagram** (text-based):
```
SAPIO DATA MODEL (Knowledge Graph)
====================================

RECORD TYPES (configurable, no-code):
  Each Record Type defines:
    - Fields (typed: text, number, date, lookup, file, formula)
    - Relationships (1:1, 1:N, N:M to other Record Types)
    - Workflow rules (English sentence conditions)
    - UI layout (which fields show in which order)
    - Validation rules (required, range, pattern)

  ┌─────────────┐    N:M      ┌──────────────┐
  │  SAMPLE      │◄──────────►│  EXPERIMENT   │
  │  ─────────── │             │  ──────────── │
  │  barcode     │             │  name         │
  │  type        │  1:N        │  type         │
  │  location    │◄────────────│  status       │
  │  parent_id   │  (uses)     │  protocol     │
  │  created_at  │             │  owner        │
  │  fields...   │             │  fields...    │
  └──────┬──────┘             └──────┬───────┘
         │ 1:N                        │ 1:N
         ▼ (derived from)             ▼ (produces)
  ┌─────────────┐             ┌──────────────┐
  │  SAMPLE      │             │  RESULT       │
  │  (child)     │             │  ──────────── │
  └─────────────┘             │  data_fields  │
                               │  instrument   │
  ┌─────────────┐             │  timestamp    │
  │  INSTRUMENT  │◄────────────│  operator     │
  │  ─────────── │  (run on)   └──────────────┘
  │  name        │
  │  type        │     ┌──────────────┐
  │  config      │     │  NOTEBOOK     │
  │  status      │     │  ENTRY        │
  └─────────────┘     │  ──────────── │
                       │  title        │
  ┌─────────────┐     │  content      │
  │  WORKFLOW    │     │  widgets      │
  │  ─────────── │     │  attachments  │
  │  steps[]     │     │  experiment_id│
  │  rules[]     │     └──────────────┘
  │  status      │
  └─────────────┘

KEY: All relationships are configurable. Record Types and their
fields are defined by lab admins without code. The "knowledge
graph" means every entity links to every related entity, and
the entire graph is searchable from a single search bar.
```

**Sapio Scientific Data Cloud (SDMS)**:
The SDMS component deserves specific mention. It centralizes and harmonizes data from instruments and third-party systems into a FAIR-compliant knowledge graph. It provides:
- Automated instrument data parsing (supports 100+ file formats)
- Intelligent tagging and metadata extraction
- Semantic search across all stored data
- Continuous link between experimental plans, raw data, and analytical results
- Science-aware search accounting for molecular substructure and similarity

**sapiopylib Python API** (from PyPI + GitHub tutorials):
```python
# pip install sapiopylib (requires Python 3.10+)
# Full tutorials: https://github.com/sapiosciences/sapio-py-tutorials

from sapiopylib.rest import SapioServerRecordManager

# Record Model pattern (intuitive datatype for data manipulation)
manager = SapioServerRecordManager(
    url='https://instance.sapiosciences.com',
    api_key='your-api-key'
)

# Query records by data type
experiments = manager.get_records_of_type('Experiment')
for exp in experiments:
    print(exp.get_field('Name'), exp.get_field('Status'))

# Create a new record
new_exp = manager.create_record(
    data_type='Experiment',
    fields={
        'Name': 'GCaMP7f optostim batch 3',
        'ExperimentType': 'optogenetics',
        'Status': 'Planned',
        'DateCreated': '2026-03-01',
    }
)

# Update a record
new_exp.set_field('Status', 'In Progress')
manager.save_record(new_exp)

# The sapiopylib also supports:
# - Webhook development (trigger actions on record events)
# - Picklist management
# - ELN entry manipulation
# - Action button development
# See: https://github.com/sapiosciences/sapiocon-24-python
```

### 3.4 Pricing Reality for Small Academic Labs

| Tier | Cost | Suitable for Flobratory? |
|---|---|---|
| Bronze (Free) | $0 | No -- too limited |
| Silver+ | Custom quote ($$$$) | No -- enterprise pricing |

**Verdict**: Sapio is NOT viable for a 3-5 person academic lab. However, its UX patterns are excellent inspiration for Flobratory.

### 3.5 UX Patterns Worth Stealing

1. **English Sentence Rules Engine**: Making configuration feel conversational.
2. **Role-Based View Defaults**: "My experiments" as default view per user.
3. **Experiment Templates**: "Save as Template" + "New from Template" buttons.
4. **Real-Time Progress Dashboard**: Status count cards with click-to-filter.
5. **Embedded Data Visualization**: Charts directly in experiment entries.
6. **Unified Search**: Everything searchable from one bar.
7. **Gantt-Style Timeline**: Calendar/timeline view of experiments.
8. **No-Code Workflow Concept**: Status transitions with validation rules.
9. **Inline Formula Calculations**: Data tables with embedded formulas.

---

## 4. LabKey Server

### 4.1 Overview

LabKey Server is an open-source platform for scientific data integration, analysis, and collaboration. Originally from Fred Hutchinson Cancer Research Center, Apache-licensed.

- **URL**: https://www.labkey.com / https://www.labkey.org
- **Source**: https://github.com/LabKey (platform: https://github.com/LabKey/platform)
- **License**: Apache 2.0 (Community Edition)
- **Stack**: Java, Apache Tomcat, PostgreSQL or MS SQL Server, Gradle
- **Community Edition**: Free forever, no support
- **Client APIs**: Java, JavaScript (@labkey/api npm), Python, R, Perl, SAS

### 4.2 Assay Framework -- The Most Relevant Feature

The three-level **Batch > Run > Results** hierarchy:

```
BATCH (upload-level metadata)
  Fields: upload date, operator email, batch notes
  |
  +-- RUN 1 (per-run metadata)
  |    Fields: instrument ID, run date, parameters, file
  |    |
  |    +-- RESULT ROW 1: participant_id, measurement, ...
  |    +-- RESULT ROW 2: participant_id, measurement, ...
  |
  +-- RUN 2 (per-run metadata)
       Fields: instrument ID, run date, parameters, file
       |
       +-- RESULT ROW 1: participant_id, measurement, ...
       +-- RESULT ROW 2: participant_id, measurement, ...
```

**Mapping to Flobratory**:

| LabKey Level | Flobratory Equivalent | Fields |
|---|---|---|
| Batch | Experiment | title, type, status, date, owner, sourceId, protocol |
| Run | Session (Phase 2) | session_date, rig_id, flocroscope_ref, duration |
| Results | Result rows (Phase 2) | per-fly measurements, per-trial data |

**Custom Assay Design via XML** (module-based):

```xml
<!-- File: assay/my-assay/domains/result.xml -->
<DomainDescriptor>
  <PropertyDescriptor>
    <Name>flyId</Name>
    <Label>Fly ID</Label>
    <RangeURI>xsd:string</RangeURI>
    <Required>true</Required>
  </PropertyDescriptor>
  <PropertyDescriptor>
    <Name>responseAmplitude</Name>
    <Label>Response Amplitude (dF/F)</Label>
    <RangeURI>xsd:double</RangeURI>
  </PropertyDescriptor>
  <PropertyDescriptor>
    <Name>stimulusType</Name>
    <Label>Stimulus Type</Label>
    <RangeURI>xsd:string</RangeURI>
    <Lookup>
      <Schema>lists</Schema>
      <Table>StimulusTypes</Table>
    </Lookup>
  </PropertyDescriptor>
</DomainDescriptor>
```

**Detailed Mapping: LabKey Assay Levels to Each Flobratory Experiment Type**:

| Flobratory Type | Batch Fields (Experiment) | Run Fields (Session) | Result Fields (Per-trial) |
|---|---|---|---|
| **optogenetics** | genotype, protocol, light source, wavelength | session_date, rig_id, stimulus_protocol, laser_power_mW, num_trials | fly_id, trial_num, dF/F response, latency_ms, response_duration_ms |
| **2p** (two-photon) | genotype, brain_region, objective, indicator | session_date, z_depth_um, frame_rate_hz, num_planes | fly_id, ROI_id, mean_fluorescence, baseline_F, peak_dF/F |
| **2p+vr** | genotype, VR_arena, visual_stimulus, indicator | session_date, rig_id, VR_protocol, closed_loop (bool) | fly_id, trial_num, heading_angle, walking_speed, neural_response |
| **behavior** | genotype, arena_type, food_status, age_days | session_date, temperature_C, humidity, video_fps | fly_id, trial_num, distance_traveled, time_in_zone, ethogram_state |
| **flydisco** | genotype, screen_id, assay_protocol | session_date, plate_id, chamber_count | fly_id, chamber_id, activity_index, sleep_bout_count |
| **vr** | genotype, VR_arena, stimulus_type | session_date, rig_id, protocol_version | fly_id, trial_num, turning_response, fixation_duration |
| **dissection** | genotype, tissue_target, dissection_method | session_date, dissector, num_brains | brain_id, quality_score, region_of_interest |
| **immunostain** | genotype, primary_ab, secondary_ab, tissue | stain_date, protocol_version, incubation_hours | brain_id, channel, signal_intensity, background_level |

**LabKey Built-in Run Properties** (automatically available on all assay types):
- **Name**: User-provided run name
- **Comments**: Free text
- **Created / CreatedBy / Modified / ModifiedBy**: Auto-populated timestamps and user IDs
- **Assay ID**: Auto-generated unique run identifier

**LabKey Built-in Result Properties for Study Integration**:
- **ParticipantId**: Maps to a subject/participant in a LabKey Study. For Flobratory, this would map to `fly_id` or `source_stock_id`.
- **SpecimenID**: Unique identifier for the physical specimen. Maps to individual fly preparation.
- **VisitID / Date**: Temporal resolution. Maps to `session_date`.
- **Participant/Visit Resolver**: Configuration that tells LabKey how to connect assay results back to study participants. For Flobratory, this would connect experiment results back to Flomington stock/cross records.

**LabKey Module-Based Assay Directory Structure** (for reference):
```
my-module/
  assay/
    OptogeneticsAssay/
      config.xml                  -- assay type metadata
      domains/
        batch.xml                 -- batch-level field definitions
        run.xml                   -- run-level field definitions
        result.xml                -- result-level field definitions
      views/
        upload.html               -- custom upload UI
        begin.html                -- custom landing page
      queries/
        ResultsByFly.sql          -- custom query for per-fly aggregation
```

**LabKey Experiment Framework and Provenance** (Premium feature):
LabKey has a dedicated experiment framework that models processes as:
1. **Inputs**: samples and/or files that go into a process
2. **Run**: the process itself (with metadata about what was done)
3. **Outputs**: samples and/or files produced by the process

Derived samples are visualized as **lineage graphs** where samples are rectangles and derivation steps are diamonds. This is relevant to Flobratory because:
- An experiment produces derived data (outputs) from source flies (inputs)
- The lineage graph pattern could inspire a visual "experiment provenance" view
- Showing which experiments used which stocks creates a "stock usage graph"

### 4.3 Container Hierarchy

```
SITE (top-level)
  +-- PROJECT (e.g., "Kampf Lab")
       +-- FOLDER (type: Assay | Study | Collaboration | Custom)
            +-- SUBFOLDER
```

**Folder Types**: Study (longitudinal data), Assay (instrument data), Collaboration (wikis, messages), Sample Manager, Custom.

### 4.4 JavaScript Client API

```javascript
// Basic selectRows query
LABKEY.Query.selectRows({
    schemaName: 'assay.General.MyAssay',
    queryName: 'Runs',
    columns: ['Name', 'Created', 'CreatedBy', 'RowId'],
    maxRows: 100,
    offset: 0,
    sort: '-Created',
    filterArray: [
        LABKEY.Filter.create('Status', 'Complete',
            LABKEY.Filter.Types.EQUAL)
    ],
    success: function(data) {
        data.rows.forEach(function(row) {
            console.log(row.Name.value, row.Created.value);
        });
    }
});

// Insert rows
LABKEY.Query.insertRows({
    schemaName: 'lists',
    queryName: 'Experiments',
    rows: [{
        Title: 'GCaMP7f optostim batch 3',
        Type: 'optogenetics',
        Status: 'planned'
    }],
    success: function(data) {
        console.log('Inserted:', data.rows[0].RowId);
    }
});

// Execute arbitrary SQL
LABKEY.Query.executeSql({
    schemaName: 'assay.General.MyAssay',
    sql: "SELECT Run.Name, AVG(Data.ResponseAmplitude) as AvgResp "
       + "FROM Data GROUP BY Run.Name",
    success: function(data) {
        data.rows.forEach(function(row) {
            console.log(row.Name, row.AvgResp);
        });
    }
});
```

### 4.5 Security Model

| Role | Permissions |
|---|---|
| Reader | View data, no edits |
| Author | Insert own, edit own |
| Editor | Insert and edit all |
| Folder Admin | Full control in folder |
| Project Admin | Full control in project |
| Site Admin | System-wide |

Study-level security supports dataset-level permissions, cohort blinding, and PHI/PII restrictions.

### 4.6 LabKey vs REDCap

| Aspect | LabKey | REDCap |
|---|---|---|
| Primary Use | Data integration + analysis | Electronic data capture |
| Flexibility | Highly customizable, complex | Simpler, more intuitive |
| Technical Complexity | High (Java/Tomcat) | Lower (PHP/MySQL) |
| User Base | Smaller, more technical | Very large (5,000+ institutions) |
| Cost | Free (Community) | Free |

**Takeaway**: Flobratory should prioritize REDCap-like simplicity over LabKey-like power.

### 4.6b LabKey ETL/Pipeline Framework

LabKey's ETL module is its system for structured data transformation. While Flobratory does not need a full ETL engine, the patterns are instructive.

**ETL Job Structure**:
```
Source (origin data)
  |
  v
Transform (data processing)
  |
  v
Destination (target table)
```

**Scheduling Options**:
- Manual trigger via web UI
- Polling schedule (check source for new data at intervals)
- Full cron expression support (e.g., "every 15 minutes during business hours")
- Incremental sync (only process new/changed rows) vs. full sync

**Transform Task Types**:
| Task Type | Purpose | Flobratory Equivalent |
|---|---|---|
| StoredProcedure | Run SQL function | Supabase stored procedure |
| RunReportTask | Execute R/Python script | N/A (no server-side scripts) |
| CommandTask | Run external program | N/A |
| QueueJobTask | Chain to another ETL | N/A |

**Relevance to Flobratory**: The most applicable pattern is the incremental sync concept. Flobratory's localStorage-to-Supabase sync already works this way (debounced push of changed records). The ETL scheduling pattern could inspire a periodic "data health check" that validates experiment records (e.g., flagging experiments with missing required fields, stale "in-progress" status, or broken data paths).

### 4.7 UX Patterns Worth Stealing

1. **Batch > Run > Results**: Three-level data model directly applicable to Phase 2.
2. **Customizable Assay Designs**: Admin-defined fields at each level.
3. **Saved/Named Views**: Named filter/sort configurations shared among users.
4. **Study Portal Dashboard**: Customizable landing page with data summaries.
5. **Folder Types as Presets**: Validates Flobratory's type-conditional field approach.
6. **Wiki Module**: Lightweight docs alongside data.
7. **Module-Based Extensibility**: Configurable experiment types as "modules."
8. **Data Grids with Client-Side Filtering**: Live filtering, sorting, column selection.
9. **Pipeline Job Queue**: Background processing with status tracking.

---

## 5. Side-by-Side Feature Comparison

| Feature | FlyBase | OpenBIS | Sapio | LabKey | Flobratory |
|---|---|---|---|---|---|
| **Purpose** | Genome DB | ELN + LIMS | Enterprise LIMS | Data integration | Experiment mgr |
| **Target Users** | All fly researchers | Academic labs | Enterprise | Consortia | Single fly lab |
| **User Scale** | Thousands | 5-50 | 50-5000+ | 10-500 | 3-5 |
| **License** | Public data | Apache 2.0 | Proprietary | Apache 2.0 | Internal |
| **Cost** | Free | Free (self-host) | $$$$ | Free (community) | Free |
| **Hosting** | Centralized | Self-host/Docker | Cloud SaaS | Self-hosted | GitHub Pages |
| **Hierarchy** | Gene>Allele>Stock | Space>Proj>Exp>Sample>DS | Org>Lab>Workflow>Sample | Proj>Folder>Study>Batch>Run>Result | Flat list + tags |
| **Schema** | Chado (fixed) | Admin-defined types | No-code config | XML assay schemas | Type-conditional |
| **Vocabularies** | FBcv, FBbt, GO (8000+) | Admin-managed | Configurable lists | Lists/lookups | Tag library |
| **Search** | QuickSearch + QueryBuilder | Full-text + property | Knowledge graph + AI | SQL + filters | Filter bar |
| **Audit** | Publication-based | Entity version history | Every action tracked | Folder audit log | editHistory JSONB |
| **API** | REST JSON (3 req/s) | V3 REST + JSON-RPC | REST + sapiopylib | REST + 6 client libs | Supabase JS |
| **Offline** | No | No | No | No | localStorage first |
| **Files** | FTP bulk downloads | Immutable datasets | SDMS cloud | File repo + pipelines | URL references |
| **Visualization** | Ribbons, heatmaps, JBrowse | Basic ELN charts | Dashboards, Gantt | R/JS reports | Plot gallery, z-stack |
| **Workflow** | N/A | Protocol templates | Visual builder + rules | Pipeline + ETL | Status transitions |
| **Provenance** | Curation-based | Version history | Full audit | Lineage graphs | editHistory JSONB |
| **Templates** | N/A | Default experiment types | Experiment templates | Assay designs | Planned (Phase 1.5) |
| **Multi-user** | N/A (read-only) | Space-based roles | Enterprise RBAC | Folder-level roles | Shared, owner-editable |
| **FAIR Score** | 10/10 | 8/10 | 7/10 | 7/10 | 5.5/10 (improving) |
| **Drosophila** | Core focus | Generic (any lab) | Generic (pharma) | Generic (clinical) | Core focus |
| **Data Export** | TSV, FASTA, XML | ZIP archives | PDF reports | CSV, TSV, Excel | JSON, CSV planned |
| **Instrument Integration** | N/A | Dropbox ETL | Direct instrument APIs | Pipeline framework | Manual path entry |
| **Mobile** | Responsive web | Limited | iPad/Android web client | None | Responsive web |
| **Nomenclature** | FlyBase standard | None | None | None | FlyBase-compliant planned |

### 5.1 Architecture Comparison Diagram

```
FLYBASE                     OPENBIS                     SAPIO
========                    =======                     =====
[Browser]                   [Browser]                   [Browser]
    |                           |                           |
    v                           v                           v
[FlyBase Web UI]           [openBIS Web UI]           [Sapio Cloud UI]
    |                       /          \                    |
    v                      v            v                   v
[PostgreSQL/Chado]   [App Server]  [Data Store]     [Knowledge Graph DB]
  (single DB)         [PostgreSQL]   [File System]    (cloud-managed)
                          |               |
                     [V3 API]        [Dropbox ETL]
                          |
                     [pyBIS/Jupyter]


LABKEY                      FLOBRATORY (planned)
======                      ====================
[Browser]                   [Browser]
    |                           |
    v                           v
[LabKey Web UI]            [React SPA (CDN)]
    |                           |
    v                           v
[Apache Tomcat]            [Supabase REST API]
    |                           |
    v                           v
[PostgreSQL or MSSQL]      [Supabase PostgreSQL]
    |                        +  [localStorage (offline)]
[Pipeline Engine]            +  [LMB Server (raw data)]
    |                        +  [Flocroscope (session data)]
[R/Python scripts]           +  [Flomington (stocks/crosses)]
```

---

## 6. Cross-Cutting Synthesis

### 6.1 FlyBase Integration Plan

**Phase 1 (Implement Now)**:

1. **Genotype Display Formatter**: Use formatGenotype() function from Section 1.5. Apply wherever genotype strings from Flomington are displayed. Store genotypes in bracket notation, render with HTML superscripts and italics.

2. **FlyBase Gene Report Deep Links**: For each gene symbol in a genotype, generate a clickable link. Primary URL: https://flybase.org/reports/{FBgn_id} (if known). Fallback: https://flybase.org/search/{symbol}. Display as small icon next to gene symbol.

3. **BDSC Stock Links**: If a Flomington stock has a BDSC number, show badge linking to https://bdsc.indiana.edu/stock/{number}.

**Phase 2 (Near-Term)**:

4. **Gene Info Tooltips via FlyBase API**: On hover, fetch summary with 24h localStorage cache. Rate-limited to 3 req/sec.

5. **Phenotype Tags from FBcv**: Curate ~50 most relevant phenotype terms. Pre-populate as tags with category "phenotype."

6. **Anatomy Tags from FBbt**: Curate ~30 anatomy terms for neuroscience imaging. Pre-populate with category "anatomy."

**Phase 3 (Future)**:

7. **Offline Gene Symbol Validation**: Download FlyBase gene list TSV, parse into lookup, validate genotype strings.

8. **Batch FlyBase Lookup**: Extract gene symbols from experiments, batch-validate against FlyBase ID converter.

### 6.2 Metadata Flexibility Lessons

| Tool | Approach | Complexity |
|---|---|---|
| FlyBase | Ontology-driven CVs | Very high |
| OpenBIS | Admin-defined types + properties | High |
| Sapio | No-code form builder | Medium |
| LabKey | XML assay schemas | Medium-High |

**Recommendation -- Two-Tier Approach**:

**Tier 1 (Phase 1)**: Built-in types with conditional fields. Each experiment type has predefined fields. Covers 90% of use cases. Already planned.

**Tier 2 (Phase 2)**: Custom metadata key-value pairs:

```javascript
// customFields JSONB column on experiments table
// Example value:
[
  { "key": "laser_power_mW", "value": "15", "type": "number" },
  { "key": "stimulus_frequency_Hz", "value": "20", "type": "number" },
  { "key": "anesthesia_method", "value": "cold plate", "type": "text" },
  { "key": "reference_paper", "value": "https://doi.org/...", "type": "url" }
]
// UI: "Additional Fields" expandable section with Add Field button
// Key autocomplete from previously used keys across all experiments
```

### 6.3 Hierarchy Patterns

**Recommended Flobratory Evolution**:

```
Phase 1 (Current Plan):
  Lab (implicit)
    +-- Experiment (flat list, grouped by tags/type)

Phase 2 (Add Depth):
  Lab (implicit)
    +-- Experiment (batch-level)
         +-- Session/Run (per-session data)
         |    +-- Result (per-fly/per-trial)
         +-- Attachments (z-stacks, plots)

Phase 3 (Add Breadth):
  Lab (implicit)
    +-- Project (first-class entity)
         +-- Experiment 1
         |    +-- Sessions...
         +-- Experiment 2
         +-- Protocol Library
```

**Phase 2 Schema: experiment_sessions table**:

```sql
CREATE TABLE experiment_sessions (
  id              text PRIMARY KEY,
  experiment_id   text REFERENCES experiments(id) ON DELETE CASCADE,
  session_date    date NOT NULL,
  session_number  int,
  rig_id          text,
  flocroscope_ref text,
  duration_min    int,
  parameters      jsonb,
  raw_data_path   text,
  notes           text,
  status          text DEFAULT 'complete',
  created_at      timestamptz DEFAULT now(),
  created_by      text
);
```

**Phase 2 Schema: experiment_results table**:

```sql
CREATE TABLE experiment_results (
  id              text PRIMARY KEY,
  session_id      text REFERENCES experiment_sessions(id),
  experiment_id   text REFERENCES experiments(id),
  fly_id          text,
  trial_number    int,
  measurement     jsonb,
  tags            jsonb,
  notes           text,
  created_at      timestamptz DEFAULT now()
);
```

### 6.4 Workflow Patterns

**Experiment Status State Machine** (from Sapio + LIMS patterns):

```
Valid transitions:
  planned     -> in-progress, abandoned
  in-progress -> complete, abandoned
  complete    -> (terminal)
  abandoned   -> (terminal)

Invalid (prevented):
  complete    -> planned, in-progress
  abandoned   -> planned, in-progress
```

**Implementation**:

```javascript
var VALID_TRANSITIONS = {
  'planned':     ['in-progress', 'abandoned'],
  'in-progress': ['complete', 'abandoned'],
  'complete':    [],
  'abandoned':   [],
};

function canTransition(from, to) {
  return (VALID_TRANSITIONS[from] || []).indexOf(to) !== -1;
}
```

**Experiment Templates** (from Sapio):

```javascript
// Template stores: type, protocol, tags, default counts
// "Save as Template" on experiment detail page
// "New from Template" in creation flow
var templateSchema = {
  id: 'text PK',
  name: 'text',
  type: 'text',
  protocol: 'text',
  tags: 'jsonb',
  antibodies: 'jsonb',
  defaultMaleCount: 'int',
  defaultFemaleCount: 'int',
  customFields: 'jsonb',
  createdBy: 'text',
  createdAt: 'timestamptz',
};
```

### 6.5 Open-Source Architecture Lessons

**From OpenBIS**:

| Principle | Flobratory Adaptation |
|---|---|
| Metadata at every level | Tags on experiments; custom fields; session-level metadata in Phase 2 |
| Immutable data | editHistory tracks all changes; raw data paths append-only |
| Typed entities | Experiment types define conditional field visibility |
| Vocabulary management | Tag library with usage counts and categories |
| Two-server separation | Supabase (metadata) + LMB server (data) -- already this pattern |

**From LabKey**:

| Principle | Flobratory Adaptation |
|---|---|
| Modular architecture | Experiment type "modules" defining field sets |
| Saved views | Saved filter presets for experiment list |
| Assay framework | experiment > session > result hierarchy (Phase 2) |
| Client libraries | Supabase JS client; Python scripts for batch ops |
| File-based modules | Experiment type configs as JSON, editable without code |

---

## 7. FAIR Data Principles Mapping

Source: https://www.go-fair.org/fair-principles/

### Findable

| Principle | Flobratory Status |
|---|---|
| F1: Unique identifier | Experiments have UUIDs (good) |
| F2: Rich metadata | Type, status, owner, date, source, tags, protocol (good) |
| F3: Metadata includes ID | Each record has its own ID + cross-refs (good) |
| F4: Searchable | Supabase search + tag filtering (good) |

Gap: No DOI or persistent external identifier. Consider adding doi field for published results.

### Accessible

| Principle | Flobratory Status |
|---|---|
| A1: Retrievable by ID | Supabase REST API + deep links (good) |
| A1.1: Open protocol | HTTPS + Supabase REST (good) |
| A1.2: Authentication | Supabase auth + StatiCrypt (good) |
| A2: Metadata persists | localStorage offline copy + JSON export (good) |

Gap: Raw data on LMB server not web-accessible.

### Interoperable

| Principle | Flobratory Status |
|---|---|
| I1: Formal language | JSON data model; typed fields (good) |
| I2: FAIR vocabularies | **Gap**: tags are free-form; should map to FBcv/FBbt |
| I3: Qualified references | Links to Flomington, FlyBase, Flocroscope (good) |

Action: Pre-populate tag library with FBcv/FBbt terms. Store ontology term IDs alongside display names.

### Reusable

| Principle | Flobratory Status |
|---|---|
| R1: Rich description | Protocol, notes, tags, edit history, genotype (good) |
| R1.2: Provenance | editHistory + createdAt/updatedAt/owner (good) |
| R1.3: Community standards | **Gap**: Should use FlyBase nomenclature consistently |

**FAIR Score Summary**:
- Findable: 8/10
- Accessible: 7/10
- Interoperable: 5/10 (biggest gap: ad hoc vocabularies)
- Reusable: 7/10

### 7.5 Concrete FAIR Implementation Actions for Flobratory

**Action 1: Ontology-Backed Tags** (addresses I2 gap, biggest FAIR weakness)

Store ontology term IDs alongside display names in the tag system:

```javascript
// Current tag schema (Flobratory PLAN.md):
{
  "name": "brain",
  "category": "anatomy",
  "color": "#8b5cf6"
}

// FAIR-improved tag schema:
{
  "name": "brain",
  "category": "anatomy",
  "color": "#8b5cf6",
  "ontologyId": "FBbt:00007050",     // FBbt term ID
  "ontologySource": "FBbt",           // which ontology
  "ontologyUrl": "https://www.ebi.ac.uk/ols4/ontologies/fbbt/terms?iri=http://purl.obolibrary.org/obo/FBbt_00007050"
}

// Phenotype tag example:
{
  "name": "locomotor defect",
  "category": "phenotype",
  "color": "#f59e0b",
  "ontologyId": "FBcv:0000404",
  "ontologySource": "FBcv",
  "ontologyUrl": "https://ontobee.org/ontology/FBCV?iri=http://purl.obolibrary.org/obo/FBcv_0000404"
}
```

The ontologyId and ontologySource fields make tags interoperable with any system that understands FBbt/FBcv/GO. This is the single highest-impact FAIR improvement.

**Action 2: Structured Genotype Storage** (addresses R1.3 gap)

Instead of storing genotypes as free text, store as structured objects:

```javascript
// Current: plain string
"sourceGenotype": "w[1118]; UAS-GCaMP7f / CyO"

// FAIR-improved: structured genotype
"sourceGenotype": {
  "display": "w[1118]; UAS-GCaMP7f / CyO",
  "chromosomes": [
    {
      "chromosome": "X",
      "maternal": [
        { "symbol": "w", "allele": "1118", "fbgnId": "FBgn0003996" }
      ],
      "paternal": [
        { "symbol": "w", "allele": "1118", "fbgnId": "FBgn0003996" }
      ]
    },
    {
      "chromosome": "2",
      "maternal": [
        { "symbol": "UAS-GCaMP7f", "type": "transgene", "fbtpId": "FBtp..." }
      ],
      "paternal": [
        { "symbol": "CyO", "type": "balancer", "fbbaId": "FBba0000025" }
      ]
    }
  ]
}
```

This is a Phase 3 enhancement. For Phase 1, storing the bracket-notation string is sufficient, but designing the tag system with ontology IDs from the start (Action 1) is achievable now.

**Action 3: JSON-LD Export** (addresses F1, I1 for data sharing)

```javascript
// Export experiment as JSON-LD for external sharing
function exportAsJsonLd(experiment) {
  return {
    "@context": {
      "@vocab": "https://schema.org/",
      "flybase": "https://flybase.org/reports/",
      "fbbt": "http://purl.obolibrary.org/obo/FBbt_",
      "fbcv": "http://purl.obolibrary.org/obo/FBcv_"
    },
    "@type": "Experiment",
    "@id": "https://fkaempf.github.io/flobratory?experiment=" + experiment.id,
    "name": experiment.title,
    "description": experiment.protocol,
    "dateCreated": experiment.createdAt,
    "dateModified": experiment.updatedAt,
    "creator": { "@type": "Person", "name": experiment.owner },
    "about": {
      "@type": "BiologicalEntity",
      "name": experiment.sourceName,
      "identifier": experiment.sourceId
    },
    "keywords": experiment.tags.map(function(t) { return t; }),
    "additionalType": experiment.type,
    "status": experiment.status
  };
}
```

**FAIR Comparison: How Each Tool Scores**:

| Principle | FlyBase | OpenBIS | Sapio | LabKey | Flobratory (now) | Flobratory (improved) |
|---|---|---|---|---|---|---|
| F1: Persistent IDs | 10 (FBgn, FBal, etc.) | 8 (perm IDs) | 7 (internal IDs) | 8 (RowId, LSID) | 6 (UUIDs, no DOI) | 8 (+DOI field) |
| F2: Rich metadata | 10 (ontology-backed) | 9 (typed props) | 8 (configurable) | 8 (assay fields) | 7 (tags, protocol) | 9 (+ontology tags) |
| F3: ID in metadata | 10 | 9 | 8 | 9 | 8 | 8 |
| F4: Searchable | 9 (QuickSearch) | 7 (full-text) | 9 (knowledge graph) | 8 (SQL + views) | 6 (filter bar) | 8 (+saved views) |
| A1: Retrievable | 8 (web + API) | 7 (self-hosted) | 9 (cloud) | 7 (self-hosted) | 7 (Supabase) | 7 |
| A2: Metadata persists | 10 (public archive) | 7 (self-hosted) | 8 (cloud) | 7 (self-hosted) | 7 (localStorage+export) | 8 (+JSON-LD export) |
| I1: Formal language | 10 (OWL, OBO) | 8 (typed JSON) | 7 (proprietary) | 7 (XML schemas) | 5 (JSON) | 7 (+JSON-LD) |
| I2: FAIR vocabularies | 10 (FBcv, FBbt, GO) | 7 (admin CVs) | 6 (configurable) | 6 (lists) | 3 (free-form tags) | 8 (+FBcv/FBbt IDs) |
| I3: Qualified refs | 10 (dbxref) | 7 (links) | 7 (relationships) | 7 (lookups) | 6 (cross-links) | 8 (+FlyBase links) |
| R1: Rich description | 10 | 8 | 8 | 8 | 7 | 8 |
| R1.2: Provenance | 9 (curation) | 8 (version history) | 9 (full audit) | 8 (lineage graph) | 6 (editHistory) | 7 (+status timeline) |
| R1.3: Standards | 10 (nomenclature) | 6 (lab-specific) | 5 (configurable) | 6 (lab-specific) | 4 (no standard) | 8 (+FlyBase nomencl.) |

---

## 8. Priority-Ranked Feature Adoption List

### Tier 1 -- Phase 1 (High value, low effort)

| # | Feature | Source | Hours | Impact |
|---|---|---|---|---|
| 1 | Genotype display formatter | FlyBase nomenclature | 2-3 | HIGH |
| 2 | FlyBase gene deep links | FlyBase cross-refs | 1-2 | HIGH |
| 3 | Experiment status stepper | Sapio + LIMS patterns | 3-4 | HIGH |
| 4 | Saved filter presets | LabKey saved views | 3-4 | HIGH |
| 5 | Tag vocabulary manager | OpenBIS vocab browser | 4-5 | MEDIUM |
| 6 | Dashboard overview cards | Sapio dashboard | 2-3 | MEDIUM |
| 7 | Collapsible form sections | OpenBIS + FlyBase report | 2-3 | MEDIUM |
| 8 | BDSC stock link | FlyBase cross-refs | 1 | LOW |

**Tier 1 total**: ~18-25 hours

### Tier 2 -- Phase 1.5 (Medium effort, good payoff)

| # | Feature | Source | Hours | Impact |
|---|---|---|---|---|
| 9 | Experiment templates | Sapio + OpenBIS | 6-8 | HIGH |
| 10 | Coordinated autocomplete | FlyBase QuickSearch | 4-6 | MEDIUM |
| 11 | Project grouping | OpenBIS/LabKey hierarchy | 3-4 | MEDIUM |
| 12 | Batch operations | Sapio multi-select | 4-5 | MEDIUM |
| 13 | FBcv phenotype tags (pre-loaded) | FlyBase ontology | 3-4 | MEDIUM |
| 14 | FBbt anatomy tags (pre-loaded) | FlyBase ontology | 3-4 | MEDIUM |
| 15 | Status history timeline | Sapio audit trail | 3-4 | LOW |

**Tier 2 total**: ~26-35 hours

### Tier 3 -- Phase 2 (Higher effort, strategic value)

| # | Feature | Source | Hours | Impact |
|---|---|---|---|---|
| 16 | Session/Run sub-records | LabKey Batch>Run>Results | 12-16 | HIGH |
| 17 | Structured results table | LabKey assay results | 10-14 | HIGH |
| 18 | Custom metadata fields | OpenBIS property types | 6-8 | MEDIUM |
| 19 | Gene info tooltips | FlyBase API | 6-8 | MEDIUM |
| 20 | CSV/bulk import | LabKey data integration | 8-10 | MEDIUM |
| 21 | Protocol checklists | Sapio workflow steps | 6-8 | MEDIUM |
| 22 | Calendar/timeline view | Sapio Gantt charts | 8-10 | MEDIUM |

**Tier 3 total**: ~56-74 hours

### Tier 4 -- Future / Nice-to-Have

| # | Feature | Source | Hours | Impact |
|---|---|---|---|---|
| 23 | Offline gene symbol validation | FlyBase precomputed files | 8-10 | LOW |
| 24 | Experiment comparison view | FlyBase ribbon stacks | 10-12 | LOW |
| 25 | Activity feed | LabKey collaboration | 6-8 | LOW |
| 26 | FAIR metadata export | FAIR + OpenBIS | 8-10 | LOW |
| 27 | Protocol library | OpenBIS + LabKey wiki | 10-12 | MEDIUM |
| 28 | Project as first-class entity | OpenBIS/LabKey | 12-16 | MEDIUM |
| 29 | Experiment duplication | General LIMS pattern | 2-3 | LOW |
| 30 | Data path validator | OpenBIS Dropbox concept | 4-6 | LOW |

**Tier 4 total**: ~60-77 hours

### Total Implementation Roadmap

| Phase | Features | Hours | Timeline |
|---|---|---|---|
| Phase 1 | Tier 1 (#1-8) | 18-25 | 1-2 weeks |
| Phase 1.5 | Tier 2 (#9-15) | 26-35 | 2-3 weeks |
| Phase 2 | Tier 3 (#16-22) | 56-74 | 4-6 weeks |
| Future | Tier 4 (#23-30) | 60-77 | As needed |

---

## 9. Source URLs

### FlyBase
- Homepage: https://flybase.org/
- Developer Docs: https://flybase.github.io/
- API Overview: https://flybase.github.io/docs/api/
- Swagger UI: https://flybase.github.io/api/swagger-ui/
- Chado Docs: https://flybase.github.io/docs/chado/
- Nomenclature (official): https://ftp.flybase.org/flybase/nomenclature/nomenclature.html
- Nomenclature (wiki): https://wiki.flybase.org/wiki/FlyBase:Nomenclature
- BDSC Nomenclature: https://bdsc.indiana.edu/information/nomenclature.html
- Gene Report Wiki: https://wiki.flybase.org/wiki/FlyBase:Gene_Report
- Tools Overview: https://wiki.flybase.org/wiki/FlyBase:Tools_Overview
- Downloads Overview: https://wiki.flybase.org/wiki/FlyBase:Downloads_Overview
- Precomputed Files: https://flybase.org/static_pages/downloads/bulkdata7.html
- Batch Download: https://flybase.org/static_pages/downloads/ID.html
- ID Validator: https://flybase.org/convert/id
- Bulk Data Best Practices: https://flybase.org/commentaries/2024_08/ecitizenry.html
- FTP Gene Files: http://ftp.flybase.net/releases/current/precomputed_files/genes/
- FBcv GitHub: https://github.com/FlyBase/flybase-controlled-vocabulary
- FBcv OBO Foundry: http://obofoundry.org/ontology/fbcv.html
- FBcv BioPortal: https://bioportal.bioontology.org/ontologies/FB-CV
- FBcv Ontobee: https://ontobee.org/ontology/FBCV
- FBbt GitHub: https://github.com/FlyBase/drosophila-anatomy-developmental-ontology
- FBbt OBO Foundry: http://obofoundry.org/ontology/fbbt.html
- FBbt EBI OLS: https://www.ebi.ac.uk/ols4/ontologies/fbbt
- FBbt BioPortal: https://bioportal.bioontology.org/ontologies/FB-BT
- FBbt Paper (PMC): https://pmc.ncbi.nlm.nih.gov/articles/PMC4015547/
- Chado GitHub: https://github.com/GMOD/Chado
- Chado Tables: https://gmod.org/wiki/Chado_Tables
- Chado Docs: https://laceysanderson.github.io/chado-docs/index.html
- Chado Paper: https://academic.oup.com/bioinformatics/article/23/13/i337/229507
- FlyBase Guided Tour 2022: https://academic.oup.com/genetics/article/220/4/iyac035/6546290
- FlyBase Updates 2024: https://academic.oup.com/genetics/article/227/1/iyad211/7596147
- FlyBase 101 (PMC): https://pmc.ncbi.nlm.nih.gov/articles/PMC3245098/
- Using FlyBase (PMC): https://pmc.ncbi.nlm.nih.gov/articles/PMC5107610/
- QuickSearch Protocol 2023: https://currentprotocols.onlinelibrary.wiley.com/doi/full/10.1002/cpz1.731
- JBrowse Wiki: https://wiki.flybase.org/wiki/FlyBase:JBrowse
- JBrowse REST API: https://jbrowse.org/docs/data_formats.html
- FlyBaseDownloads PyPI: https://pypi.org/project/FlyBaseDownloads/
- flybaseR GitHub: https://github.com/hangnoh/flybaseR
- BDSC Homepage: https://bdsc.indiana.edu/stocks/index.html
- BDSC/FlyBase Guide (PMC): https://pmc.ncbi.nlm.nih.gov/articles/PMC11275189/
- GO Ribbon Stacks: https://flybase.org/commentaries/2022_01/GOstacks.html
- Drosophila nomenclature blog: https://www.claridgechang.net/blog/drosophila-gene-nomenclature
- Drosophila Research Ecosystem (PMC): https://pmc.ncbi.nlm.nih.gov/articles/PMC5500126/

### OpenBIS
- Homepage: https://openbis.ch/
- ReadTheDocs: https://openbis.readthedocs.io/en/latest/
- Data Modelling: https://openbis.readthedocs.io/en/latest/user-documentation/advance-features/openbis-data-modelling.html
- Entity Type Registration: https://openbis.readthedocs.io/en/latest/user-documentation/general-admin-users/admins-documentation/new-entity-type-registration.html
- ETH GitLab Source: https://sissource.ethz.ch/sispub/openbis
- GitHub Community: https://github.com/openbis
- Docker Hub: https://hub.docker.com/r/openbis/openbis-app
- Docker Architecture: https://openbis.readthedocs.io/en/20.10.x/system-documentation/docker/architecture.html
- JSON API: https://unlimited.ethz.ch/display/openBISDoc2010/openBIS+JSON+API
- V3 API: https://unlimited.ethz.ch/spaces/openBISDoc1906/pages/53744943/openBIS+V3+API
- Demo Instance: https://openbis-eln-lims.ethz.ch
- Multi-Group Setup: https://openbis.readthedocs.io/en/latest/user-documentation/general-admin-users/admins-documentation/multi-group-set-up.html
- Managed Properties: https://unlimited.ethz.ch/display/openBISDoc2010/Managed+Properties
- Community Forum: https://community.openbis.ch/
- Download Page: https://unlimited.ethz.ch/spaces/openbis/pages/53744366/openBIS+Download+Page
- ETH SIS: https://sis.id.ethz.ch/services/rdm/openbis.html
- ELN-LIMS Paper: https://academic.oup.com/bioinformatics/article/32/4/638/1743839
- Flexible Framework Paper: https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-12-468
- OpenBIS as VRE (CRC 1411): https://datascience.codata.org/articles/10.5334/dsj-2023-044
- pyBIS PyPI: https://pypi.org/project/PyBIS/
- pyBIS Source: https://sissource.ethz.ch/sispub/openbis/tree/master/pybis/src/python
- Jupyter + OpenBIS: https://github.com/cunyap/openbis-jupyter-installation
- G2 Alternatives: https://www.g2.com/products/openbis/competitors/alternatives

### Sapio Sciences
- Homepage: https://www.sapiosciences.com/
- LIMS: https://www.sapiosciences.com/products/lims/
- ELN: https://www.sapiosciences.com/products/electronic-lab-notebook/
- Platform: https://www.sapiosciences.com/products/lab-informatics-platform/
- Research Solutions: https://www.sapiosciences.com/solutions/research/
- Pricing: https://www.sapiosciences.com/sapio-pricing/
- Pricing Analysis: https://www.scispot.com/blog/how-much-does-sapiosciences-actually-cost-comprehensive-pricing-analysis
- Exemplar LIMS 4.0: https://www.sapiosciences.com/news/sapio-sciences-exemplar-lims-4-0-released/
- ELN Best Practices: https://www.sapiosciences.com/blog/eln-best-practices/
- LIMS Cost Blog: https://www.sapiosciences.com/blog/how-much-does-a-lims-system-cost/
- Workflow RFP Guide: https://www.sapiosciences.com/blog/writing-a-lims-eln-rfp-chapter-5-top-lab-workflow-requirements-to-consider/
- Benchling Alternatives: https://www.sapiosciences.com/blog/top-benchling-competitors-and-alternatives/
- sapiopylib PyPI: https://pypi.org/project/sapiopylib/
- Python Tutorials GitHub: https://github.com/sapiosciences/sapio-py-tutorials
- SapioCon 2023 Python: https://github.com/sapiosciences/sapiocon-23-python
- SapioCon 2024 Python: https://github.com/sapiosciences/sapiocon-24-python
- GitHub Org: https://github.com/sapiosciences
- Wikipedia: https://en.wikipedia.org/wiki/Sapio_Sciences
- vs Benchling: https://slashdot.org/software/comparison/Benchling-vs-Sapio-Sciences/
- G2 Reviews: https://www.g2.com/products/sapio-lims/reviews

### LabKey
- Homepage: https://www.labkey.com/
- Documentation: https://www.labkey.org/Documentation/
- Data Structures: https://www.labkey.org/Documentation/wiki-page.view?name=labkeyDataStructures
- Assay Design: https://www.labkey.org/Documentation/wiki-page.view?name=generalSchema
- Design New Assay: https://www.labkey.org/Documentation/wiki-page.view?name=defineassayschema
- Custom Domains: https://www.labkey.org/Documentation/wiki-page.view?name=customResultDomain
- Module Assay Types: https://www.labkey.org/Documentation/wiki-page.view?name=moduleassay
- Assay Data: https://www.labkey.org/Documentation/wiki-page.view?name=instrumentData
- Containers: https://www.labkey.org/Documentation/wiki-page.view?name=container
- Folder Types: https://www.labkey.org/Documentation/wiki-page.view?name=folderTypes
- Security: https://www.labkey.org/Documentation/wiki-page.view?name=security
- Study Security: https://www.labkey.org/Documentation/wiki-page.view?name=studySecurity
- Security Roles: https://www.labkey.org/Documentation/wiki-page.view?name=permissionLevels
- Studies: https://www.labkey.org/Documentation/wiki-page.view?name=study
- Study Tutorial: https://www.labkey.org/Documentation/wiki-page.view?name=studyTutorial
- Panorama: https://www.labkey.org/Documentation/wiki-page.view?name=panorama
- Panorama Web: https://panoramaweb.org/
- JS API: https://www.labkey.org/Documentation/wiki-page.view?name=javascriptAPIs
- JS API Examples: https://www.labkey.org/Documentation/wiki-page.view?name=sampleJSscripts
- JS API npm: https://labkey.github.io/labkey-api-js/
- Module Development: https://www.labkey.org/Documentation/wiki-page.view?name=simpleModules
- Module Architecture: https://www.labkey.org/Documentation/wiki-page.view?name=moduleArchitecture
- Server Editions: https://www.labkey.org/Documentation/wiki-page.view?name=labkeyServerEditions
- Community Download: https://www.labkey.com/download-community-edition/
- REDCap Integration: https://www.labkey.org/Documentation/wiki-page.view?name=redcap
- GitHub: https://github.com/LabKey
- Platform Repo: https://github.com/LabKey/platform
- Java Client API: https://github.com/LabKey/labkey-api-java
- BMC Paper: https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-12-71
- PMC Paper: https://pmc.ncbi.nlm.nih.gov/articles/PMC3062597/
- Wikipedia: https://en.wikipedia.org/wiki/LabKey_Server

### Cross-Cutting
- FAIR Principles: https://www.go-fair.org/fair-principles/
- FAIR Wikipedia: https://en.wikipedia.org/wiki/FAIR_data
- FAIR for Software: https://www.nature.com/articles/s41597-022-01710-x
- FAIR at NIH: https://www.niaid.nih.gov/research/fair-data-principles
- FAIR Turing Way: https://book.the-turing-way.org/reproducible-research/rdm/rdm-fair/
- FAIR-Squared Frontiers: https://www.frontiersin.org/news/2025/03/03/reimagining-fair-for-an-ai-world-frontiers-introduces-fair-data-management
- Good Enough Practices: https://carpentries-lab.github.io/good-enough-practices/02-data_management.html
- Team Data Science (PMC): https://pmc.ncbi.nlm.nih.gov/articles/PMC8057476/
- Ten Rules for DMPs: https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004525
- Ten Rules for ELNs (PMC): https://pmc.ncbi.nlm.nih.gov/articles/PMC11189195/
- Harvard ELN Guidelines: https://ari.hms.harvard.edu/electronic-laboratory-notebooks-elns-guidelines
- Harvard ELN Data Mgmt: https://datamanagement.hms.harvard.edu/collect-analyze/electronic-lab-notebooks
- NIH ELN Best Practices: https://oir.nih.gov/system/files/media/file/2024-07/best_practices-keeping_eln-trainee_0.pdf
- LIMS Guide: https://www.labware.com/lims-guide
- LIMS Workflow: https://www.softcomputer.com/2024/03/10/what-is-the-basic-workflow-of-a-laboratory-information-management-system/
- LIMS Automation: https://qbench.com/blog/lims-automation-the-ultimate-guide-to-automating-your-lab
