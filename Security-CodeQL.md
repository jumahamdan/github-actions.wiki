# Security · CodeQL

Analyzes supported source languages with CodeQL and applies the shared security policy to the resulting findings.

## When to use it

Use it when the product selects CodeQL, has the necessary entitlement, and its code can be analyzed by the supported Linux toolchain. This reusable workflow runs only when a product caller invokes it.

## What it produces

A security receipt. Uploading analysis to GitHub’s Security tab is a separate explicit option requiring the appropriate permissions and plan.

## Setup and limits

Confirm licensing and avoid running both GitHub default setup and this custom setup. This workflow does not supply Swift/macOS, Dart or PHP CodeQL analysis; those products need their applicable native or language checks.

## Details

- [Configuration and operating guide](https://github.com/jumahamdan/github-actions/blob/6d271810b46709f1d6079d563235f05ef396b0d5/docs/security.md)
- [Exact inputs, outputs and secret names](https://github.com/jumahamdan/github-actions/blob/6d271810b46709f1d6079d563235f05ef396b0d5/docs/workflow-contracts.md#v2-codeql)
- [Workflow source](https://github.com/jumahamdan/github-actions/blob/6d271810b46709f1d6079d563235f05ef396b0d5/.github/workflows/v2-codeql.yml)
- [All workflows](https://github.com/jumahamdan/github-actions/wiki/Workflow-index)
