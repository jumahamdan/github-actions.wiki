# Build · Containers

Builds a Docker image once, runs the product’s image tests and saves the tested image for later delivery.

## When to use it

Use it when a product ships as a container. Its build configuration must identify the actual source and tests; the starter begins with a manual staging build. This reusable workflow runs only when a product caller invokes it.

## What it produces

A Docker archive, its checksum and the build/test receipt. Candidate evidence can retain those exact files for publication and deployment.

## Setup and limits

The current build creates a single-platform image. Registry publication and server deployment are separate operations. The build context must exclude secrets; this job does not inherit registry or cloud credentials.

## Details

- [Configuration and operating guide](https://github.com/jumahamdan/github-actions/blob/cc25699e7f0e189910a1a7d7b8ebb713a9f2ee9b/docs/containers.md)
- [Exact inputs, outputs and secret names](https://github.com/jumahamdan/github-actions/blob/cc25699e7f0e189910a1a7d7b8ebb713a9f2ee9b/docs/workflow-contracts.md#v2-container-build)
- [Workflow source](https://github.com/jumahamdan/github-actions/blob/cc25699e7f0e189910a1a7d7b8ebb713a9f2ee9b/.github/workflows/v2-container-build.yml)
- [All workflows](https://github.com/jumahamdan/github-actions/wiki/Workflow-index)
