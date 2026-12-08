# Third-party dependency inventory: HydraFlow

Generated from the lockfiles and manifests at commit 78540af8e (branch staging). Python licenses are taken from PyPI package metadata for the locked version; npm licenses are taken from the `license` field recorded in each `package-lock.json`. A machine-readable copy is in `third-party-dependencies.csv` alongside this file.

## Summary

- Python packages (distinct name and version): 92
- npm packages (distinct name and version): 280
- Container base images: 5
- Third-party GitHub Actions: 23
- Entries flagged for review: 18

### Licenses by count

| License | Packages |
|---|---|
| MIT | 274 |
| BSD-3-Clause | 17 |
| ISC | 16 |
| MPL-2.0 | 15 |
| Apache-2.0 | 13 |
| MIT License | 7 |
| BSD License | 4 |
| Apache Software License | 3 |
| BSD-2-Clause | 3 |
| PSF-2.0 | 2 |
| Mozilla Public License 2.0 (MPL 2.0) | 2 |
| MIT-0 | 2 |
| 0BSD | 2 |
| Apache-2.0 license | 1 |
| MIT AND PSF-2.0 | 1 |
| BSD | 1 |
| Apache-2.0 OR BSD-2-Clause | 1 |
| UNKNOWN | 1 |
| MIT license | 1 |
| Dual License | 1 |
| PSF | 1 |
| Apache 2.0 | 1 |
| Artistic License | 1 |
| BlueOak-1.0.0 | 1 |
| CC0-1.0 | 1 |

## Flagged for review

Strong copyleft (GPL, LGPL, AGPL and similar), weak file-level copyleft (MPL, EPL), and packages whose license could not be determined from metadata. Weak copyleft obligations attach to the licensed files themselves, not to code that uses them. Each flagged entry still needs a human check of the actual license text.

| Package | Version | License | Scope | Used in | Flag |
|---|---|---|---|---|---|
| certifi | 2026.1.4 | MPL-2.0 | transitive | (root) | weak copyleft (file-level; MPL/EPL style) |
| hypothesis | 6.151.9 | MPL-2.0 | direct | (root) | weak copyleft (file-level; MPL/EPL style) |
| pathspec | 1.1.0 | Mozilla Public License 2.0 (MPL 2.0) | transitive | (root) | weak copyleft (file-level; MPL/EPL style) |
| pytest-base-url | 2.1.0 | Mozilla Public License 2.0 (MPL 2.0) | transitive | (root) | weak copyleft (file-level; MPL/EPL style) |
| pytest-rerunfailures | 16.1 | MPL-2.0 | direct | (root) | weak copyleft (file-level; MPL/EPL style) |
| lightningcss | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-android-arm64 | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-darwin-arm64 | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-darwin-x64 | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-freebsd-x64 | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-linux-arm-gnueabihf | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-linux-arm64-gnu | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-linux-arm64-musl | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-linux-x64-gnu | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-linux-x64-musl | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-win32-arm64-msvc | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-win32-x64-msvc | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |

### Reviewed and resolved

Flagged entries that a person has reviewed. Decisions are recorded in `resolutions.json`.

| Package | Version | License | Scope | Used in | Flag |
|---|---|---|---|---|---|
| playwright | 1.58.0 | UNKNOWN | transitive | (root) | resolved: Apache-2.0; license not declared in PyPI metadata (confirmed by Travis Frisinger, 2026-12-08) |

## Container base images

| Image | Dockerfile(s) |
|---|---|
| `mcr.microsoft.com/playwright/python:v1.49.0-noble` | Dockerfile.playwright |
| `nginx:1.27-alpine` | src/ui/Dockerfile.ui |
| `node:20-alpine` | src/ui/Dockerfile.ui |
| `node:20-slim` | Dockerfile.factory |
| `python:3.11-slim` | Dockerfile.agent, Dockerfile.agent-base, gateway/Dockerfile |

## GitHub Actions

