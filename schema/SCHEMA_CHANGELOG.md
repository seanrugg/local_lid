# LID Schema changelog

History of the Learning Intelligence Dashboard (LID) JSON schema used by `local_lid`, with migration notes. For which version is current and which prompt produces it, see [`SCHEMA_VERSION.md`](SCHEMA_VERSION.md). For how the plugin handles stored data across versions, see [`../docs/local_lid_docs_schema-compatibility.md`](../docs/local_lid_docs_schema-compatibility.md).

Plugin versions below are `$plugin->version` values from `version.php`, as recorded in `db/upgrade.php`.

---

## v1.2 — Forum discussion schema

**Plugin version:** 2026032003
**Produced by:** `prompts/forum-discussion-analyzer.md` (Forum Discussion Analyzer v1.0), for `student_forum` and `thread` scope analyses
**Formal schema:** [`lid-schema-v1.2.json`](lid-schema-v1.2.json)

v1.2 is a separate branch for retrospective analysis of closed forum discussions, not an additive change to v1.1. The validator routes v1.2 records down their own path.

### Changes from v1.1

| Area | v1.1 | v1.2 |
|---|---|---|
| Value block | `roi` | Replaced by `discussion_value` |
| Learner-facing outputs | `employer_value`, `portfolio` | Replaced by `instructor_notes` |
| `scores` | — | Adds `critical_discourse_score` (Rubric 2) |
| `scores` | `roi_awareness_pct` | Removed |
| `cognitive_performance_index` | Optional | Required |
| CPI weights | depth 0.35, meta-cognition 0.25, strategic 0.20, engagement 0.15, ROI awareness 0.05 | depth 0.35, critical discourse 0.25, strategic 0.20, engagement 0.15, meta-cognition 0.05 |
| `session` | — | Adds `word_count` and `character_count` (exact values supplied by the plugin) |
| `session.source` / `source_type` | Free | Fixed to `"Moodle Forum"` / `"other"` |

### New blocks

- `discussion_value` — `application_readiness`, `participation_depth`, `session_hours`, `discussion_contribution_index` (0.0–10.0), `dci_components` (five components, each 0.0–2.0), and `retention_indicators`.
- `instructor_notes` — `participation_summary`, `standout_moments` (`Strength` / `Growth Opportunity`), `growth_indicators`, and `constructive_feedback` written for grade book use.

### Migration notes

- No data migration. Existing v1.0/v1.1 rows keep their `schema_version` and render as before.
- The upgrade step changes the default of `local_lid_analysis.schema_version` to `1.2`, adds `discussion_model` to `local_lid_forum_config` (selects the Critical Discourse rubric variant: `independent_first`, `open_engagement` or `structured_debate`), and adds the `scope_thread` index.
- Aggregate rows are written as v1.2 but leave out `instructor_notes`, and leave out `cognitive_performance_index` when no source record has one.

---

## v1.1 — Cognitive Performance Index

**Plugin version:** 2026032001 (release 0.2.0)
**Produced by:** `prompts/default-session-analyzer.md` (LI Dashboard Prompt v1.2 rubrics), for post-scope analyses

### Changes from v1.0

- Adds the optional `cognitive_performance_index` block: `cpi_score` (70–145), `cpi_band`, `cpi_band_description`, `component_weights`, `component_scores`, and `calculation_note`.
- `calculation_note` must contain the disclaimer "Not a measure of general intelligence or a psychometric IQ equivalent."
- Introduces explicit scoring rubrics and a required `meta.notes` format that documents the scoring math.
- Purely additive: every v1.0 field is unchanged.

### Migration notes

- No database change; the block is stored inside the existing `analysis_json` column.
- v1.0 records without a CPI block render with the CPI panel hidden.

---

## v1.0 — Initial schema

**Plugin version:** 2026032000 (release 0.1.0)
**Produced by:** LID Session Analyzer prompt v1.0

Root keys: `schema_version`, `session`, `scores`, `competencies`, `radar`, `blooms_progression`, `roi`, `timeline`, `employer_value`, `portfolio`, `meta`.

Scoring was free-form; the LLM estimated metrics without explicit rubrics.
