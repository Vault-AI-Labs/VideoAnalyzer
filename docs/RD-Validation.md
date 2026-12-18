# R&D opportunity scoring: validation and rollout

This is the integration/acceptance checklist for the opportunity-v1 scoring proposal in PR #2. It is not a release announcement. R&D sources are untrusted media and must never be treated as commands or automatically deployed.

## Current evidence

- The scoring change uses a private optional UTF-8 strategy file (`VA_PRODUCTION_CONTEXT`, 1–8000 characters), independent relevance, impact, feasibility, testability and evidence dimensions, a deterministic score and blocker gate.
- Existing export payload keys are retained; the score audit trail is in the recommendation rationale, while full assessment and context fingerprint are in local metadata.
- 61 tests were reported passing on the original branch on 2026-12-15 (51 existing and 10 new simulated-answer tests). This is not a live model benchmark or proof of production ingest.
- 2026-12-18: local copy of the scoring code was checked against the branch's research.py blob hash; all 10 strategy tests and Python syntax compilation passed. The complete suite could not be rerun offline because Flask was not installed/cached in that environment. Re-run it on the target development machine.

## Safe validation checklist

1. In your private environment, inspect the currently deployed analyzer launcher, configured local model endpoint, environment/config and ingestion schema. Use a test workspace and set `VA_AUTO_EXPORT=0` before analyzing a controlled test set.
2. Keep the actual strategy file and any API keys outside this public repository. Use a configured strategy file with current goals, constraints and hardware inventory; never assume model fit. Review context fingerprint and model identity in each saved analysis; an invalid configured context should fail clearly.
3. Collect a representative, permissioned labeled evaluation set covering strong and weak evidence, genuine but speculative opportunities, irrelevant sources, multi-topic videos, missing or malformed model output, and material technical/legal/security blockers. Use at least a small hand-reviewed starter set, then expand using disagreements. Compare old/new ranking and trial/skip false positives and negatives; do not treat model scores as ground truth.
4. Run `uv run --with flask python -m unittest discover -s tests` in a suitable environment. For a dependency-free focused check use `python -m unittest discover -s tests -p test_research_strategy.py`. Exercise live model output against the reviewed sample. Record model revision, strategy fingerprint, prompt policy, baseline, actual scores and reviewer verdicts; no personal/source data in public issues.
5. Verify the receiver against a staging database: identical source keys deduplicate, reanalysis is additive/versioned, user notes and decisions survive, retries are idempotent, and any versioned schema migration is backward-compatible. Existing export compatibility is not proof the receiver preserves revisions. Do not batch reanalyze/export historical lessons until this is verified.
6. Confirm approval, backup/restore, rollback to prior analyzer and context, monitoring and representative test results before enabling automatic export. No automatic adoption, production execution or deployment from source text.

## Ownership

VideoAnalyzer owns local capture/analysis and compatibility of the current ingest contract. The receiving system owns durable records, human decisions, opportunity grouping, experiments and approved deployments. A source-quality failure is not a reason to overwrite historical records; record the evidence and reviewer disposition instead. Content generation/publishing is a separate workflow.