| Action | Workflow(s) |
|---|---|
| `actions/cache@v4` | .github/workflows/ci.yml |
| `actions/checkout@v4` | .github/workflows/arch-regen.yml, .github/workflows/build-agent-base-image.yml, .github/workflows/build-agent-image.yml, .github/workflows/build-factory-image.yml, .github/workflows/ci.yml, .github/workflows/claude-security-review.yml, .github/workflows/codeql.yml, .github/workflows/gates-drift.yml, .github/workflows/pages-deploy.yml, .github/workflows/quality.yml, .github/workflows/rc-promotion-scenario.yml, .github/workflows/sandbox-dispatch.yml, .github/workflows/staging-rc-dryrun.yml, .github/workflows/xdist-audit.yml |
| `actions/deploy-pages@v4` | .github/workflows/pages-deploy.yml |
| `actions/download-artifact@v4` | .github/workflows/build-agent-base-image.yml, .github/workflows/build-agent-image.yml, .github/workflows/build-factory-image.yml, .github/workflows/staging-rc-dryrun.yml |
| `actions/github-script@v7` | .github/workflows/restrict-issues.yml |
| `actions/setup-dotnet@v4` | .github/workflows/quality.yml |
| `actions/setup-go@v5` | .github/workflows/quality.yml |
| `actions/setup-java@v4` | .github/workflows/quality.yml |
| `actions/setup-node@v4` | .github/workflows/ci.yml, .github/workflows/quality.yml, .github/workflows/rc-promotion-scenario.yml |
| `actions/setup-python@v5` | .github/workflows/arch-regen.yml, .github/workflows/ci.yml, .github/workflows/gates-drift.yml, .github/workflows/pages-deploy.yml, .github/workflows/quality.yml, .github/workflows/rc-promotion-scenario.yml, .github/workflows/sandbox-dispatch.yml, .github/workflows/staging-rc-dryrun.yml, .github/workflows/xdist-audit.yml |
| `actions/upload-artifact@v4` | .github/workflows/build-agent-base-image.yml, .github/workflows/build-agent-image.yml, .github/workflows/build-factory-image.yml, .github/workflows/ci.yml, .github/workflows/rc-promotion-scenario.yml, .github/workflows/sandbox-dispatch.yml, .github/workflows/staging-rc-dryrun.yml, .github/workflows/xdist-audit.yml |
| `actions/upload-pages-artifact@v3` | .github/workflows/pages-deploy.yml |
| `advanced-security/dismiss-alerts@v2` | .github/workflows/codeql.yml |
| `anthropics/claude-code-security-review@main` | .github/workflows/claude-security-review.yml |
| `astral-sh/setup-uv@v4` | .github/workflows/arch-regen.yml, .github/workflows/ci.yml, .github/workflows/pages-deploy.yml, .github/workflows/rc-promotion-scenario.yml, .github/workflows/xdist-audit.yml |
| `astral-sh/setup-uv@v5` | .github/workflows/ci.yml, .github/workflows/quality.yml |
| `docker/build-push-action@v6` | .github/actions/build-agent-image/action.yml, .github/workflows/build-agent-base-image.yml, .github/workflows/build-agent-image.yml, .github/workflows/build-factory-image.yml |
| `docker/login-action@v3` | .github/workflows/build-agent-base-image.yml, .github/workflows/build-agent-image.yml, .github/workflows/build-factory-image.yml |
| `docker/setup-buildx-action@v3` | .github/actions/build-agent-image/action.yml, .github/workflows/build-agent-base-image.yml, .github/workflows/build-agent-image.yml, .github/workflows/build-factory-image.yml |
| `dorny/paths-filter@v3` | .github/workflows/ci.yml, .github/workflows/quality.yml |
| `github/codeql-action/analyze@v3` | .github/workflows/codeql.yml |
| `github/codeql-action/init@v3` | .github/workflows/codeql.yml |
| `ruby/setup-ruby@v1` | .github/workflows/quality.yml |

## Python packages

