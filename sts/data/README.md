# Kotoba Speech-to-Speech Translation (STS)

Real-time speech-to-speech translation on Amazon SageMaker. You stream speech in one language over a SageMaker bidirectional stream and get the translation back on the same stream, as speech and as text, while the speaker is still talking.

| | |
| --- | --- |
| Product | Kotoba Speech-to-Speech Translation (STS) |
| Languages | Japanese (`ja`), English (`en`), Korean (`ko`), Chinese (`zh`) |
| Transport | SageMaker bidirectional streaming (HTTP/2), JSON events |
| Pricing | Per minute of input audio (see [Billing](#billing)) |

## Contents

- [Highlights](#highlights)
- [Files](#files)
- [Quick start](#quick-start)
- [Protocol flow](#protocol-flow)
- [Session configuration](#session-configuration)
- [Language pairs](#language-pairs)
- [Client events](#client-events)
- [Server events](#server-events)
- [Audio formats](#audio-formats)
- [Errors](#errors)
- [Limits and timeouts](#limits-and-timeouts)
- [Capacity](#capacity)
- [Billing](#billing)

## Highlights

- Translated speech and translated text stream back while audio is still arriving.
- Any direction between Japanese, English, Korean and Chinese.
- The translated speech is a continuous 24 kHz audio stream that stays aligned in time with the audio you send.
- Accepts `pcm16`, `float32` and `twilio` (G.711 μ-law) input at any sample rate, mono or multi-channel.

## Files

| File | Description |
| --- | --- |
| [`kotoba-sts.ipynb`](../kotoba-sts.ipynb) | Sample notebook: subscribe, deploy, stream a WAV file, save the translated speech, clean up |
| [`sample_input.json`](./sample_input.json) | Client → server event sequence |
| [`sample_output.json`](./sample_output.json) | Server → client event sequence |

## Quick start

1. Subscribe to the product on AWS Marketplace and copy the **Model Package ARN** for your region.
2. Deploy a real-time endpoint from the model package on a supported instance (see [Capacity](#capacity)).
3. Open a bidirectional stream with [`aws-sdk-python[sagemaker-runtime-http2]==0.13.1`](https://pypi.org/project/aws-sdk-python/) and `smithy-http[awscrt]` (Python 3.12+), using model invocation path `v1/realtime_voice`.
4. Exchange the JSON events described below. The [sample notebook](../kotoba-sts.ipynb) has a working client.

> [!IMPORTANT]
> The endpoint accepts **bidirectional streaming only**. `POST /invocations` and batch transform jobs do not translate audio.
>
> Send every event as a UTF-8 text payload (`RequestPayloadPart(bytes_=..., data_type="UTF8")`). A payload sent without `data_type="UTF8"` reaches the server as a binary frame, which it cannot read as an event: the server answers with an `invalid_json` error and ignores it.

The invocation path `invocations-bidirectional-stream` (the SageMaker default) serves the same session as `v1/realtime_voice`.

## Protocol flow

```
Client                                                       Server
  │◄──────────── voice_session.created ────────────────────────│
  │───────────── voice_session.update ────────────────────────►│  once
  │◄──────────── voice_session.updated ────────────────────────│
  │───────────── input_audio_buffer.append ───────────────────►│  repeated
  │◄──────────── conversation.item.created ────────────────────│  once, on the first append
  │◄──────────── ...input_audio_transcription.audio.delta ─────│  repeated
  │◄──────────── ...input_audio_transcription.text.delta ──────│  repeated
  │───────────── input_audio_buffer.commit ───────────────────►│  end of audio
  │◄──────────── ...audio.delta / ...text.delta ───────────────│  remaining translation
  │◄──────────── input_audio_buffer.committed ─────────────────│
  │                                    (stream closes ~5 s later) │
```

1. Wait for `voice_session.created`.
2. Send `voice_session.update` once. The settings cannot be changed later; open a new stream to change them.
3. Wait for `voice_session.updated`, then stream audio with `input_audio_buffer.append`.
4. Play or store the `audio.delta` events and show the `text.delta` events as they arrive.
5. When the audio ends, send `input_audio_buffer.commit`. The server finishes translating the audio it has, sends `input_audio_buffer.committed`, ignores any further events, and closes the stream about 5 seconds later. A session handles one commit.

## Session configuration

The `session` object of `voice_session.update`:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `input_audio_format` | `"pcm16"` \| `"float32"` \| `"twilio"` | `"pcm16"` | Encoding of the audio you send. See [Audio formats](#audio-formats). |
| `input_audio_sample_rate` | integer | `24000` | Sample rate of the audio you send, in Hz. Any positive rate; the server resamples. Ignored for `twilio` (8 kHz). |
| `input_audio_number_of_channels` | integer | `1` | Interleaved channels in the audio you send; the server downmixes them to mono. |
| `input_audio_transcription.language` | string | *(required)* | Language spoken in the audio: `"ja"`, `"en"`, `"ko"` or `"zh"`. |
| `input_audio_transcription.target_language` | string | *(required)* | Language to translate into: `"ja"`, `"en"`, `"ko"` or `"zh"`. |

Example:

```json
{
  "type": "voice_session.update",
  "session": {
    "input_audio_format": "pcm16",
    "input_audio_sample_rate": 16000,
    "input_audio_number_of_channels": 1,
    "input_audio_transcription": {
      "language": "ja",
      "target_language": "en"
    }
  }
}
```

`voice_session.updated` echoes the settings the server applied, defaults included. It can carry fields not listed here; ignore any field you do not recognize. Do not send fields that are not listed here: some names are reserved and are rejected or change how the session behaves. Leave `turn_detection` out (only `false` is accepted).

## Language pairs

Set `language` to the language the speaker uses and `target_language` to the language you want to hear. Every direction between the four languages is supported:

| `language` \ `target_language` | `ja` | `en` | `ko` | `zh` |
| --- | --- | --- | --- | --- |
| `ja` (Japanese) | — | ✓ | ✓ | ✓ |
| `en` (English) | ✓ | — | ✓ | ✓ |
| `ko` (Korean) | ✓ | ✓ | — | ✓ |
| `zh` (Chinese) | ✓ | ✓ | ✓ | — |

Any other language code fails the session (see [Errors](#errors)).

## Client events

| Event | Fields | Description |
| --- | --- | --- |
| `voice_session.update` | `session` | Configures the session. Send once, after `voice_session.created`. |
| `input_audio_buffer.append` | `audio`, `event_id` (optional) | One chunk of base64-encoded audio in the configured format. |
| `input_audio_buffer.commit` | — | No more audio. The server finishes translating and replies with `input_audio_buffer.committed`. |

`event_id` on `append` is optional: a string of up to 56 characters. It is returned as the `item_id` of the deltas the server produces while it processes that chunk's audio. Because the translation runs behind the speech, `item_id` marks when a delta was produced, not which words it translates. Without `event_id`, `item_id` is `null`. Event ids starting with `commit_postprocess_` are reserved: do not use them.

The server sends no acknowledgement for `append`, and ignores events of any other `type` once the session is configured.

## Server events

| Event | Fields | Description |
| --- | --- | --- |
| `voice_session.created` | `event_id` | The stream is open. Send `voice_session.update` next. |
| `voice_session.updated` | `event_id`, `session` | The settings were accepted. Start sending audio. |
| `conversation.item.created` | `event_id` | Sent once, on the first `append`. Informational. |
| `conversation.item.input_audio_transcription.audio.delta` | `item_id`, `delta` | A piece of the translated speech: base64-encoded 16-bit PCM, 24,000 Hz, mono (see [Output audio](#output-audio)). |
| `conversation.item.input_audio_transcription.text.delta` | `item_id`, `delta` | A piece of the translated text, in `target_language`. Deltas are often empty, for example during silence or while the model waits for more speech. |
| `input_audio_buffer.committed` | `event_id` | The translation of all audio is finished. This is the last event; the server closes the stream about 5 seconds later. |
| `error` | see [Errors](#errors) | Something went wrong. |

To build the results:

- **Text:** concatenate the `text.delta` values in order. `input_audio_buffer.committed` marks the end.
- **Speech:** base64-decode each `audio.delta` and append the bytes in order. The result is one continuous 16-bit PCM stream.

### Output audio

| Property | Value |
| --- | --- |
| Encoding | 16-bit signed integer PCM, little-endian |
| Sample rate | 24,000 Hz |
| Channels | 1 (mono) |
| Container | none (raw PCM in base64) |

The output is fixed; it does not follow `input_audio_format` or `input_audio_sample_rate`. Output arrives as the input is processed, including silence while the speaker pauses and before the translation starts, so the output stream stays aligned in time with your input and can be played as it arrives.

## Audio formats

| `input_audio_format` | Encoding | Sample rate |
| --- | --- | --- |
| `pcm16` | 16-bit signed integer PCM, little-endian | Any (`input_audio_sample_rate`) |
| `float32` | 32-bit float PCM, little-endian, range `[-1.0, 1.0]` | Any (`input_audio_sample_rate`) |
| `twilio` | G.711 μ-law ([Twilio Media Streams](https://www.twilio.com/docs/voice/media-streams/websocket-messages) payloads as-is) | 8,000 Hz |

Recommendations:

- Send small chunks in real time. **80 ms per `append`** is a good default: the model works in 80 ms frames, and larger chunks add latency.
- Use **24 kHz** mono PCM when you control the capture format; it needs no resampling.
- Each chunk must hold whole samples for every channel (for `pcm16`, a multiple of `2 × channels` bytes).

## Errors

The server reports problems in two shapes.

**Error object.** Problems with an event you sent arrive as an object with an `error` field and **no `type` field**. Match on `error.code`; `param` names the field when known:

```json
{
  "error": {
    "type": "invalid_request_error",
    "code": "failed_init",
    "message": "failed_init",
    "param": "session.input_audio_transcription.target_language"
  }
}
```

| `error.code` | When | What happens |
| --- | --- | --- |
| `failed_init` | `voice_session.update` does not match its schema: a missing `target_language`, an unsupported `input_audio_format`, a value of the wrong type, and similar. Also sent when any other event arrives before the session is configured. | The stream stays open; send a corrected `voice_session.update`. |
| `failed_init` | `input_audio_sample_rate` cannot be used (for example `0`). The `message` starts with `invalid audio session parameters`. | The stream stays open; send a corrected `voice_session.update`. |
| `invalid_languages` | `input_audio_transcription.language` is missing or empty. | The stream stays open; send a corrected `voice_session.update`. |
| `invalid_languages` | `language` or `target_language` is not one of `ja`, `en`, `ko`, `zh`. The `message` names the language, e.g. `unsupported target language: 'fr'`. | The server closes the stream. |
| `invalid_json` | An event is not valid JSON or was sent as a binary payload, or, once the session is configured, has no `type`. | That event is ignored; the session continues. |
| `invalid_json` | An `append` does not match its schema (for example no `audio`, or an `event_id` over 56 characters). | That event is ignored; the session continues. |

**Error event.** Other failures arrive as `{"type": "error", "error": "<message>"}`, where `error` is a plain string:

| `error` | When | What happens |
| --- | --- | --- |
| `Invalid audio data` | An `append` carries audio that cannot be decoded, such as invalid base64 or PCM that is not a whole number of samples × channels. | That chunk is dropped and not billed; the session continues. |
| starts with `No available batch slot` | The model had no room for the session. | The server closes the stream. Retry with backoff. |
| `failed_init` | The session could not join the model after `voice_session.update` was accepted. | The server closes the stream. Retry with backoff. |
| `Internal server error` | An internal error. | Start a new session. |

When the endpoint is already serving its maximum number of sessions, the stream does not open: the connection is refused with HTTP 503 before `voice_session.created`, with error code `system_busy` (at capacity) or `worker_unavailable` (the model is not ready). Retry with backoff, or add instances.

## Limits and timeouts

| Item | Limit |
| --- | --- |
| Commits per session | 1. After `input_audio_buffer.commit` the server reads no more events. |
| After commit | The server sends `input_audio_buffer.committed` once the translation is finished, then closes the stream about 5 seconds later. |
| `event_id` | 56 characters |

The server sets no time limit on a session and no inactivity timeout: a session that receives no audio stays open and keeps a session slot on the instance. Enforce your own client-side timeouts and close sessions you no longer need.

## Capacity

The model runs on one GPU. Supported real-time instance types:

| Instance types | GPU | Concurrent sessions per instance |
| --- | --- | --- |
| `ml.g6e.4xlarge`, `ml.g6e.8xlarge`, `ml.g6e.16xlarge` | 1× NVIDIA L40S | up to 24 |
| `ml.g7e.4xlarge`, `ml.g7e.8xlarge` | 1× NVIDIA RTX PRO 6000 Blackwell Server Edition | up to 112 |
| `ml.p5.4xlarge` | 1× NVIDIA H100 | up to 96 |

A connection over capacity is refused before the stream opens (see [Errors](#errors)). For more sessions, raise the endpoint's instance count.

## Billing

- **Software:** metered by the duration of input audio, in hours: one unit is one hour of audio, reported with six decimals (about 3.6 ms). The listing price is **$2.40 per hour** of input audio ($0.040 per minute); the AWS Marketplace listing is authoritative.
- **Infrastructure:** SageMaker charges for the endpoint's instances while the endpoint exists, even when idle. Delete endpoints you no longer use.

How input audio is counted:

- Usage is the duration of the audio you send with `input_audio_buffer.append`, counted as each chunk is decoded. You pay for the audio you send, not for how long the stream stays open or how much translated output comes back.
- Usage is not rounded up to whole minutes or hours: it is measured to a few milliseconds and reported to AWS Marketplace while the session runs.
- Silence you send counts like speech. The silence the server adds after `input_audio_buffer.commit` to finish the translation does not count.
- Duration does not depend on the format, sample rate or channel count: one minute of stereo audio counts as one minute.
- Chunks rejected with an error (for example `Invalid audio data`) are not counted.

The stream carries no usage or billing events. The endpoint reports usage to AWS Marketplace itself; you do not need to do anything.

## Support

Contact kotoba_product+marketplace@kotoba.tech.
