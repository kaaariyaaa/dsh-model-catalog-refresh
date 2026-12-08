# Configuration and refresh reference

This document covers the details of model discovery, configuration writes and failure handling. For installation and basic usage, see the [README](../README.md).

## Provider configuration

Providers are discovered through DSH's configurable-provider directory, rather than a hard-coded list of service names.

A provider is eligible for refresh when:

- It has an explicit supported `api` value.
- Its `models` field is an array.
- A `baseURL` or an adapter default endpoint is available.
- Its configuration is stored in the writable profile layer, normally `cordis.patch.yml`.

Routes that omit `models` use their adapter's catalog and are skipped. An inherited provider with an explicit model list outside the writable layer is reported as a failure rather than copied into the profile automatically.

| DSH API type | Model listing protocol |
| --- | --- |
| `openai-completions` | OpenAI-compatible |
| `openai-responses` | OpenAI-compatible |
| `anthropic-messages` | Anthropic |
| `google-generative-ai` | Google Gemini |

Azure OpenAI, Bedrock and Vertex AI protocols are not supported.

### Authentication

When `apiKeyEnv` is set, the plugin resolves that credential through DSH's Credentials service first, then the launch environment and process environment. A missing or invalid credential causes the provider's refresh to fail.

Configured `headers` are used for the listing request. Without `apiKeyEnv` or an authentication header, the plugin attempts an unauthenticated request.

The plugin does not register providers or obtain new credentials.

## Refresh behavior

Automatic refresh starts asynchronously after the ACP application is ready and repeats every four hours. The interval is fixed; it is not a background service that continues after DSH exits.

The manual command refreshes all eligible providers once, prints a report and exits without starting the ACP stdio bridge.

```sh
dsh --profile acp model-refresh
```

Example output:

```text
model-catalog-refresh: manual refresh
  opencode-go: updated — 30 models, +1, -4
  commandcode-goat: updated — 105 models, +8, -1
model-catalog-refresh: 2 updated, 0 unchanged, 0 failed in 362ms (saved)
```

| Exit code | Meaning |
| --- | --- |
| `0` | No failures, including unchanged catalogs or no eligible providers |
| `1` | At least one provider failed, or the refresh itself failed |

### Model reconciliation

The plugin compares model IDs from the fetched chat-model listing with the stored `models` array.

| Model ID | Result |
| --- | --- |
| Present only in the fetched listing | Added |
| Present in both lists | Existing entry retained |
| Present only in the stored list | Removed |

Existing entries retain their order and all stored fields, including custom context lengths, input modalities and reasoning settings. New entries are appended in the endpoint's order. Where available, newly added models receive the display name, context window, output token limit and input modalities supplied by the API.

The plugin synchronizes the list with the provider's response; it is not an append-only catalog. A valid but incomplete response that does not advertise pagination can therefore remove models from the stored list.

Only the raw `models` array is written. Other provider configuration is preserved, and schema defaults are not inserted into existing model entries.

### Non-chat models

The listing parser filters entries identified as embedding, reranking, moderation, image, audio, video or other non-chat models. It also recognizes embedding-specific metadata and, when no type is declared, common non-chat model ID patterns.

Models that explicitly advertise only non-text output are excluded. For Gemini, entries that explicitly list supported generation methods without `generateContent` are also excluded.

### Pagination and request limits

Anthropic pagination uses `has_more` and `last_id`; Gemini uses `nextPageToken`. The plugin follows at most 20 pages and rejects repeated cursors or incomplete paginated results.

OpenAI-compatible APIs do not have a single pagination contract. If a response advertises more pages, the plugin refuses to update that catalog rather than saving a partial list. Silent truncation cannot be detected, so these endpoints must return the complete list.

The default request limits are 30 seconds and 4 MiB per page. Up to four providers are fetched concurrently.

## Failure handling and security

HTTP errors, timeouts, invalid JSON, empty listings and listings containing no eligible chat models leave the existing catalog unchanged. A failure for one provider does not stop the others from being fetched and saved.

The configuration editor checks that the stored model list still matches the snapshot taken before the request. If another edit changed that list, the write is rejected. Concurrent refresh requests within one service instance join the active run; scheduled cycles skip a run already in progress.

The plugin also applies the following safeguards:

- HTTP redirects are rejected to avoid forwarding credentials to another origin.
- Credential values and credential reference names are omitted from authentication errors.
- HTTP errors identify the URL origin, not its path, query, fragment or user information.
- API response bodies are not logged, and external exception messages are sanitized.
- API keys are trimmed and rejected if empty or unsafe for an HTTP header.
- Report strings are length-limited and stripped of control characters.
- Model IDs are limited to 256 characters and display names to 200 characters. Unsafe IDs such as `__proto__`, `constructor` and `prototype` are rejected.

## ACP integration

After a successful write, the plugin emits `llm/models-updated` and `llm/adapters-updated`. ACP forwards updated model options to connected sessions through `config_option_update`; new sessions also receive the refreshed list.

The bundle patch replaces the ACP startup entry and disables the ACP bridge for the manual command. It detects the ACP app bundle rather than relying on the literal profile name, so renamed ACP profiles can use the same integration.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| A provider is missing from the report | Confirm that it is registered in DSH and has explicit `api` and `models` fields. Adapter-managed catalogs are skipped. |
| Authentication fails | Check the provider's `apiKeyEnv` reference or configured authentication headers. |
| The existing list is retained | Check the reported error and verify that the model-list endpoint returns a complete, non-empty chat-model listing. |
| Configuration cannot be saved | Check whether the provider is defined in the writable profile layer or blocked by a home patch or `--patch` overlay. |
| The command is not recognized | Confirm the profile contains `@deepseek-ai/dsh-acp-app` and that this plugin is loaded after it. |
| Manual refresh does not exit | Ensure a home patch or `--patch` overlay has not re-enabled the `acp` bridge row. |
| Automatic refresh stops when DSH closes | This is expected; the scheduler runs only inside DSH. |

If the refresh service is unavailable, normal ACP startup continues without automatic refresh. The manual command reports an error and exits.

Non-ACP profiles may warn that `acp-app-startup` is missing. The refresh service can still be mounted, but the ACP startup integration remains disabled. Manual refresh outside ACP requires separate startup integration.

There is no configurable refresh interval, web UI, provider registration, usage tracking or billing functionality.
