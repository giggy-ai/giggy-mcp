# Giggy MCP speech tools

This document covers the speech-related MCP tools exposed by Giggy.

The remote server is:

```text
https://giggy.ai/mcp
```

Authentication:

```text
Authorization: Bearer $GIGGY_API_KEY
```

## `list_voices`

List public Giggy voices.

### Arguments

```json
{
  "query": "optional search string",
  "language": "optional language",
  "limit": 10,
  "offset": 0
}
```

### Constraints

```text
query       optional
language    optional
limit       integer, 1 through 20
offset      integer, 0 or greater
```

Use the returned `voice_id` exactly when calling `generate_speech`.

---

## `list_my_voices`

List completed custom voices owned by the Personal space or Workspace associated with the authenticated Giggy API key.

### Arguments

```json
{
  "limit": 10,
  "offset": 0
}
```

### Constraints

```text
limit       integer, 1 through 20
offset      integer, 0 or greater
```

---

## `generate_speech`

Create a Giggy speech generation.

### Minimum arguments

```json
{
  "text": "Hello from Giggy.",
  "voice_id": "00000000-0000-0000-0000-000000000000",
  "mode": "batch"
}
```

The zero UUID is a placeholder: replace it with a returned authorized voice_id before calling. The minimum example explicitly selects zero-credit Batch because an omitted mode defaults to paid Fast. Request and queue limits still apply.

### Full argument shape (paid Streaming; do not run without authorization)

```json
{
  "text": "Hello from Giggy.",
  "voice_id": "00000000-0000-0000-0000-000000000000",
  "speed": 1,
  "mode": "streaming",
  "stream": true,
  "seed": 1234,
  "idempotency_key": "example-generation-1"
}
```

### Fields

`text`

Required Unicode text.

Current limits are mode-dependent.

Consult the live Speech API documentation for the exact current text bounds.

`voice_id`

Required Giggy voice UUID returned by `list_voices` or `list_my_voices`.

`speed`

Optional.

Range:

```text
0.25 through 4
```

`mode`

Optional.

Values:

```text
batch
fast
streaming
```

Default:

```text
fast
```

Current pricing semantics:

```text
batch       zero-credit Batch queue
fast        credit-backed
streaming   credit-backed
```

`stream`

Optional.

This is a Streaming-mode transport control.

Do not supply it with Batch or Fast mode. It does not make the MCP response an audio-byte stream; MCP still returns generation metadata.

`seed`

Optional.

Range:

```text
0 through 4294967295
```

`idempotency_key`

Optional but strongly recommended whenever the client may retry.

Generate a new value for a new intended synthesis.

Reuse the same value only when retrying that exact synthesis operation.

### Important result behavior

The MCP tool returns generation metadata.

It does not return live audio bytes.

Save:

```text
generation.generation_uuid
```

and poll the generation with `get_speech_generation`.

---

## `get_speech_generation`

Read durable generation state.

### Arguments

```json
{
  "generation_uuid": "00000000-0000-0000-0000-000000000000"
}
```

### Typical statuses

```text
queued
processing
completed
failed
```

While the generation is:

```text
queued
processing
```

poll this tool.

When:

```text
completed
```

use:

```text
generation.result.url
```

The result URL is temporary.

Do not start another generation merely because an existing generation is still processing.


---

## `transcribe_audio`

Transcribe an authorized completed WAV using the connected MCP schema. This is not a microphone or live-PCM transport. Raw REST recording limits must not be assumed to override MCP's data-URL/body limits.

### Arguments

| Field | Requirement |
| --- | --- |
| `source_audio_data_url` | Required validated WAV encoded as an audio/wav or audio/x-wav Base64 data URL; do not send a local filename or arbitrary remote URL. |
| `mode` | batch, fast or streaming. Explicitly select batch for the free queued path; omission defaults to paid fast. Fast/Streaming require authorized credits. |
| `language` | Optional supported language code/name; omit or use null for detection. |
| `idempotency_key` | A fresh key for each intended recording; reuse only for identical audio, mode and language. Consult the connected schema for its accepted characters/length. |

1. Inspect the connected tools/list schema and input limits before preparing audio. Do not infer microphone support from the mode name streaming.
2. Validate the completed PCM16 mono 16 kHz WAV, encode it in the required data URL, and submit once with explicit mode and a fresh intended-operation key.
3. Retain generation.generation_uuid. While queued/processing, poll get_speech_generation for that same UUID without submitting again.
4. After completed, retrieve generation.result.url and fetch the signed transcript JSON without forwarding the API key or live-input tokens. Return the actual text, not the admission metadata.
5. Surface terminal failure/cancellation, missing results or expired/deleted content. Refresh owned metadata for an expired signed URL; do not claim the content still exists or re-upload automatically.

MCP recorded Streaming still returns asynchronous generation metadata, not transcript SSE. Use the separate [live WebSocket guide](https://giggy.ai/docs/speech-api#api-stt-low-latency) for microphone audio. Code-only validation must not upload recordings or create paid sessions.

## Verify setup without generation

Read-only discovery and configuration validation are separate from successful inference. Confirm the client configuration, initialize the connection and inspect tools/list; expect list_voices, list_my_voices, generate_speech, get_speech_generation and transcribe_audio. Do not print keys or invoke a generation tool merely to test installation. A missing tool or authentication error should be reported with the client version and sanitized message, not solved by changing providers or exposing secrets.
