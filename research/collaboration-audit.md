# Collaboration, Audit Trails & Compliance -- Flobratory Design Report

## Executive Summary

This report designs the multi-user collaboration and audit features for Flobratory, the experiment lifecycle manager for a small Drosophila neuroscience lab (3-5 people). It is based on extensive research into Benchling's ELN collaboration model, FDA 21 CFR Part 11 audit trail regulations, UK academic record-keeping requirements (UKRI/EPSRC), Supabase real-time capabilities, and UX patterns from Notion, Figma, and Google Docs.

The recommendations prioritize practical simplicity over enterprise-grade compliance, using Supabase + localStorage as the data layer and a single-file React app as the delivery mechanism. The goal is a system that feels lightweight but records enough to satisfy academic record-keeping norms, PI oversight requirements, and UKRI data management expectations.

**Key architectural constraints:**
- Single HTML file, CDN-loaded React 18 + Tailwind (same as Flomington)
- No server-side code beyond Supabase
- No authentication system (users selected from dropdown, app protected by StatiCrypt shared password)
- localStorage as primary data store with async Supabase sync
- 3-5 concurrent users maximum

---

## 1. Multi-User Editing Strategy

### 1.1 Why Not Real-Time Collaborative Editing

Google Docs uses Operational Transformation (OT) to resolve conflicts when multiple users edit the same paragraph simultaneously. All edits are reduced to three operations -- insert, delete, and style -- stored as a revision log. When two users insert at the same position, OT reorders operations so both insertions are preserved. This requires a central server to orchestrate transforms and a persistent WebSocket connection per user.

