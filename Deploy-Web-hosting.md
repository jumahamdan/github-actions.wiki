# Deploy · Web hosting

Runs a configured website or application deployment/promotion through the supported Cloudflare, Vercel or Netlify adapter.

## When to use it

Use it for the provider actually hosting that product, after its candidate and destination have been approved. This reusable workflow runs only when a product caller invokes it.

## What it produces

A deployment receipt identifying the candidate, provider, target and result.

## Setup and limits

Each provider receives only its explicitly named existing token. Review any provider-side automatic deployment triggers to avoid duplicate or ungated deployment. A successful provider operation still needs the product’s deployed health checks; the web-delivery caller can add them with `health: true`. For Cloudflare/OpenNext, deploy the single bundled Worker file (not `.open-next/worker.js`), and use named staging and production Wrangler environments. Production is a second deployment of the same retained candidate, decided by the product owner; `promote` is rollback within one Worker. See the [Cloudflare flow](https://github.com/jumahamdan/github-actions/blob/3cb8469efa183eafc3ae711007bf80c2ae4d1094/docs/deployment.md#cloudflare-staging-check-production).

## Details

- [Configuration and operating guide](https://github.com/jumahamdan/github-actions/blob/3cb8469efa183eafc3ae711007bf80c2ae4d1094/docs/deployment.md)
- [Exact inputs, outputs and secret names](https://github.com/jumahamdan/github-actions/blob/3cb8469efa183eafc3ae711007bf80c2ae4d1094/docs/workflow-contracts.md#v2-web-deploy)
- [Workflow source](https://github.com/jumahamdan/github-actions/blob/3cb8469efa183eafc3ae711007bf80c2ae4d1094/.github/workflows/v2-web-deploy.yml)
- [All workflows](https://github.com/jumahamdan/github-actions/wiki/Workflow-index)
