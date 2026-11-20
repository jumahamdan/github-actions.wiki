# Dependabot Updates

GitHub manages these dependency-update runs. They are not one of the library’s reusable product jobs.

## When it runs

According to each repository’s Dependabot configuration. The shared library currently checks GitHub Actions and its AI-tool npm dependencies weekly.

## What it produces

Dependency update PRs when GitHub finds eligible changes. Those PRs still need their normal checks and review before merging.

## Product setup

Start with the template and retain only the package ecosystems and directories that the product actually uses. Dependabot alerts and security updates also need the appropriate repository settings. This does not automatically merge updates or promote a product to staging or production.

## Details

- [This library’s configuration](https://github.com/jumahamdan/github-actions/blob/0505fffa8a9b6f230aa831015c6cbc2a706fe98a/.github/dependabot.yml)
- [Product configuration template](https://github.com/jumahamdan/github-actions/blob/0505fffa8a9b6f230aa831015c6cbc2a706fe98a/templates/dependabot.yml)
- [Security setup and limits](https://github.com/jumahamdan/github-actions/blob/0505fffa8a9b6f230aa831015c6cbc2a706fe98a/docs/security.md#dependency-updates-and-reporting)
- [All workflows](https://github.com/jumahamdan/github-actions/wiki/Workflow-index)
