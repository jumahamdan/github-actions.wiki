# Release · Publish

Publishes the selected GitHub release with its approved notes and exact retained assets.

## When to use it

Use it after the approved tag exists and the product has deliberately selected the candidate and publication operation. This reusable workflow runs only when a product caller invokes it.

## What it produces

A draft or published GitHub release and a receipt verifying the uploaded asset inventory and bytes.

## Setup and limits

It checks the expected commit, library revision and toolchain. Conflicting assets fail rather than silently replacing published files. A GitHub release does not prove TestFlight readiness or public App Store/Play availability.

## Details

- [Configuration and operating guide](https://github.com/jumahamdan/github-actions/blob/272b33b41668410f2f47c838cdb0e0afa5425a5d/docs/releases.md)
- [Exact inputs, outputs and secret names](https://github.com/jumahamdan/github-actions/blob/272b33b41668410f2f47c838cdb0e0afa5425a5d/docs/workflow-contracts.md#v2-release-publish)
- [Workflow source](https://github.com/jumahamdan/github-actions/blob/272b33b41668410f2f47c838cdb0e0afa5425a5d/.github/workflows/v2-release-publish.yml)
- [All workflows](https://github.com/jumahamdan/github-actions/wiki/Workflow-index)
