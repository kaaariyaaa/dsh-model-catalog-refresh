# Development and testing

This plugin is written in TypeScript and targets DeepSeek Harness ACP profiles.

## Setup

Use Node.js 22.12 or later. Although the project's package metadata currently declares Node.js 20 or later, its Commander 15 dependency requires Node.js 22.12 or later.

```sh
git clone https://github.com/kaaariyaaa/dsh-model-catalog-refresh.git
cd dsh-model-catalog-refresh
npm ci
npm run build
```

To install a local build into DSH, run the following with the absolute path to your checkout:

```sh
dsh plugin --profile acp add /path/to/dsh-model-catalog-refresh
```

The repository includes the compiled `lib/` output. Rebuild it when changing TypeScript source before distributing a GitHub installation.

## Tests

Run the standard test suite (includes a build):

```sh
npm test
```

Run the type checker without emitting files:

```sh
npm run typecheck
```

To include integration tests against DSH:

```sh
DSH_INTEGRATION=1 npm test
```

The integration tests cover manual command exit, provider failure isolation, model reconciliation, normal ACP startup and live model-option updates.

## Project layout

| File | Responsibility |
| --- | --- |
| [`src/index.ts`](src/index.ts) | DSH service registration, configuration editor and event integration |
| [`src/acp.ts`](src/acp.ts) | ACP startup and the manual refresh command |
| [`src/service.ts`](src/service.ts) | Provider discovery, fetching and persistence |
| [`src/listing.ts`](src/listing.ts) | Listing URLs, parsing and model filtering |
| [`src/fetch.ts`](src/fetch.ts) | HTTP requests, authentication, pagination and limits |
| [`src/merge.ts`](src/merge.ts) | Reconciliation of existing and discovered models |
| [`src/raw-config.ts`](src/raw-config.ts) | Reading and writing raw configuration paths |
| [`src/errors.ts`](src/errors.ts) | Error types and sanitized diagnostics |
| [`src/report.ts`](src/report.ts) | CLI reports and logging |
| [`src/scheduler.ts`](src/scheduler.ts) | Startup and periodic refresh timers |
| [`src/types.ts`](src/types.ts) | Shared types |
| [`cordis.patch.yml`](cordis.patch.yml) | Bundle activation and ACP startup replacement |

Unit and integration tests are in [`test/`](test/).

## Compatibility

The declared DSH version range is `>=0.2.2-0 <0.3.0`. Development dependencies are pinned to DSH 0.2.2-rc.5.

The original project documentation records manual testing on November 24, 2026, with DSH 0.2.2-rc.5:

| Provider | Final model count | Observed changes |
| --- | ---: | --- |
| OpenCode Go | 31 | +1 / -4 on the first run, then +1 |
| CommandCode GOAT | 105 | +8 / -1 |

These are historical test results, not fixed catalog sizes.

For user-facing behavior and constraints, see the [refresh reference](docs/reference.md).
