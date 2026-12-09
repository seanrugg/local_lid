# LID Schema version

**Current schema version:** 1.2
**Supported for reading:** 1.0, 1.1, 1.2
**Plugin release:** 0.10.3 (`$plugin->version` 2026101402)

The plugin produces two schema families, depending on the analysis scope:

| Analysis scope | Prompt | Schema produced | Formal schema |
|---|---|---|---|
| `student_forum`, `thread` (closed-discussion analysis) | `prompts/forum-discussion-analyzer.md` (Forum Discussion Analyzer v1.0) — fixed, cannot be overridden at course or forum level | **v1.2** | [`lid-schema-v1.2.json`](lid-schema-v1.2.json) |
| Post scope (legacy per-post analysis) | Site, course or forum prompt template; plugin default is `prompts/default-session-analyzer.md` | **v1.1** | Not yet published as JSON Schema; see [`SCHEMA_CHANGELOG.md`](SCHEMA_CHANGELOG.md) |
| Aggregates (forum, student, course) | None — computed by `classes/analysis/aggregator.php` | **v1.2** form, without `instructor_notes` | Derived; not validated against the JSON Schema |

Custom prompts at site, course or forum level may emit v1.0 or v1.1. Any other `schema_version` value is rejected by the validator.

## Where the version is defined

Changing the schema means keeping all of these in step:

| Location | What it holds |
|---|---|
| `prompts/forum-discussion-analyzer.md` | The output contract the LLM is told to follow (authoritative for v1.2 field definitions) |
| `classes/analysis/schema_validator.php` | `SCHEMA_VERSION`, `SUPPORTED_VERSIONS`, required keys, enums and ranges |
| `classes/analysis/aggregator.php` | `SCHEMA_VERSION` written into aggregate rows |
| `classes/output/renderer.php` | Rendering branch per `schema_version` |
| `db/install.xml`, `db/upgrade.php` | Default value of `local_lid_analysis.schema_version` |
| `schema/lid-schema-v<N>.json` | Formal JSON Schema (draft-07) for the version |
| `schema/SCHEMA_CHANGELOG.md` | Change and migration notes |
| `docs/local_lid_docs_schema-compatibility.md` | How stored data is handled across versions |
| `README.md` | Header and "LID Schema" section |

## Validating output against the JSON Schema

Any draft-07 validator works. For example, with Python:

```bash
pip install jsonschema
python -c "import json,jsonschema; jsonschema.validate(json.load(open('output.json')), json.load(open('schema/lid-schema-v1.2.json')))"
```

The JSON Schema is stricter than the runtime validator. `schema_validator.php` treats missing root keys and empty required arrays as errors, but downgrades range, enum and most nested-key problems to warnings and stores the record anyway. Use the JSON Schema when testing prompt changes or new models; a record that fails it may still be accepted by the plugin.
