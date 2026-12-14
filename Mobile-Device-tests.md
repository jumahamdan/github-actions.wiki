# Mobile · Device tests

Runs the configured Google device tests against selected verified mobile artifacts.

## When to use it

Use it when a product explicitly requires device testing and has configured the real test project, device selection and assertions. This reusable workflow runs only when a product caller invokes it.

## What it produces

A device-test receipt tied to the selected candidate and provider result.

## Setup and limits

Device tests can incur charges and require the product’s existing Google identity and permissions. Unit tests or a passing upload do not prove installation and behavior on a real device; product adoption verifies that coverage.

## Details

- [Configuration and operating guide](https://github.com/jumahamdan/github-actions/blob/574a4f7554b49e8b4c82653a53f4dd5b540dfb4e/docs/mobile.md)
- [Exact inputs, outputs and secret names](https://github.com/jumahamdan/github-actions/blob/574a4f7554b49e8b4c82653a53f4dd5b540dfb4e/docs/workflow-contracts.md#v2-device-tests)
- [Workflow source](https://github.com/jumahamdan/github-actions/blob/574a4f7554b49e8b4c82653a53f4dd5b540dfb4e/.github/workflows/v2-device-tests.yml)
- [All workflows](https://github.com/jumahamdan/github-actions/wiki/Workflow-index)
