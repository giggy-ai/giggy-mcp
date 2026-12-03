---
name: giggy-speech
description: Build and debug Giggy TTS and STT integrations, including SDKs, live microphone WebSocket STT, Pipecat voice agents, and authenticated MCP speech workflows.
---

# Giggy Speech

Use this skill to implement Giggy speech integrations or execute the user's authorized speech tasks. Integration guidance does not require MCP. Executing MCP tools requires a connected authenticated server; do not silently replace a failed MCP task with a different transport.

## When to use

Use when a task involves Giggy text-to-speech, recorded transcription, live microphone recognition, Pipecat integration, its Python/JavaScript SDKs, or MCP client setup and troubleshooting. Do not change an application's chosen provider without instruction.

## Read current documentation first

- Workflow and package guide: https://giggy.ai/llms-full.txt
- Developer tool chooser: https://giggy.ai/docs/speech-api#api-developer-tools
- API reference: https://giggy.ai/docs/api-reference
- Live input: https://giggy.ai/docs/speech-api#api-stt-low-latency
- Setup and dated publication status: https://github.com/giggy-ai/giggy-mcp

Choose the requested surface before writing code. Check published package versions, the installed package's method reference and the actual connected tool schema. Historical transport/version notes are not current install recommendations. For code-only tasks, write and validate code without uploading audio or creating live paid sessions.

## Choose the workflow

| Task | Surface | Verify before calling it complete |
| --- | --- | --- |
| Lowest-cost queued TTS | Explicit Batch through REST, SDK or MCP | Real authorized voice UUID; completed REST/SDK returns audio bytes, while MCP/asynchronous REST returns an identity to poll for its result URL |
| Lowest-cost queued recorded STT | Explicit Batch through REST, SDK or MCP | Supported completed WAV input; final canonical transcript, not admission metadata |
| Live microphone STT | Server-owned WebSocket or the installed SDK's live methods; paid Streaming | Readiness, ordered real PCM, explicit stop, final identity/input acknowledgement and saved text/duration |
| Pipecat voice integration | Published Giggy adapter with its pinned Pipecat dependency; paid Streaming | Application-owned transport/upstream VAD, per-utterance bounds, turn order and drained final verification |
| Coding-agent transcription | Connected MCP transcribe_audio tool | Current schema, one submission, same-UUID polling and durable transcript retrieval |

SDKs and adapters do not automatically capture microphone hardware or convert every input format. A file replay checks the live protocol, not physical microphone/echo-cancellation behavior. The direct API's duration ceiling does not override an adapter, preview or client deadline.

## Implement or debug an integration

1. Read the relevant current guide and package reference. Start with existing runnable examples rather than inventing fields or endpoints.
2. Keep keys in the application server environment or client secret store, never prompts or browser bundles.
3. Use explicit modes. SDK recording helpers may default to Batch while raw REST defaults to paid Fast; do not rely on an omitted mode to mean the lowest-cost mode. Every mode uses credits.
4. For live input, wait for readiness, send ordered PCM over the chosen connection and explicitly end input. Replace cumulative transcript revisions instead of appending them.
5. Match the response contract: SDK speech.create and completed REST TTS return audio bytes, not a transcript/result JSON object. Asynchronous REST TTS requires Prefer: respond-async; do not invent an SDK create option for that header. SDK transcriptions.transcribe returns a transcript object; read its text field rather than treating the whole result as a string. Retain a generation identity when returned and verify durable completion for asynchronous workflows. If final text arrives before saved-result verification, drain the lifecycle and surface later errors.
6. On errors inspect the existing generation when its UUID is known. Never automatically replay ambiguous input, switch providers or invent a successful result.
7. Respect the user's budget and existing authorization. Do not execute paid examples as part of a code-only or zero-spend task.

## MCP text-to-speech workflow

1. Check that Giggy MCP tools are available. In Claude Code with the plugin installed, missing tools or a 401 mean the user has not signed in: ask them to run `/mcp`, select `giggy-speech` and authenticate. Otherwise use this repository's client instructions; do not claim the server is connected.
2. Call list_voices for public voices or list_my_voices for owned custom voices.
3. Select an actual returned voice_id; never invent one or use a custom voice without authorization.
4. Call generate_speech using the connected schema, explicit Batch unless another mode is authorized, and a fresh idempotency_key for each intended generation.
5. Retain generation.generation_uuid and poll get_speech_generation without resubmitting.
6. After completed, return the real generation.result.url. Do not claim admission is finished audio.

## MCP recorded-transcription workflow

1. Inspect transcribe_audio's current schema and limits. A local path is not automatically accessible to the remote server.
2. Prepare the user's authorized completed recording according to that schema. Use explicit Batch for the lowest-cost queued workflow; every mode uses credits, so the user's authorization must cover the usage.
3. Submit once with a fresh idempotency key for the intended operation and retain the generation UUID.
4. Poll that same UUID through get_speech_generation. After durable completion retrieve the canonical transcript result.
5. Surface errors or unavailable results instead of fabricating text or resubmitting ambiguously admitted audio.

MCP does not capture microphones, accept live PCM frames or return transcript SSE. Use the separate live WebSocket/SDK workflow for microphone STT. Do not claim diarization, word timestamps, sentiment analysis or PII redaction from the current transcript contract. MCP speech generation also does not return progressive MP3/PCM bytes.

## Setup and task prompts

Install the skill separately from MCP when only implementation guidance is needed. For MCP execution use OAuth sign-in (the Claude Code plugin or an OAuth-capable client) or the client-specific API-key configuration in the README, with each user's own account. Local plugin installation, Registry publication and directory approval are distinct checks.

Useful prompts:

- "Write a Giggy Batch TTS integration that saves SDK audio bytes, or a Batch recorded-STT integration that retrieves final text. Use explicit mode and match the documented response contract. Use current docs; do not run requests."
- "Implement live microphone STT using the documented WebSocket protocol and identify where paid admission begins. Write code only."
- "Adapt my Pipecat pipeline to Giggy without changing its LLM, transport or VAD timing. Respect adapter limits and drain final verification. Do not run paid examples."
- "Review this placeholder-only MCP configuration and read-only tool discovery. Do not expose credentials or invoke generation."
- "Diagnose this sanitized error using the known generation UUID and installed package version. Do not resubmit input or change providers."

Use https://giggy.ai/pricing for current costs. MCP endpoint: https://giggy.ai/mcp.