Source: [How Google Docs Resolves Conflicts (Medium)](https://medium.com/@roopa.kushtagi/how-google-docs-resolves-conflicts-in-real-time-collaboration-at-scale-ad485eef8c3a)

This is architecturally incompatible with Flobratory for three reasons:

1. **No OT/CRDT library budget.** Yjs is ~45KB minified; Automerge is ~200KB. In a single-file CDN app, every dependency matters and these libraries require bundling infrastructure.
2. **Flobratory edits structured fields, not free-form documents.** An experiment has discrete fields (title, protocol, notes, status) -- not a single long text document. Field-level conflict resolution is far simpler than character-level OT.
3. **3-5 users rarely collide.** In a small lab, the probability of two people editing the same experiment at the same instant is very low. Advisory presence is sufficient.

### 1.2 How Benchling Handles Concurrent Editing

Benchling -- the most widely used ELN in biotech -- does NOT use real-time collaborative editing. Instead:

> "When a user is making edits to an entry, that entry will be 'locked' until the user is finished editing. No other users can make edits until the user is finished."

Source: [Benchling Entry Locking (Release Notes Vol 2, 2023)](https://help.benchling.com/hc/en-us/articles/14291791335949-Release-Notes-Volume-2-2023)

Benchling also shows **presence indicators** -- you can see who else is viewing or editing an entry. Edits auto-sync to every user who has the entry open. But only one user edits at a time.

This validates the turn-based approach for ELN-style applications. If the most successful commercial ELN uses entry locking, Flobratory does not need to build something more sophisticated.

### 1.3 Recommendation: Soft Advisory Locking with Supabase Presence

Flobratory should use a **soft advisory lock** model: when a user is editing, others see a warning banner but are not hard-blocked from editing. This is more forgiving than Benchling's hard lock (appropriate for a small trust-based lab) while still preventing accidental overwrites.

#### State Machine for Editing

```
User opens experiment
    |
    v
[VIEWING] -- user clicks any editable field --> [EDITING]
    |                                               |
    | (navigates away)                              | (saves / navigates away / 3min idle)
    v                                               v
[LEFT] (presence cleared)                      [VIEWING]
```

#### Supabase Presence Implementation (Complete)

```javascript
// === useExperimentPresence.js (custom React hook) ===

function useExperimentPresence(supabase, experimentId, currentUser) {
  const [viewers, setViewers] = React.useState([]);
  const [editors, setEditors] = React.useState([]);
  const channelRef = React.useRef(null);

  React.useEffect(() => {
    if (!experimentId || !supabase) return;

    const channel = supabase.channel(`experiment:${experimentId}`, {
      config: {
        presence: {
          key: currentUser.name,  // Use user name as presence key
        },
      },
    });

    // Listen for presence sync events
    channel.on('presence', { event: 'sync' }, () => {
      const state = channel.presenceState();
      const allPresences = Object.values(state).flat();
      setViewers(allPresences.filter(p => p.action === 'viewing'));
      setEditors(allPresences.filter(p => p.action === 'editing'));
    });

    // Listen for join/leave events for toast notifications
    channel.on('presence', { event: 'join' }, ({ newPresences }) => {
      newPresences.forEach(p => {
        if (p.user !== currentUser.name) {
          showToast(`${p.user} is now viewing this experiment`);
        }
      });
    });

    channel.on('presence', { event: 'leave' }, ({ leftPresences }) => {
      leftPresences.forEach(p => {
        if (p.user !== currentUser.name) {
          // If an editor left, clear the editing warning
          if (p.action === 'editing') {
            showToast(`${p.user} stopped editing`);
          }
        }
      });
    });

    // Subscribe and track initial presence
    channel.subscribe(async (status) => {
      if (status === 'SUBSCRIBED') {
        await channel.track({
          user: currentUser.name,
          role: currentUser.role,
          action: 'viewing',
          online_at: new Date().toISOString(),
        });
      }
    });

    channelRef.current = channel;

    return () => {
      channel.unsubscribe();
    };
  }, [experimentId, currentUser.name]);

  // Function to upgrade from viewing to editing
  const startEditing = React.useCallback(async () => {
    if (channelRef.current) {
      await channelRef.current.track({
        user: currentUser.name,
        role: currentUser.role,
        action: 'editing',
        online_at: new Date().toISOString(),
      });
    }
  }, [currentUser.name]);

  // Function to downgrade from editing back to viewing
  const stopEditing = React.useCallback(async () => {
    if (channelRef.current) {
      await channelRef.current.track({
        user: currentUser.name,
        role: currentUser.role,
        action: 'viewing',
        online_at: new Date().toISOString(),
      });
    }
  }, [currentUser.name]);

  return { viewers, editors, startEditing, stopEditing };
}
```

Source: [Supabase Realtime Presence Docs](https://supabase.com/docs/guides/realtime/presence), [Supabase Presence Feature Page](https://supabase.com/features/realtime-presence)

#### Supabase Free Tier Limits for Presence

The free tier supports up to **200 concurrent connections** and an unlimited number of API requests. Realtime messages are dropped after the monthly cap (which is generous). For a 3-5 person lab, this is more than sufficient -- even if every user has multiple tabs open.

Source: [Supabase Pricing](https://supabase.com/pricing), [Supabase Realtime Limits](https://supabase.com/docs/guides/realtime/limits)

#### UI: Presence Indicator Bar

```
+------------------------------------------------------------------+
| Experiment: GCaMP7f x elav optostim batch 3                      |
|                                                                  |
| Viewers: [A] Alice  [B] Bob                                     |
|                                                                  |
| +--------------------------------------------------------------+|
| | ! Alice is currently editing this experiment.                 ||
| |   Changes you make may conflict with her edits.              ||
| |   [Wait for Alice to finish]  [Edit anyway]                  ||
| +--------------------------------------------------------------+|
|                                                                  |
| Title: [GCaMP7f x elav optostim batch 3          ]              |
| ...                                                              |
+------------------------------------------------------------------+
```

The presence indicator bar sits at the top of the experiment detail view. It shows:

- **Avatar circles** with first-initial letters for each user currently viewing the experiment. Gray fill for viewers, amber fill for editors.
- **Warning banner** (amber background) if another user is actively editing. Two action buttons: "Wait for Alice to finish" (closes the banner and keeps fields read-only) and "Edit anyway" (acknowledges the risk and enables editing).
- The banner **auto-dismisses** when the editing user finishes (leaves or downgrades to viewing).

#### Idle Timeout

If a user has the "editing" state but has not interacted with the page for 3 minutes, automatically downgrade them to "viewing" and re-track presence. This prevents stale editing locks when someone walks away from their computer.

```javascript
// Idle timeout for editing state
let idleTimer = null;

function resetIdleTimer() {
  clearTimeout(idleTimer);
  idleTimer = setTimeout(() => {
    stopEditing();
    showToast('Editing session timed out due to inactivity');
  }, 3 * 60 * 1000); // 3 minutes
}

// Attach to relevant DOM events
['keydown', 'mousedown', 'scroll', 'touchstart'].forEach(event => {
  document.addEventListener(event, resetIdleTimer, { passive: true });
});
```

#### Cross-Tab Awareness via BroadcastChannel

Since the app uses localStorage, a user may have Flobratory open in multiple tabs. Use the BroadcastChannel API to synchronize presence state across tabs on the same browser, preventing the same user from appearing as multiple presences:

```javascript
const bc = new BroadcastChannel('flobratory-presence');

// When presence changes in one tab, notify others
bc.postMessage({ type: 'presence-update', experimentId, action: 'editing' });

// Other tabs listen
bc.onmessage = (event) => {
  if (event.data.type === 'presence-update') {
    // Suppress duplicate presence tracking for same user
  }
};
```

Source: [BroadcastChannel API for Cross-Tab Sync (Medium)](https://medium.com/@behzadsoleimani97/synchronizing-localstorage-across-multiple-tabs-using-javascrip-f683cc8d0907)

Note: Safari has unreliable BroadcastChannel support in older versions. Fall back to the `storage` event on localStorage if BroadcastChannel is unavailable.

---

## 2. Edit History / Audit Trail Design

### 2.1 What FDA 21 CFR Part 11 Actually Requires

The actual regulation text from 21 CFR Section 11.10(e) states:

> "Use of secure, computer-generated, time-stamped audit trails to independently record the date and time of operator entries and actions that create, modify, or delete electronic records. Record changes shall not obscure previously recorded information. Such audit trail documentation shall be retained for a period at least as long as that required for the subject electronic records and shall be available for agency review and copying."

Source: [eCFR: 21 CFR Part 11](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-11), [Ofni Systems: 21 CFR 11.10(e)](https://www.ofnisystems.com/21-cfr-11-10e-audit-trails/)

Key requirements extracted:
1. **Computer-generated** -- timestamps must come from the system, not user input
2. **Time-stamped** -- every action gets a date+time
3. **Independent recording** -- the audit trail operates separately from the data it tracks
4. **Non-obscuring** -- old values must be preserved, not overwritten
5. **Retained** -- kept as long as the records themselves
6. **Available for review** -- exportable and human-readable

Additional requirements from 11.10(a-k):
- **Authority checks** (11.10(d)) -- only authorized individuals can alter records
- **Device checks** (11.10(f)) -- use of operational system checks to enforce sequencing
- **Training** (11.10(i)) -- persons who develop, maintain, or use electronic records must have appropriate training

Critically, the FDA's own guidance document clarifies that Part 11 applies primarily to records "required to be maintained under predicate rules" (e.g., drug manufacturing, clinical trials). **Basic academic research records are NOT covered by Part 11.**

Source: [FDA Guidance: Part 11 Scope and Application](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/part-11-electronic-records-electronic-signatures-scope-and-application)

### 2.2 What a UK Academic Lab Actually Needs

Flobratory is used at what appears to be a UK-based lab (references to "LMB server" suggest MRC Laboratory of Molecular Biology, Cambridge). UK academic labs operate under UKRI/EPSRC data management requirements, not FDA regulations.

**EPSRC requirements:**
- All research data supporting published findings must be made as freely and openly as possible within 12 months
- Publications must include a statement describing how to access underlying research data
- Research data must be securely preserved for **at least 10 years** from the date that privileged access expires
- Data must be cited with persistent links (DOIs)

Source: [EPSRC Policy Framework on Research Data](https://www.ukri.org/who-we-are/epsrc/our-policies-and-standards/policy-framework-on-research-data/), [University of Bath: UKRI DMP Requirements](https://library.bath.ac.uk/research-data/data-management-plans/ukri-requirements), [Cambridge: EPSRC-funded Researchers](https://www.data.cam.ac.uk/funders/epsrc-funded-researchers)

**What this means for Flobratory:**
- Experiments need to be **exportable** in a format that can be deposited in a data repository
- The audit trail (who did what when) is valuable for reproducibility but is NOT a regulatory requirement
- The 10-year retention requirement means Supabase persistence matters, but also that JSON export capability is essential as a backup
- There is no requirement for electronic signatures, validated systems, or FDA-style audit trails

### 2.3 ALCOA+ Principles: The Gold Standard for Data Integrity

Even though ALCOA+ is not legally required for academic research, it represents best practice that Flobratory should aspire to. ALCOA+ was coined by Stan Woollen at the FDA and has become the universal framework for data integrity:

| Principle | Meaning | Flobratory Implementation |
|-----------|---------|--------------------------|
| **A**ttributable | Who performed the action and when? | Every edit records `user` and auto-generated `timestamp` |
| **L**egible | Can the record be read and understood? | Edit history rendered as human-readable timeline with field labels |
| **C**ontemporaneous | Was it recorded at the time of the event? | Edits recorded at save time with `Date.now()`, not user-editable |
| **O**riginal | Is this the first recording of the data? | `oldValue` preserved in every edit entry; original creation event logged |
| **A**ccurate | Is the record correct and precise? | Field-level granularity; system prevents ambiguity about what changed |
| **C**omplete | Is all data preserved, including modifications? | All field changes recorded; status changes never trimmed |
| **C**onsistent | Is data recorded chronologically in a defined format? | Standardized edit entry schema; ISO-8601 timestamps throughout |
| **E**nduring | Are records stored on durable media? | Supabase (cloud PostgreSQL) + localStorage + JSON export backup |
| **A**vailable | Can records be accessed for review? | Viewable in UI, exportable as JSON, queryable via Supabase |

Source: [ALCOA Principles Guide (Tulip)](https://tulip.co/blog/alcoa-principles-a-guide-to-data-integrity/), [ALCOA+ Explanation (ECA Academy)](https://www.gmp-compliance.org/gmp-news/alcoa-what-does-it-mean), [ALCOA Data Integrity (Beckman Coulter)](https://www.beckman.com/resources/industry-standards/alcoa)

### 2.4 How Benchling Implements Audit Trails

Benchling's Validated Cloud includes:
- Every edit tracked with visible timestamps and a complete audit trail
- Audit trails and data can be accessed and exported in both human-readable and electronic forms
- Electronic signature control applied to all entries
- Records become locked and non-editable upon signature
- Ability to track and trace engagement and changes within the system

Source: [Benchling Validated Cloud](https://www.benchling.com/validated-cloud), [Benchling GxP Whitepaper](https://assets.ctfassets.net/kzeezny59h5p/2O45mw02zaVA17bH3y89zE/04a8f7d5e9e4497e3b60ce796efd1849/Validation_and_Compliance_Considerations_for_using_Benchling_as_a_GxP_.pdf)

How eLabFTW (open-source ELN) handles it:
- Changes to entries are internally recorded and cannot be tampered with by users
- Version history is available with adjustable granularity
- Nearly every action performed is logged including timestamp, user identity, and nature of change
- Trusted timestamping via RFC 3161 is available
- Overwriting a file marks the previous version as "Archived"

Source: [eLabFTW Features](https://doc.elabftw.net/features.html), [eLabFTW User Guide](https://doc.elabftw.net/user-guide.html)

### 2.5 Field-Level vs Document-Level Tracking

**Field-level** (recommended for Flobratory): Each changed field gets its own audit entry. You can see "Alice changed protocol from X to Y" and "Bob changed status from planned to in-progress" as separate events. This is what Benchling and eLabFTW use.

**Document-level**: One audit entry per save, recording that "something changed." Less useful for understanding what specifically was modified.

Field-level is strongly preferred because:
- It directly satisfies the 21 CFR Part 11 requirement that "record changes shall not obscure previously recorded information"
- It enables the PI to see exactly which fields were modified during review
- It enables meaningful conflict detection (Section 7)

### 2.6 JSONB-on-Row vs Separate Audit Table: Deep Analysis

The PLAN.md specifies `editHistory` as a JSONB array on the experiment row. Research into PostgreSQL JSONB audit patterns reveals tradeoffs:

**JSONB on the row (current plan):**

Pros:
- Simple queries -- no joins needed to display experiment + history
- Works with localStorage sync (history travels with the experiment)
- Generic JSONB-based audit triggers show great performance due to PostgreSQL's efficient JSONB implementation
- Less PL/pgSQL parsing/planning overhead

Cons:
- Row size grows over time (each edit adds ~200-500 bytes)
- The 50-entry cap in PLAN.md means history is lost
- JSONB audit logs consume about twice the space of a separate table
- Less suitable for cross-experiment queries ("show me all edits by Alice this month")

Source: [JSONB Auditing Pro & Contra (PostgreSQL EU)](https://www.postgresql.eu/events/pgconfde2018/sessions/session/1963/slides/85/Kunde_JSON_Auditing_Pro_Contra_pgConfDE.pdf), [Audit Logging Using JSONB in Postgres (Elephas)](https://elephas.io/audit-logging-using-jsonb-in-postgres/)

**Separate audit table:**

Pros:
- Unlimited history, properly indexed
- Better query performance for complex historical queries
- Can be made truly append-only with database-level permissions
- Standard pattern used by pg-audit-json and similar tools

Cons:
- Requires joins to display experiment with history
- Cannot be synced to localStorage without additional logic
- More complex schema

Source: [pg-audit-json (GitHub)](https://github.com/m-martinez/pg-audit-json), [PostgreSQL Audit Trigger Wiki](https://wiki.postgresql.org/wiki/Audit_trigger)

**Recommendation: Hybrid approach**

Keep JSONB on the row for the **active working set** (most recent 100 entries), but add a database trigger that copies entries to a separate `audit_log` table before they are trimmed. This gives you:
- Fast, join-free display of recent history (localStorage-compatible)
- Complete, immutable history in a separate table (Supabase-only, for compliance)
- No history loss even after the JSONB array is trimmed

```sql
-- Separate audit_log table for permanent storage
CREATE TABLE audit_log (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  experiment_id text NOT NULL REFERENCES experiments(id) ON DELETE CASCADE,
  user_name text NOT NULL,
  timestamp timestamptz NOT NULL DEFAULT now(),
  field text NOT NULL,
  field_label text,
  old_value jsonb,
  new_value jsonb,
  change_type text NOT NULL, -- 'create','update','status_change','review','comment','lock'
  summary text,
  review_action text,        -- 'approve','return' (only for change_type='review')
  created_at timestamptz NOT NULL DEFAULT now()
);

-- Index for querying by experiment
CREATE INDEX idx_audit_log_experiment ON audit_log(experiment_id, timestamp DESC);

-- Index for querying by user across experiments
CREATE INDEX idx_audit_log_user ON audit_log(user_name, timestamp DESC);

-- Index for filtering by change type
CREATE INDEX idx_audit_log_type ON audit_log(change_type, timestamp DESC);
```

### 2.7 Enhanced Edit History Entry Schema

```javascript
// Each entry in the editHistory JSONB array on the experiment row
{
  id: "uuid-v4",                    // Unique ID for this edit event
  user: "Alice",                    // Who made the change (from user selector)
  timestamp: "2026-03-15T14:30:00.000Z", // ISO-8601 from Date.now(), NOT user-editable
  field: "protocol",               // Machine-readable field name
  fieldLabel: "Protocol",          // Human-readable label for display
  oldValue: "Step 1: Mount fly...",// Previous value (truncated to 500 chars for large text)
  newValue: "Step 1: Mount fly under...", // New value (truncated to 500 chars)
  truncated: false,                // True if old/newValue were truncated
  changeType: "update",            // Enum: create | update | status_change | review | lock | reopen
  summary: "Updated protocol step 1", // Auto-generated or user-provided
  // Only present for changeType: "review"
  reviewAction: null,              // "approve" | "return" | null
  reviewComment: null,             // PI comment when returning for revision
}
```

#### Auto-Generating Edit History Entries

```javascript
function recordFieldChange(experiment, field, oldValue, newValue, currentUser) {
  // Skip if value hasn't actually changed
  if (JSON.stringify(oldValue) === JSON.stringify(newValue)) return null;

  const FIELD_LABELS = {
    title: 'Title',
    type: 'Experiment Type',
    status: 'Status',
    date: 'Experiment Date',
    owner: 'Owner',
    sourceType: 'Source Type',
    sourceId: 'Source ID',
    sourceName: 'Source Name',
    maleCount: 'Male Count',
    femaleCount: 'Female Count',
    protocol: 'Protocol',
    notes: 'Notes',
    antibodies: 'Antibodies',
    stainProtocol: 'Staining Protocol',
    rawDataPath: 'Raw Data Path',
    flocroscopeRef: 'Flocroscope Reference',
    tags: 'Tags',
  };

  const MAX_VALUE_LENGTH = 500;

  const truncate = (val) => {
    const str = typeof val === 'string' ? val : JSON.stringify(val);
    if (str && str.length > MAX_VALUE_LENGTH) {
      return { value: str.substring(0, MAX_VALUE_LENGTH) + '...', truncated: true };
    }
    return { value: val, truncated: false };
  };

  const oldTrunc = truncate(oldValue);
  const newTrunc = truncate(newValue);

  const changeType = field === 'status'
    ? 'status_change'
    : (experiment.id ? 'update' : 'create');

  const entry = {
    id: crypto.randomUUID(),
    user: currentUser.name,
    timestamp: new Date().toISOString(),
    field: field,
    fieldLabel: FIELD_LABELS[field] || field,
    oldValue: oldTrunc.value,
    newValue: newTrunc.value,
    truncated: oldTrunc.truncated || newTrunc.truncated,
    changeType: changeType,
    summary: generateSummary(field, oldValue, newValue, changeType),
    reviewAction: null,
    reviewComment: null,
  };

  return entry;
}

function generateSummary(field, oldValue, newValue, changeType) {
  if (changeType === 'create') return 'Created experiment';
  if (changeType === 'status_change') return `Changed status from "${oldValue}" to "${newValue}"`;
  if (field === 'tags') return 'Updated tags';
  if (field === 'antibodies') return 'Updated antibody list';
  return `Updated ${FIELD_LABELS[field] || field}`;
}
```

#### Trimming Strategy with Archival

```javascript
function trimEditHistory(editHistory, maxEntries = 100) {
  // Never trim status changes or review actions
  const protected = editHistory.filter(
    e => e.changeType === 'status_change' ||
         e.changeType === 'review' ||
         e.changeType === 'lock' ||
         e.changeType === 'create'
  );

  const trimmable = editHistory.filter(
    e => !protected.includes(e)
  );

  if (editHistory.length <= maxEntries) return { kept: editHistory, archived: [] };

  // Sort trimmable by timestamp ascending (oldest first)
  trimmable.sort((a, b) => new Date(a.timestamp) - new Date(b.timestamp));

  const overflow = editHistory.length - maxEntries;
  const archived = trimmable.slice(0, overflow);
  const kept = [...protected, ...trimmable.slice(overflow)];

  // Re-sort kept by timestamp descending for display
  kept.sort((a, b) => new Date(b.timestamp) - new Date(a.timestamp));

  return { kept, archived };
}

// When saving, archive overflow to Supabase audit_log table
async function saveWithArchival(experiment, supabase) {
  const { kept, archived } = trimEditHistory(experiment.editHistory);

  if (archived.length > 0 && supabase) {
    // Insert archived entries into the permanent audit_log table
    const archiveRows = archived.map(entry => ({
      experiment_id: experiment.id,
      user_name: entry.user,
      timestamp: entry.timestamp,
      field: entry.field,
      field_label: entry.fieldLabel,
      old_value: entry.oldValue,
      new_value: entry.newValue,
      change_type: entry.changeType,
      summary: entry.summary,
      review_action: entry.reviewAction,
    }));

    await supabase.from('audit_log').insert(archiveRows);
  }

  experiment.editHistory = kept;
  return experiment;
}
```

### 2.8 UI: Edit History Timeline

```
+------------------------------------------------------------------+
| Edit History                                    [Export] [v]      |
+------------------------------------------------------------------+
|                                                                  |
| TODAY                                                            |
| ------                                                           |
|                                                                  |
| [o] 3:15 PM  Bob                                     STATUS     |
|     Changed status: in-progress -> needs-review                  |
|     "Ready for PI review. All trials completed."                 |
|                                                                  |
| [o] 2:30 PM  Alice                                    UPDATE    |
|     Updated Protocol                                             |
|     - "Step 1: Mount fly on holder with UV glue"                |
|     + "Step 1: Mount fly on holder with UV glue. Wait 30s..."   |
|     [Show full diff]                                             |
|                                                                  |
| [o] 10:00 AM  Alice                                  COMMENT    |
|     Added comment: "GCaMP signal looks weak in trial 3"         |
|                                                                  |
| YESTERDAY                                                        |
| ---------                                                        |
|                                                                  |
| [o] 4:00 PM  Alice                                   CREATE     |
|     Created experiment                                           |
|                                                                  |
| --- Showing 4 of 4 entries. 0 archived. ---                     |
|                                                                  |
| Filter: [All types v] [All users v]                              |
+------------------------------------------------------------------+
```

Design decisions inspired by:
- **GitHub's activity timeline**: Events grouped by date, icons indicate event type, newest first
- **Benchling's audit trail**: Field-level changes with old/new values visible inline
- **Notion's page history**: Collapsible sections with diffs for text changes

Source: [GitHub Timeline Events API](https://docs.github.com/en/rest/issues/timeline), [Designing Chronological Activity Feeds (Aubergine)](https://www.aubergine.co/insights/a-guide-to-designing-chronological-activity-feeds)

The `[Export]` button generates a JSON file containing the complete edit history (including archived entries fetched from the `audit_log` table). This supports the EPSRC 10-year data retention requirement -- even if Supabase is discontinued, the exported JSON preserves the full audit trail.

---

## 3. Experiment Review/Approval Workflow

### 3.1 How Benchling Handles Review

Benchling's review process is the industry standard for ELN review workflows. Key features discovered through research:

**Review Process Types:**
- **Self-review**: Authors review and complete their own entries in a single stage
- **Parallel review**: Multiple reviewers can complete stages in any order
- **Sequential review**: Reviewers must complete stages in a specified order

**Review States:**
- Entry is sent for review -> entry is **locked** (no further edits allowed)
- Reviewers are notified and can initiate their assigned stages
- Each stage has a customizable action label (e.g., "Approve", "Witness", "Sign")
- If rejected, the entry must be **retracted**, edited, and **resent**
- Each review action is logged with timestamp and reviewer identity

**Critical detail**: After sending an entry for review, the entry is locked and **no one can edit the entry** unless it is removed from the review process and re-opened.

Source: [Benchling Review Process](https://help.benchling.com/hc/en-us/articles/39952320412685-Create-and-use-review-processes), [Benchling Legacy Review](https://help.benchling.com/hc/en-us/articles/39952586404109-Create-and-use-legacy-review), [Benchling Review Flow](https://help.benchling.com/hc/en-us/articles/9684250240141-Learn-the-review-flow), [Benchling Witness Best Practices](https://help.benchling.com/hc/en-us/articles/20298045926541-Witness-and-Review-Best-Practices)

### 3.2 What Flobratory Needs (Simplified)

Benchling's multi-stage sequential/parallel review is designed for pharmaceutical companies with regulatory requirements. A Drosophila neuroscience lab needs something much simpler:

- The experimenter (researcher) records their work
- The PI reviews it periodically (weekly lab meetings, or ad-hoc)
- The PI may request changes or mark it as complete
- Completed experiments should not be casually modified

This maps to a single-stage review with two roles: **Author** and **PI Reviewer**.

### 3.3 State Machine Design

The experiment status field should follow a strict state machine pattern. Using a state machine prevents invalid transitions (e.g., jumping from "planned" directly to "complete" without going through "in-progress").

```
                    +---> [abandoned]
                    |     (requires note)
                    |
[planned] ---> [in-progress] ---> [needs-review] ---> [complete]
                    ^                    |                  |
                    |                    |                  |
                    +--- (return) -------+                  |
                    |                                       |
                    +------------ (reopen) -----------------+
```

Source: [State Machine Design Pattern (LinkedIn)](https://www.linkedin.com/pulse/state-machine-design-pattern-concepts-examples-python-sajad-rahimi), [State Design Pattern (Refactoring Guru)](https://refactoring.guru/design-patterns/state)

#### Valid Transitions Table

| From | To | Who Can Do It | Side Effects |
|------|----|--------------|--------------|
| `planned` | `in-progress` | Owner, PI | Logs status change |
| `in-progress` | `needs-review` | Owner only | Locks experiment, notifies PI |
| `in-progress` | `abandoned` | Owner, PI | Requires abandonment note |
| `needs-review` | `complete` | PI only | Logs PI approval, locks permanently |
| `needs-review` | `in-progress` | PI only | Requires return comment, unlocks experiment |
| `complete` | `in-progress` | PI only | Logs reopen event, adds explanation |
| `abandoned` | `in-progress` | Owner, PI | Logs resurrection event |

#### Implementation: Transition Validator

```javascript
const VALID_TRANSITIONS = {
  'planned':       ['in-progress'],
  'in-progress':   ['needs-review', 'abandoned'],
  'needs-review':  ['complete', 'in-progress'],
  'complete':      ['in-progress'],  // reopen
  'abandoned':     ['in-progress'],  // resurrect
};

const TRANSITION_PERMISSIONS = {
  'planned->in-progress':       ['pi', 'researcher'],
  'in-progress->needs-review':  ['researcher'],  // owner only (checked separately)
  'in-progress->abandoned':     ['pi', 'researcher'],
  'needs-review->complete':     ['pi'],
  'needs-review->in-progress':  ['pi'],
  'complete->in-progress':      ['pi'],
  'abandoned->in-progress':     ['pi', 'researcher'],
};

function canTransition(fromStatus, toStatus, currentUser, experiment) {
  // Check if transition is valid
  const validTargets = VALID_TRANSITIONS[fromStatus];
  if (!validTargets || !validTargets.includes(toStatus)) return false;

  // Check permission
  const key = `${fromStatus}->${toStatus}`;
  const allowedRoles = TRANSITION_PERMISSIONS[key];
  if (!allowedRoles || !allowedRoles.includes(currentUser.role)) return false;

  // Owner-only check for submit-for-review
  if (key === 'in-progress->needs-review' && experiment.owner !== currentUser.name) {
    return false;
  }

  return true;
}

function performTransition(experiment, toStatus, currentUser, options = {}) {
  const fromStatus = experiment.status;

  if (!canTransition(fromStatus, toStatus, currentUser, experiment)) {
    throw new Error(`Cannot transition from ${fromStatus} to ${toStatus}`);
  }

  // Record the transition in edit history
  const entry = {
    id: crypto.randomUUID(),
    user: currentUser.name,
    timestamp: new Date().toISOString(),
    field: 'status',
    fieldLabel: 'Status',
    oldValue: fromStatus,
    newValue: toStatus,
    changeType: toStatus === 'complete' ? 'review' : 'status_change',
    summary: generateTransitionSummary(fromStatus, toStatus, currentUser),
    reviewAction: toStatus === 'complete' ? 'approve'
                : (fromStatus === 'needs-review' && toStatus === 'in-progress') ? 'return'
                : null,
    reviewComment: options.comment || null,
  };

  experiment.editHistory = [entry, ...experiment.editHistory];
  experiment.status = toStatus;
  experiment.updatedAt = new Date().toISOString();
  experiment.updatedBy = currentUser.name;

  // Set review metadata
  if (toStatus === 'complete') {
    experiment.reviewedBy = currentUser.name;
    experiment.reviewedAt = new Date().toISOString();
    experiment.lockedAt = new Date().toISOString();
    experiment.lockedBy = currentUser.name;
  }

  // Unlock if returned for revision or reopened
  if (fromStatus === 'needs-review' && toStatus === 'in-progress') {
    experiment.lockedAt = null;
    experiment.lockedBy = null;
    experiment.reviewedBy = null;
    experiment.reviewedAt = null;
  }

  return experiment;
}
```

### 3.4 UI: Review Actions

#### Submit for Review Button (shown to experiment owner when status is "in-progress")

```
+------------------------------------------------------------------+
| Status: [In Progress v]                                          |
|                                                                  |
| [Submit for PI Review]                                           |
|                                                                  |
| +--------------------------------------------------------------+|
| | Submitting for review will lock this experiment for editing.  ||
| | The PI will be notified and can approve or return it.         ||
| | Add an optional note for the PI:                              ||
| |                                                                ||
| | [All 5 trials completed. Results look consistent.     ]       ||
| |                                                                ||
| | [Cancel]  [Submit for Review]                                  ||
| +--------------------------------------------------------------+|
+------------------------------------------------------------------+
```

#### PI Review Panel (shown to PI when status is "needs-review")

```
+------------------------------------------------------------------+
| Status: NEEDS REVIEW                                             |
| Submitted by: Alice on Mar 15, 2026 at 3:15 PM                  |
| Note: "All 5 trials completed. Results look consistent."        |
|                                                                  |
| PI Review Actions:                                               |
| +--------------------------------------------------------------+|
| | [Approve & Complete]                                          ||
| |   This experiment meets lab standards.                        ||
| |                                                                ||
| | [Return for Revision]                                         ||
| |   Reason: [                                              ]    ||
| |   (required)                                                  ||
| +--------------------------------------------------------------+|
+------------------------------------------------------------------+
```

#### PI Review Badge on Experiment List

```
+------------------------------------------------------------------+
| Experiments                    [Needs Review: 3]  [+ New]        |
+------------------------------------------------------------------+
| [!] GCaMP7f optostim batch 3          Alice    NEEDS REVIEW     |
|     optogenetics | Mar 15 | 5M 5F     [Review]                  |
|                                                                  |
| [!] VR closed-loop #7                 Bob      NEEDS REVIEW     |
|     vr | Mar 14 | 3M 3F               [Review]                  |
|                                                                  |
| [*] 2P imaging run #12                Alice    COMPLETE          |
|     2p | Mar 13 | 2M 2F               Approved by Dr. Kampf     |
|                                                                  |
| [ ] Behavior baseline #1              Charlie  IN PROGRESS       |
|     behavior | Mar 12 | 10M 10F                                 |
+------------------------------------------------------------------+
```

The `[Needs Review: 3]` badge in the header is visible to the PI at all times. Clicking it filters the list to show only experiments awaiting review.

### 3.5 Locking Behavior

| Status | Editable by Owner? | Editable by PI? | Editable by Others? |
|--------|-------------------|-----------------|---------------------|
| `planned` | Yes | Yes | No |
| `in-progress` | Yes | Yes | Collaborators only |
| `needs-review` | No (locked) | Comments only | No |
| `complete` | No (locked) | Reopen only | No |
| `abandoned` | No (locked) | Resurrect only | No |

When an experiment is locked, all form fields show as read-only with a subtle gray overlay. A lock icon and explanation text appear at the top:

```
+--------------------------------------------------------------+
| [lock] This experiment is locked (status: Complete).          |
|        Approved by Dr. Kampf on Mar 16, 2026.                |
|        Only the PI can reopen this experiment for editing.    |
+--------------------------------------------------------------+
```

---

## 4. Commenting System Design

### 4.1 Research: How Notion, Figma, and Benchling Handle Comments

**Notion's commenting model:**
- Page-level comments and inline (block-level/text-level) comments
- By default, page comments appear to the right of the corresponding text
- Threaded replies with a "more comments" fold for long threads
- @mentions trigger notifications
- Any user with "Can edit" permission can resolve a comment thread
- A Comments Sidebar at the top of each page shows all open/resolved comments

Source: [Notion Comments & Discussions](https://www.notion.com/help/guides/comments-and-discussions), [Notion Comments, Mentions & Reactions](https://www.notion.com/help/comments-mentions-and-reminders)

**Figma's commenting model:**
- Comments are **pinned to specific elements** on the canvas
- Multiple nearby comments cluster together with hover-to-preview
- Threaded replies with @mentions and emoji reactions
- Resolved comments remain archived (canvas stays clean, history preserved)
- Comments include a visual pin indicator on the design

Source: [Figma: View and Manage Comments](https://help.figma.com/hc/en-us/articles/360041547593-View-and-manage-comments), [Figma: Guide to Comments](https://help.figma.com/hc/en-us/articles/360039825314-Guide-to-comments-in-Figma)

**Benchling's commenting model:**
- @mentioning tags other organization members in notebook entries
- Mentioned collaborators receive an email notification
- When performing @mentions, entities surface based on name and relevance
- Comments appear in the recipient's Benchling inbox/activity feed

Source: [Benchling Tips and Tricks](https://www.benchling.com/blog/tips-and-tricks-for-the-benchling-notebook)

### 4.2 Design Decision: Section-Anchored Comments

Flobratory experiments have clear sections (protocol, notes, source, results, etc.). The commenting model should anchor comments to these sections, similar to how Figma pins comments to design elements, but adapted for a form-based UI.

Each experiment section header gets a small comment icon with a count:

```
+------------------------------------------------------------------+
| Protocol                                    [comment icon] (2)   |
+------------------------------------------------------------------+
| Step 1: Feed flies ATR 48h prior to experiment                   |
| Step 2: Mount fly on holder with UV glue                         |
| Step 3: ...                                                      |
+------------------------------------------------------------------+
```

Clicking the comment icon or hovering on it shows the comments for that section in a slide-out panel:

```
                                          +----------------------------+
Protocol                  [comment] (2)   | Comments: Protocol         |
+----------------------------+            +----------------------------+
| Step 1: Feed flies ATR ... |            | Alice - Mar 15, 2:30 PM   |
| Step 2: Mount fly on ...   |            | The ATR concentration      |
| Step 3: ...                |            | should be 1mM not 0.5mM.  |
+----------------------------+            | @Bob please confirm.       |
                                          |   [Reply] [Resolve]        |
                                          |                            |
                                          |   Bob - Mar 15, 3:15 PM   |
                                          |   Confirmed, 1mM is       |
                                          |   correct for GCaMP7f.    |
                                          |                            |
                                          | [Resolved] Alice - Mar 14 |
                                          | Need to order more ATR.   |
                                          |                            |
                                          | +------------------------+|
                                          | | Add a comment...       ||
                                          | | [@] [Attach]  [Send]   ||
                                          | +------------------------+|
                                          +----------------------------+
```

Additionally, a global "All Comments" view is accessible from the experiment header, showing all comments across all sections sorted chronologically.

### 4.3 Comment Data Model

```javascript
// Comments stored as JSONB array on the experiment row
// Field: comments jsonb DEFAULT '[]'::jsonb

// Single comment object:
{
  id: "uuid-v4",
  user: "Alice",
  timestamp: "2026-03-15T14:30:00.000Z",
  text: "The ATR concentration should be 1mM not 0.5mM. @Bob please confirm.",

  // Threading
  parentId: null,           // null = top-level comment. String = reply to that comment ID.

  // Section anchoring
  section: "protocol",      // Which experiment section this comment relates to.
                            // Enum: "general" | "protocol" | "notes" | "source" | "antibodies"
                            //       | "stainProtocol" | "zStack" | "summaryPlots"
                            //       | "rawData" | "flocroscope" | "tags"

  // Metadata
  mentions: ["Bob"],        // Extracted @mentions for notification dispatch
  resolved: false,          // Can be marked as resolved
  resolvedBy: null,         // Who resolved it
  resolvedAt: null,         // When it was resolved
  editedAt: null,           // Timestamp if comment was edited (null = never edited)
  deleted: false,           // Soft delete (preserve in audit trail, hide in UI)
}
```

### 4.4 @Mention Implementation

When the user types `@` in the comment input, show a dropdown of lab members:

```javascript
function MentionDropdown({ users, onSelect, filterText }) {
  const filtered = users.filter(u =>
    u.name.toLowerCase().includes(filterText.toLowerCase())
  );

  return (
    <div className="absolute bg-white shadow-lg rounded-lg border p-1 z-50">
      {filtered.map(user => (
        <button
          key={user.name}
          onClick={() => onSelect(user.name)}
          className="block w-full text-left px-3 py-2 hover:bg-violet-50 rounded"
        >
          <span className="font-medium">{user.name}</span>
          <span className="text-gray-400 ml-2 text-sm">{user.role}</span>
        </button>
      ))}
    </div>
  );
}

// Extract mentions from comment text
function extractMentions(text, userNames) {
  const mentions = [];
  userNames.forEach(name => {
    if (text.includes(`@${name}`)) {
      mentions.push(name);
    }
  });
  return mentions;
}
```

### 4.5 Comment Operations

| Operation | Who Can Do It | Audit Trail? |
|-----------|--------------|-------------|
| Add comment | Any user | Logged in editHistory as changeType: "comment" |
| Reply to comment | Any user | Logged |
| Edit own comment | Comment author (within 24h) | editedAt timestamp updated |
| Delete own comment | Comment author (within 24h) | Soft delete (deleted: true) |
| Resolve comment | Owner, PI, or comment author | resolvedBy + resolvedAt set |
| Unresolve comment | Owner, PI, or comment author | resolvedBy/At cleared |
| Delete any comment | PI only | Soft delete |

### 4.6 Scaling Considerations

For a small lab with 3-5 people, comments as a JSONB array on the experiment row is fine. Typical experiments will accumulate 5-20 comments over their lifetime. If a single experiment ever exceeds 200 comments (extremely unlikely in this context), the UI should paginate and only load the most recent 50, with a "Load older comments" button.

If the lab grows or commenting becomes heavy, migrate to a separate `experiment_comments` table:

```sql
CREATE TABLE experiment_comments (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  experiment_id text NOT NULL REFERENCES experiments(id) ON DELETE CASCADE,
  user_name text NOT NULL,
  text text NOT NULL,
  parent_id uuid REFERENCES experiment_comments(id),
  section text DEFAULT 'general',
  mentions jsonb DEFAULT '[]',
  resolved boolean DEFAULT false,
  resolved_by text,
  resolved_at timestamptz,
  edited_at timestamptz,
  deleted boolean DEFAULT false,
  created_at timestamptz DEFAULT now()
);
```

This migration can happen transparently by writing a one-time migration script that moves existing JSONB comments to the new table.

---

## 5. User Roles and Permissions Model

### 5.1 Benchling's Permission Model (Reference)

Benchling uses a layered permission system:

- **Tenant-wide permissions**: Global admin settings
- **Organization permissions**: All admins of an organization get admin access to its projects
- **Project-level permissions**: Owner + Read/Write collaborators. Projects are the foundation of access control.
- **Folder-level permissions**: Inherit from parent project but can be more permissive (never less). "Apply the least permissive access policies to projects and grant additional access to their contained folders as needed."
- **Most permissive wins**: If a user belongs to multiple groups with different permissions, Benchling applies the most permissive access.

Source: [Benchling Permissions Overview](https://help.benchling.com/hc/en-us/articles/9684210957581-Permissions-overview), [Benchling Folder Collaborators](https://help.benchling.com/hc/en-us/articles/21790128550029-Managing-folder-collaborators-and-access), [Benchling Data Sharing](https://help.benchling.com/hc/en-us/articles/39943855017229-Share-data-in-Benchling)

This is far too complex for a 3-5 person lab. Flobratory needs a flat, simple model.

### 5.2 Recommended Three-Tier Model

| Role | Intended For | Core Abilities |
|------|-------------|----------------|
| **PI** | Lab director (1 person) | Everything + review/approve + manage templates + delete any experiment + reopen completed experiments |
| **Researcher** | Lab members (2-4 people) | Create + edit own experiments + comment anywhere + submit for review + create templates |
| **Viewer** | Rotation students, collaborators | View all experiments + add comments (no editing) |

### 5.3 Implementation: Permission System

```javascript
// Permission definitions
const ROLE_PERMISSIONS = {
  pi: {
    experiments: {
      create: true,
      editOwn: true,
      editAny: true,
      deleteOwn: true,
      deleteAny: true,
      submitForReview: true,
      approve: true,
      returnForRevision: true,
      reopen: true,
      changeOwner: true,
    },
    comments: {
      create: true,
      editOwn: true,
      deleteOwn: true,
      deleteAny: true,
      resolve: true,
    },
    templates: {
      create: true,
      edit: true,
      delete: true,
    },
    admin: {
      manageUsers: true,
      importExport: true,
      viewAuditLog: true,
      manageSettings: true,
    },
  },
  researcher: {
    experiments: {
      create: true,
      editOwn: true,
      editAny: false,
      deleteOwn: true,
      deleteAny: false,
      submitForReview: true,
      approve: false,
      returnForRevision: false,
      reopen: false,
      changeOwner: false,
    },
    comments: {
      create: true,
      editOwn: true,
      deleteOwn: true,
      deleteAny: false,
      resolve: true,  // Can resolve comments on own experiments
    },
    templates: {
      create: true,
      edit: false,    // Can only edit templates they created
      delete: false,
    },
    admin: {
      manageUsers: false,
      importExport: true,  // Can export own data
      viewAuditLog: false, // Can see own experiment history
      manageSettings: false,
    },
  },
  viewer: {
    experiments: {
      create: false,
      editOwn: false,
      editAny: false,
      deleteOwn: false,
      deleteAny: false,
      submitForReview: false,
      approve: false,
      returnForRevision: false,
      reopen: false,
      changeOwner: false,
    },
    comments: {
      create: true,
      editOwn: true,
      deleteOwn: true,
      deleteAny: false,
      resolve: false,
    },
    templates: {
      create: false,
      edit: false,
      delete: false,
    },
    admin: {
      manageUsers: false,
      importExport: false,
      viewAuditLog: false,
      manageSettings: false,
    },
  },
};

// Permission check function
function hasPermission(user, category, action, context = {}) {
  const rolePerms = ROLE_PERMISSIONS[user.role];
  if (!rolePerms) return false;

  const categoryPerms = rolePerms[category];
  if (!categoryPerms) return false;

  // Direct permission check
  if (categoryPerms[action] === true) return true;
  if (categoryPerms[action] === false) return false;

  // Special cases
  if (action === 'editOwn' && context.experiment) {
    return context.experiment.owner === user.name && categoryPerms.editOwn;
  }

  return false;
}

// Convenience wrappers
function canEditExperiment(user, experiment) {
  if (user.role === 'pi') return true;
  if (experiment.owner === user.name) return hasPermission(user, 'experiments', 'editOwn');
  return false;
}

function canDeleteExperiment(user, experiment) {
  if (user.role === 'pi') return true;
  if (experiment.owner === user.name) return hasPermission(user, 'experiments', 'deleteOwn');
  return false;
}
```

### 5.4 User List Storage

The user list is stored in localStorage and optionally synced to Supabase, matching the same pattern as Flomington:

```javascript
const DEFAULT_USERS = [
  { name: 'Dr. Kampf', role: 'pi', color: '#8b5cf6' },
  { name: 'Alice', role: 'researcher', color: '#06b6d4' },
  { name: 'Bob', role: 'researcher', color: '#f59e0b' },
  { name: 'Charlie', role: 'researcher', color: '#10b981' },
];

// User management (PI only)
// Stored in localStorage key: 'flobratory-users'
// Synced to Supabase 'app_config' table as a JSON blob
```

### 5.5 Supabase RLS: The No-Auth Tradeoff

Flobratory does not use Supabase Auth. Users are selected from a dropdown, and the app is protected by a StatiCrypt shared password. This means:

- RLS policies **cannot** use `auth.uid()` because there is no authenticated session
- All Supabase queries use the `anon` key
- Permission enforcement happens **entirely in the application layer** (React components)

This is a known security tradeoff. It means a technically sophisticated user could bypass permissions by directly calling the Supabase API with the anon key. For a small trust-based academic lab with a shared password, this is acceptable.

**If Supabase Auth is ever adopted**, the migration path is:
1. Create Supabase Auth users for each lab member
2. Add a `user_id` column to experiments (or map `owner` to auth users)
3. Add RLS policies:

```sql
-- Example: Only owner or PI can edit
CREATE POLICY "experiment_edit" ON experiments
  FOR UPDATE USING (
    auth.uid() = owner_user_id
    OR exists(
      SELECT 1 FROM user_roles
      WHERE user_id = auth.uid() AND role = 'pi'
    )
  );
```

Source: [Supabase RLS Docs](https://supabase.com/docs/guides/database/postgres/row-level-security), [Supabase RBAC](https://supabase.com/docs/guides/database/postgres/custom-claims-and-role-based-access-control-rbac)

---

## 6. Notification Patterns

### 6.1 The No-Server Challenge

Flobratory has no backend server (only Supabase). This creates a fundamental challenge for notifications: when Alice @mentions Bob in a comment, how does Bob find out? The options range from simple (in-app only) to complex (email via Edge Functions).

### 6.2 Phase 1: Supabase Broadcast for Live Notifications

Supabase Broadcast sends low-latency messages between connected clients **without database persistence**. This is perfect for notifications when both users are online:

```javascript
// === Notification sender (when Alice @mentions Bob) ===
async function sendNotification(supabase, notification) {
  const channel = supabase.channel('lab-notifications');
  await channel.subscribe();

  await channel.send({
    type: 'broadcast',
    event: 'notification',
    payload: notification,
  });
}

// Usage:
sendNotification(supabase, {
  type: 'mention',
  recipient: 'Bob',
  fromUser: 'Alice',
  experimentId: 'abc-123',
  experimentTitle: 'GCaMP7f optostim batch 3',
  message: 'Alice mentioned you in a comment on "GCaMP7f optostim batch 3"',
  timestamp: new Date().toISOString(),
  link: '?experiment=abc-123',
});


// === Notification receiver (in Bob's browser) ===
function useNotifications(supabase, currentUser) {
  const [notifications, setNotifications] = React.useState(() => {
    // Load persisted notifications from localStorage
    const stored = localStorage.getItem(`flobratory-notifications-${currentUser.name}`);
    return stored ? JSON.parse(stored) : [];
  });

  React.useEffect(() => {
    const channel = supabase.channel('lab-notifications');

    channel.on('broadcast', { event: 'notification' }, ({ payload }) => {
      // Only process notifications intended for this user
      if (payload.recipient === currentUser.name) {
        const notif = { ...payload, id: crypto.randomUUID(), read: false };
        setNotifications(prev => {
          const updated = [notif, ...prev].slice(0, 50); // Keep last 50
          localStorage.setItem(
            `flobratory-notifications-${currentUser.name}`,
            JSON.stringify(updated)
          );
          return updated;
        });
      }
    });

    channel.subscribe();

    return () => channel.unsubscribe();
  }, [currentUser.name]);

  const markAsRead = (notifId) => {
    setNotifications(prev => {
      const updated = prev.map(n => n.id === notifId ? { ...n, read: true } : n);
      localStorage.setItem(
        `flobratory-notifications-${currentUser.name}`,
        JSON.stringify(updated)
      );
      return updated;
    });
  };

  const unreadCount = notifications.filter(n => !n.read).length;

  return { notifications, unreadCount, markAsRead };
}
```

Source: [Supabase Broadcast Docs](https://supabase.com/docs/guides/realtime/broadcast), [Supabase Broadcast Feature Page](https://supabase.com/features/realtime-broadcast)

**Limitation**: Broadcast messages are only delivered to currently connected clients. If Bob is not online when Alice @mentions him, he will not receive the notification.

### 6.3 Phase 2: Supabase Notifications Table for Persistent Notifications

To ensure Bob gets the notification next time he opens the app (even if he was offline when it was created):

```sql
CREATE TABLE notifications (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  recipient text NOT NULL,
  type text NOT NULL,  -- 'mention','review_request','review_complete','comment','status_change'
  experiment_id text REFERENCES experiments(id) ON DELETE CASCADE,
  experiment_title text,
  from_user text NOT NULL,
  message text NOT NULL,
  read boolean DEFAULT false,
  created_at timestamptz DEFAULT now()
);

-- Index for fast lookup of unread notifications per user
CREATE INDEX idx_notifications_recipient ON notifications(recipient, read, created_at DESC);

-- Auto-cleanup: delete read notifications older than 30 days
-- (Can be done via a Supabase cron job or application-level cleanup)
```

On app load, fetch unread notifications:

```javascript
async function loadNotifications(supabase, currentUser) {
  const { data } = await supabase
    .from('notifications')
    .select('*')
    .eq('recipient', currentUser.name)
    .eq('read', false)
    .order('created_at', { ascending: false })
    .limit(50);

  return data || [];
}
```

Subscribe to real-time inserts for live delivery:

```javascript
supabase
  .channel('user-notifications')
  .on(
    'postgres_changes',
    {
      event: 'INSERT',
      schema: 'public',
      table: 'notifications',
      filter: `recipient=eq.${currentUser.name}`,
    },
    (payload) => {
      addNotificationToState(payload.new);
      showToast(`New notification from ${payload.new.from_user}`);
    }
  )
  .subscribe();
```

Source: [Supabase Postgres Changes Docs](https://supabase.com/docs/guides/realtime/postgres-changes)

### 6.4 Phase 3: Email Notifications via Edge Functions

For critical events (PI review requests, experiment approvals), email notifications can be sent using Supabase Database Webhooks + Edge Functions + Resend:

```
[notifications table INSERT]
    |
    v
[Database Webhook]
    |
    v
[Supabase Edge Function]
    |
    v
[Resend API] ---> Email to recipient
```

The Edge Function:

```javascript
// supabase/functions/send-notification-email/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts';

serve(async (req) => {
  const payload = await req.json();
  const record = payload.record;

  // Only send emails for high-priority notification types
  const EMAIL_TYPES = ['review_request', 'review_complete'];
  if (!EMAIL_TYPES.includes(record.type)) {
    return new Response('Skipped', { status: 200 });
  }

  // Map user names to email addresses (stored in app config or hardcoded)
  const USER_EMAILS = {
    'Dr. Kampf': 'fk123@cam.ac.uk',
    'Alice': 'alice@cam.ac.uk',
    // ...
  };

  const email = USER_EMAILS[record.recipient];
  if (!email) return new Response('No email for user', { status: 200 });

  const res = await fetch('https://api.resend.com/emails', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${Deno.env.get('RESEND_API_KEY')}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      from: 'Flobratory <noreply@flobratory.lab>',
      to: [email],
      subject: `[Flobratory] ${record.message}`,
      html: `
        <p>${record.message}</p>
        <p><a href="https://fkaempf.github.io/flobratory?experiment=${record.experiment_id}">
          View experiment: ${record.experiment_title}
        </a></p>
      `,
    }),
  });

  return new Response('Sent', { status: 200 });
});
```

Source: [Supabase Database Webhooks](https://supabase.com/docs/guides/database/webhooks), [Supabase Edge Functions](https://supabase.com/docs/guides/functions), [Send Emails with Supabase Edge Functions (Bejamas)](https://bejamas.com/hub/guides/send-emails-supabase-edge-functions-database-triggers)

### 6.5 UI: Notification Bell

```
+------------------------------------------------------------------+
| Flobratory                          [bell (3)]  [Alice v]        |
+------------------------------------------------------------------+

Clicking the bell:

+------------------------------------------------------------------+
| Flobratory                          [bell (3)]  [Alice v]        |
+---------------------------+                                      |
| Notifications             |                                      |
+---------------------------+                                      |
| [*] Dr. Kampf returned    |                                      |
|     "Optostim #3" for     |                                      |
|     revision. 2h ago      |                                      |
|                           |                                      |
| [*] Bob mentioned you in  |                                      |
|     "VR exp #7". 4h ago   |                                      |
|                           |                                      |
| [*] Charlie commented on  |                                      |
|     "2P run #12". 1d ago  |                                      |
|                           |                                      |
| [ ] Bob created "Immunost |                                      |
|     ain #5". 2d ago       |                                      |
|                           |                                      |
| [Mark all as read]        |                                      |
+---------------------------+                                      |
```

The bell icon shows a red badge with the unread count. The dropdown is positioned top-right, matching common notification center patterns. Each notification is clickable and navigates to the relevant experiment. Unread notifications have a bold dot indicator `[*]`, read ones have `[ ]`.

Source: [React Notification Badges (MagicBell)](https://www.magicbell.com/blog/react-notification-badges), [PatternFly Notification Badge](https://www.patternfly.org/components/notification-badge/)

### 6.6 Notification Triggers Summary

| Event | Recipient(s) | Phase 1 (Broadcast) | Phase 2 (DB) | Phase 3 (Email) |
|-------|-------------|---------------------|-------------|----------------|
| @mention in comment | Mentioned user(s) | Yes | Yes | No |
| Comment on my experiment | Experiment owner | Yes | Yes | No |
| Submit for review | PI | Yes | Yes | **Yes** |
| PI approves experiment | Experiment owner | Yes | Yes | **Yes** |
| PI returns experiment | Experiment owner | Yes | Yes | **Yes** |
| Status change | Owner + PI | Yes | Yes | No |
| Experiment created (my stocks) | Stock owner in Flomington | No | Phase 2+ | No |

---

## 7. Conflict Resolution Strategy

### 7.1 How Real-World Systems Handle Conflicts

**Google Docs**: Uses Operational Transformation (OT) for character-level merging. All edits are three types: insert, delete, style. A central server transforms operations to maintain consistency. This produces seamless real-time collaboration but requires persistent WebSocket connections and a transform server.

Source: [How Google Docs Resolves Conflicts (Medium)](https://medium.com/@roopa.kushtagi/how-google-docs-resolves-conflicts-in-real-time-collaboration-at-scale-ad485eef8c3a), [Google Drive Blog: Conflict Resolution](https://drive.googleblog.com/2010/09/whats-different-about-new-google-docs_22.html)

**Optimistic Locking (database pattern)**: Each record has a version number. When updating, the application checks that the version number has not changed since it was read. If it has, the update is rejected and the user must resolve the conflict. This is the standard pattern for web applications with structured data.

Source: [Optimistic Locking Guide (SystemDesignSchool)](https://systemdesignschool.io/blog/optimistic-locking), [Optimistic Locking (Medium)](https://medium.com/@gaddamnaveen192/understanding-optimistic-locking-a-key-to-handling-data-conflicts-63c086b850d5)

**VS Code's three-way merge**: Shows the two divergent versions side by side with a merged result below. Users can select which changes to keep from each branch. This is the gold standard for merge conflict UX.

Source: [VS Code Three-Way Merge UX (GitHub Issue)](https://github.com/microsoft/vscode/issues/146091)

### 7.2 Flobratory's Strategy: Optimistic Locking with Field-Level Merge

Since Flobratory edits structured fields (not free-form documents), the conflict resolution can be much simpler than Google Docs:

1. **Each experiment has a `version` counter** (integer, incremented on every save)
2. **Before saving, check the remote version** against the local version
3. **If versions match**: Save normally, increment version
4. **If versions differ**: Compare field-by-field to detect true conflicts
5. **Different fields modified**: Auto-merge (no user intervention needed)
6. **Same field modified**: Show conflict resolution UI

#### Adding Version Field to Experiments

```sql
-- Add version column to experiments table
ALTER TABLE experiments ADD COLUMN version integer DEFAULT 1;
```

#### Complete Conflict Detection and Resolution

```javascript
async function saveExperiment(localExp, supabase, currentUser) {
  // Step 1: Fetch current remote state
  const { data: remoteExp, error } = await supabase
    .from('experiments')
    .select('*')
    .eq('id', localExp.id)
    .single();

  if (error) {
    // New experiment or network error -- save optimistically
    return performSave(localExp, supabase, currentUser);
  }

  // Step 2: Check version
  if (remoteExp.version === localExp.version) {
    // No conflict -- save normally
    return performSave(localExp, supabase, currentUser);
  }

  // Step 3: Version mismatch -- detect field-level conflicts
  const TRACKED_FIELDS = [
    'title', 'type', 'status', 'date', 'owner',
    'sourceType', 'sourceId', 'sourceName',
    'maleCount', 'femaleCount',
    'protocol', 'notes',
    'antibodies', 'stainProtocol',
    'rawDataPath', 'flocroscopeRef',
    'tags',
  ];

  const conflicts = [];
  const autoMerged = [];

  for (const field of TRACKED_FIELDS) {
    const localChanged = JSON.stringify(localExp[field]) !== JSON.stringify(localExp._snapshot[field]);
    const remoteChanged = JSON.stringify(remoteExp[field]) !== JSON.stringify(localExp._snapshot[field]);

    if (localChanged && remoteChanged) {
      // CONFLICT: Both modified the same field
      conflicts.push({
        field,
        localValue: localExp[field],
        remoteValue: remoteExp[field],
        baseValue: localExp._snapshot[field],
        remoteUser: remoteExp.updatedBy,
      });
    } else if (!localChanged && remoteChanged) {
      // Remote changed, local didn't -- accept remote
      autoMerged.push({ field, value: remoteExp[field], source: 'remote' });
    }
    // If local changed and remote didn't -- keep local (will be saved)
  }

  // Step 4: Apply auto-merged fields
  for (const merge of autoMerged) {
    localExp[merge.field] = merge.value;
  }

  // Step 5: Handle true conflicts
  if (conflicts.length > 0) {
    return showConflictDialog(conflicts, localExp, remoteExp, supabase, currentUser);
  }

  // Step 6: No true conflicts -- save merged result
  localExp.version = remoteExp.version; // Update to remote version before save
  return performSave(localExp, supabase, currentUser);
}

// Store a snapshot when experiment is loaded for later comparison
function loadExperiment(experiment) {
  experiment._snapshot = JSON.parse(JSON.stringify(experiment));
  return experiment;
}
```

#### Snapshot Pattern

When an experiment is loaded (from localStorage or Supabase), store a deep copy as `_snapshot`. This allows the conflict resolver to determine which fields the local user actually changed (comparing current vs snapshot) and which fields the remote user changed (comparing remote vs snapshot).

### 7.3 UI: Conflict Resolution Dialog

When true conflicts are detected (same field modified by two users), show a clear dialog:

```
+------------------------------------------------------------------+
| Conflict Detected                                            [X] |
+------------------------------------------------------------------+
|                                                                  |
| This experiment was modified by Bob while you were editing.      |
| 2 fields need your attention:                                    |
|                                                                  |
| +--------------------------------------------------------------+|
| | PROTOCOL (conflict)                                          ||
| |                                                              ||
| | Bob's version (saved 10 min ago):                            ||
| | "Step 1: Mount fly with UV glue. Wait 60s for curing."      ||
| |                                                              ||
| | Your version:                                                ||
| | "Step 1: Mount fly with UV glue. Wait 30s for curing."      ||
| |                                                              ||
| | ( ) Keep Bob's version                                       ||
| | (o) Keep my version                                          ||
| | ( ) Keep both (append mine below Bob's)                      ||
| +--------------------------------------------------------------+|
|                                                                  |
| +--------------------------------------------------------------+|
| | NOTES (conflict)                                             ||
| |                                                              ||
| | Bob's version: "Laser power was 15mW"                       ||
| | Your version: "Laser power was 12mW"                        ||
| |                                                              ||
| | (o) Keep Bob's version                                       ||
| | ( ) Keep my version                                          ||
| +--------------------------------------------------------------+|
|                                                                  |
| Auto-merged (no conflict):                                       |
| - Tags: accepted Bob's addition of "batch-3" tag                |
|                                                                  |
| [Cancel (discard my changes)]  [Save resolved version]          |
+------------------------------------------------------------------+
```

Design principles from the research:
- Show both versions clearly with labels indicating whose version is whose
- Default selection should be the remote version (safer, since it was already saved)
- Offer "keep both" for text fields where combining makes sense
- Show auto-merged fields for transparency
- The conflict dialog is modal -- the user must resolve before continuing

Source: [XWiki Merge Conflict Resolution UI](https://design.xwiki.org/xwiki/bin/view/Design/MergeConflictResolutionUI), [GitLab Merge Conflicts UX](https://gitlab.com/gitlab-org/gitlab/-/issues/329842)

---

## 8. Activity Feed Design

### 8.1 Research: Activity Feed Patterns

**GitHub's approach:**
- 15+ event types (commits, issues, PRs, comments, reviews)
- Events shown chronologically, newest first
- Dashboard feed includes up to 300 events from the past 30 days
- Uses ETag headers for efficient polling
- Events are typed: `PushEvent`, `IssueCommentEvent`, `PullRequestReviewEvent`, etc.

Source: [GitHub Events API](https://docs.github.com/en/rest/activity/events), [GitHub Dashboard Feed Refresh](https://github.blog/changelog/2025-09-04-the-dashboard-feed-page-gets-a-refreshed-faster-experience/)

**Event Sourcing pattern:**
- Store every state change as an immutable event
- Current state is derived by replaying events
- Events capture: event type, timestamp, aggregate ID, payload
- This naturally produces an activity feed as a byproduct

Source: [Event Sourcing Database Design Patterns (GeeksforGeeks)](https://www.geeksforgeeks.org/dbms/event-sourcing-database-design-patterns/), [Event Sourcing with PostgreSQL (Medium)](https://medium.com/@tobyhede/event-sourcing-with-postgresql-28c5e8f211a2)

**Activity Stream design pattern:**
- Actor (who) + Verb (what) + Object (on what) + Time (when)
- Example: "Alice updated the protocol on GCaMP7f optostim batch 3"
- Icons distinguish event types at a glance
- Filter and search capabilities for finding relevant events

Source: [Activity Stream Pattern (UI-Patterns)](https://ui-patterns.com/patterns/ActivityStream), [Activity Feed Design Guide (GetStream)](https://getstream.io/blog/activity-feed-design/)

### 8.2 Flobratory Activity Feed: Two Levels

#### Level 1: Experiment-Level Timeline (in experiment detail view)

Already covered in Section 2.8 above. This is the `editHistory` JSONB array rendered as a chronological timeline within each experiment.

#### Level 2: Global Lab Dashboard (on experiment list home screen)

A "Recent Activity" panel on the home screen showing lab-wide activity across all experiments. This is generated by aggregating `editHistory` from all experiments -- no separate activity table needed.

```
+------------------------------------------------------------------+
| Experiments                                                      |
+------------------------------------------------------------------+
| [Recent Activity]  [My Experiments]  [All Experiments]           |
+------------------------------------------------------------------+
|                                                                  |
| TODAY                                                            |
|                                                                  |
| [status] Bob submitted "Optostim batch 5"          2:30 PM      |
|          for PI review                                           |
|                                                                  |
| [edit]   Alice updated protocol on                 11:00 AM     |
|          "2P imaging run #13"                                    |
|                                                                  |
| [comment] Charlie commented on                     10:15 AM     |
|           "Immunostain sample 4":                                |
|           "Secondary Ab looks off..."                            |
|                                                                  |
| YESTERDAY                                                        |
|                                                                  |
| [review] Dr. Kampf approved "VR exp #3"            4:30 PM      |
|                                                                  |
| [new]    Alice created "2P imaging run #13"        2:00 PM      |
|                                                                  |
| [status] Bob changed "Behavior baseline #1"        9:00 AM      |
|          status to in-progress                                   |
|                                                                  |
| Filter: [All types v] [All users v] [Last 7 days v]             |
+------------------------------------------------------------------+
```

#### Event Type Icons and Colors

| Event Type | Icon | Color | Example |
|-----------|------|-------|---------|
| `create` | + circle | Green | "Alice created experiment" |
| `update` | Pencil | Blue | "Bob updated protocol" |
| `status_change` | Arrow | Amber | "Changed status to in-progress" |
| `review` (approve) | Checkmark | Green | "Dr. Kampf approved" |
| `review` (return) | Return arrow | Red | "Dr. Kampf returned for revision" |
| `comment` | Speech bubble | Purple | "Charlie commented" |
| `lock` | Lock | Gray | "Experiment locked" |

### 8.3 Implementation: Aggregating Activity

```javascript
function buildGlobalActivityFeed(experiments, options = {}) {
  const {
    limit = 30,
    userFilter = null,
    typeFilter = null,
    daysBack = 7,
  } = options;

  const cutoff = new Date();
  cutoff.setDate(cutoff.getDate() - daysBack);

  const allEvents = experiments.flatMap(exp =>
    (exp.editHistory || []).map(entry => ({
      ...entry,
      experimentId: exp.id,
      experimentTitle: exp.title,
      experimentType: exp.type,
      experimentOwner: exp.owner,
    }))
  );

  let filtered = allEvents.filter(e => new Date(e.timestamp) > cutoff);

  if (userFilter) {
    filtered = filtered.filter(e => e.user === userFilter);
  }

  if (typeFilter) {
    filtered = filtered.filter(e => e.changeType === typeFilter);
  }

  // Sort newest first
  filtered.sort((a, b) => new Date(b.timestamp) - new Date(a.timestamp));

  // Deduplicate: If the same user made multiple field edits within 1 minute on
  // the same experiment, group them into a single "Updated X fields" entry
  const grouped = groupNearbyEdits(filtered, 60 * 1000);

  return grouped.slice(0, limit);
}

function groupNearbyEdits(events, windowMs) {
  const groups = [];
  let currentGroup = null;

  for (const event of events) {
    if (
      currentGroup &&
      currentGroup.user === event.user &&
      currentGroup.experimentId === event.experimentId &&
      currentGroup.changeType === 'update' &&
      event.changeType === 'update' &&
      Math.abs(new Date(currentGroup.timestamp) - new Date(event.timestamp)) < windowMs
    ) {
      // Merge into current group
      currentGroup.fields = currentGroup.fields || [currentGroup.field];
      currentGroup.fields.push(event.field);
      currentGroup.summary = `Updated ${currentGroup.fields.length} fields`;
    } else {
      if (currentGroup) groups.push(currentGroup);
      currentGroup = { ...event };
    }
  }

  if (currentGroup) groups.push(currentGroup);
  return groups;
}
```

### 8.4 Performance: Avoiding Full Scan

Building the global feed by scanning all experiments' `editHistory` arrays is fine for a small lab (50-200 experiments). If performance becomes a concern:

1. Maintain a `lastActivity` JSONB field on each experiment containing only the most recent editHistory entry -- this allows sorting experiments by latest activity without parsing full history
2. Use the `audit_log` table (Section 2.6) for efficient cross-experiment queries with proper indexing

---

## 9. Lab Notebook Compliance Considerations

### 9.1 What a UK Academic Drosophila Lab Actually Needs

Based on research into UKRI/EPSRC requirements and academic lab practices:

**EPSRC Data Management Requirements:**
- All research data supporting published findings must be made as freely and openly as possible within 12 months of publication
- Publications must include a statement describing how to access underlying research data
- Research data must be securely preserved for **at least 10 years**
- Data should be cited with persistent links (DOIs)
- Project-specific data management plans should exist for all data

Source: [EPSRC Policy Framework](https://www.ukri.org/who-we-are/epsrc/our-policies-and-standards/policy-framework-on-research-data/), [UKRI Best Practice Guidance](https://www.ukri.org/wp-content/uploads/2020/10/UKRI-020920-GuidanceBestPracticeManagementResearchData.pdf)

**What a Drosophila neuroscience lab records for experiments:**

Based on published protocols for two-photon calcium imaging and optogenetics in Drosophila:

- **Fly information**: Genotype, age, sex, rearing conditions (temperature, light cycle, food), ATR feeding duration for optogenetics
- **Preparation**: Mounting method, dissection steps, buffer composition
- **Imaging parameters**: Laser wavelength, power at sample, PMT settings, pixel dwell time, frame rate, z-step size
- **Stimulus parameters**: LED wavelength/intensity for optogenetics, visual stimulus parameters for VR, arena specifications for behavior
- **Environmental conditions**: Room temperature, humidity
- **Data paths**: Where raw data is stored, analysis pipeline used
- **Results summary**: ROIs selected, delta-F/F traces, statistical analysis

Source: [Protocol for In Vivo Two-Photon Calcium Imaging (STAR Protocols)](https://www.sciencedirect.com/science/article/pii/S2666166725006008), [Functional Imaging and Optogenetics in Drosophila (FlyBook)](https://pmc.ncbi.nlm.nih.gov/articles/PMC5887132/)

**PI Oversight Patterns:**
- PIs typically review lab notebooks during weekly lab meetings or one-on-one meetings
- In many academic institutions, lab notebooks are considered property of the institution, not the researcher
- The Drosophila Interest Group at NIH meets quarterly with research presentations where methodology and data analyses are discussed

Source: [NIH Drosophila Interest Group](https://oir.nih.gov/sigs/drosophila-interest-group)

### 9.2 Neuroscience Metadata Standards

The Brain Imaging Data Structure (BIDS) is the standard for organizing neuroimaging data. While BIDS was designed for human brain imaging (MRI), its principles are applicable to Drosophila calcium imaging:

- **File naming conventions**: Consistent naming with key-value pairs
- **JSON sidecars**: Metadata stored alongside data files
- **Standardized directory structure**: Organized by subject/session
- **Machine-readable metadata**: Enables automated processing pipelines

Source: [BIDS Standard](https://bids.neuroimaging.io/standards/index.html), [BIDS Paper (Nature Scientific Data)](https://www.nature.com/articles/sdata201644)

**Flobratory implication**: The `rawDataPath` field should encourage (but not enforce) a consistent naming convention:

```
//lmb-server/data/<user>/<date>/<experiment-type>/<experiment-id>/
```

And the JSON export should include enough metadata to serve as a BIDS-like sidecar for the raw data.

### 9.3 Compliance Summary Table

| Requirement | Source | Flobratory Support | Priority |
|-------------|--------|-------------------|----------|
| Data preserved 10+ years | EPSRC | JSON export + Supabase backup | **Must have** |
| Attributable records | ALCOA+ | User + timestamp on every edit | **Must have** |
| Contemporaneous recording | ALCOA+ | Auto-generated timestamps | **Must have** |
| Data access statement in publications | EPSRC | Export includes data paths and metadata | **Must have** |
| PI review of records | Academic practice | Review workflow (Section 3) | **Should have** |
| Field-level audit trail | ALCOA+ / best practice | editHistory with old/new values | **Should have** |
| Experiment locking | eLabFTW pattern | Lock on completion/review | **Should have** |
| Version history viewable in UI | eLabFTW pattern | Edit History timeline | **Should have** |
| Trusted timestamping | GLP / 21 CFR Part 11 | NOT NEEDED (academic) | Not needed |
| Electronic signatures | 21 CFR Part 11 | NOT NEEDED (no auth system) | Not needed |
| System validation (IQ/OQ/PQ) | GxP | NOT NEEDED (academic) | Not needed |
| Data in open repository | EPSRC | JSON export enables deposit | Nice to have |

### 9.4 Export Format for Compliance

The JSON export should produce a self-contained file that can be deposited in a university data repository:

```javascript
{
  "exportVersion": "1.0",
  "exportDate": "2026-03-15T10:00:00Z",
  "exportedBy": "Alice",
  "application": "Flobratory v1.0",
  "lab": "Kampf Lab, MRC LMB, Cambridge",

  "experiments": [
    {
      "id": "abc-123",
      "title": "GCaMP7f x elav optostim batch 3",
      "type": "optogenetics",
      "status": "complete",
      "date": "2026-03-10",
      "owner": "Alice",
      "createdAt": "2026-03-09T14:00:00Z",

      "source": {
        "type": "cross",
        "id": "cross-456",
        "name": "GCaMP7f x elav-GAL4",
        "flomingtonLink": "https://fkaempf.github.io/flomington?cross=cross-456"
      },

      "flyCount": { "male": 5, "female": 5 },

      "protocol": "Step 1: Feed flies ATR (1mM) 48h prior...",
      "notes": "Trial 3 showed weak signal...",

      "rawDataPath": "//lmb-server/data/alice/2026-03-10/optostim/abc-123/",

      "tags": ["optogenetics", "GCaMP7f", "batch-3"],

      "reviewedBy": "Dr. Kampf",
      "reviewedAt": "2026-03-12T16:00:00Z",

      "editHistory": [ /* full history */ ],
      "comments": [ /* all comments */ ],

      "templateSource": {
        "id": "template-789",
        "name": "GCaMP Optogenetic Stimulation",
        "version": 2
      }
    }
  ],

  "templates": [ /* all templates */ ],
  "tags": [ /* tag library */ ]
}
```

---

## 10. SOP/Template Management for the Lab

### 10.1 How ELN Platforms Handle Templates

**Benchling:**
- Notebook templates are pre-formatted entries configured by admins
- Sub-templates enable reusable content blocks (headers, safety reminders, shared tables)
- Template Collections organize templates into groups
- Scientists have created over 1 million experiment records in Benchling -- more than half from templates
- 100,000+ templates are active, with 3,000 added monthly

Source: [Benchling Templates Configuration](https://help.benchling.com/hc/en-us/articles/39939099777933-Configure-Notebook-templates-and-Template-Collections), [Benchling Template Best Practices](https://community.benchling.com/benchling-best-practice-guides-14/best-practice-guide-templates-91), [Benchling Blog: Template Capabilities](https://www.benchling.com/blog/create-structured-rd-processes-w-new-template-capabilities)

**eLabFTW:**
- Experiment templates with insert functionality
- Version control of records with adjustable granularity
- Overwriting a file marks the previous version as "Archived"

Source: [eLabFTW Documentation](https://doc.elabftw.net/), [eLabFTW User Guide](https://doc.elabftw.net/user-guide.html)

**SciNote + protocols.io integration:**
- Protocol repository serves as a centralized digital library
- Integration with protocols.io for importing public protocols
- Standardizes protocol execution across multiple labs
- Simplifies onboarding of graduate students and postdocs

Source: [SciNote Protocol & SOP Management](https://www.scinote.net/product/protocol-sop-management/), [SciNote + protocols.io Integration](https://www.scinote.net/blog/protocols-io-integration/)

### 10.2 Template Data Model

```sql
CREATE TABLE experiment_templates (
  id text PRIMARY KEY DEFAULT gen_random_uuid()::text,
  name text NOT NULL,                    -- "Standard 2P Calcium Imaging Protocol"
  type text NOT NULL,                    -- Matches experiment type enum
  description text,                      -- Brief description of when to use this template
  protocol text,                         -- Pre-filled protocol steps
  default_tags jsonb DEFAULT '[]',       -- Tags to auto-apply
  antibodies jsonb DEFAULT '[]',         -- Pre-filled antibody list (immunostain templates)
  default_fields jsonb DEFAULT '{}',     -- Other pre-filled field values as key-value pairs
  created_by text NOT NULL,
  updated_at timestamptz DEFAULT now(),
  updated_by text,
  version integer DEFAULT 1,
  is_active boolean DEFAULT true,        -- Soft delete / archive
  usage_count integer DEFAULT 0,         -- How many experiments created from this template
  created_at timestamptz DEFAULT now()
);

-- Index for type-based filtering
CREATE INDEX idx_templates_type ON experiment_templates(type, is_active);
```

### 10.3 Template Versioning

When a template is updated, the version increments. Experiments record which version they were instantiated from:

```javascript
async function updateTemplate(template, changes, currentUser, supabase) {
  // Increment version
  template.version += 1;
  template.updatedAt = new Date().toISOString();
  template.updatedBy = currentUser.name;

  // Apply changes
  Object.assign(template, changes);

  // Save to Supabase
  const { data, error } = await supabase
    .from('experiment_templates')
    .update(toSnake(template))
    .eq('id', template.id);

  return { data, error };
}

// When creating an experiment from a template
function createFromTemplate(template, currentUser) {
  return {
    id: crypto.randomUUID(),
    title: '',  // User fills in
    type: template.type,
    status: 'planned',
    date: new Date().toISOString().split('T')[0],
    owner: currentUser.name,
    protocol: template.protocol,
    tags: [...template.defaultTags],
    antibodies: template.antibodies ? [...template.antibodies] : [],
    templateId: template.id,
    templateVersion: template.version,
    createdAt: new Date().toISOString(),
    editHistory: [{
      id: crypto.randomUUID(),
      user: currentUser.name,
      timestamp: new Date().toISOString(),
      field: '_experiment',
      fieldLabel: 'Experiment',
      oldValue: null,
      newValue: null,
      changeType: 'create',
      summary: `Created from template "${template.name}" (v${template.version})`,
    }],
    comments: [],
    version: 1,
  };
}
```

### 10.4 "Save as Template" Flow

Any experiment can be converted into a template:

```
+------------------------------------------------------------------+
| Experiment: GCaMP7f optostim batch 3                     [...]   |
+------------------------------------------------------------------+
| [...] menu:                                                      |
| +---------------------------+                                    |
| | Save as Template          |                                    |
| | Duplicate Experiment      |                                    |
| | Export as JSON             |                                    |
| | Delete Experiment          |                                    |
| +---------------------------+                                    |
+------------------------------------------------------------------+

After clicking "Save as Template":

+------------------------------------------------------------------+
| Save Experiment as Template                                  [X] |
+------------------------------------------------------------------+
|                                                                  |
| Template Name: [GCaMP Optogenetic Stimulation Protocol    ]      |
|                                                                  |
| Description:   [Standard protocol for CsChrimson/GCaMP   ]      |
|                [optogenetic stimulation experiments.       ]      |
|                                                                  |
| Fields to include:                                               |
| [x] Protocol steps                                               |
| [x] Tags (optogenetics, GCaMP7f)                                |
| [ ] Antibodies (none)                                            |
| [x] Experiment type (optogenetics)                               |
| [ ] Source (will vary per experiment)                            |
| [ ] Fly counts (will vary per experiment)                        |
| [ ] Notes (specific to this experiment)                         |
|                                                                  |
| [Cancel]  [Save Template]                                        |
+------------------------------------------------------------------+
```

The user can choose which fields to include in the template. Source, fly counts, and notes are unchecked by default because they vary per experiment. Protocol and tags are checked by default because they represent reusable content.

### 10.5 Template Library UI

```
+------------------------------------------------------------------+
| Experiments | Templates | Settings                               |
+------------------------------------------------------------------+
| Protocol Library                              [+ New Template]   |
+------------------------------------------------------------------+
|                                                                  |
| Filter: [All types v]  Search: [                    ]            |
|                                                                  |
| +--------------------------------------------------------------+|
| | Standard 2P Calcium Imaging                         v2       ||
| | Type: 2p | Created by: Dr. Kampf | Used: 12 times           ||
| | "Fly prep, craniotomy, PMT settings, laser power..."         ||
| | [Use this template]  [Edit]  [View history]                  ||
| +--------------------------------------------------------------+|
|                                                                  |
| +--------------------------------------------------------------+|
| | GCaMP Optogenetic Stimulation                       v3       ||
| | Type: optogenetics | Created by: Alice | Used: 8 times      ||
| | "ATR feeding (48h prior), LED wavelength/intensity..."       ||
| | [Use this template]  [Edit]  [View history]                  ||
| +--------------------------------------------------------------+|
|                                                                  |
| +--------------------------------------------------------------+|
| | Whole-Brain Immunostain                             v1       ||
| | Type: immunostain | Created by: Bob | Used: 5 times         ||
| | "4% PFA fixation, PBST washes, Ab incubation..."            ||
| | [Use this template]  [Edit]  [View history]                  ||
| +--------------------------------------------------------------+|
|                                                                  |
+------------------------------------------------------------------+
```

### 10.6 Default Templates for the Lab

These should be pre-loaded with demo data and refined by the lab over time:

| Template | Type | Protocol Outline |
|----------|------|-----------------|
| Standard 2P Calcium Imaging | `2p` | Fly prep (age, genotype verification) -> Mounting on holder (UV glue, 30s cure) -> Craniotomy (saline bath, fine forceps) -> Laser alignment (920nm, measure power at sample) -> PMT settings -> ROI selection -> Acquisition (frame rate, duration) -> Data save path |
| GCaMP Optogenetic Stimulation | `optogenetics` | ATR feeding schedule (1mM, 48h) -> Control group (no ATR) -> Mounting -> LED calibration (wavelength, intensity at fly) -> Stimulus protocol (pulse duration, inter-pulse interval, number of trials) -> Simultaneous 2P imaging -> Data save path |
| Whole-Brain Immunostain | `immunostain` | Dissection (PBS, fine forceps) -> Fixation (4% PFA, 20min RT) -> Washes (3x PBST, 10min each) -> Blocking (5% NGS, 1h RT) -> Primary Ab (dilution, 4C overnight) -> Washes -> Secondary Ab (dilution, 2h RT) -> Washes -> Mount (Vectashield) -> Image |
| FlyDisco Behavior Analysis | `flydisco` | Fly collection (age, gender separation) -> CO2 anesthesia recovery (minimum 2h) -> Arena setup (LED panel check, camera alignment) -> Transfer flies to arena -> Start recording (duration, FPS) -> Temperature/humidity log -> Run FlyDisco pipeline -> Review ethograms |
| VR Closed-Loop Experiment | `vr` | Ball preparation (lightweight, friction coating) -> Projector calibration (resolution, brightness) -> Fly mounting on ball -> Closed-loop gain calibration -> Stimulus program selection -> Trial structure (open-loop baseline, closed-loop test, open-loop recovery) -> Data save |
| Brain Dissection + Stain | `dissection` | Dissection tools prep -> Anesthetize fly (ice, 5min) -> Remove head -> Open cuticle in PBS -> Extract brain -> Transfer to fixative -> Follow immunostain protocol -> Image on confocal |

---

## 11. Architecture Summary

### 11.1 Complete Data Flow

```
User Action (click, type, etc.)
    |
    v
React Component
    |
    +---> Permission check (ROLE_PERMISSIONS lookup)
    |        |
    |        +---> Denied? Show disabled UI / error toast
    |        |
    |        +---> Allowed? Continue...
    |
    +---> Update React state (immediate UI response)
    |
    +---> Update localStorage (optimistic persistence)
    |        |
    |        +---> BroadcastChannel: notify other tabs
    |
    +---> Record editHistory entry (field-level)
    |
    +---> Debounced Supabase sync (300ms debounce)
    |        |
    |        +---> Conflict check (version number comparison)
    |        |        |
    |        |        +---> No conflict: save + increment version
    |        |        +---> Conflict: show resolution dialog
    |        |
    |        +---> Archive overflow editHistory to audit_log table
    |
    +---> Dispatch notifications
             |
             +---> Supabase Broadcast (live, ephemeral)
             +---> Supabase notifications table (persistent, Phase 2)
             +---> Edge Function email (critical events only, Phase 3)

Other Users:
    |
    +---> Supabase Presence: see who's viewing/editing
    +---> Supabase Postgres Changes: get live data updates
    +---> Supabase Broadcast: receive live notifications
    +---> On app load: pull from Supabase to localStorage
```

### 11.2 New and Modified Tables

| Table | New? | Sync to localStorage? | Purpose |
|-------|------|----------------------|---------|
| `experiments` | Modified | Yes | Enhanced with comments, version, template fields, review fields, lock fields |
| `tags` | Existing | Yes | Tag library (unchanged) |
| `experiment_templates` | **New** | Yes | SOP/protocol templates |
| `audit_log` | **New** | No (Supabase only) | Permanent archive of all edit history |
| `notifications` | **New (Phase 2)** | No (Supabase only) | Persistent cross-user notifications |

### 11.3 New Fields on `experiments` Table

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `comments` | jsonb | `'[]'` | Array of comment objects |
| `version` | integer | `1` | Optimistic locking version counter |
| `templateId` | text | `null` | Source template ID |
| `templateVersion` | integer | `null` | Source template version |
| `reviewedBy` | text | `null` | PI who approved |
| `reviewedAt` | timestamptz | `null` | When PI approved |
| `lockedAt` | timestamptz | `null` | When experiment was locked |
| `lockedBy` | text | `null` | Who locked it |

### 11.4 Supabase Realtime Channels

| Channel | Type | Purpose |
|---------|------|---------|
| `experiment:{id}` | Presence | Track who's viewing/editing each experiment |
| `lab-notifications` | Broadcast | Deliver live notifications to online users |
| `user-notifications` | Postgres Changes | Deliver persistent notifications from DB inserts |
| `experiments-sync` | Postgres Changes | Detect remote changes for conflict resolution |

---

## 12. Implementation Priority

### Phase 1: MVP (ship with core app)

| Feature | Effort | Section |
|---------|--------|---------|
| Field-level editHistory (enhanced schema) | Medium | 2.7 |
| Auto-generated edit history entries on save | Medium | 2.7 |
| Edit History timeline UI in experiment detail | Medium | 2.8 |
| Three-tier role system (PI/Researcher/Viewer) | Low | 5 |
| Permission checks on UI components | Medium | 5.3 |
| Status lifecycle state machine | Medium | 3.3 |
| Submit-for-review + PI approve/return | Medium | 3.4 |
| Experiment locking on completion | Low | 3.5 |
| Basic commenting (top-level, no threading) | Medium | 4 |
| Experiment templates table + 3 defaults | Medium | 10 |
| "Create from template" flow | Low | 10.3 |
| JSON export with full audit trail | Low | 9.4 |

### Phase 2: Collaboration Features

| Feature | Effort | Section |
|---------|--------|---------|
| Supabase Presence (viewing/editing indicators) | Medium | 1.3 |
| Idle timeout for editing state | Low | 1.3 |
| Optimistic locking with version field | Medium | 7.2 |
| Conflict detection and resolution dialog | High | 7.3 |
| Threaded comments with replies | Medium | 4 |
| @mention dropdown and extraction | Medium | 4.4 |
| Section-anchored comments | Medium | 4.2 |
| Comment resolve/unresolve | Low | 4.5 |
| Supabase Broadcast notifications | Medium | 6.2 |
| Notification bell with badge count | Medium | 6.5 |
| Global activity feed on home screen | Medium | 8.2 |
| Activity feed filtering | Low | 8.2 |
| Template versioning | Low | 10.3 |
| "Save as Template" from experiment | Low | 10.4 |
| Template library tab | Medium | 10.5 |

### Phase 3: Advanced (if needed)

| Feature | Effort | Section |
|---------|--------|---------|
| Supabase notifications table (persistent) | Medium | 6.3 |
| Postgres Changes subscription for live updates | Medium | 6.3 |
| Email notifications via Edge Functions | High | 6.4 |
| Audit log archival table | Medium | 2.6 |
| Cross-tab BroadcastChannel sync | Low | 1.3 |
| Experiment visibility controls (private) | Low | 5 |
| Export audit trail as PDF | Medium | 9 |
| BIDS-inspired data path conventions | Low | 9.2 |
| protocols.io-style public protocol sharing | High | 10 |

---

## 13. Research Sources

### Benchling Collaboration & ELN Features
- [Benchling Academic ELN](https://www.benchling.com/academic)
- [Benchling Notebook Guide](https://www.benchling.com/blog/notebook-guide)
- [Benchling ELN Best Practices](https://www.benchling.com/electronic-lab-notebook-best-practices)
- [Benchling Permissions Overview](https://help.benchling.com/hc/en-us/articles/9684210957581-Permissions-overview)
- [Benchling Folder Collaborators](https://help.benchling.com/hc/en-us/articles/21790128550029-Managing-folder-collaborators-and-access)
- [Benchling Data Sharing](https://help.benchling.com/hc/en-us/articles/39943855017229-Share-data-in-Benchling)
- [Benchling Data Organization](https://help.benchling.com/hc/en-us/articles/39955310171789-Organize-your-data-in-Benchling)
- [Benchling Review Process](https://help.benchling.com/hc/en-us/articles/39952320412685-Create-and-use-review-processes)
- [Benchling Legacy Review](https://help.benchling.com/hc/en-us/articles/39952586404109-Create-and-use-legacy-review)
- [Benchling Review Flow](https://help.benchling.com/hc/en-us/articles/9684250240141-Learn-the-review-flow)
- [Benchling Witness Best Practices](https://help.benchling.com/hc/en-us/articles/20298045926541-Witness-and-Review-Best-Practices)
- [Benchling Validated Cloud](https://www.benchling.com/validated-cloud)
- [Benchling GxP Whitepaper (PDF)](https://assets.ctfassets.net/kzeezny59h5p/2O45mw02zaVA17bH3y89zE/04a8f7d5e9e4497e3b60ce796efd1849/Validation_and_Compliance_Considerations_for_using_Benchling_as_a_GxP_.pdf)
- [Benchling Template Configuration](https://help.benchling.com/hc/en-us/articles/39939099777933-Configure-Notebook-templates-and-Template-Collections)
- [Benchling Template Best Practices](https://community.benchling.com/benchling-best-practice-guides-14/best-practice-guide-templates-91)
- [Benchling Template Capabilities Blog](https://www.benchling.com/blog/create-structured-rd-processes-w-new-template-capabilities)
- [Benchling Entry Locking (Release Notes)](https://help.benchling.com/hc/en-us/articles/14291791335949-Release-Notes-Volume-2-2023)
- [Benchling Session Timeouts](https://help.benchling.com/hc/en-us/articles/9684254711053-Setting-idle-and-session-timeouts)
- [Benchling Notebook Entry Structure](https://help.benchling.com/hc/en-us/articles/39971013709965-Plan-experiments-and-collect-data-in-the-Notebook)
- [Benchling Structured Tables](https://help.benchling.com/hc/en-us/articles/39940813149709-Standardize-data-capture-with-structured-tables)
- [Benchling Tips and Tricks](https://www.benchling.com/blog/tips-and-tricks-for-the-benchling-notebook)

### FDA 21 CFR Part 11 & Audit Trails
- [eCFR: 21 CFR Part 11 Full Text](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-11)
- [eCFR: 21 CFR Part 11 Subpart B](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-11/subpart-B)
- [FDA Guidance: Part 11 Scope and Application](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/part-11-electronic-records-electronic-signatures-scope-and-application)
- [21 CFR 11.10(e) Audit Trails (Ofni Systems)](https://www.ofnisystems.com/21-cfr-11-10e-audit-trails/)
- [FDA 21 CFR Part 11 Audit Trails (SimplerQMS)](https://simplerqms.com/21-cfr-part-11-audit-trail/)
- [21 CFR Part 11 Audit Trail Requirements (Remington-Davis)](https://www.remdavis.com/news/21-cfr-part-11-audit-trail-requirements)
- [Audit Trail Requirements (Integra IT)](https://www.integrait.co/what-are-the-requirements-of-audit-trail-in-crf-21-part-11/)
- [Automating Audit Trail Compliance (IntuitionLabs)](https://intuitionlabs.ai/articles/audit-trails-21-cfr-part-11-annex-11-compliance)
- [Beginner's Guide to 21 CFR Part 11 (Advarra)](https://www.advarra.com/blog/beginners-guide-to-21-cfr-part-11-compliance/)

### ALCOA+ Data Integrity
- [ALCOA Principles Guide (Tulip)](https://tulip.co/blog/alcoa-principles-a-guide-to-data-integrity/)
- [ALCOA+ Explanation (ECA Academy)](https://www.gmp-compliance.org/gmp-news/alcoa-what-does-it-mean)
- [ALCOA Data Integrity (Beckman Coulter)](https://www.beckman.com/resources/industry-standards/alcoa)
- [ALCOA Validation Data (NNIT)](https://www.nnit.com/insights/articles/alcoa-validation-data)
- [ALCOA+ (Labguru)](https://www.labguru.com/glossary/alcoa)

### UK Academic Data Management
- [EPSRC Policy Framework on Research Data](https://www.ukri.org/who-we-are/epsrc/our-policies-and-standards/policy-framework-on-research-data/)
- [UKRI Best Practice Guidance (PDF)](https://www.ukri.org/wp-content/uploads/2020/10/UKRI-020920-GuidanceBestPracticeManagementResearchData.pdf)
- [University of Bath: UKRI DMP Requirements](https://library.bath.ac.uk/research-data/data-management-plans/ukri-requirements)
- [Cambridge: EPSRC-funded Researchers](https://www.data.cam.ac.uk/funders/epsrc-funded-researchers)
- [MRC Retention Framework (PDF)](https://www.ukri.org/wp-content/uploads/2023/03/MRC-100323-RegulatorySupportCentre-RetentionFrameworkResearchDataRecords.pdf)
- [Oxford: Funder Requirements](https://researchdata.ox.ac.uk/funder-requirements)

### Supabase Real-Time & Multi-User
- [Supabase Realtime Presence Docs](https://supabase.com/docs/guides/realtime/presence)
- [Supabase Presence Feature Page](https://supabase.com/features/realtime-presence)
- [Supabase Broadcast Docs](https://supabase.com/docs/guides/realtime/broadcast)
- [Supabase Broadcast Feature Page](https://supabase.com/features/realtime-broadcast)
- [Supabase Postgres Changes](https://supabase.com/docs/guides/realtime/postgres-changes)
- [Supabase Realtime Concepts](https://supabase.com/docs/guides/realtime/concepts)
- [Supabase Realtime Limits](https://supabase.com/docs/guides/realtime/limits)
- [Supabase Realtime Pricing](https://supabase.com/docs/guides/realtime/pricing)
- [Supabase Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [Supabase RBAC with Custom Claims](https://supabase.com/docs/guides/database/postgres/custom-claims-and-role-based-access-control-rbac)
- [Supabase Database Webhooks](https://supabase.com/docs/guides/database/webhooks)
- [Supabase Edge Functions](https://supabase.com/docs/guides/functions)
- [Supabase Pricing](https://supabase.com/pricing)
- [Building Collaborative Whiteboard with Supabase (Dev.to)](https://dev.to/keyurparalkar/mastering-real-time-collaboration-building-figma-and-miro-inspired-features-with-supabase-57eh)
- [Supabase Realtime Architecture (Medium)](https://medium.com/@ansh91627/building-scalable-real-time-systems-a-deep-dive-into-supabase-realtime-architecture-and-eccb01852f2b)

### Collaborative Editing & Conflict Resolution
- [How Google Docs Resolves Conflicts (Medium)](https://medium.com/@roopa.kushtagi/how-google-docs-resolves-conflicts-in-real-time-collaboration-at-scale-ad485eef8c3a)
- [OT: The Algorithm Behind Google Docs (Loremine)](https://www.loremine.com/blogs/operational-transformation-algorithm-behind-google-docs)
- [Google Drive Blog: Conflict Resolution](https://drive.googleblog.com/2010/09/whats-different-about-new-google-docs_22.html)
- [Optimistic Locking Guide (SystemDesignSchool)](https://systemdesignschool.io/blog/optimistic-locking)
- [Optimistic Locking (Medium)](https://medium.com/@gaddamnaveen192/understanding-optimistic-locking-a-key-to-handling-data-conflicts-63c086b850d5)
- [Optimistic Locking with Prisma (OneUptime)](https://oneuptime.com/blog/post/2026-01-25-optimistic-locking-prisma-nodejs/view)
- [VS Code Three-Way Merge UX](https://github.com/microsoft/vscode/issues/146091)
- [XWiki Merge Conflict Resolution UI](https://design.xwiki.org/xwiki/bin/view/Design/MergeConflictResolutionUI)
- [GitLab Merge Conflicts UX](https://gitlab.com/gitlab-org/gitlab/-/issues/329842)

### Commenting System Design
- [Notion Comments & Discussions](https://www.notion.com/help/guides/comments-and-discussions)
- [Notion Comments, Mentions & Reactions](https://www.notion.com/help/comments-mentions-and-reminders)
- [Notion Comments API](https://developers.notion.com/docs/working-with-comments)
- [Notion Comments Reimagined (Notion VIP)](https://www.notion.vip/insights/notion-comments-reimagined)
- [Figma: View and Manage Comments](https://help.figma.com/hc/en-us/articles/360041547593-View-and-manage-comments)
- [Figma: Guide to Comments](https://help.figma.com/hc/en-us/articles/360039825314-Guide-to-comments-in-Figma)
- [Figma Comments & Collaboration (JulioEdi)](https://julioedi.com/blog/2025/07/comments-collaboration-in-figma/)

### ELN Platforms
- [eLabFTW Features](https://doc.elabftw.net/features.html)
- [eLabFTW User Guide](https://doc.elabftw.net/user-guide.html)
- [eLabFTW FAQ](https://doc.elabftw.net/faq.html)
- [eLabFTW as Open Science Tool (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8323070/)
- [SciNote Protocol & SOP Management](https://www.scinote.net/product/protocol-sop-management/)
- [SciNote + protocols.io Integration](https://www.scinote.net/blog/protocols-io-integration/)
- [SciNote ELN](https://www.scinote.net/)

### Activity Feed & Event Sourcing
- [Activity Stream Pattern (UI-Patterns)](https://ui-patterns.com/patterns/ActivityStream)
- [Activity Feed Design Guide (GetStream)](https://getstream.io/blog/activity-feed-design/)
- [Designing Chronological Activity Feeds (Aubergine)](https://www.aubergine.co/insights/a-guide-to-designing-chronological-activity-feeds)
- [GitHub Events API](https://docs.github.com/en/rest/activity/events)
- [GitHub Timeline Events](https://docs.github.com/en/rest/issues/timeline)
- [GitHub Dashboard Feed Refresh](https://github.blog/changelog/2025-09-04-the-dashboard-feed-page-gets-a-refreshed-faster-experience/)
- [Event Sourcing Database Patterns (GeeksforGeeks)](https://www.geeksforgeeks.org/dbms/event-sourcing-database-design-patterns/)
- [Event Sourcing with PostgreSQL (Medium)](https://medium.com/@tobyhede/event-sourcing-with-postgresql-28c5e8f211a2)

### PostgreSQL Audit Trail Patterns
- [PostgreSQL Audit Trigger Wiki](https://wiki.postgresql.org/wiki/Audit_trigger)
- [pg-audit-json (GitHub)](https://github.com/m-martinez/pg-audit-json)
- [Audit Logging Using JSONB in Postgres (Elephas)](https://elephas.io/audit-logging-using-jsonb-in-postgres/)
- [JSONB Auditing Pro & Contra (PostgreSQL EU)](https://www.postgresql.eu/events/pgconfde2018/sessions/session/1963/slides/85/Kunde_JSON_Auditing_Pro_Contra_pgConfDE.pdf)
- [PostgreSQL Audit Logging Triggers (Vlad Mihalcea)](https://vladmihalcea.com/postgresql-audit-logging-triggers/)
- [PostgreSQL Trigger-Based Audit Log (Medium)](https://medium.com/israeli-tech-radar/postgresql-trigger-based-audit-log-fd9d9d5e412c)

### Offline-First & Cross-Tab Sync
- [PowerSync for Supabase](https://www.powersync.com/blog/bringing-offline-first-to-supabase)
- [RxDB Supabase Replication](https://rxdb.info/replication-supabase.html)
- [Supabase Offline Discussion](https://github.com/orgs/supabase/discussions/357)
- [BroadcastChannel API for Cross-Tab Sync (Medium)](https://medium.com/@behzadsoleimani97/synchronizing-localstorage-across-multiple-tabs-using-javascrip-f683cc8d0907)
- [TabStateSync Library (GitHub)](https://github.com/robertluiz/TabStateSync)
- [BroadcastChannel API (Dev.to)](https://dev.to/henriqueschroeder/stop-using-localstorage-discover-the-power-of-broadcastchannel-26fe)

### Drosophila Lab Methods & Metadata
- [Protocol for In Vivo Two-Photon Calcium Imaging (STAR Protocols)](https://www.sciencedirect.com/science/article/pii/S2666166725006008)
- [Functional Imaging and Optogenetics in Drosophila (FlyBook)](https://pmc.ncbi.nlm.nih.gov/articles/PMC5887132/)
- [Drosophila Lab Manual (Bloomington)](https://bdsc.indiana.edu/pdf/markstein_flymanual2019.pdf)
- [NIH Drosophila Interest Group](https://oir.nih.gov/sigs/drosophila-interest-group)
- [BIDS Standard](https://bids.neuroimaging.io/standards/index.html)
- [BIDS Paper (Nature Scientific Data)](https://www.nature.com/articles/sdata201644)

### Notification System Design
- [React Notification Badges (MagicBell)](https://www.magicbell.com/blog/react-notification-badges)
- [PatternFly Notification Badge](https://www.patternfly.org/components/notification-badge/)
- [Send Emails with Supabase Edge Functions (Bejamas)](https://bejamas.com/hub/guides/send-emails-supabase-edge-functions-database-triggers)
- [Supabase Database Webhooks Quickstart](https://nextjsstarter.com/blog/automate-with-supabase-webhooks-quickstart-guide/)

### State Machine & Workflow Design
- [State Machine Design Pattern (LinkedIn)](https://www.linkedin.com/pulse/state-machine-design-pattern-concepts-examples-python-sajad-rahimi)
- [State Design Pattern (Refactoring Guru)](https://refactoring.guru/design-patterns/state)
- [State Machine Workflows (.NET)](https://learn.microsoft.com/en-us/dotnet/framework/windows-workflow-foundation/state-machine-workflows)
