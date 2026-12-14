# Mobile · Store distribution

Performs the configured Google Play or Apple store operation on an existing verified build.

## When to use it

Use it for an explicitly selected tester distribution, store selection, submission or supported status operation. Production release authority remains with the product owner. This reusable workflow runs only when a product caller invokes it.

## What it produces

A store-operation receipt and durable retry state. The result distinguishes a completed submission from processing, review and actual availability.

## Setup and limits

Reuse the existing signed candidate and project credentials. Never discard uncertain operation state and retry blindly. A release must import a candidate from its successful producing attempt; a failed-jobs-only retry may require a fresh staging run. Play submission alone remains pending availability.

## Details

- [Configuration and operating guide](https://github.com/jumahamdan/github-actions/blob/3cb8469efa183eafc3ae711007bf80c2ae4d1094/docs/stores.md)
- [Exact inputs, outputs and secret names](https://github.com/jumahamdan/github-actions/blob/3cb8469efa183eafc3ae711007bf80c2ae4d1094/docs/workflow-contracts.md#v2-mobile-stores)
- [Workflow source](https://github.com/jumahamdan/github-actions/blob/3cb8469efa183eafc3ae711007bf80c2ae4d1094/.github/workflows/v2-mobile-stores.yml)
- [All workflows](https://github.com/jumahamdan/github-actions/wiki/Workflow-index)
