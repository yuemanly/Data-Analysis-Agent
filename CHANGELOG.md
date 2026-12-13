# Changelog

All notable changes to Business Analytics Agent are documented in this file.

## 1.0.0 (2026-12-13)

### Features

* cloud login system with per-user token quota (Railway only) ([a3a9354](https://github.com/yuemanly/Data-Analysis-Agent/commit/a3a9354807abc727f24eae796dce8800c9591c82))
* cost event ledger, team profiles and workflow token budgets ([2f1a66b](https://github.com/yuemanly/Data-Analysis-Agent/commit/2f1a66b458fe34f21c87cf30df4ba924a48b4291))
* deliver governed analysis, remote training and bounded datasets ([0b5c8c9](https://github.com/yuemanly/Data-Analysis-Agent/commit/0b5c8c9675106aab19688f2640deff761d53a905))
* **llm:** add Infistar provider, drop AtlasCloud and claude ([42f570a](https://github.com/yuemanly/Data-Analysis-Agent/commit/42f570afb3c136507424b6bb4ddd4bc4279fde66))
* logout button, icon optimization, user agreement ([99a934a](https://github.com/yuemanly/Data-Analysis-Agent/commit/99a934a851b38fc5980659bc2e035c4e5cd24e1e))
* production-grade multi-tenant data isolation ([70c65c6](https://github.com/yuemanly/Data-Analysis-Agent/commit/70c65c6e942cb7456b267625a81d0224fa2f2fef))
* support cloud deployment with auto LLM config and disclaimer banner ([99cc175](https://github.com/yuemanly/Data-Analysis-Agent/commit/99cc175afc557b38f0c5a06902a03615cb90dd8f))
* switch auth from username to email + verification code ([6323e16](https://github.com/yuemanly/Data-Analysis-Agent/commit/6323e16434d7904f7c0d801c10dfc3388d4133fc))
* token quota indicator in sidebar footer (cloud-only) ([5492389](https://github.com/yuemanly/Data-Analysis-Agent/commit/549238931e79a768fddb91c1bafe97b57c28d135))
* **ui:** skill-based welcome hints and motion polish ([3c59186](https://github.com/yuemanly/Data-Analysis-Agent/commit/3c5918607a56ed5f96014da7251d295b06435fdd))

### Bug Fixes

* add missing system libs for numpy/sklearn/matplotlib on slim image ([6e30522](https://github.com/yuemanly/Data-Analysis-Agent/commit/6e30522f80a6ee83fb4ededd3dcd1921efa9f4d2))
* add parents=True to mkdir calls in datasource blueprint ([ed1f353](https://github.com/yuemanly/Data-Analysis-Agent/commit/ed1f3530ae8aca71831fdd05a73eeefb57a2c6f3))
* chat.py syntax error — wrong indentation in memory consolidation try/except ([ae4aa04](https://github.com/yuemanly/Data-Analysis-Agent/commit/ae4aa04d463da0706b78dac75d8934655c9f00f8))
* Cloudflare 1010 — add User-Agent header to Resend API call ([b873409](https://github.com/yuemanly/Data-Analysis-Agent/commit/b87340956438789a2c7f40e2928151c897cdbbef))
* **dashboard:** prevent embedded chart clipping ([12c5066](https://github.com/yuemanly/Data-Analysis-Agent/commit/12c5066f98ed1fbaa18489bfd488e0614f0b51cb))
* **deps:** address Dependabot alerts ([746d4c9](https://github.com/yuemanly/Data-Analysis-Agent/commit/746d4c9ae6c038a3ad6f5fe7293370395113f783))
* **deps:** patch cross-spawn and minimatch ([d68b3ca](https://github.com/yuemanly/Data-Analysis-Agent/commit/d68b3caace2fd374df51c1764177a0d26f2f2aa2))
* **desktop:** default standalone packages to local mode ([25b241e](https://github.com/yuemanly/Data-Analysis-Agent/commit/25b241e03d91ae2c8b7d6c49b764c94b7a74aae7))
* exclude private documents and local regressions from publication ([361ffb7](https://github.com/yuemanly/Data-Analysis-Agent/commit/361ffb770bfd18157579c676cd1cc074b4254f66))
* graceful degradation when agent.memory module is not deployed ([fb07383](https://github.com/yuemanly/Data-Analysis-Agent/commit/fb073830071d4900d3d2370a624eac88b5a24b3b))
* improve chart recommendation confidence ([135460b](https://github.com/yuemanly/Data-Analysis-Agent/commit/135460be92dd65e4522900404cab3dc42feaae8a))
* install unixODBC in macOS build ([c2dc54b](https://github.com/yuemanly/Data-Analysis-Agent/commit/c2dc54bd17786499702dc3c9a2229a48f56d0368))
* log Resend HTTP error body to diagnose 403 ([452d51b](https://github.com/yuemanly/Data-Analysis-Agent/commit/452d51befb8bb246d7aa825e3c5e04d1054f7a9e))
* login page CSP compliance + logo + branding ([5144649](https://github.com/yuemanly/Data-Analysis-Agent/commit/5144649183486212bb69163002ed75dc5f5374ed))
* login page JS blocked by CSP — extract to external file ([2779264](https://github.com/yuemanly/Data-Analysis-Agent/commit/27792647fdd44f2ad4a356e0ac11659e12ed53a7))
* login page tab title 云端演示登录 → 登录 ([5eef002](https://github.com/yuemanly/Data-Analysis-Agent/commit/5eef0022be283539c61a23afd1777458fc9f6ef2))
* make api.memory blueprint import optional ([fd6b560](https://github.com/yuemanly/Data-Analysis-Agent/commit/fd6b5609fc225e524c9dfe3381da6635307cd7e2))
* **packaging:** exclude PyArrow test fixtures from desktop bundles ([b87e782](https://github.com/yuemanly/Data-Analysis-Agent/commit/b87e782a19b6c752756dfb3e5bc2e04097548a5e))
* Railway blocks SMTP — add Resend HTTP API as primary sender ([5547664](https://github.com/yuemanly/Data-Analysis-Agent/commit/554766459ac79abc8cbfbfff65b36c7e3bdddc3b))
* **release:** enable automated semantic-release workflow and changelog generation ([cb5b8e5](https://github.com/yuemanly/Data-Analysis-Agent/commit/cb5b8e552cfe05f2c5b2d4f96d4d1b3c4f7dc304))
* restore Test/ ignore rule (all test files are local-only) ([ed17311](https://github.com/yuemanly/Data-Analysis-Agent/commit/ed17311c87738160f95863e2ac388423ce7a4d52))
* SMTP Network unreachable — add IPv4 force + 587 fallback ([e0e19f3](https://github.com/yuemanly/Data-Analysis-Agent/commit/e0e19f3c8fe1a082b7ae7d1a09b513a6652e62e5))
* support SQL Server connections ([90cb130](https://github.com/yuemanly/Data-Analysis-Agent/commit/90cb130511214bd3b4caeca91c08b62d42b9da1e))
* switch Railway from Railpack to Dockerfile builder ([a6c9e1d](https://github.com/yuemanly/Data-Analysis-Agent/commit/a6c9e1d7605c059b881aeb18c0bd0159fe073f96))
* **ui:** keep skill, knowledge and MCP panels above chat content ([#83](https://github.com/yuemanly/Data-Analysis-Agent/issues/83)) ([61878cd](https://github.com/yuemanly/Data-Analysis-Agent/commit/61878cd9f7ed79ce320256513ba23ed08c38685d))
* User_Agreement.md excluded from Docker build by .dockerignore ([142bb8b](https://github.com/yuemanly/Data-Analysis-Agent/commit/142bb8b92d36761f49e916d6bf6576487e2f0841))

## [1.5.3](https://github.com/Zafer-Liu/Data-Analysis-Agent/compare/v1.5.2...v1.5.3) (2026-12-07)

### Bug Fixes

* **dashboard:** prevent embedded chart clipping ([12c5066](https://github.com/Zafer-Liu/Data-Analysis-Agent/commit/12c5066f98ed1fbaa18489bfd488e0614f0b51cb))
* **deps:** address Dependabot alerts ([746d4c9](https://github.com/Zafer-Liu/Data-Analysis-Agent/commit/746d4c9ae6c038a3ad6f5fe7293370395113f783))
* **deps:** patch cross-spawn and minimatch ([d68b3ca](https://github.com/Zafer-Liu/Data-Analysis-Agent/commit/d68b3caace2fd374df51c1764177a0d26f2f2aa2))
* **release:** enable automated semantic-release workflow and changelog generation ([cb5b8e5](https://github.com/Zafer-Liu/Data-Analysis-Agent/commit/cb5b8e552cfe05f2c5b2d4f96d4d1b3c4f7dc304))
