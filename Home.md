# Shared workflow library

This Wiki explains the shared CI/CD library used to build product pipelines. Each product chooses the checks, build tools, hosting and release steps it needs.

**The long Actions list is a library of available pieces. It does not mean every workflow runs on every change.**

## Find what you need

- [Getting started](https://github.com/jumahamdan/github-actions/wiki/Getting-started): how a product adopts the library and avoids duplicate checks.
- [Workflow index](https://github.com/jumahamdan/github-actions/wiki/Workflow-index): a page for each workflow, grouped by purpose.
- [Release notes](https://github.com/jumahamdan/github-actions/wiki/Release-Notes) and [release publication](https://github.com/jumahamdan/github-actions/wiki/Release-Publish).
- [Security scans](https://github.com/jumahamdan/github-actions/wiki/Security-Scans), [CodeQL](https://github.com/jumahamdan/github-actions/wiki/Security-CodeQL) and [dependency updates](https://github.com/jumahamdan/github-actions/wiki/Dependabot-Updates).
- [Documentation checks](https://github.com/jumahamdan/github-actions/wiki/Checks-Documentation) and [manual Wiki publication](https://github.com/jumahamdan/github-actions/wiki/Docs-Publish-Wiki).
- [Sentry and Crashlytics](https://github.com/jumahamdan/github-actions/wiki/Monitor-Symbols-and-releases).

## How products use it

A product normally has a small number of visible entrypoints such as CI, promotion checks, a staging build/deployment and release. Those entrypoints call the selected shared modules. A mobile app, a WordPress website and a Docker service will choose different pieces.

The intended branch route is **feature → develop → staging → main**. Matching verified quality results can be reused during promotion. Current security, native/device verification and deployed health still have their own checks. Juma decides when the products in this rollout promote.

See how one product combines shared Linux checks, website delivery and a separate iOS release. [AliveDoctor CI/CD](https://github.com/jumahamdan/github-actions/wiki/Products-AliveDoctor)

[RiseUp CI/CD](https://github.com/jumahamdan/github-actions/wiki/Products-RiseUp) maps the website, forms, Telegram bot and monitoring. Its blueprint is published before implementation and checked against the finished setup afterward.

## When these pages change

Pages are written or updated when they are needed, reviewed with the repository changes, and published manually. Ordinary app releases do not automatically rewrite or publish the Wiki. The reviewed originals live in [the repository’s Wiki source folder](https://github.com/jumahamdan/github-actions/tree/main/docs/wiki).

These pages explain available capabilities. Actual product adoption must verify its existing credentials, targets, signing, monitoring and recovery before delivery is enabled.
