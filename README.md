# TriageMinion — an approval-gated issue triage agent

TriageMinion reads issue reports from a local inbox, classifies each one
with a real model through the OpenMinion Python SDK — category, severity,
summary, duplicate detection, and a maintainer reply draft — stages the
result as a *proposal*, and finalizes it only when a human explicitly
approves or rejects it. A scheduled re-scan processes only new or changed
issues. Nothing is ever sent anywhere: every artifact is a local file a
maintainer can inspect.

Built for **Cortensor Hackathon #5** (OpenMinion SDK track).

## Measured results (live runs, 2026-10-23)

On the seeded 5-issue inbox, with a local `qwen2.5:3b-instruct` model on a
2 vCPU / ~8 GB RAM box with no GPU:

- **9/9 objective sanity checks** (categories, severity bands, duplicate pair)
- ~3.5 min per issue; a decided inbox re-scans in milliseconds with **zero** model calls
- The malformed 5th issue is quarantined with a structured error record — it never crashes the run and never reaches the approval gate

## Design principles

- **The model proposes; the human disposes.** Only an explicit `approve` / `reject` writes a final record.
- **Deterministic work stays off the model.** Duplicate candidates come from fingerprint + token-Jaccard locally; the model only confirms.
- **Fresh session per issue.** Sessions are used for isolation, not continuity.
- **Validated output, one repair retry.** Model replies are extracted and Pydantic-validated locally; on failure the model sees its own error once.

## Tests

20 unit/integration tests cover JSON extraction, schema validation, the
classifier's repair-retry, dedup, the approval gate, quarantine (malformed
input *and* classification failure), change detection, the explicit reject
path, and re-scan deltas — all against a deterministic test double.
Live-model behaviour is verified by captured evidence runs, not by the unit suite.

## License

MIT
