<div align="center">

<img src="assets/prajwal-labs.svg" alt="Prajwal Labs" width="72" height="72" />

<br/>

<strong>P R A J W A L &nbsp; L A B S</strong>

# RESONANCE

### Every voice tells a story.

**An AI-native voice studio built to think beyond speaker similarity.**

[**Experience Resonance ↗**](https://resonance-by-prajwallabs.vercel.app/)

<sub>Live web prototype · Desktop & mobile · Browser + cloud inference · MP3 output</sub>

</div>

---

## A voice is more than its timbre.

Cloning a voice is not just making a new recording sound *roughly like the same person*. A voice carries identity, cadence, accent, emotion and small patterns of expression that make someone recognizable.

**Resonance approaches voice generation as a multidimensional fidelity problem.**

### The voice fidelity framework

| Dimension | What it means | Resonance v2.4 status |
|:--|:--|:--|
| **Voice identity & timbre** | Does the vocal signature resemble the reference speaker? | Reference-conditioned synthesis; perceptual validation |
| **Rhythm & intonation** | Are stress, emphasis, pauses and pitch contours convincing? | Core evaluation dimension; precise prosody transfer is not implemented |
| **Accent & pronunciation** | Does speech retain articulation and phonetic character? | Evaluated by listening; no automated accent score |
| **Speaking pace** | Is delivery close to the source speaker's typical rate? | **Implemented:** reference-aware, bounded pitch-preserving matching |
| **Emotional expression** | Does the voice convey warmth, energy, restraint or intensity? | Model-dependent; fidelity evaluated qualitatively |
| **Naturalness & consistency** | Is speech fluent and coherent across words and segments? | Sentence-aware audio assembly; ongoing evaluation |
| **Technical audio quality** | Is the result intelligible, clean and usable? | Browser diagnostics, playback and MP3 export |

> **The product thesis:** A strong clone must preserve **who** is speaking, **how** they speak and **how consistently** those qualities survive a different script.

**What is real today:** reference analysis, automatic local transcription, transcript-conditioned or X-vector cloning, two Qwen Base model choices, conservative pace matching, sentence-aware generation and MP3 delivery.

**What is not yet claimed:** automatic scoring of every fidelity dimension, exact emotional/prosodic transfer, validated multilingual cloning or guaranteed high speaker-similarity scores.

---

## Experience the studio

| Create | How it works |
|:--|:--|
| **Voice Clone** | Upload a voice you are authorized to use, enter a new script, choose a Qwen model and generate audio. |
| **Text to Speech** | Convert text into speech locally in the browser using Kokoro. |
| **Voice Design** | Describe a new vocal character and generate audio through Qwen Voice Design. |

The product includes a responsive listening room, reference/output playback, MP3 download, an animated generation state, and a mobile-first creation workflow.

### The cloning workflow

**Reference → diagnostics → local transcription → model conditioning → generation → pace matching → listening room**

Transcription is automatic when needed, with optional correction. The reference-rate estimate uses **detected active speech**, not the total duration of a recording. Pitch-preserving adjustment is intentionally limited to about **±12%**; it does not replace true prosody modeling.

---

## System architecture

This is the architecture behind the working prototype, including the local/browser path, the Qwen cloud route, resilience mechanisms and final audio pipeline.

```mermaid
flowchart TB
    A["User — desktop or mobile"] --> B["Resonance Studio<br/>Vite + Tailwind CSS"]
    B --> C{"Creation mode"}

    C -->|Text to speech| D["Kokoro 82M<br/>Browser WASM"]
    C -->|Voice design| E["Script + voice direction"]
    C -->|Voice clone| F["Authorized reference + target script"]

    F --> G["Browser audio diagnostics"]
    G --> H{"Reference conditioning"}
    H -->|Transcript| I["Whisper Base<br/>Local WASM transcription"]
    I --> J["Optional transcript review"]
    H -->|X-vector| K["Speaker embedding conditioning"]
    J --> L["Consent for cloud processing"]
    K --> L

    E --> M["Sentence-aware segmentation"]
    L --> M
    M --> N["Vercel inference gateway"]
    N --> O["Qwen3-TTS<br/>Shared Hugging Face GPU"]
    O --> P["Detached result collection"]
    P --> Q[("Private temporary audio cache")]
    Q --> R["Browser polling and retrieval"]
    R --> S["PCM segment assembly"]
    S --> T{"Voice clone?"}
    T -->|Yes| U["Bounded pitch-preserving pace match"]
    T -->|No| V["Audio finishing"]
    U --> V
    D --> V
    V --> W["Browser MP3 worker"]
    W --> X["Listening room<br/>Play · compare · download"]
    B -.-> Y["Motion and progress layer"]
    R -.-> Y

    classDef browser fill:#eaf1ff,stroke:#638ef1,color:#17244f
    classDef cloud fill:#f2ecff,stroke:#9e78e8,color:#39225f
    classDef output fill:#e5f8f1,stroke:#43aa88,color:#164b3c
    class A,B,D,G,I,J,S,U,V,W browser
    class E,F,H,K,L,M,N,O,P,Q,R,T cloud
    class X,Y output
```

**[Explore the detailed architecture and system constraints →](docs/architecture.md)**

The detailed document contains the end-to-end pipeline, a sequence diagram for detached cloud jobs, the fidelity evaluation matrix, language limitations and reliability boundaries.

---

## Under the hood

| Layer | Technologies / approach |
|:--|:--|
| **Frontend** | Vite, Tailwind CSS, custom interactive motion, responsive web experience |
| **Browser intelligence** | Audio diagnostics, Whisper Base WASM, reference-rate analysis |
| **Voice inference** | Qwen3-TTS cloning and voice design via a shared hosted GPU |
| **Local TTS** | Kokoro 82M in-browser |
| **Cloud orchestration** | Vercel serverless gateway, detached collection and temporary private cache |
| **Audio delivery** | Sentence-aware assembly, bounded pitch-preserving processing, MP3 worker |

### Product engineering principles

**Low-cost by design.** Resonance uses browser compute where practical and shared inference for cloud-dependent modes. This is a prototype architecture, not a promise of permanently free or unlimited GPU capacity.

**The reference is not automatically the target language.** A multilingual recording does not mean the connected model can synthesize every language. Hindi and Kannada target speech are **not** supported on the current Qwen route.

**Consent is explicit.** Voice cloning is intended only for recordings the user owns or has permission to use. Cloud processing requires a separate acknowledgement.

**Graceful constraints over misleading promises.** The system discloses unsupported languages and shared-provider limitations rather than presenting them as reliable features.

---

## Current scope & limitations

- Shared Qwen GPU inference can queue, throttle, fail or be temporarily unavailable; no service-level guarantee is offered.
- Speaker resemblance, accent, intonation and naturalness require human evaluation; a full automated fidelity scoring system is a roadmap direction.
- Long-form segmentation improves resilience but may introduce expressive discontinuities.
- Hindi/Kannada and mixed-language generation remain areas for dedicated model qualification.
- The repository is a **public product and architecture showcase**, not the application source distribution.

---

<div align="center">

<img src="assets/prajwal-labs.svg" alt="Prajwal Labs" width="40" height="40" />

**Built by Prajwal Labs**

*Designed for expression. Engineered for fidelity.*

**[Launch Resonance](https://resonance-by-prajwallabs.vercel.app/)**

</div>
