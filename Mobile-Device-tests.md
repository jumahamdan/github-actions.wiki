# Mobile · Device tests

Runs the configured Google device tests against selected verified mobile artifacts.

## When to use it

Use it when a product explicitly requires device testing and has configured the real test project, device selection and assertions. This reusable workflow runs only when a product caller invokes it.

## What it produces

A device-test receipt tied to the selected candidate and provider result.

## Setup and limits

Device tests can incur charges and require the product’s existing Google identity and permissions. Unit tests or a passing upload do not prove installation and behavior on a real device; product adoption verifies that coverage.

## Details

- [Configuration and operating guide](https://github.com/jumahamdan/github-actions/blob/0505fffa8a9b6f230aa831015c6cbc2a706fe98a/docs/mobile.md)
- [Exact inputs, outputs and secret names](https://github.com/jumahamdan/github-actions/blob/0505fffa8a9b6f230aa831015c6cbc2a706fe98a/docs/workflow-contracts.md#v2-device-tests)
- [Workflow source](https://github.com/jumahamdan/github-actions/blob/0505fffa8a9b6f230aa831015c6cbc2a706fe98a/.github/workflows/v2-device-tests.yml)
- [All workflows](https://github.com/jumahamdan/github-actions/wiki/Workflow-index)