| Package | Version | License | Scope | Used in | Flag |
|---|---|---|---|---|---|
| annotated-doc | 0.0.4 | MIT | transitive | (root) |  |
| annotated-types | 0.7.0 | MIT License | transitive | (root) |  |
| anyio | 4.12.1 | MIT | transitive | (root) |  |
| babel | 2.18.0 | BSD-3-Clause | transitive | (root) |  |
| backrefs | 6.2 | MIT | transitive | (root) |  |
| bandit | 1.8.0 | Apache-2.0 license | direct | (root) |  |
| beautifulsoup4 | 4.14.3 | MIT License | transitive | (root) |  |
| certifi | 2026.1.4 | MPL-2.0 | transitive | (root) | weak copyleft (file-level; MPL/EPL style) |
| charset-normalizer | 3.4.4 | MIT | transitive | (root) |  |
| click | 8.3.1 | BSD-3-Clause | transitive | (root) |  |
| colorama | 0.4.6 | BSD License | transitive | (root) |  |
| coverage | 7.13.4 | Apache-2.0 | transitive | (root) |  |
| docker | 7.1.0 | Apache Software License | direct | (root) |  |
| editorconfig | 0.17.1 | PSF-2.0 | transitive | (root) |  |
| execnet | 2.1.2 | MIT | transitive | (root) |  |
| fastapi | 0.136.3 | MIT | direct | (root) |  |
| freezegun | 1.5.5 | Apache-2.0 | direct | (root) |  |
| ghp-import | 2.1.0 | Apache Software License | transitive | (root) |  |
| gitdb | 4.0.12 | BSD License | transitive | (root) |  |
| gitpython | 3.1.58 | BSD-3-Clause | transitive | (root) |  |
| greenlet | 3.4.0 | MIT AND PSF-2.0 | transitive | (root) |  |
| h11 | 0.16.0 | MIT | transitive | (root) |  |
| httpcore | 1.0.9 | BSD-3-Clause | transitive | (root) |  |
| httpx | 0.28.1 | BSD-3-Clause | direct | (root) |  |
| hypothesis | 6.151.9 | MPL-2.0 | direct | (root) | weak copyleft (file-level; MPL/EPL style) |
| idna | 3.18 | BSD-3-Clause | transitive | (root) |  |
| iniconfig | 2.3.0 | MIT | transitive | (root) |  |
| jinja2 | 3.1.6 | BSD License | direct | (root) |  |
| jsbeautifier | 1.15.4 | MIT | transitive | (root) |  |
| markdown | 3.10.2 | BSD-3-Clause | direct | (root) |  |
| markdown-it-py | 4.0.0 | MIT License | transitive | (root) |  |
| markupsafe | 3.0.3 | BSD-3-Clause | transitive | (root) |  |
| mdurl | 0.1.2 | MIT License | transitive | (root) |  |
| mergedeep | 1.3.4 | MIT License | transitive | (root) |  |
| mkdocs | 1.6.1 | BSD License | direct | (root) |  |
| mkdocs-get-deps | 0.2.2 | MIT | transitive | (root) |  |
| mkdocs-git-revision-date-localized-plugin | 1.5.1 | MIT | direct | (root) |  |
| mkdocs-material | 9.7.7 | MIT | direct | (root) |  |
| mkdocs-material-extensions | 1.3.1 | MIT License | transitive | (root) |  |
| mkdocs-mermaid2-plugin | 1.2.3 | MIT | direct | (root) |  |
| nodeenv | 1.10.0 | BSD | transitive | (root) |  |
| packaging | 26.0 | Apache-2.0 OR BSD-2-Clause | transitive | (root) |  |
| paginate | 0.5.7 | MIT | transitive | (root) |  |
| pathspec | 1.1.0 | Mozilla Public License 2.0 (MPL 2.0) | transitive | (root) | weak copyleft (file-level; MPL/EPL style) |
| platformdirs | 4.9.6 | MIT | transitive | (root) |  |
| playwright | 1.58.0 | UNKNOWN | transitive | (root) | resolved: Apache-2.0; license not declared in PyPI metadata (confirmed by Travis Frisinger, 2026-12-08) |
| pluggy | 1.6.0 | MIT | transitive | (root) |  |
| py | 1.11.0 | MIT license | transitive | (root) |  |
| pydantic | 2.12.5 | MIT | direct | (root) |  |
| pydantic-core | 2.41.5 | MIT | transitive | (root) |  |
| pyee | 13.0.1 | MIT | transitive | (root) |  |
| pyfakefs | 6.2.0 | Apache-2.0 | direct (dev) | (root) |  |
| pygments | 2.20.0 | BSD-2-Clause | transitive | (root) |  |
| pymdown-extensions | 11.0.1 | MIT | transitive | (root) |  |
| pyright | 1.1.408 | MIT | direct | (root) |  |
| pytest | 9.0.3 | MIT | direct | (root) |  |
| pytest-asyncio | 1.3.0 | Apache-2.0 | direct | (root) |  |
| pytest-base-url | 2.1.0 | Mozilla Public License 2.0 (MPL 2.0) | transitive | (root) | weak copyleft (file-level; MPL/EPL style) |
| pytest-cov | 7.0.0 | MIT | direct | (root) |  |
| pytest-forked | 1.6.0 | MIT | direct | (root) |  |
| pytest-mock | 3.15.1 | MIT | direct | (root) |  |
| pytest-playwright | 0.7.2 | Apache Software License | direct | (root) |  |
| pytest-rerunfailures | 16.1 | MPL-2.0 | direct | (root) | weak copyleft (file-level; MPL/EPL style) |
| pytest-timeout | 2.4.0 | MIT | direct | (root) |  |
| pytest-xdist | 3.8.0 | MIT | direct | (root) |  |
| python-dateutil | 2.9.0.post0 | Dual License | transitive | (root) |  |
| python-dotenv | 1.2.2 | BSD-3-Clause | direct | (root) |  |
| python-slugify | 8.0.4 | MIT | transitive | (root) |  |
| python-ulid | 3.1.0 | MIT | direct | (root) |  |
| pywin32 | 311 | PSF | transitive | (root) |  |
| pyyaml | 6.0.3 | MIT | direct | (root) |  |
| pyyaml-env-tag | 1.1 | MIT | transitive | (root) |  |
| requests | 2.33.0 | Apache-2.0 | transitive | (root) |  |
| rich | 14.3.2 | MIT | transitive | (root) |  |
| ruff | 0.15.0 | MIT License | direct | (root) |  |
| sentry-sdk | 2.68.1 | MIT | direct | (root) |  |
| setuptools | 83.0.0 | MIT | direct | (root) |  |
| six | 1.17.0 | MIT | transitive | (root) |  |
| smmap | 5.0.3 | BSD-3-Clause | transitive | (root) |  |
| sortedcontainers | 2.4.0 | Apache 2.0 | transitive | (root) |  |
| soupsieve | 2.8.4 | MIT | transitive | (root) |  |
| starlette | 1.3.1 | BSD-3-Clause | transitive | (root) |  |
| stevedore | 5.6.0 | Apache-2.0 | transitive | (root) |  |
| text-unidecode | 1.3 | Artistic License | transitive | (root) |  |
| tomli | 2.4.0 | MIT | transitive | (root) |  |
| typing-extensions | 4.15.0 | PSF-2.0 | transitive | (root) |  |
| typing-inspection | 0.4.2 | MIT | transitive | (root) |  |
| tzdata | 2026.2 | Apache-2.0 | transitive | (root) |  |
| urllib3 | 2.7.0 | MIT | transitive | (root) |  |
| uvicorn | 0.41.0 | BSD-3-Clause | direct | (root) |  |
| watchdog | 6.0.0 | Apache-2.0 | transitive | (root) |  |
| websockets | 16.0 | BSD-3-Clause | direct | (root) |  |

