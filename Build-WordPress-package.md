# Build · WordPress package

Checks selected WordPress code files and packages them for the existing website publishing process.

## When to use it

Use it when a theme, plugin or other tracked WordPress component needs a release package. Dashboard-only content is outside this workflow. This reusable workflow runs only when a product caller invokes it.

## What it produces

A deterministic ZIP, file hashes and a receipt marked as packaged but not published.

## Setup and limits

It does not update a live WordPress site or operate the Hostinger dashboard. Installation, backup, cache clearing and a website check remain part of the explicit publishing handoff.

## Details

- [Configuration and operating guide](https://github.com/jumahamdan/github-actions/blob/cc25699e7f0e189910a1a7d7b8ebb713a9f2ee9b/docs/deployment.md)
- [Exact inputs, outputs and secret names](https://github.com/jumahamdan/github-actions/blob/cc25699e7f0e189910a1a7d7b8ebb713a9f2ee9b/docs/workflow-contracts.md#v2-wordpress-package)
- [Workflow source](https://github.com/jumahamdan/github-actions/blob/cc25699e7f0e189910a1a7d7b8ebb713a9f2ee9b/.github/workflows/v2-wordpress-package.yml)
- [All workflows](https://github.com/jumahamdan/github-actions/wiki/Workflow-index)
