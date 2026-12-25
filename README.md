# public-apis-json-api

> **Historical JSON snapshot.** This repository contains a generated catalog from the public-apis source list, not a live API service. The checked-in JSON is preserved for reference, without a freshness or availability guarantee.
>
> For current API discovery, browse [Reqistry](https://reqistry.dev/) or consult its [REST API reference](https://docs.reqistry.dev/api/overview). Reqistry has a separate API contract; do not assume it is a drop-in replacement for this JSON file.

A generated JSON catalog scraped from the [public-apis](https://github.com/public-apis/public-apis) repository with Puppeteer, organized by category.

<img src="./screenshot/screenshot.png" alt="example"/>
## What it contains 
 - 51 category
 - 1400+ api
 - Each category have an apis object
 - Each api object have:
   - Name
   - Description
   - Auth
   - Https
   - Cors
   - Link

### [View the historical JSON snapshot](./result/apis.json)


## Provenance and licensing

The original list comes from [public-apis/public-apis](https://github.com/public-apis/public-apis), which publishes its own [MIT license and attribution](https://github.com/public-apis/public-apis/blob/master/LICENSE). Preserve the upstream attribution.

The repository previously described its license as MIT, while `package.json` declares ISC; no root LICENSE file is present. The applicable terms for this repository's scraper code and generated data need clarification from the maintainer. This notice does not relicense any code or data.

## Historical source

The TypeScript scraper is under [src/](src/), with dependencies described in [package.json](package.json). Build and run steps have not been verified on a current toolchain.
