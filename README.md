# dsh-model-catalog-refresh

Keep the model picker in DeepSeek Harness (DSH) up to date without editing your model lists by hand.

This plugin refreshes the catalogs of API providers already configured in your ACP (Agent Client Protocol) profile. It runs automatically at startup and every four hours, and can also be triggered from the command line.

## Installation

Requirements: DSH 0.2.2 (including release candidates, below 0.3.0), Node.js 22.12 or later, and an ACP profile.

```sh
dsh plugin --profile acp add github:kaaariyaaa/dsh-model-catalog-refresh
```

No additional plugin configuration is required. Your providers must already be configured in DSH.

## Usage

Start ACP as usual:

```sh
dsh --profile acp
```

The first refresh runs in the background after startup. The plugin then refreshes every four hours while DSH is running. Updated models appear in the ACP model picker without a restart.

To refresh immediately and exit:

```sh
dsh --profile acp model-refresh
```

The command prints the result for each provider, including the number of models added or removed.

## Supported providers

The plugin detects providers automatically, including services such as OpenCode Go and CommandCode GOAT. It supports these DSH API types:

- OpenAI-compatible: `openai-completions`, `openai-responses`
- Anthropic: `anthropic-messages`
- Google Gemini: `google-generative-ai`

Providers must expose a complete model listing and have an explicit `models` array in the writable profile configuration. Adapter-managed catalogs are not changed.

## What gets updated?

- New chat models are added.
- Models missing from the provider's returned list are removed.
- Existing models retain their custom settings.
- If a listing is empty or cannot be fetched, the existing list is kept.

Only the provider's `models` array is modified. Endpoints, credentials and headers are left unchanged.

## Documentation

- [Configuration, refresh behavior and troubleshooting](docs/reference.md)
- [Development and testing](CONTRIBUTING.md)

## License

[MIT](LICENSE)
