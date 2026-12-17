# Changelog

## 1.0.0
- Initial baseline release of the official `omniroute` provider package (`provider.json` + `adapter.cjs`).
- Implemented OstroJS Omniroute gateway adapter (`https://omniroute.ostrojs.com/v1`) with Bearer authentication, `reasoning_effort` forwarding, `tool_choice: 'auto'` tool calling, SSE stream parsing, non-streaming response parsing, and `/models` discovery.
- Configured default routing aliases (`kilo-code`, `ostro-smart`, `gpt-auto`, `claude-web-chat`, `Kimi Coding`, `non-stop`) and `tierDefaults` (`reasoning`, `coding`, `fast`).
