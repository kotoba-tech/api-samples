# Kotoba Multilingual Speech-to-Text (STT) Batch

Speech transcription of recorded audio on Amazon SageMaker. You send one audio file per `InvokeEndpoint` request and get the transcript back as one JSON response.

| | |
| --- | --- |
| Product | Kotoba Multilingual Speech-to-Text (STT) Batch |
| Version | `v1.0` |
| Languages | Japanese (`ja`), English (`en`), Korean (`ko`), Mandarin Chinese (`zh`), Taiwanese Mandarin (`zh-tw`), Cantonese (`zh-hk`), Spanish (`es`), or automatic detection (`auto`) |
| Transport | SageMaker `InvokeEndpoint` (`POST /invocations`), `multipart/form-data` request, JSON response |
| Pricing | Per hour of input audio (see [Billing](#billing)) |

## Contents

- [Highlights](#highlights)
- [Files](#files)
- [Quick start](#quick-start)
- [Protocol flow](#protocol-flow)
- [Request](#request)
- [Response](#response)
- [Timestamps and speakers](#timestamps-and-speakers)
- [Audio formats](#audio-formats)
- [Errors](#errors)
- [Limits and timeouts](#limits-and-timeouts)
- [Long recordings](#long-recordings)
- [Capacity](#capacity)
- [Billing](#billing)

## Highlights

- One request per audio file, one JSON response with the full transcript.
- Seven languages, or automatic language detection (`auto`).
- Optional word timestamps (`with_timestamps`) and speaker labels (`diarization`).
- Keyword biasing for names, products and jargon: up to 1,000 terms.
- Katakana person names for Japanese (`kana`).
- Accepts WAV, FLAC, MP3 and Ogg files, or headerless 16 kHz PCM.

## Files

| File | Description |
| --- | --- |
| [`kotoba-multilingual-stt-batch.ipynb`](./kotoba-multilingual-stt-batch.ipynb) | Sample notebook: subscribe, deploy, transcribe files, clean up |
| [`data/sample_input.json`](./data/sample_input.json) | Request: the `InvokeEndpoint` call and its form fields |
| [`data/sample_output.json`](./data/sample_output.json) | Response bodies and error examples |

## Quick start

1. Subscribe to the product on [AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-4pjdk3bdga6uk) and copy the **Model Package ARN** for your region.
2. Deploy a real-time endpoint from the model package on a supported instance (see [Capacity](#capacity)).
3. Call `InvokeEndpoint` with [`boto3`](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) (`boto3[crt]` if you sign in with `aws login`). Send the audio file and its options as a `multipart/form-data` body.
4. Read the JSON response. The [sample notebook](./kotoba-multilingual-stt-batch.ipynb) has a working client.

> [!IMPORTANT]
> The endpoint accepts **`InvokeEndpoint` only**. Bidirectional streaming and batch transform jobs are not supported. For live audio, use a Kotoba streaming STT product.

```python
import boto3
from urllib3 import encode_multipart_formdata

with open("audio.wav", "rb") as f:
    body, content_type = encode_multipart_formdata([
        ("file", ("audio.wav", f.read(), "application/octet-stream")),
        ("language", "ja"),
        ("with_timestamps", "true"),
    ])

response = boto3.client("sagemaker-runtime").invoke_endpoint(
    EndpointName="<ENDPOINT_NAME>",
    ContentType=content_type,  # carries the multipart boundary
    Accept="application/json",
    Body=body,
)
print(response["Body"].read().decode())
```

## Protocol flow

```
Client                                         SageMaker endpoint
  │                                              │
  │──── InvokeEndpoint (POST /invocations) ─────►│
  │     ContentType: multipart/form-data         │
  │     Body: file, language, keywords, ...      │
  │                                              │
  │◄──── 200 application/json ───────────────────│
  │     {language_code, text, words,             │
  │      audio_duration_secs}                    │
```

## Request

The request body is `multipart/form-data` (the same form as an HTTP file upload). Pass the encoded body as `Body`, and its content type with the boundary as `ContentType`.

| Field | Required | Default | Description |
| --- | --- | --- | --- |
| `file` | **Yes** | — | The audio file (see [Audio formats](#audio-formats)). |
| `file_format` | No | `other` | `other` for an encoded file; `pcm_s16le_16` for headerless 16 kHz mono 16-bit little-endian PCM. |
| `language` | No | `ja` | `ja`, `en`, `ko`, `zh`, `es`, `zh-hk`, `zh-tw` or `auto` (case-insensitive). |
| `keywords` | No | none | One form field per term, to bias recognition toward it. Write each term as it should appear in the transcript. Blank terms are ignored. |
| `kana` | No | `false` | `true` writes person names in katakana (Japanese). |
| `with_timestamps` | No | `false` | `true` adds `start` / `end` (seconds) to each item in `words`. |
| `diarization` | No | `false` | `true` adds `speaker_id` to each item in `words`. |

Send boolean fields as the strings `true` / `false`. Repeat the `keywords` field once per term.

## Response

A successful response is HTTP 200 with a JSON body:

```json
{
  "language_code": "ja",
  "language_probability": 1.0,
  "text": "こんにちは、世界。",
  "words": [
    {"text": "こんにちは", "type": "word", "start": 0.24, "end": 0.88, "speaker_id": null}
  ],
  "audio_duration_secs": 2.0
}
```

| Field | Type | Description |
| --- | --- | --- |
| `language_code` | string | The language of the request (`language`, in lower case). |
| `language_probability` | number | `1.0` when the request has a `language` field; `0.0` for `auto` or when the field is left out. |
| `text` | string | The full transcript. |
| `words` | array | Empty unless `with_timestamps` or `diarization` is `true` (see [Timestamps and speakers](#timestamps-and-speakers)). |
| `audio_duration_secs` | number | The length of the decoded audio in seconds. This is the billed length. |

## Timestamps and speakers

With `with_timestamps` or `diarization`, `words` lists the transcript in order. Each item has:

| Field | Description |
| --- | --- |
| `text` | The word, or the space between two words. |
| `type` | `word` or `spacing`. |
| `start`, `end` | Seconds from the start of the audio, with `with_timestamps`; else `null`. |
| `speaker_id` | For example `speaker_1`, with `diarization`; else `null`. |

- The `text` of all items, joined, is equal to `text`.
- Japanese and Chinese are split into dictionary words. English, Spanish and Korean are split at spaces.
- Speaker ids are per request. The same voice can get a different id in another request.

## Audio formats

| `file_format` | Accepted input |
| --- | --- |
| `other` (default) | WAV, FLAC, MP3 or Ogg; at most 8 channels (mixed down to mono) and 192 kHz. |
| `pcm_s16le_16` | Headerless PCM: 16 kHz, mono, 16-bit signed integer, little-endian. |

The request body has a size limit (see [Limits and timeouts](#limits-and-timeouts)). A compressed format (FLAC, MP3 or Ogg) at 16 kHz mono fits more audio into one request than WAV.

## Errors

The endpoint answers a bad request with HTTP 400 and an `error` object:

```json
{
  "error": {
    "type": "invalid_request_error",
    "code": "invalid_parameters",
    "message": "language is not supported; use one of ja, en, ko, zh, es, zh-hk, zh-tw, auto.",
    "param": "language"
  }
}
```

| HTTP status | `error.code` | When | What to do |
| --- | --- | --- | --- |
| 400 | `invalid_parameters` | A field is invalid: the file is empty or cannot be decoded, an unsupported `language`, keywords over the limits, `diarization` on audio that is too long. `param` names the field. | Fix the field that `param` names and send the request again. |
| 503 | `worker_unavailable` | A server-side failure, or the instance is busy. | Retry with backoff, or add instances. |

SageMaker returns a 4xx or 5xx response from the model as a `ModelError` (HTTP 424). Its `OriginalStatusCode` and `OriginalMessage` carry the status and the body above. Non-ASCII text in an error body is escaped as `\uXXXX`; parse the body as JSON to read it.

A request body over the size limit gets HTTP 413 from SageMaker before the model receives it. boto3 raises a `ClientError` with error code `413` and an empty message, not a `ModelError`.

## Limits and timeouts

| Item | Limit |
| --- | --- |
| Request body | **25,000,000 bytes**, set by `InvokeEndpoint`. |
| Processing time | **60 s** per request, set by `InvokeEndpoint`. |
| `diarization` | Audio of at most 120 s. |
| Keywords | 1,000 terms, 64 characters each. |
| Channels and sample rate | At most 8 channels and 192 kHz. |

## Long recordings

Each request must fit in the 25,000,000-byte body and finish within the 60 s processing time (see [Limits and timeouts](#limits-and-timeouts)). For a recording that does not fit in one request, split it on the client and send each part as its own request.

The [sample notebook](./kotoba-multilingual-stt-batch.ipynb) cuts the audio into parts, converts each part to 16 kHz mono FLAC, sends it, and joins the transcripts and timestamps. Cutting at fixed times can split a word; cut at pauses where you can.

## Capacity

The model runs on one GPU. The server splits audio longer than 120 s into chunks and transcribes the chunks in parallel. One request uses at most half of the instance's chunk slots, so a long file does not block short requests.

| Instance types | GPU | Concurrent audio chunks per instance |
| --- | --- | --- |
| `ml.g6e.xlarge`, `ml.g6e.2xlarge`, `ml.g6e.4xlarge`, `ml.g6e.8xlarge`, `ml.g6e.16xlarge` | 1× NVIDIA L40S | 32 |
| `ml.g7e.2xlarge`, `ml.g7e.4xlarge`, `ml.g7e.8xlarge` | 1× NVIDIA RTX PRO 6000 Blackwell | 96 |
| `ml.p5.4xlarge` | 1× NVIDIA H100 | 96 |

A new endpoint needs some minutes to load the model. Deploy with a long container health-check timeout (the notebook uses `container_startup_health_check_timeout=3600`, in seconds). The endpoint is ready when its status is `InService`.

## Billing

- **Software:** metered per hour of input audio. The AWS Marketplace listing gives the price per "request" (dimension `inference.count`). One request there is 3,600 s (one hour) of decoded input audio, not one HTTP call; shorter audio is billed in proportion. For example, a 6-minute file is 0.1 request.
  - Counted: the decoded audio (`audio_duration_secs`) of each successful (HTTP 200) response.
  - Not counted: error responses.
- **Infrastructure:** SageMaker charges for the endpoint's instances while the endpoint exists, even when idle. Delete endpoints you no longer use.

See the [AWS Marketplace listing](https://aws.amazon.com/marketplace/pp/prodview-4pjdk3bdga6uk) for prices.

## Support

Contact kotoba_product+marketplace@kotoba.tech.
