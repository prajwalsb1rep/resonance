# Resonance — architecture and fidelity systems

[← Product overview](../README.md) · [Launch Resonance](https://resonance-by-prajwallabs.vercel.app/)

This document explains the **deployed v2.4.0 prototype**. It follows the original end-to-end architecture map and separates working functionality from research directions.

## Full system diagram

~~~mermaid
flowchart TB
    U["User on desktop or mobile"] --> UI["Resonance Studio<br/>Vite + Tailwind CSS"]
    UI --> MODES{"Creation mode"}
    MODES -->|Text to speech| TTS["Kokoro 82M<br/>Browser WASM"]
    MODES -->|Voice design| DESIGN["Script and voice direction"]
    MODES -->|Voice clone| CLONE["Authorized reference<br/>and target script"]
    CLONE --> DIAG["Browser audio diagnostics"]
    DIAG --> COND{"Reference conditioning"}
    COND -->|Transcript-conditioned| WHISPER["Whisper Base<br/>Local WASM worker"]
    WHISPER --> REVIEW["Review transcript if needed"]
    COND -->|X-vector only| XVEC["Speaker embedding conditioning"]
    REVIEW --> CONSENT["Cloud processing and consent"]
    XVEC --> CONSENT
    DESIGN --> SEG["Sentence-aware segmentation"]
    CONSENT --> SEG
    SEG --> GATEWAY["Vercel serverless inference gateway"]
    GATEWAY --> GPU["Qwen3-TTS<br/>Shared Hugging Face GPU"]
    GPU --> COLLECT["Detached result collection"]
    COLLECT --> CACHE[("Temporary private audio cache")]
    CACHE --> POLL["Browser polling and retrieval"]
    POLL --> ASSEMBLY["PCM segment assembly"]
    ASSEMBLY --> ISCLONE{"Voice clone?"}
    ISCLONE -->|Yes| PACE["Bounded pitch-preserving<br/>pace matching"]
    ISCLONE -->|No| FINISH["Audio finishing"]
    PACE --> FINISH
    TTS --> FINISH
    FINISH --> MP3["Browser MP3 worker"]
    MP3 --> LISTEN["Listening room<br/>MP3 download"]
    UI -.-> MOTION["Progress-driven motion layer"]
    POLL -.-> MOTION
~~~

## Generation paths

| Creation mode | Inputs | Inference route | Output |
|---|---|---|---|
| **Text to speech** | Script, selected voice, pace | Kokoro in the browser | MP3 |
| **Voice clone** | Authorized reference, target script, permissions | Diagnostics → optional Whisper transcription → Qwen3-TTS → PCM assembly → bounded pace matching | MP3 |
| **Voice design** | Script, natural-language voice direction | Qwen Voice Design through the cloud | MP3 |

## Reliability and recovery

~~~mermaid
sequenceDiagram
    participant B as Browser
    participant V as Vercel gateway
    participant Q as Qwen public demo
    participant C as Private temporary cache
    B->>V: Start job and provide authorized input
    V->>Q: Submit inference request
    Q-->>V: Queue event ID
    V-->>B: Generation identifier
    B->>V: Start detached collection
    V->>Q: Retrieve generated result
    V-->>B: Accepted
    Q-->>V: Generated audio
    V->>C: Store result temporarily
    loop Until ready or failed
        B->>V: Poll job token
        V->>C: Check state
        V-->>B: Pending / audio / error
    end
    B->>B: Assemble audio, optionally match pace
    B->>B: Encode, play and download MP3
~~~

- Detached collection and polling reduce reliance on a single uninterrupted browser connection.
- The temporary private audio cache is for job recovery, **not** a user audio library.
- Sentence-aware segmentation can improve long-script resilience while introducing possible variations between chunks.
- Shared GPU inference can be queued, unavailable or rate limited; **no uptime guarantee** is implied.

## Rhythm, accent, emotion and naturalness

Resonance treats voice fidelity as multiple interacting properties:

| Dimension | Implemented treatment | Research / evaluation gap |
|---|---|---|
| Identity and timbre | Reference-conditioned voice generation | Validated automated speaker similarity |
| **Rhythm and intonation** | Qualitative comparison; approximate pace adjustment | Stress, pause and pitch-contour transfer |
| **Accent and pronunciation** | Reference conditioning; listening-based evaluation | Phonetic and multilingual accuracy assessment |
| Emotional expression | Model-dependent conditioning or descriptive voice direction | Reliable emotional transfer and control |
| **Naturalness and consistency** | Speech generation and sentence-aware assembly | Standardized subjective/objective scoring, cross-segment continuity |
| Speaking pace | Reference transcript word rate over active speech; bounded stretching | Word-/phoneme-aligned timing |
| Technical audio quality | Input diagnostics and MP3 export | Wider automated audio quality testing |

### Pace matching is intentionally conservative

The approximate reference and output rates are:

**Words per active-speech second** = transcript words ÷ estimated seconds of detected speech.

The correction is bounded to approximately **0.88×–1.12×** using a pitch-preserving browser Worker. It does **not** mean that the system reproduces the original speaker's exact emotion, pronunciation, individual pauses or prosodic contour.

## Languages and responsible use

- The connected Qwen cloning endpoint supports a specified set of languages, but **Hindi and Kannada target generation are not officially supported**. The interface blocks detected Indic-script output rather than claiming it works.
- Multilingual source audio does not guarantee multilingual generated speech; romanized code-switching is harder to detect.
- Users must own a voice or have explicit permission to clone it, and separately consent to cloud processing.

**Documentation only:** Application source, private credentials and uploaded voices are intentionally absent from this public repository.
