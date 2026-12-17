# Omniroute (`omniroute`)

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](./provider.json)
[![Version](https://img.shields.io/badge/version-v1.0.0-green.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/type-providers-purple.svg)](https://marketplace.ostrojs.com/providers/omniroute)
[![Category](https://img.shields.io/badge/category-ai--gateway-orange.svg)](https://marketplace.ostrojs.com/providers/omniroute)
[![Marketplace](https://img.shields.io/badge/Marketplace-providers%2Fomniroute-0ea5e9.svg)](https://marketplace.ostrojs.com/providers/omniroute)
[![Team](https://img.shields.io/badge/team-%40OstroCowork%2Fproviders-181717.svg)](https://github.com/OstroCowork)

> Official OstroJS Omniroute multi-provider AI gateway with unified routing, sticky KV prompt caching, and automatic failover across frontier coding models.

- **Marketplace**: [https://marketplace.ostrojs.com/providers/omniroute](https://marketplace.ostrojs.com/providers/omniroute)
- **Maintainer Team**: `@OstroCowork/providers`

## Endpoint & Protocol

| Field | Value |
| :--- | :--- |
| **Default Base URL** | `https://omniroute.ostrojs.com/v1` |
| **Provider Type / Protocol** | `omniroute` (OpenAI-compatible REST / SSE) |
| **Auth Type** | `bearer` |
| **Entry Point** | `adapter.cjs` |
| **Publisher Tier** | `official_default` |
| **Audience** | `system_only` |
| **Removable** | `true` |

## Adapter Implementation (`adapter.cjs`)

Exports `id: 'omniroute'` along with `buildRequest`, `parseStreamLine`, `parseResponse`, `buildModelsRequest`, and `parseModelsResponse`:

- **Request Formatting (`buildRequest`)**:
  - Normalizes `baseUrl` (default `https://omniroute.ostrojs.com/v1`) and detects versioned suffixes (`/v\d+(?:beta\d*)?|openai|gateway/`) via `hasVersionSuffix`, targeting `${root}/chat/completions` (or `${root}/v1/chat/completions` if unversioned, or `root` if already ending in `/chat/completions`).
  - Sets `Content-Type: application/json` and `Authorization: Bearer <apiKey>` when `apiKey` is provided.
  - Sends `{ model, stream: input.stream !== false, messages }`, forwards `reasoning_effort` (lowercased with spaces replaced by `_`) when `input.effort` is set, and includes `tools` with `tool_choice: 'auto'` when tools are present.
- **Streaming & SSE Parsing (`parseStreamLine`)**:
  - Parses `data:` SSE lines (`[DONE]` or empty payload returns `{ done: true }`).
  - Extracts `choices[0].delta.content` as `delta`, `reasoning_content || reasoning || thinking` as `reasoningDelta`, incremental `tool_calls` (`index`, `id`, `function.name`, `function.arguments`), and `parsed.usage` when present.
- **Non-Streaming Parsing (`parseResponse`)**:
  - Reads `choices[0].message` (`content`, `reasoning_content`, `tool_calls`) and returns `rawJson.usage`.
- **Model Discovery (`buildModelsRequest` / `parseModelsResponse`)**:
  - Queries `GET` `${root}/models` (or `${root}/v1/models` when unversioned) with optional `Authorization: Bearer <apiKey>`.
  - Maps `rawJson.data` entries to `{ id, name: m.name || m.id }`.

## Efforts & Capabilities

- **Supported Efforts**: `low`, `medium`, `high`
- **Tier Defaults**:
  - `reasoning`: `ostro-smart` (`effort: "high"`)
  - `coding`: `kilo-code` (`effort: "medium"`)
  - `fast`: `gpt-auto` (`effort: "low"`)

## Supported Models

| Model ID | Display Name | Default |
| :--- | :--- | :---: |
| `kilo-code` | Kilo Code (Smart Route) | Yes |
| `ostro-smart` | Ostro Smart Router | No |
| `gpt-auto` | GPT Auto | No |
| `claude-web-chat` | Claude Web Chat | No |
| `Kimi Coding` | Kimi Coding | No |
| `non-stop` | Non-Stop Autonomous | No |

## Package Files

| File | Purpose |
| :--- | :--- |
| `provider.json` | Extension manifest, default models, tier defaults, and repository metadata |
| `adapter.cjs` | Omniroute gateway request builder, SSE/response parser, and model discovery adapter |
| `README.md` | Package documentation |
| `CHANGELOG.md` | Version release history |

## Install

```text
ostro-cowork://install?type=providers&slug=omniroute&repo=https://github.com/OstroCowork/omniroute
```

---

© 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