## npm packages

| Package | Version | License | Scope | Used in | Flag |
|---|---|---|---|---|---|
| @acemir/cssom | 0.9.31 | MIT | transitive (dev) | src/ui |  |
| @adobe/css-tools | 4.4.4 | MIT | transitive (dev) | src/ui |  |
| @asamuzakjp/css-color | 4.1.2 | MIT | transitive (dev) | src/ui |  |
| @asamuzakjp/dom-selector | 6.8.1 | MIT | transitive (dev) | src/ui |  |
| @asamuzakjp/nwsapi | 2.3.9 | MIT | transitive (dev) | src/ui |  |
| @babel/code-frame | 7.29.0 | MIT | transitive (dev) | src/ui |  |
| @babel/helper-validator-identifier | 7.28.5 | MIT | transitive (dev) | src/ui |  |
| @babel/runtime | 7.28.6 | MIT | transitive (dev) | src/ui |  |
| @bramus/specificity | 2.4.2 | MIT | transitive (dev) | src/ui |  |
| @csstools/color-helpers | 6.0.1 | MIT-0 | transitive (dev) | src/ui |  |
| @csstools/css-calc | 3.1.1 | MIT | transitive (dev) | src/ui |  |
| @csstools/css-color-parser | 4.0.1 | MIT | transitive (dev) | src/ui |  |
| @csstools/css-parser-algorithms | 4.0.0 | MIT | transitive (dev) | src/ui |  |
| @csstools/css-syntax-patches-for-csstree | 1.0.27 | MIT-0 | transitive (dev) | src/ui |  |
| @csstools/css-tokenizer | 4.0.0 | MIT | transitive (dev) | src/ui |  |
| @emnapi/core | 1.10.0 | MIT | transitive (dev) | src/ui |  |
| @emnapi/runtime | 1.10.0 | MIT | transitive (dev) | src/ui |  |
| @emnapi/wasi-threads | 1.2.1 | MIT | transitive (dev) | src/ui |  |
| @exodus/bytes | 1.14.1 | MIT | transitive (dev) | src/ui |  |
| @jridgewell/sourcemap-codec | 1.5.5 | MIT | transitive (dev) | src/ui |  |
| @napi-rs/wasm-runtime | 1.1.5 | MIT | transitive (dev) | src/ui |  |
| @oxc-project/types | 0.133.0 | MIT | transitive (dev) | src/ui |  |
| @rolldown/binding-android-arm64 | 1.0.3 | MIT | transitive (dev) | src/ui |  |
| @rolldown/binding-darwin-arm64 | 1.0.3 | MIT | transitive (dev) | src/ui |  |
| @rolldown/binding-darwin-x64 | 1.0.3 | MIT | transitive (dev) | src/ui |  |
| @rolldown/binding-freebsd-x64 | 1.0.3 | MIT | transitive (dev) | src/ui |  |
| @rolldown/binding-linux-arm-gnueabihf | 1.0.3 | MIT | transitive (dev) | src/ui |  |
| @rolldown/binding-linux-arm64-gnu | 1.0.3 | MIT | transitive (dev) | src/ui |  |
| @rolldown/binding-linux-arm64-musl | 1.0.3 | MIT | transitive (dev) | src/ui |  |
| @rolldown/binding-linux-ppc64-gnu | 1.0.3 | MIT | transitive (dev) | src/ui |  |
| @rolldown/binding-linux-s390x-gnu | 1.0.3 | MIT | transitive (dev) | src/ui |  |
| @rolldown/binding-linux-x64-gnu | 1.0.3 | MIT | transitive (dev) | src/ui |  |
| @rolldown/binding-linux-x64-musl | 1.0.3 | MIT | transitive (dev) | src/ui |  |
| @rolldown/binding-openharmony-arm64 | 1.0.3 | MIT | transitive (dev) | src/ui |  |
| @rolldown/binding-wasm32-wasi | 1.0.3 | MIT | transitive (dev) | src/ui |  |
| @rolldown/binding-win32-arm64-msvc | 1.0.3 | MIT | transitive (dev) | src/ui |  |
| @rolldown/binding-win32-x64-msvc | 1.0.3 | MIT | transitive (dev) | src/ui |  |
| @rolldown/pluginutils | 1.0.1 | MIT | transitive (dev) | src/ui |  |
| @rollup/rollup-linux-arm64-gnu | 4.60.2 | MIT | direct | src/ui |  |
| @standard-schema/spec | 1.1.0 | MIT | transitive (dev) | src/ui |  |
| @testing-library/dom | 10.4.1 | MIT | transitive (dev) | src/ui |  |
| @testing-library/jest-dom | 6.9.1 | MIT | direct (dev) | src/ui |  |
| @testing-library/react | 16.3.2 | MIT | direct (dev) | src/ui |  |
| @tybys/wasm-util | 0.10.2 | MIT | transitive (dev) | src/ui |  |
| @types/aria-query | 5.0.4 | MIT | transitive (dev) | src/ui |  |
| @types/chai | 5.2.3 | MIT | transitive (dev) | src/ui |  |
| @types/d3-color | 3.1.3 | MIT | transitive | src/ui |  |
| @types/d3-drag | 3.0.7 | MIT | transitive | src/ui |  |
| @types/d3-interpolate | 3.0.4 | MIT | transitive | src/ui |  |
| @types/d3-selection | 3.0.11 | MIT | transitive | src/ui |  |
| @types/d3-transition | 3.0.9 | MIT | transitive | src/ui |  |
| @types/d3-zoom | 3.0.8 | MIT | transitive | src/ui |  |
| @types/debug | 4.1.12 | MIT | transitive | src/ui |  |
| @types/deep-eql | 4.0.2 | MIT | transitive (dev) | src/ui |  |
| @types/estree | 1.0.8 | MIT | transitive | src/ui |  |
| @types/estree-jsx | 1.0.5 | MIT | transitive | src/ui |  |
| @types/hast | 3.0.4 | MIT | transitive | src/ui |  |
| @types/mdast | 4.0.4 | MIT | transitive | src/ui |  |
| @types/ms | 2.1.0 | MIT | transitive | src/ui |  |
| @types/react | 19.2.14 | MIT | transitive | src/ui |  |
| @types/unist | 2.0.11 | MIT | transitive | src/ui |  |
| @types/unist | 3.0.3 | MIT | transitive | src/ui |  |
| @ungap/structured-clone | 1.3.0 | ISC | transitive | src/ui |  |
| @vitejs/plugin-react | 6.0.2 | MIT | direct (dev) | src/ui |  |
| @vitest/expect | 4.1.0 | MIT | transitive (dev) | src/ui |  |
| @vitest/mocker | 4.1.0 | MIT | transitive (dev) | src/ui |  |
| @vitest/pretty-format | 4.1.0 | MIT | transitive (dev) | src/ui |  |
| @vitest/runner | 4.1.0 | MIT | transitive (dev) | src/ui |  |
| @vitest/snapshot | 4.1.0 | MIT | transitive (dev) | src/ui |  |
| @vitest/spy | 4.1.0 | MIT | transitive (dev) | src/ui |  |
| @vitest/utils | 4.1.0 | MIT | transitive (dev) | src/ui |  |
| @xyflow/react | 12.10.2 | MIT | direct | src/ui |  |
| @xyflow/system | 0.0.76 | MIT | transitive | src/ui |  |
| agent-base | 7.1.4 | MIT | transitive (dev) | src/ui |  |
| ansi-regex | 5.0.1 | MIT | transitive (dev) | src/ui |  |
| ansi-styles | 5.2.0 | MIT | transitive (dev) | src/ui |  |
| aria-query | 5.3.0 | Apache-2.0 | transitive (dev) | src/ui |  |
| assertion-error | 2.0.1 | MIT | transitive (dev) | src/ui |  |
| bail | 2.0.2 | MIT | transitive | src/ui |  |
| base64-arraybuffer | 1.0.2 | MIT | transitive | src/ui |  |
| bidi-js | 1.0.3 | MIT | transitive (dev) | src/ui |  |
| ccount | 2.0.1 | MIT | transitive | src/ui |  |
| chai | 6.2.2 | MIT | transitive (dev) | src/ui |  |
| character-entities | 2.0.2 | MIT | transitive | src/ui |  |
| character-entities-html4 | 2.1.0 | MIT | transitive | src/ui |  |
| character-entities-legacy | 3.0.0 | MIT | transitive | src/ui |  |
| character-reference-invalid | 2.0.1 | MIT | transitive | src/ui |  |
| classcat | 5.0.5 | MIT | transitive | src/ui |  |
| comma-separated-tokens | 2.0.3 | MIT | transitive | src/ui |  |
| convert-source-map | 2.0.0 | MIT | transitive (dev) | src/ui |  |
| css-line-break | 2.1.0 | MIT | transitive | src/ui |  |
| css-tree | 3.1.0 | MIT | transitive (dev) | src/ui |  |
| css.escape | 1.5.1 | MIT | transitive (dev) | src/ui |  |
| cssstyle | 6.0.1 | MIT | transitive (dev) | src/ui |  |
| csstype | 3.2.3 | MIT | transitive | src/ui |  |
| d3-color | 3.1.0 | ISC | transitive | src/ui |  |
| d3-dispatch | 3.0.1 | ISC | transitive | src/ui |  |
| d3-drag | 3.0.0 | ISC | transitive | src/ui |  |
| d3-ease | 3.0.1 | BSD-3-Clause | transitive | src/ui |  |
| d3-force | 3.0.0 | ISC | direct | src/ui |  |
| d3-interpolate | 3.0.1 | ISC | transitive | src/ui |  |
| d3-quadtree | 3.0.1 | ISC | transitive | src/ui |  |
| d3-selection | 3.0.0 | ISC | transitive | src/ui |  |
| d3-timer | 3.0.1 | ISC | transitive | src/ui |  |
| d3-transition | 3.0.1 | ISC | transitive | src/ui |  |
| d3-zoom | 3.0.0 | ISC | transitive | src/ui |  |
| data-urls | 7.0.0 | MIT | transitive (dev) | src/ui |  |
| debug | 4.4.3 | MIT | transitive | src/ui |  |
| decimal.js | 10.6.0 | MIT | transitive (dev) | src/ui |  |
| decode-named-character-reference | 1.3.0 | MIT | transitive | src/ui |  |
| dequal | 2.0.3 | MIT | transitive | src/ui |  |
| detect-libc | 2.1.2 | Apache-2.0 | transitive (dev) | src/ui |  |
| devlop | 1.1.0 | MIT | transitive | src/ui |  |
| dom-accessibility-api | 0.5.16 | MIT | transitive (dev) | src/ui |  |
| dom-accessibility-api | 0.6.3 | MIT | transitive (dev) | src/ui |  |
| echarts | 6.1.0 | Apache-2.0 | direct | src/ui |  |
| echarts-for-react | 3.0.6 | MIT | direct | src/ui |  |
| entities | 6.0.1 | BSD-2-Clause | transitive (dev) | src/ui |  |
| es-module-lexer | 2.1.0 | MIT | transitive (dev) | src/ui |  |
| escape-string-regexp | 5.0.0 | MIT | transitive | src/ui |  |
| estree-util-is-identifier-name | 3.0.0 | MIT | transitive | src/ui |  |
| estree-walker | 3.0.3 | MIT | transitive (dev) | src/ui |  |
| expect-type | 1.3.0 | Apache-2.0 | transitive (dev) | src/ui |  |
| extend | 3.0.2 | MIT | transitive | src/ui |  |
| fast-deep-equal | 3.1.3 | MIT | transitive | src/ui |  |
| fdir | 6.5.0 | MIT | transitive (dev) | src/ui |  |
| fsevents | 2.3.3 | MIT | transitive (dev) | src/ui |  |
| hast-util-to-jsx-runtime | 2.3.6 | MIT | transitive | src/ui |  |
| hast-util-whitespace | 3.0.0 | MIT | transitive | src/ui |  |
| html-encoding-sniffer | 6.0.0 | MIT | transitive (dev) | src/ui |  |
| html-url-attributes | 3.0.1 | MIT | transitive | src/ui |  |
| html2canvas | 1.4.1 | MIT | direct | src/ui |  |
| http-proxy-agent | 7.0.2 | MIT | transitive (dev) | src/ui |  |
| https-proxy-agent | 7.0.6 | MIT | transitive (dev) | src/ui |  |
| indent-string | 4.0.0 | MIT | transitive (dev) | src/ui |  |
| inline-style-parser | 0.2.7 | MIT | transitive | src/ui |  |
| is-alphabetical | 2.0.1 | MIT | transitive | src/ui |  |
| is-alphanumerical | 2.0.1 | MIT | transitive | src/ui |  |
| is-decimal | 2.0.1 | MIT | transitive | src/ui |  |
| is-hexadecimal | 2.0.1 | MIT | transitive | src/ui |  |
| is-plain-obj | 4.1.0 | MIT | transitive | src/ui |  |
| is-potential-custom-element-name | 1.0.1 | MIT | transitive (dev) | src/ui |  |
| js-tokens | 4.0.0 | MIT | transitive | src/ui |  |
| jsdom | 28.1.0 | MIT | direct (dev) | src/ui |  |
| lightningcss | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-android-arm64 | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-darwin-arm64 | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-darwin-x64 | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-freebsd-x64 | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-linux-arm-gnueabihf | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-linux-arm64-gnu | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-linux-arm64-musl | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-linux-x64-gnu | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-linux-x64-musl | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-win32-arm64-msvc | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| lightningcss-win32-x64-msvc | 1.32.0 | MPL-2.0 | transitive (dev) | src/ui | weak copyleft (file-level; MPL/EPL style) |
| longest-streak | 3.1.0 | MIT | transitive | src/ui |  |
| loose-envify | 1.4.0 | MIT | transitive | src/ui |  |
| lru-cache | 11.2.6 | BlueOak-1.0.0 | transitive (dev) | src/ui |  |
| lucide-react | 0.263.1 | ISC | direct | src/ui |  |
| lz-string | 1.5.0 | MIT | transitive (dev) | src/ui |  |
| magic-string | 0.30.21 | MIT | transitive (dev) | src/ui |  |
| markdown-table | 3.0.4 | MIT | transitive | src/ui |  |
| mdast-util-find-and-replace | 3.0.2 | MIT | transitive | src/ui |  |
| mdast-util-from-markdown | 2.0.2 | MIT | transitive | src/ui |  |
| mdast-util-gfm | 3.1.0 | MIT | transitive | src/ui |  |
| mdast-util-gfm-autolink-literal | 2.0.1 | MIT | transitive | src/ui |  |
| mdast-util-gfm-footnote | 2.1.0 | MIT | transitive | src/ui |  |
| mdast-util-gfm-strikethrough | 2.0.0 | MIT | transitive | src/ui |  |
| mdast-util-gfm-table | 2.0.0 | MIT | transitive | src/ui |  |
| mdast-util-gfm-task-list-item | 2.0.0 | MIT | transitive | src/ui |  |
| mdast-util-mdx-expression | 2.0.1 | MIT | transitive | src/ui |  |
| mdast-util-mdx-jsx | 3.2.0 | MIT | transitive | src/ui |  |
| mdast-util-mdxjs-esm | 2.0.1 | MIT | transitive | src/ui |  |
| mdast-util-phrasing | 4.1.0 | MIT | transitive | src/ui |  |
| mdast-util-to-hast | 13.2.1 | MIT | transitive | src/ui |  |
| mdast-util-to-markdown | 2.1.2 | MIT | transitive | src/ui |  |
| mdast-util-to-string | 4.0.0 | MIT | transitive | src/ui |  |
| mdn-data | 2.12.2 | CC0-1.0 | transitive (dev) | src/ui |  |
| micromark | 4.0.2 | MIT | transitive | src/ui |  |
| micromark-core-commonmark | 2.0.3 | MIT | transitive | src/ui |  |
| micromark-extension-gfm | 3.0.0 | MIT | transitive | src/ui |  |
| micromark-extension-gfm-autolink-literal | 2.1.0 | MIT | transitive | src/ui |  |
| micromark-extension-gfm-footnote | 2.1.0 | MIT | transitive | src/ui |  |
| micromark-extension-gfm-strikethrough | 2.1.0 | MIT | transitive | src/ui |  |
| micromark-extension-gfm-table | 2.1.1 | MIT | transitive | src/ui |  |
| micromark-extension-gfm-tagfilter | 2.0.0 | MIT | transitive | src/ui |  |
| micromark-extension-gfm-task-list-item | 2.1.0 | MIT | transitive | src/ui |  |
| micromark-factory-destination | 2.0.1 | MIT | transitive | src/ui |  |
| micromark-factory-label | 2.0.1 | MIT | transitive | src/ui |  |
| micromark-factory-space | 2.0.1 | MIT | transitive | src/ui |  |
| micromark-factory-title | 2.0.1 | MIT | transitive | src/ui |  |
| micromark-factory-whitespace | 2.0.1 | MIT | transitive | src/ui |  |
| micromark-util-character | 2.1.1 | MIT | transitive | src/ui |  |
| micromark-util-chunked | 2.0.1 | MIT | transitive | src/ui |  |
| micromark-util-classify-character | 2.0.1 | MIT | transitive | src/ui |  |
| micromark-util-combine-extensions | 2.0.1 | MIT | transitive | src/ui |  |
| micromark-util-decode-numeric-character-reference | 2.0.2 | MIT | transitive | src/ui |  |
| micromark-util-decode-string | 2.0.1 | MIT | transitive | src/ui |  |
| micromark-util-encode | 2.0.1 | MIT | transitive | src/ui |  |
| micromark-util-html-tag-name | 2.0.1 | MIT | transitive | src/ui |  |
| micromark-util-normalize-identifier | 2.0.1 | MIT | transitive | src/ui |  |
| micromark-util-resolve-all | 2.0.1 | MIT | transitive | src/ui |  |
| micromark-util-sanitize-uri | 2.0.1 | MIT | transitive | src/ui |  |
| micromark-util-subtokenize | 2.1.0 | MIT | transitive | src/ui |  |
| micromark-util-symbol | 2.0.1 | MIT | transitive | src/ui |  |
| micromark-util-types | 2.0.2 | MIT | transitive | src/ui |  |
| min-indent | 1.0.1 | MIT | transitive (dev) | src/ui |  |
| ms | 2.1.3 | MIT | transitive | src/ui |  |
| nanoid | 3.3.16 | MIT | transitive (dev) | src/ui |  |
| obug | 2.1.1 | MIT | transitive (dev) | src/ui |  |
| parse-entities | 4.0.2 | MIT | transitive | src/ui |  |
| parse5 | 8.0.0 | MIT | transitive (dev) | src/ui |  |
| pathe | 2.0.3 | MIT | transitive (dev) | src/ui |  |
| picocolors | 1.1.1 | ISC | transitive (dev) | src/ui |  |
| picomatch | 4.0.4 | MIT | transitive (dev) | src/ui |  |
| postcss | 8.5.23 | MIT | transitive (dev) | src/ui |  |
| pretty-format | 27.5.1 | MIT | transitive (dev) | src/ui |  |
| property-information | 7.1.0 | MIT | transitive | src/ui |  |
| punycode | 2.3.1 | MIT | transitive (dev) | src/ui |  |
| react | 18.3.1 | MIT | direct | src/ui |  |
| react-dom | 18.3.1 | MIT | direct | src/ui |  |
| react-is | 17.0.2 | MIT | transitive (dev) | src/ui |  |
| react-markdown | 10.1.0 | MIT | direct | src/ui |  |
| redent | 3.0.0 | MIT | transitive (dev) | src/ui |  |
| remark-gfm | 4.0.1 | MIT | direct | src/ui |  |
| remark-parse | 11.0.0 | MIT | transitive | src/ui |  |
| remark-rehype | 11.1.2 | MIT | transitive | src/ui |  |
| remark-stringify | 11.0.0 | MIT | transitive | src/ui |  |
| require-from-string | 2.0.2 | MIT | transitive (dev) | src/ui |  |
| rolldown | 1.0.3 | MIT | transitive (dev) | src/ui |  |
| saxes | 6.0.0 | ISC | transitive (dev) | src/ui |  |
| scheduler | 0.23.2 | MIT | transitive | src/ui |  |
| siginfo | 2.0.0 | ISC | transitive (dev) | src/ui |  |
| size-sensor | 1.0.3 | ISC | transitive | src/ui |  |
| source-map-js | 1.2.1 | BSD-3-Clause | transitive (dev) | src/ui |  |
| space-separated-tokens | 2.0.2 | MIT | transitive | src/ui |  |
| stackback | 0.0.2 | MIT | transitive (dev) | src/ui |  |
| std-env | 4.1.0 | MIT | transitive (dev) | src/ui |  |
| stringify-entities | 4.0.4 | MIT | transitive | src/ui |  |
| strip-indent | 3.0.0 | MIT | transitive (dev) | src/ui |  |
| style-to-js | 1.1.21 | MIT | transitive | src/ui |  |
| style-to-object | 1.0.14 | MIT | transitive | src/ui |  |
| symbol-tree | 3.2.4 | MIT | transitive (dev) | src/ui |  |
| text-segmentation | 1.0.3 | MIT | transitive | src/ui |  |
| tinybench | 2.9.0 | MIT | transitive (dev) | src/ui |  |
| tinyexec | 1.0.2 | MIT | transitive (dev) | src/ui |  |
| tinyglobby | 0.2.17 | MIT | transitive (dev) | src/ui |  |
| tinyrainbow | 3.1.0 | MIT | transitive (dev) | src/ui |  |
| tldts | 7.0.23 | MIT | transitive (dev) | src/ui |  |
| tldts-core | 7.0.23 | MIT | transitive (dev) | src/ui |  |
| tough-cookie | 6.0.0 | BSD-3-Clause | transitive (dev) | src/ui |  |
| tr46 | 6.0.0 | MIT | transitive (dev) | src/ui |  |
| trim-lines | 3.0.1 | MIT | transitive | src/ui |  |
| trough | 2.2.0 | MIT | transitive | src/ui |  |
| tslib | 2.3.0 | 0BSD | transitive | src/ui |  |
| tslib | 2.8.1 | 0BSD | transitive (dev) | src/ui |  |
| undici | 7.29.0 | MIT | transitive (dev) | src/ui |  |
| unified | 11.0.5 | MIT | transitive | src/ui |  |
| unist-util-is | 6.0.1 | MIT | transitive | src/ui |  |
| unist-util-position | 5.0.0 | MIT | transitive | src/ui |  |
| unist-util-stringify-position | 4.0.0 | MIT | transitive | src/ui |  |
| unist-util-visit | 5.1.0 | MIT | transitive | src/ui |  |
| unist-util-visit-parents | 6.0.2 | MIT | transitive | src/ui |  |
| use-sync-external-store | 1.6.0 | MIT | transitive | src/ui |  |
| utrie | 1.0.2 | MIT | transitive | src/ui |  |
| vfile | 6.0.3 | MIT | transitive | src/ui |  |
| vfile-message | 4.0.3 | MIT | transitive | src/ui |  |
| vite | 8.0.16 | MIT | direct (dev) | src/ui |  |
| vitest | 4.1.0 | MIT | direct (dev) | src/ui |  |
| w3c-xmlserializer | 5.0.0 | MIT | transitive (dev) | src/ui |  |
| webidl-conversions | 8.0.1 | BSD-2-Clause | transitive (dev) | src/ui |  |
| whatwg-mimetype | 5.0.0 | MIT | transitive (dev) | src/ui |  |
| whatwg-url | 16.0.1 | MIT | transitive (dev) | src/ui |  |
| why-is-node-running | 2.3.0 | MIT | transitive (dev) | src/ui |  |
| xml-name-validator | 5.0.0 | Apache-2.0 | transitive (dev) | src/ui |  |
| xmlchars | 2.2.0 | MIT | transitive (dev) | src/ui |  |
| zrender | 6.1.0 | BSD-3-Clause | transitive | src/ui |  |
| zustand | 4.5.7 | MIT | transitive | src/ui |  |
| zwitch | 2.0.4 | MIT | transitive | src/ui |  |

## Method and limits

- Scope is from the lockfile graph: `direct` packages are named by a project manifest, `transitive` ones are pulled in by other packages, `(dev)` marks development or test only.
- License strings are as declared by each package's metadata, not a legal review of the license text. Packages flagged `unknown` declared nothing usable in metadata.
- Container base images and GitHub Actions carry their own licenses and are listed for completeness without a license column.
- Licenses of operating-system packages installed inside the container images are not included.
