# openai-tools-shim
A lightweight proxy that makes OpenAI tool/function calling work reliably with OpenAI-compatible providers (e.g. OpenRouter, DeepInfra). It translates tools into a Roo-style prompt protocol, parses tool tags from model output, and returns proper OpenAI-compatible tool_calls. Fully compatible with Letta, RooCode, and any OpenAI client.
