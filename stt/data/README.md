# STT Sample Data

This directory contains sample input and output files for the Kotoba STT bidirectional streaming service.

## Files

| File                 | Description                             |
| -------------------- | --------------------------------------- |
| `sample_input.json`  | Input event sequence (client → server)  |
| `sample_output.json` | Output event sequence (server → client) |

## sample_input.json

Contains the event sequence that clients send to the STT service:

1. `transcription_session.update` - Configure session (audio format, language)
2. `input_audio_buffer.append` - Send audio chunks (base64 encoded) in real time
3. `input_audio_buffer.commit` - Signal end of audio

Set `input_audio_transcription.style_preference` to choose the transcript style:

- `human_name`: `"kana"` transcribes person names in katakana (default: `"default"`).
- `verbatim`: `false` (default) omits fillers and restarts (e.g. えーと, あの) from Japanese transcripts; `true` keeps them.

`input_audio_transcription.kana` is **deprecated and will be removed in a future release**. `kana: true` still works and is the same as `style_preference.human_name: "kana"` (`transcription_session.updated` echoes it that way, with no `kana` field); please migrate to `style_preference`.

`input_audio_transcription.language` and `target_language` accept only `"ja"`; any other value, `"en"` included, is rejected with `invalid_parameters`.

Set `input_audio_transcription.keywords` to bias recognition toward the listed terms: up to 1,000 terms, each up to 64 characters. A list over either limit is rejected with an `error` event (`code`: `invalid_parameters`), and the server keeps waiting for a corrected `transcription_session.update` within the 60 s session-init window.

### Turn detection

`turn_detection` accepts either:

- `false` (default) — no automatic turn detection; concatenate `delta` events and use `input_audio_buffer.committed` as the "done" signal.
- a server VAD config object — `{ "type": "server_vad", "silence_duration_ms": 800 }`. The server then emits a `conversation.item.input_audio_transcription.completed` event (carrying the turn's `item_id` and full `transcript`) at each detected turn boundary.
- a semantic VAD config object — `{ "type": "semantic_vad", "eagerness": "auto" }`. A turn ends soon after the speaker finishes a sentence, and waits longer through pauses inside a sentence. `eagerness` is `"low"`, `"medium"`, `"high"` or `"auto"` (default, same as `"medium"`).

With turn detection, `item_id` is a server-generated turn ID shared by the turn's deltas and its `completed` event; an empty delta sent before a turn starts has `item_id: null`.

`silence_duration_ms` is the trailing silence that ends a turn. **It defaults to 800 ms, but should be tuned for your application and the pipeline it is embedded in** (e.g. shorter for snappy turn-taking, longer to avoid splitting on natural pauses).

### Audio Format Specifications

| Format    | Sample Rate | Channels | Encoding              |
| --------- | ----------- | -------- | --------------------- |
| `pcm16`   |             | 1+ (downmixed to mono) | Little-endian int16   |
| `float32` |             | 1+ (downmixed to mono) | Little-endian float32 |
| `mulaw`   | 8000 Hz     | 1+ (downmixed to mono) | G.711 μ-law           |
| `opus`    | 24000/48000 | From the stream (downmixed to mono) | Ogg/Opus per append   |

### Limits

- Max audio per event: 8 seconds
- Stream audio in real time: when about 8 seconds of audio is waiting to be processed, the server ends the session with `server_error`
- Recommended chunk size: 80ms
- Recommended sampling rate: 24kHz

### Server-side Timeouts

| Phase               | Server behavior                                                                                                                                                                                                                                                                                                                                                            |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Session init        | `transcription_session.update` must arrive within **60 s** of connecting. Otherwise the server sends a final `error` event (`code`: `timeout_error`) and closes the stream.                                                                                                                                                                                                                          |
| Established session | **No inactivity or result timeout.** There is no STT equivalent of the TTS `WS_IDLE_TIMEOUT` / `WS_RESULT_TIMEOUT` / `WS_RESULT_TIMEOUT_LIMIT`, and no `timeout` event in the STT protocol. A session that completed init but never receives `input_audio_buffer.append` stays open until the client (or transport) closes it — enforce your own client-side read timeout. |
| After commit        | The server closes the stream (close code 1000) right after sending `input_audio_buffer.committed`. Send nothing after `committed`.                                                                                                                                                                                                                                                   |

## sample_output.json

Contains the event sequence that the server sends back:

1. `transcription_session.created` - Session initialized
2. `transcription_session.updated` - Configuration confirmed
3. `conversation.item.created` - Audio processing started
4. `conversation.item.input_audio_transcription.delta` - Transcription fragments (multiple)
5. `input_audio_buffer.committed` - Processing complete

When `turn_detection` is a `server_vad` or `semantic_vad` object, the server additionally emits `conversation.item.input_audio_transcription.completed` (one per detected turn, with the turn's full `transcript`).

Deltas and `input_audio_buffer.committed` carry `audio_processed_ms`, a position in the input audio that the server reports, in milliseconds from the start of the session; on `committed` it equals the length of the audio sent. `committed.item_id` is the commit's `event_id` (`null` when none was sent).

Every `error` event carries `error.code`, `error.param` and an English `error.message`.

## Protocol Flow

```
Client                                    Server
  │                                         │
  │◄──── transcription_session.created ─────│
  │                                         │
  │──── transcription_session.update ──────►│
  │                                         │
  │◄──── transcription_session.updated ─────│
  │                                         │
  │──── input_audio_buffer.append ─────────►│
  │     (audio chunks)                      │
  │◄──── transcription.delta ───────────────│
  │     (text fragments)                    │
  │◄──── transcription.completed ───────────│
  │     (if turn_detection on, per turn)    │
  │                                         │
  │──── input_audio_buffer.commit ─────────►│
  │                                         │
  │◄──── input_audio_buffer.committed ──────│
  │                                         │
```
