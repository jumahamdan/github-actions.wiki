# Legacy · AI code review

The earlier AI review caller, retained so existing integrations can keep their original callable path.

## When it runs

Only when an existing caller invokes it. It is not selected for new product adoption.

## What to know

It selects the older extraction/review actions and requires existing provider credentials. Its permissions include PR/issue writes. This is not the same contract as the newer aggregate-only AI evaluation and advisory-review module.

Keep it until its consumers have migrated through their own reviewed changes. Removing a legacy file is not part of creating this Wiki.

## Details

- [Current replacement guidance](https://github.com/jumahamdan/github-actions/blob/272b33b41668410f2f47c838cdb0e0afa5425a5d/docs/ai-evaluations.md)
- [Compatibility policy](https://github.com/jumahamdan/github-actions/blob/272b33b41668410f2f47c838cdb0e0afa5425a5d/docs/workflow-catalog.md#legacy-compatibility)
- [Original callable workflow](https://github.com/jumahamdan/github-actions/blob/272b33b41668410f2f47c838cdb0e0afa5425a5d/.github/workflows/ai-code-review.yml)
- [All workflows](https://github.com/jumahamdan/github-actions/wiki/Workflow-index)
