## [6.0.9](https://github.com/truss44/mcp-crypto-price/compare/v6.0.8...v6.0.9) (2026-12-22)

### Bug Fixes

* **deps:** override semver to patched versions (GHSA-rfgr-cjwv-66j6) ([#275](https://github.com/truss44/mcp-crypto-price/issues/275)) ([ba21be3](https://github.com/truss44/mcp-crypto-price/commit/ba21be3d6ea97de5e328e531d8da1a62978f9ab5))

## [6.0.8](https://github.com/truss44/mcp-crypto-price/compare/v6.0.7...v6.0.8) (2026-12-12)

### Bug Fixes

* **style:** remove em and en dashes across the codebase ([b900613](https://github.com/truss44/mcp-crypto-price/commit/b900613f85a635c9bd49ef4c5d74eadbef69716b))

## [6.0.7](https://github.com/truss44/mcp-crypto-price/compare/v6.0.6...v6.0.7) (2026-12-08)

### Bug Fixes

* **deps:** patch vulnerable transitive dependencies ([#270](https://github.com/truss44/mcp-crypto-price/issues/270)) ([8a8817a](https://github.com/truss44/mcp-crypto-price/commit/8a8817af35c06eb6e1d6fd6b0886ec57e6495314))

## [6.0.6](https://github.com/truss44/mcp-crypto-price/compare/v6.0.5...v6.0.6) (2026-12-07)

### Bug Fixes

* **ci:** correct quoting in node-version for release workflow ([5137a5f](https://github.com/truss44/mcp-crypto-price/commit/5137a5f0f8259d5310aa530d480a7aed0da58cda))

## [6.0.5](https://github.com/truss44/mcp-crypto-price/compare/v6.0.4...v6.0.5) (2026-12-07)

### Bug Fixes

* **build:** bump docker pnpm to 12.26.0 to match packageManager ([1538f96](https://github.com/truss44/mcp-crypto-price/commit/1538f96d054d7b4054f57caf32291636fc709447))

## [6.0.4](https://github.com/truss44/mcp-crypto-price/compare/v6.0.3...v6.0.4) (2026-11-24)

### Bug Fixes

* **deps:** patch @hono/node-server and minimatch advisories ([bb7e137](https://github.com/truss44/mcp-crypto-price/commit/bb7e1378485a53c2b85f6642f14ec61b34d3d920))

## [6.0.3](https://github.com/truss44/mcp-crypto-price/compare/v6.0.2...v6.0.3) (2026-09-06)

### Bug Fixes

* **deps:** use correct corepack hash and upgrade corepack in build configs ([6919e28](https://github.com/truss44/mcp-crypto-price/commit/6919e288104ce7392794851f7c4f04d8d3476460))

## [6.0.2](https://github.com/truss44/mcp-crypto-price/compare/v6.0.1...v6.0.2) (2026-08-31)

### Bug Fixes

* **commitlint:** assign config to variable before default export ([82196e0](https://github.com/truss44/mcp-crypto-price/commit/82196e0c8bffc2018c13108338102f846f229812))

## [6.0.1](https://github.com/truss44/mcp-crypto-price/compare/v6.0.0...v6.0.1) (2026-08-12)

### Bug Fixes

* **deps:** batch merge dependabot updates and fix all security vulnerabilities ([88459e8](https://github.com/truss44/mcp-crypto-price/commit/88459e8857ab3d0470380130ec6c02eed59eedde)), closes [#231](https://github.com/truss44/mcp-crypto-price/issues/231) [#228](https://github.com/truss44/mcp-crypto-price/issues/228)

## [6.0.0](https://github.com/truss44/mcp-crypto-price/compare/v5.1.0...v6.0.0) (2026-08-12)

### ⚠ BREAKING CHANGES

* MCP SDK upgraded from v1 to v2 packages. Server now
speaks the 2026-07-28 protocol revision with stateless compatibility
for 2025-era clients. Requires Node.js >=22.14.0.

- Replace @modelcontextprotocol/sdk with @modelcontextprotocol/server
  and @modelcontextprotocol/node (v2 package split)
- Remove unused hono dependency and its .npmrc override
- Migrate stdio entry point to serveStdio() from @modelcontextprotocol/server/stdio
- Migrate HTTP entry point to createMcpHandler() + toNodeHandler()
  with legacy: stateless for backward compatibility
- Change createServer() to return McpServer instead of low-level Server

### Features

* migrate to MCP SDK v2 and 2026-07-28 protocol ([5f865ba](https://github.com/truss44/mcp-crypto-price/commit/5f865baac66e32096db0f10645c3948f9d856843))

## [5.1.0](https://github.com/truss44/mcp-crypto-price/compare/v5.0.4...v5.1.0) (2026-07-02)

### Features

* update homepage to showcase all tools and prompts ([#212](https://github.com/truss44/mcp-crypto-price/issues/212)) ([b01df72](https://github.com/truss44/mcp-crypto-price/commit/b01df72f9140132d734b5dd253c9b1f6e8e48bc0))

## [5.0.4](https://github.com/truss44/mcp-crypto-price/compare/v5.0.3...v5.0.4) (2026-07-02)

### Bug Fixes

* update candlestick schema to match v3 API response shape ([9b1fc22](https://github.com/truss44/mcp-crypto-price/commit/9b1fc22b5792ef77b7bddff4d53e79626fa3a36a))

## [5.0.3](https://github.com/truss44/mcp-crypto-price/compare/v5.0.2...v5.0.3) (2026-07-02)

### Bug Fixes

* migrate candlestick tool to v3 /ta/{slug}/candlesticks endpoint ([72fc4ec](https://github.com/truss44/mcp-crypto-price/commit/72fc4ecf0c053f2168c3bbba342fa0a2544ad627))

## [5.0.2](https://github.com/truss44/mcp-crypto-price/compare/v5.0.1...v5.0.2) (2026-07-02)

### Bug Fixes

* normalize quote currency IDs for candlestick API and improve error messages ([04b9bfc](https://github.com/truss44/mcp-crypto-price/commit/04b9bfcfb2ffa629332e30e21fa1cc07466f9c7d))

## [5.0.1](https://github.com/truss44/mcp-crypto-price/compare/v5.0.0...v5.0.1) (2026-07-02)

### Bug Fixes

* add structuredContent to all early return and error paths ([455db5c](https://github.com/truss44/mcp-crypto-price/commit/455db5ca340484efbc2fc586fd7a78391a7817c5))

## [5.0.0](https://github.com/truss44/mcp-crypto-price/compare/v4.0.1...v5.0.0) (2026-07-02)

### ⚠ BREAKING CHANGES

* Tool names changed from dot-notation to hyphen-based
  price.get       -> price-get
  price.convert   -> price-convert
  market.analysis -> market-analysis
  market.global   -> market-global
  market.rates    -> market-rates
  market.exchanges -> market-exchanges
  assets.top      -> assets-top
  assets.search   -> assets-search
  assets.info     -> assets-info
  assets.compare  -> assets-compare
  analysis.historical -> analysis-historical
  analysis.technical  -> analysis-technical
  analysis.candlestick -> analysis-candlestick

### Bug Fixes

* revert dot-notation to hyphen-based tool names for MCP spec compliance ([120942a](https://github.com/truss44/mcp-crypto-price/commit/120942a901c59d5b20d11ae37cb598ba9c1e3e93))

## [4.0.1](https://github.com/truss44/mcp-crypto-price/compare/v4.0.0...v4.0.1) (2026-07-02)

### Bug Fixes

* upgrade CodeQL action to v4 to fix deprecation warning ([7826f4e](https://github.com/truss44/mcp-crypto-price/commit/7826f4edd98bc06c97f80b02dba816c114347d0f))

## [4.0.0](https://github.com/truss44/mcp-crypto-price/compare/v3.7.0...v4.0.0) (2026-07-02)

### ⚠ BREAKING CHANGES

* Tool names changed from kebab-case to dot-notation
  get-crypto-price      -> price.get
  get-market-analysis   -> market.analysis
  get-historical-analysis -> analysis.historical
  get-top-assets        -> assets.top
  get-technical-analysis -> analysis.technical
  get-rates             -> market.rates
  get-exchanges         -> market.exchanges
  search-assets         -> assets.search
  get-global-metrics    -> market.global
  compare-crypto        -> assets.compare
  get-candlestick-data  -> analysis.candlestick
  get-price-conversion  -> price.convert
  get-asset-info        -> assets.info

### Features

* add outputSchema and dot-notation tool names for Smithery AI scoring ([d253884](https://github.com/truss44/mcp-crypto-price/commit/d2538849ffc4f9b89ccd8197057814e8f0adfc20))

## [3.7.0](https://github.com/truss44/mcp-crypto-price/compare/v3.6.0...v3.7.0) (2026-07-02)

### Features

* add 6 new prompts to README and CLAUDE.md ([99e7e13](https://github.com/truss44/mcp-crypto-price/commit/99e7e13d80a9b50e4f87ef00597a7c1d19650e66))

## [3.6.0](https://github.com/truss44/mcp-crypto-price/compare/v3.5.12...v3.6.0) (2026-07-02)

### Features

* new tools and MCP best practices ([#203](https://github.com/truss44/mcp-crypto-price/issues/203)) ([e51c2c6](https://github.com/truss44/mcp-crypto-price/commit/e51c2c6fb075e25e7d66cd3f4fe470e394908795)), closes [#196](https://github.com/truss44/mcp-crypto-price/issues/196) [#197](https://github.com/truss44/mcp-crypto-price/issues/197) [#198](https://github.com/truss44/mcp-crypto-price/issues/198) [#199](https://github.com/truss44/mcp-crypto-price/issues/199) [#200](https://github.com/truss44/mcp-crypto-price/issues/200) [#201](https://github.com/truss44/mcp-crypto-price/issues/201)

## [3.5.12](https://github.com/truss44/mcp-crypto-price/compare/v3.5.11...v3.5.12) (2026-04-12)

### Bug Fixes

* make COINCAP_API_KEY required instead of optional ([a9a0c1f](https://github.com/truss44/mcp-crypto-price/commit/a9a0c1fe87b497522e5780bc7090c7dd1addba66))

## [3.5.11](https://github.com/truss44/mcp-crypto-price/compare/v3.5.10...v3.5.11) (2026-04-12)

### Bug Fixes

* add comprehensive tests for technical analysis response normalization ([b6d68ec](https://github.com/truss44/mcp-crypto-price/commit/b6d68ecf2765268470175733a21cbbb1adc19d64))

## [3.5.10](https://github.com/truss44/mcp-crypto-price/compare/v3.5.9...v3.5.10) (2026-04-12)

### Bug Fixes

* add fetchInterval parameter to technical analysis endpoint ([90f2899](https://github.com/truss44/mcp-crypto-price/commit/90f28992d2cb9611b8b41f0c9d6bc12ada80e3a2))

## [3.5.9](https://github.com/truss44/mcp-crypto-price/compare/v3.5.8...v3.5.9) (2026-04-12)

### Bug Fixes

* clarify tool naming convention in documentation ([becd8bd](https://github.com/truss44/mcp-crypto-price/commit/becd8bd025307df6b174f82e38280aeb201b40e2))

## [3.5.8](https://github.com/truss44/mcp-crypto-price/compare/v3.5.7...v3.5.8) (2026-04-12)

### Reverts

* change tool names back to kebab-case (from dot-notation) ([df92472](https://github.com/truss44/mcp-crypto-price/commit/df924724d4a7e649047855f0dd793cae8226e0a2))

## [3.5.7](https://github.com/truss44/mcp-crypto-price/compare/v3.5.6...v3.5.7) (2026-04-12)

### Bug Fixes

* enable server card endpoint for Smithery discovery ([12adc7c](https://github.com/truss44/mcp-crypto-price/commit/12adc7cdb91d2d34920fd3fd230571c9465b0bba))

## [3.5.6](https://github.com/truss44/mcp-crypto-price/compare/v3.5.5...v3.5.6) (2026-04-12)

### Bug Fixes

* add missing tools to HTTP server card (technical-analysis, rates, exchanges) ([cc2411c](https://github.com/truss44/mcp-crypto-price/commit/cc2411c2e56e9b3e2b67c2f457c862cc867d5333))

## [3.5.3](https://github.com/truss44/mcp-crypto-price/compare/v3.5.2...v3.5.3) (2026-04-12)

### Reverts

* remove explicit CodeQL workflow, use default setup ([783f060](https://github.com/truss44/mcp-crypto-price/commit/783f06021d6d53483151deaa119a3ddd986e2b43))

## [3.5.2](https://github.com/truss44/mcp-crypto-price/compare/v3.5.1...v3.5.2) (2026-04-12)

### Bug Fixes

* add simple annotation to latest tag ([3260b37](https://github.com/truss44/mcp-crypto-price/commit/3260b37c93d1a5d34eea86a7825b320e30638cde))

## [3.5.1](https://github.com/truss44/mcp-crypto-price/compare/v3.5.0...v3.5.1) (2026-04-12)

### Bug Fixes

* force push latest tag to remote ([f7eed1e](https://github.com/truss44/mcp-crypto-price/commit/f7eed1ec43db71ed86fbf36801c0629d089d08b7))

## [3.5.0](https://github.com/truss44/mcp-crypto-price/compare/v3.4.1...v3.5.0) (2026-04-12)

### Features

* add latest tag that auto-updates to latest release ([47e6153](https://github.com/truss44/mcp-crypto-price/commit/47e61533148a27cd89b67c66ea77a6360c6bf319))

### Bug Fixes

* correct semantic-release exec plugin configuration ([fbe32d0](https://github.com/truss44/mcp-crypto-price/commit/fbe32d0affbaca8703012d29506ee56581c74249))
* use HEAD instead of version tag for latest tag ([97d9b98](https://github.com/truss44/mcp-crypto-price/commit/97d9b98dd030b73fb912a3d6a0bfab985d133456))

## [3.5.0](https://github.com/truss44/mcp-crypto-price/compare/v3.4.1...v3.5.0) (2026-04-12)

### Features

* add latest tag that auto-updates to latest release ([47e6153](https://github.com/truss44/mcp-crypto-price/commit/47e61533148a27cd89b67c66ea77a6360c6bf319))

### Bug Fixes

* correct semantic-release exec plugin configuration ([fbe32d0](https://github.com/truss44/mcp-crypto-price/commit/fbe32d0affbaca8703012d29506ee56581c74249))

## [3.4.1](https://github.com/truss44/mcp-crypto-price/compare/v3.4.0...v3.4.1) (2026-04-12)

### Bug Fixes

* restore @semantic-release/git after adding github-actions bypass ([7bd2a88](https://github.com/truss44/mcp-crypto-price/commit/7bd2a8856f23c97f598954ad662fd9167c768bbc))
* use GH_TOKEN PAT for release to bypass branch protection ([31877a7](https://github.com/truss44/mcp-crypto-price/commit/31877a751e486d0452c3350618e40db4ce01c7ed))

## [3.3.1](https://github.com/truss44/mcp-crypto-price/compare/v3.3.0...v3.3.1) (2026-03-24)

### Bug Fixes

* add homepage landing page for the MCP crypto tool ([#148](https://github.com/truss44/mcp-crypto-price/issues/148)) ([c5102b5](https://github.com/truss44/mcp-crypto-price/commit/c5102b5f376dc601792cb8b1c1ae303f663d2083)), closes [#146](https://github.com/truss44/mcp-crypto-price/issues/146)

## [3.3.0](https://github.com/truss44/mcp-crypto-price/compare/v3.2.0...v3.3.0) (2026-03-24)

### Features

* add homepage landing page for the MCP crypto tool ([#147](https://github.com/truss44/mcp-crypto-price/issues/147)) ([35a8998](https://github.com/truss44/mcp-crypto-price/commit/35a89982e7bb561b03090d43049c625957153c25)), closes [#146](https://github.com/truss44/mcp-crypto-price/issues/146)

## [3.2.0](https://github.com/truss44/mcp-crypto-price/compare/v3.1.0...v3.2.0) (2026-03-23)

### Features

* add MCP tool annotations and parameter descriptions to HTTP discovery ([#145](https://github.com/truss44/mcp-crypto-price/issues/145)) ([95fe758](https://github.com/truss44/mcp-crypto-price/commit/95fe758d46f8030151795e175f65b53b3207ad10)), closes [#144](https://github.com/truss44/mcp-crypto-price/issues/144)

## [3.1.0](https://github.com/truss44/mcp-crypto-price/compare/v3.0.4...v3.1.0) (2026-03-21)

### Features

* improve Smithery score - complete annotations, descriptions, optional config ([#143](https://github.com/truss44/mcp-crypto-price/issues/143)) ([25d39a0](https://github.com/truss44/mcp-crypto-price/commit/25d39a0da4de64e4c6ff402c337e98e8c9bd3b58))

## [3.0.4](https://github.com/truss44/mcp-crypto-price/compare/v3.0.3...v3.0.4) (2026-03-21)

### Bug Fixes

* align schemas with CoinCap v3 API drift ([#142](https://github.com/truss44/mcp-crypto-price/issues/142)) ([f92158b](https://github.com/truss44/mcp-crypto-price/commit/f92158b258832f7725db3d4c3ffc89b013851d49)), closes [#141](https://github.com/truss44/mcp-crypto-price/issues/141)

## [3.0.3](https://github.com/truss44/mcp-crypto-price/compare/v3.0.2...v3.0.3) (2026-03-21)

### Bug Fixes

* resolve HTTP 404 and COINCAP_API_KEY not applied when connecting via query params ([#140](https://github.com/truss44/mcp-crypto-price/issues/140)) ([8f333ff](https://github.com/truss44/mcp-crypto-price/commit/8f333ffef6cb0a6c3be5e28f3605839324c8ff18)), closes [#138](https://github.com/truss44/mcp-crypto-price/issues/138)

## [3.0.2](https://github.com/truss44/mcp-crypto-price/compare/v3.0.1...v3.0.2) (2026-03-21)

### Bug Fixes

* resolve 404 and missing API key when connecting via query params ([#139](https://github.com/truss44/mcp-crypto-price/issues/139)) ([6a6a842](https://github.com/truss44/mcp-crypto-price/commit/6a6a8421c9f1f07ff228ed62346900870e3d7649)), closes [#138](https://github.com/truss44/mcp-crypto-price/issues/138)

## [3.0.1](https://github.com/truss44/mcp-crypto-price/compare/v3.0.0...v3.0.1) (2026-03-21)

### Bug Fixes

* add .well-known/mcp/server-card.json endpoint for Smithery discovery ([#137](https://github.com/truss44/mcp-crypto-price/issues/137)) ([94546e0](https://github.com/truss44/mcp-crypto-price/commit/94546e094dc2de6d90303aed9053afb254bab105))

## [3.0.0](https://github.com/truss44/mcp-crypto-price/compare/v2.6.1...v3.0.0) (2026-03-21)

### ⚠ BREAKING CHANGES

* COINCAP_API_KEY environment variable is now required.
The CoinCap v2 API has been sunset. All requests now use v3 exclusively.
A free API key can be obtained at https://pro.coincap.io/dashboard

### Features

* remove CoinCap v2 API support, require API key for v3 ([#136](https://github.com/truss44/mcp-crypto-price/issues/136)) ([cab9710](https://github.com/truss44/mcp-crypto-price/commit/cab971017838b88df3dfcb2d9a91a031038dab9b)), closes [#135](https://github.com/truss44/mcp-crypto-price/issues/135)

## [2.6.1](https://github.com/truss44/mcp-crypto-price/compare/v2.6.0...v2.6.1) (2026-03-21)

### Bug Fixes

* update smithery.yaml to use HTTP transport and icon field ([4815fc0](https://github.com/truss44/mcp-crypto-price/commit/4815fc078270718aefd15653a5d73452e9898824))

## [2.6.0](https://github.com/truss44/mcp-crypto-price/compare/v2.5.0...v2.6.0) (2026-03-21)

### Features

* add icon to mcp server ([#133](https://github.com/truss44/mcp-crypto-price/issues/133)) ([809e333](https://github.com/truss44/mcp-crypto-price/commit/809e3335df46e697e5ebb25db117a9f24ad6e452)), closes [#131](https://github.com/truss44/mcp-crypto-price/issues/131) [#130](https://github.com/truss44/mcp-crypto-price/issues/130)
* update icon ([#134](https://github.com/truss44/mcp-crypto-price/issues/134)) ([a852c19](https://github.com/truss44/mcp-crypto-price/commit/a852c198d90e17dfb5108ea68ded2e89f763be07)), closes [#131](https://github.com/truss44/mcp-crypto-price/issues/131) [#130](https://github.com/truss44/mcp-crypto-price/issues/130)

### Bug Fixes

* remove unsupported MCP tool icons metadata ([9b16dbb](https://github.com/truss44/mcp-crypto-price/commit/9b16dbb2597f4df0f88d3b4efecdabbab78994e3))

## [2.5.0](https://github.com/truss44/mcp-crypto-price/compare/v2.4.0...v2.5.0) (2026-03-21)

### Features

* improve Smithery quality score ([b94054e](https://github.com/truss44/mcp-crypto-price/commit/b94054e705d85f5eb5a4f4952e8d1bb49fb5ff89))

### Bug Fixes

* rename iconUrl to icon in smithery.yaml ([a0f0757](https://github.com/truss44/mcp-crypto-price/commit/a0f0757438967ab5dc4cdaca7736cfaccfbe43dc))

## [2.4.0](https://github.com/truss44/mcp-crypto-price/compare/v2.3.2...v2.4.0) (2026-03-21)

### Features

* improve Smithery quality score ([#130](https://github.com/truss44/mcp-crypto-price/issues/130)) ([28b4df8](https://github.com/truss44/mcp-crypto-price/commit/28b4df8b173b1791995155f4acd8a90863de990e))

## [2.3.2](https://github.com/truss44/mcp-crypto-price/compare/v2.3.1...v2.3.2) (2026-03-21)

### Bug Fixes

* route POST / to MCP handler, reserve GET / for health checks ([821b2cd](https://github.com/truss44/mcp-crypto-price/commit/821b2cde160755bb892fd67238015901ebd2eb40))
* serve 200 on root path for default health check probes ([3b0491b](https://github.com/truss44/mcp-crypto-price/commit/3b0491b462c1c5065a726255ae49acc38fd52681))

## [2.3.1](https://github.com/truss44/mcp-crypto-price/compare/v2.3.0...v2.3.1) (2026-03-21)

### Bug Fixes

* add health check endpoint and Dockerfile HEALTHCHECK for Coolify ([#127](https://github.com/truss44/mcp-crypto-price/issues/127)) ([1ed1675](https://github.com/truss44/mcp-crypto-price/commit/1ed1675f3dcd627e4442de52be3f95bc2c187eaa))

## [2.3.0](https://github.com/truss44/mcp-crypto-price/compare/v2.2.0...v2.3.0) (2026-03-21)

### Features

* replace Smithery with native MCP HTTP transport for Coolify deployment ([#125](https://github.com/truss44/mcp-crypto-price/issues/125)) ([2863561](https://github.com/truss44/mcp-crypto-price/commit/28635613edcbee6be776b36ea117dc0a15df0ec3)), closes [#124](https://github.com/truss44/mcp-crypto-price/issues/124)

### Bug Fixes

* update release workflow to use unified build script ([#126](https://github.com/truss44/mcp-crypto-price/issues/126)) ([063f161](https://github.com/truss44/mcp-crypto-price/commit/063f161361bd85af450a013f6b712bf7c63bd8d2))

## [2.2.0](https://github.com/truss44/mcp-crypto-price/compare/v2.1.5...v2.2.0) (2026-03-21)

### Features

* add get-top-assets tool and support asset lookup by name ([2c113d1](https://github.com/truss44/mcp-crypto-price/commit/2c113d146605bfb3ed5145fb9ad8c56bb4e41f2f))

### Bug Fixes

* resolve 4 high-priority bugs ([#114](https://github.com/truss44/mcp-crypto-price/issues/114), [#115](https://github.com/truss44/mcp-crypto-price/issues/115), [#116](https://github.com/truss44/mcp-crypto-price/issues/116), [#117](https://github.com/truss44/mcp-crypto-price/issues/117)) ([#122](https://github.com/truss44/mcp-crypto-price/issues/122)) ([fe77be7](https://github.com/truss44/mcp-crypto-price/commit/fe77be7f35bb9eaab4f8d49bb2ffe3e1b33fc8f6))
* resolve 4 high-priority issues ([#118](https://github.com/truss44/mcp-crypto-price/issues/118), [#119](https://github.com/truss44/mcp-crypto-price/issues/119), [#120](https://github.com/truss44/mcp-crypto-price/issues/120), [#121](https://github.com/truss44/mcp-crypto-price/issues/121)) ([#123](https://github.com/truss44/mcp-crypto-price/issues/123)) ([1d7e3ae](https://github.com/truss44/mcp-crypto-price/commit/1d7e3ae3b515c569e6e289b66515873eb168287c))

## [2.1.5](https://github.com/truss44/mcp-crypto-price/compare/v2.1.4...v2.1.5) (2026-02-27)

### Bug Fixes

* bump semantic-release packages and add empty resource/prompt handlers ([f82c856](https://github.com/truss44/mcp-crypto-price/commit/f82c8560b46891f5e2828fe4355c5a103e9c182d))
* replace empty resource/prompt handlers with server-info resource ([6525679](https://github.com/truss44/mcp-crypto-price/commit/6525679a0846d4702e6edeef92ba17ebae37a296))

## [2.1.4](https://github.com/truss44/mcp-crypto-price/compare/v2.1.3...v2.1.4) (2026-02-14)

### Bug Fixes

* add Windows cmd.exe config and Smithery CLI usage notes ([d210cdb](https://github.com/truss44/mcp-crypto-price/commit/d210cdbbfecfd0fe411a38724379d11d9c6aee76))
* disable GitHub release labels in semantic-release config ([6947c17](https://github.com/truss44/mcp-crypto-price/commit/6947c179b7448cfbd0d8deee29527bc18b0c64f2))
* improve module exports and add sandbox server support ([a6212b3](https://github.com/truss44/mcp-crypto-price/commit/a6212b38eaca2029f951957403440e730ecd88c9))

## [2.1.3](https://github.com/truss44/mcp-crypto-price/compare/v2.1.2...v2.1.3) (2025-12-05)

### Bug Fixes

* **security:** bump semantic-release from 24.2.3 to 25.0.2 ([314a9a3](https://github.com/truss44/mcp-crypto-price/commit/314a9a34a0a5b921e2153854192070d42997dd18))

## [2.1.2](https://github.com/truss44/mcp-crypto-price/compare/v2.1.1...v2.1.2) (2025-11-25)

### Bug Fixes

* improve stdio transport startup detection with CLI run check ([6ac7376](https://github.com/truss44/mcp-crypto-price/commit/6ac7376138d6fe1cce590a54f7435430c711ee42))

## [2.1.1](https://github.com/truss44/mcp-crypto-price/compare/v2.1.0...v2.1.1) (2025-10-02)

### Bug Fixes

* update Jest config and dependencies for ESM support ([#63](https://github.com/truss44/mcp-crypto-price/issues/63)) ([618ce84](https://github.com/truss44/mcp-crypto-price/commit/618ce84aae409f5e945ff130d16858daf43e97f8))

## [2.1.0](https://github.com/truss44/mcp-crypto-price/compare/v2.0.0...v2.1.0) (2025-09-09)

### Features

* add HTTP transport support with build configs and SSH signing docs ([#54](https://github.com/truss44/mcp-crypto-price/issues/54)) ([692aced](https://github.com/truss44/mcp-crypto-price/commit/692aced77ae4153636176e96dc5d7d756408995f))

## [2.0.0](https://github.com/truss44/mcp-crypto-price/compare/v1.2.0...v2.0.0) (2025-09-08)

### ⚠ BREAKING CHANGES

* add conventional-changelog-conventionalcommits dependency for… (#53)
* enable debug logs and use conventionalcommits preset for semantic-release (#52)
* add SSH commit signing configuration to release workflow (#51)
* **deps:** bump the github-actions group across 1 directory with 2 updates (#49)
* add HTTP server support and upgrade to MCP SDK v1.17.3 (#50)

### Features

* add HTTP server support and upgrade to MCP SDK v1.17.3 ([#50](https://github.com/truss44/mcp-crypto-price/issues/50)) ([890d5c5](https://github.com/truss44/mcp-crypto-price/commit/890d5c5adf0d0972a199d548a1eebb1830f91cdb))
* add SSH commit signing configuration to release workflow ([#51](https://github.com/truss44/mcp-crypto-price/issues/51)) ([a9cd461](https://github.com/truss44/mcp-crypto-price/commit/a9cd461683a5b090ea32f8db74b2b5059dde2158))

### Miscellaneous Chores

* add conventional-changelog-conventionalcommits dependency for… ([#53](https://github.com/truss44/mcp-crypto-price/issues/53)) ([008fce2](https://github.com/truss44/mcp-crypto-price/commit/008fce270a392f11dc783337d197367f89d5283d))
* **deps:** bump the github-actions group across 1 directory with 2 updates ([#49](https://github.com/truss44/mcp-crypto-price/issues/49)) ([be77ee9](https://github.com/truss44/mcp-crypto-price/commit/be77ee9803e54613219b1ed94eab0aa12a31f17b))
* enable debug logs and use conventionalcommits preset for semantic-release ([#52](https://github.com/truss44/mcp-crypto-price/issues/52)) ([3024d1d](https://github.com/truss44/mcp-crypto-price/commit/3024d1d9244ac27f973292fc636c63f30ff34828))

# [1.2.0](https://github.com/truss44/mcp-crypto-price/compare/v1.1.1...v1.2.0) (2025-05-18)


### Features

* enable GPG signing for semantic-release git commits ([#21](https://github.com/truss44/mcp-crypto-price/issues/21)) ([f14ec1c](https://github.com/truss44/mcp-crypto-price/commit/f14ec1ce282057da1352cca3d9caea7469a6db46))


### Performance Improvements

* security updates ([ba17b96](https://github.com/truss44/mcp-crypto-price/commit/ba17b96964d974d1cf3260cc8aa1248b293baaa5))
* update package-lock.json dependencies ([#20](https://github.com/truss44/mcp-crypto-price/issues/20)) ([8ba64f3](https://github.com/truss44/mcp-crypto-price/commit/8ba64f3c8f2f9c93b37220572397e45ff1b4f3fb))

## [1.1.1](https://github.com/truss44/mcp-crypto-price/compare/v1.1.0...v1.1.1) (2025-03-17)


### Bug Fixes

* removing original distro ([111e4d7](https://github.com/truss44/mcp-crypto-price/commit/111e4d7b1c245f47c4a18b72f585826a3347cc7f))

# [1.1.0](https://github.com/truss44/mcp-crypto-price/compare/v1.0.4...v1.1.0) (2025-03-17)


### Features

* adding v3 with v2 backwards compatibility ([ecfa9e4](https://github.com/truss44/mcp-crypto-price/commit/ecfa9e4cb8e1d25faf86ba57f39269670d36229a))
