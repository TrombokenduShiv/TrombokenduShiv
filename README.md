<div align="center">

<img src="./assets/terminal-bio.svg" width="100%" alt="Terminal profile of Trombokendu Chakraborty: ML researcher and systems builder, with a rotating ASCII brain">

# Trombokendu Chakraborty

*Machine learning research · Systems · Quantitative methods*

[Email](mailto:trombokendu@gmail.com) &nbsp;|&nbsp; [LinkedIn](https://www.linkedin.com/in/trombokendu-chakraborty) &nbsp;|&nbsp; [Medium](https://medium.com/@trombokendu)

</div>

## Abstract

I am a dual-degree undergraduate (BS Data Science and Applications, IIT Madras; BE Computer Science and Engineering, Chandigarh University; both expected 2029). Markets, optimisers and machines interest me for one reason: each punishes a comfortable assumption. I write predictions down before I look, and I keep measured results apart from simulated ones.

## Method

```mermaid
flowchart LR
    A[Question] --> B[Preregister the prediction] --> C[Build from first principles] --> D[Try to break it] --> E[Report, including cannot tell]
    D -->|it broke| B
```

## Selected work

### I. [quant-gauntlet](https://github.com/TrombokenduShiv/quant-gauntlet): what is predictable in crypto markets?
At a 20-day horizon, past variance ranks future variance far better than past return ranks future return (rank correlation 0.544 against 0.015; 95% interval of the gap 0.447 to 0.610; Binance spot, 2020 to 2024). At 5 days the verdict is *cannot tell*. Rules were [fixed before results](https://github.com/TrombokenduShiv/quant-gauntlet/blob/HEAD/PREREG.md). The shuffle floor test is still to be run.
<br><sub>Python, Polars</sub>

### II. [Vyuha](https://github.com/TrombokenduShiv/Vyuha): on-device defence against coerced payments
A 954-parameter mixture of experts running in Kotlin, paired with a temporal heterogeneous graph transformer. Local decision path: 0.36 ms p50 and 1.09 ms p95 on a desktop CPU. All models are trained and measured on synthetic data. Team of four.
<br><sub>PyTorch, ONNX, Kotlin</sub>

### III. [Mnemos](https://github.com/TrombokenduShiv/mnemos): semantic search with zero dependencies
A hand-built BPE tokenizer, PPMI/SVD embeddings, SimHash retrieval and crash-safe WAL + SSTable storage, using only the Go standard library. Fully offline. Built for a 72-hour hackathon.
<br><sub>Go</sub>

### IV. [Brutus Voice Digital Twin](https://github.com/TrombokenduShiv/Brutus-Voice-Digital-Twin): speech that fails closed
A provider-agnostic synthesis pipeline that refuses to speak when voice identity cannot be guaranteed, with training stages for LoRA speaker adaptation and streaming distillation.
<br><sub>PyTorch, TTS</sub>

### V. [Chronos Ledger](https://github.com/TrombokenduShiv/Not-So-Expense-Tracker-in-Java): tamper-evident event sourcing
A SHA-256 hash-chained, append-only ledger with seeded Monte Carlo forecasting. Coursework case study, team of three.
<br><sub>Java 21, SQLite</sub>

## Manuscripts (co-authored, unpublished)

1. **Hardware-Aware Bregman Descent.** Device topology built into optimiser geometry through Schatten-p norms and a graph Laplacian. Theory stage.
2. **Lock-Free, NUMA-Aware Neural Network Inference.** A review tracing CPU latency to false sharing, coherence traffic and remote memory access.

## Open questions I am working on

- How much optimiser memory actually does useful work?
- How early can a model tell that the rules changed, and not merely the weather?

## Experience and honours

| | |
|---|---|
| ML Research Intern, stealth startup | Sep 2025 to Feb 2026. Architected a 21-level multi-agent hierarchy |
| Software Development Intern, SMG Electric Scooters | Dec 2025 to Jan 2026. Batch runs from hours to seconds |
| Hackathons | Top 10 of 1,500 (Build for Bharat); Top 30 of 5,000 teams (Zinnovatio 3.0); Top 15 (ByteBuilt) |
| Community | GDG Cloud Lead; Joint Secretary, IEEE Photonics Society and C Square |

## Instruments

Python · C++ · Go · Java · Kotlin · SQL · PyTorch · ONNX · Polars · FastAPI · Django · Docker

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./output/github-contribution-grid-snake-dark.svg">
  <img src="./output/github-contribution-grid-snake.svg" alt="Contribution graph animation">
</picture>

*If you can find the flaw in any result above, I would like to hear from you.*

</div>
