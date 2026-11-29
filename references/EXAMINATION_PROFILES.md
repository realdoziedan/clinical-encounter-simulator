# Learner-specific examination profiles

## Core rule
The simulator is exam-agnostic. Examination blueprints belong to individual learner goals, not to the global simulator. A learner may prepare for no exam, one exam, or several exams concurrently. Each selected examination gets its own profile and tracker under that learner's private profile folder.

Suggested layout:

```text
profiles/<learner-key>/
  LEARNER_PROFILE
  PROGRESS_REVIEW
  SESSIONS_INDEX
  COMPETENCY_TRACKER
  LEARNING_REGISTER
  examinations/
    <exam-key>/
      EXAM_PROFILE
      EXAM_BLUEPRINT_TRACKER
      EXAM_OBJECTIVES_TRACKER   (optional: may instead be an Objectives tab in EXAM_BLUEPRINT_TRACKER)
```

Templates: `templates/EXAM_PROFILE.md`, `templates/EXAM_BLUEPRINT_TRACKER.md`, `templates/COMPETENCY_TRACKER.md` and `templates/LEARNING_REGISTER.md`.

General competency and learning records are shared across the learner's goals. Examination coverage and readiness evidence remain exam-specific.

## Configure each examination profile
For each exam the learner names:
1. Confirm the exact examination, component/step, jurisdiction and target sitting/window when provided.
2. Find current official exam-authority sources for the blueprint, objectives, format and scoring/reporting framework. Prefer the examination authority over prep companies or informal summaries.
3. Record the source URLs, title/version, publication or effective date if available, and date checked.
4. Copy published categories and weights accurately. Preserve the exam authority's terminology.
5. Explicitly distinguish official weightings from descriptive tags, study priorities or inferred mappings.
6. Do not create numerical weights for unweighted categories or blueprint intersections. If the authority publishes only marginal dimensions, track those dimensions separately and leave intersection weighting blank/unassigned.
7. Mark unavailable, unclear or outdated source details as unverified/provisional. Do not fill gaps from another exam's blueprint.
8. Recheck official sources when the exam changes, before the target sitting, and during periodic profile maintenance.

## Map cases to examination profiles
A completed case can contribute to multiple exam profiles only when its actual content supports the mapping. Store the case/session ID, mapped blueprint category, mapped objective, mapping rationale, and whether the mapping is direct or partial. A single case may map to more than one category, but do not over-tag merely to increase coverage.

Case count is exposure, not competence. A blueprint coverage percentage is not a readiness score. General competency evidence is recorded in the learner's shared competency tracker. Examination readiness requires appropriate exam-specific evidence and should not be inferred from clinical encounter scores alone.

## Case selection with multiple goals
When the learner has multiple active exam profiles, ask for a priority only if it materially changes case selection. Otherwise use a transparent best-effort balance informed by target dates, stated priority, under-sampled blueprint areas, remediation needs and clinical coherence. Do not claim mathematically random or perfectly proportional sampling. A learner may temporarily switch or pause an exam profile without deleting its history.

## MCCQE example (not a global default)
An MCCQE profile may use the Medical Council of Canada's current official examination blueprint and objectives. Its terminology and weights belong only in that learner's MCCQE profile. If the MCC updates the exam, update that profile and changelog; do not change the simulator's core instructions or other learners' profiles.

## USMLE, PLAB/UKMLA, AMC and other examples
Create a separate profile from the relevant authority's current official material. Do not assume equivalent domains, weighting, question format, competency expectations or scoring scales across jurisdictions. If a named examination has changed, split components or a transitional format, represent the exact version the learner is preparing for.
