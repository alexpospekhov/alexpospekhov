# Alex Pospekhov

Data fusion. Sensor fusion. Satellite, ground, archive — one picture.  
Founder, [hyperfocus.tech](https://hyperfocus.tech) — Creative Superintelligence  
20+ years in tech, 5+ in space systems.  
Exited founder.  
**Engineer · Innovator · Entrepreneur**

#### #tech
`#Swift6` `#AppleCoreAI` `#CoreML` `#AppleNeuralEngine` `#Metal` `#AccelerateAMX` `#SAR` `#RadarPhysics` `#SensorFusion` `#DataFusion` `#SignalProcessing`

#### #ml
`#VideoLLM` `#SlowFast` `#VideoTokenization` `#AudioVisualFusion` `#PerceiverResampler` `#TrajectoryTracking` `#VideoMamba` `#FastViT` `#TemporalActionDetection`

---

Founder at [hyperfocus.tech](https://hyperfocus.tech) | 20+ years in tech, 5+ in space systems and frontier tech. I come from an industry where "we'll fix it in prod" gets people killed. You learn to obsess over data integrity, real-time visibility, and margins of error.

---

### Projects

- **[inkling-2-mini-apple-silicon](https://github.com/alexpospekhov/inkling-2-mini-apple-silicon)** ([Hugging Face Collection](https://huggingface.co/collections/alexpospekhov/inkling-2-mini-for-apple-silicon-6b0c0d29294d30cac49efa8d) · [Write-up](https://huggingface.co/blog/alexpospekhov/inkling-2-mini-apple-silicon)) — Two native Swift 6 runtimes for Thinking Machines Lab's Inkling-2-Mini (26.4B MoE VLM, zero Python at runtime) measured on a 48 GB M3 Max: Pure Apple Core AI (68.8 tok/s lossless on macOS 27.3 Beta 2 / 66.4 on Beta 3, 83.3% AIME 2026, 2.4–2.9 GB dirty RAM with 18.6 GB weights clean-mapped from SSD, 205K at 45.4 tok/s) and universal Swift 6 + mlx-swift with 43 custom Metal kernels (65.7 tok/s lossless, 768K sparse context at 52.5 tok/s, 18.5 ms ANE Vision, 29 hardware laws). DOIs: [Code 10.5281/zenodo.24875148](https://doi.org/10.5281/zenodo.24875148) · [Core AI 10.57967/hf/12189](https://doi.org/10.57967/hf/12189) · [MLX 10.57967/hf/12190](https://doi.org/10.57967/hf/12190)
- **[CoreML-PhysicsNeMo](https://github.com/alexpospekhov/coreml-physicsnemo)** ([Hugging Face Collection](https://huggingface.co/collections/alexpospekhov/nvidia-physicsnemo-on-apple-silicon-6b1e44d835749c569b67a343) · [Core AI Dataset](https://huggingface.co/datasets/alexpospekhov/PhysicsNeMo-CoreAI-Apple-Silicon)) — Native Swift 6.4 + MLX implementation of all 32 registered NVIDIA PhysicsNeMo 2.1.1 architectures paired with 26 verified checkpoints in Apple Core AI 1.0 GA (24 open-license `.aimodel` bundles, 15.36 GB SI). Instruments and IOReport traces on M3 Max confirm 100% Metal GPU placement (0 ANE intervals, 0.0000 W ANE), 8.42–295.32 ms warm latency (DLWP-CS64 to FourCastNet v1 FP32), custom tiled Metal `natten2d_rope`, and four upstream `NVIDIA/physicsnemo` defects (`#2300`–`#2302`). DOIs: [Code v2.0.0 10.5281/zenodo.25154083](https://doi.org/10.5281/zenodo.25154083) · [Dataset 10.57967/hf/12403](https://doi.org/10.57967/hf/12403) · [Code v0.1.1 10.5281/zenodo.24891252](https://doi.org/10.5281/zenodo.24891252) · [Legacy Models 10.57967/hf/12206](https://doi.org/10.57967/hf/12206)
- **[earth2-apple-silicon](https://github.com/alexpospekhov/earth2-apple-silicon)** ([Hugging Face Collection](https://huggingface.co/collections/alexpospekhov/nvidia-earth-2-on-apple-silicon-6b1e413ca5fe652cbde2c5aa)) — Four NVIDIA Earth-2 v1.0 weather and climate models on Apple Silicon (FourCastNet 3 in MLX BF16 with custom Metal CSR DISCO, cBottle HEALPix 64, StormScope-GOES-MRMS, StormScope-NSRDB in Core AI 1.0 GA Metal GPU), verified in FP64 and on real NOAA/GOES/AMIP Hurricane Milton data. DOIs: [Code 10.5281/zenodo.25154470](https://doi.org/10.5281/zenodo.25154470) · [FCN3 10.57967/hf/12391](https://doi.org/10.57967/hf/12391) · [cBottle 10.57967/hf/12392](https://doi.org/10.57967/hf/12392) · [GOES-MRMS 10.57967/hf/12394](https://doi.org/10.57967/hf/12394) · [NSRDB 10.57967/hf/12395](https://doi.org/10.57967/hf/12395)
- **[nemo-retriever-apple-silicon](https://github.com/alexpospekhov/nemo-retriever-apple-silicon)** ([Hugging Face Collection](https://huggingface.co/collections/alexpospekhov/nvidia-nemotron-retriever-on-apple-neural-engine-6b1e413f1c25be2686605b4d)) — Four NVIDIA Nemotron Retriever models (Embed 1B, Rerank 1B, Pixtral 24L Vision, Page Elements v3) running 100% on the 16-core Apple Neural Engine with 0% Metal GPU contention. DOIs: [Code 10.5281/zenodo.25154472](https://doi.org/10.5281/zenodo.25154472) · [Embed 10.57967/hf/12396](https://doi.org/10.57967/hf/12396) · [Rerank 10.57967/hf/12393](https://doi.org/10.57967/hf/12393) · [Vision 10.57967/hf/12397](https://doi.org/10.57967/hf/12397) · [Page Elements 10.57967/hf/12398](https://doi.org/10.57967/hf/12398)
- **[kumo-apple-silicon](https://github.com/alexpospekhov/kumo-apple-silicon)** ([Hugging Face Collection](https://huggingface.co/collections/alexpospekhov/nvidia-kumo-on-apple-neural-engine-6b1e41427e2c851c14d978ee)) — NVIDIA Kumo-Forecast 1.2 and Kumo-Anomaly multivariate time-series models running 100% on Apple Neural Engine (Core AI 1.0 GA), validated on NOAA Buoy 42036 Hurricane Milton telemetry. DOIs: [Code 10.5281/zenodo.25154479](https://doi.org/10.5281/zenodo.25154479) · [Forecast 10.57967/hf/12399](https://doi.org/10.57967/hf/12399) · [Anomaly 10.57967/hf/12400](https://doi.org/10.57967/hf/12400)
- **[cosmos-egm-apple-silicon](https://github.com/alexpospekhov/cosmos-egm-apple-silicon)** ([Hugging Face Collection](https://huggingface.co/collections/alexpospekhov/nvidia-cosmos-and-egm-on-apple-silicon-6b1e414471bfb89b06eb88f0)) — NVIDIA Cosmos-Embed1-448p (3.0 ms ANE text + 376.0 ms Metal GPU 448p vision) and EGM-4B (MLX 4-bit visual grounding at 30-40 tok/s, zero remote code). DOIs: [Code 10.5281/zenodo.25154481](https://doi.org/10.5281/zenodo.25154481) · [Cosmos-Embed1 10.57967/hf/12401](https://doi.org/10.57967/hf/12401) · [EGM-4B 10.57967/hf/12402](https://doi.org/10.57967/hf/12402)
- **[hyperfocus.tech](https://hyperfocus.tech)** — Creative Superintelligence. Your video ad team owns the taste. Hyperfocus runs the creative loop.
- **[SwiftVectorKit](https://github.com/alexpospekhov/SwiftVectorKit)** — On-device semantic code search and vector indexing for Swift on Apple Silicon. DOI: [10.5281/zenodo.24891254](https://doi.org/10.5281/zenodo.24891254)
- **[searchstack-aeo](https://github.com/alexpospekhov/searchstack-aeo)** — Open-source AEO / GEO / SEO CLI for AI-native founders. DOI: [10.5281/zenodo.24891258](https://doi.org/10.5281/zenodo.24891258)
- **[claude-memory-gcp](https://github.com/alexpospekhov/claude-memory-gcp)** — Persistent memory for Claude Code with PostgreSQL + Vertex AI. DOI: [10.5281/zenodo.24891260](https://doi.org/10.5281/zenodo.24891260)

---

### Connect

- **Website:** [https://alexpospekhov.com](https://alexpospekhov.com)
- **Hyperfocus:** [https://hyperfocus.tech](https://hyperfocus.tech)
- **Hugging Face:** [https://huggingface.co/alexpospekhov](https://huggingface.co/alexpospekhov)
- **ORCID:** [https://orcid.org/0009-0006-0382-4576](https://orcid.org/0009-0006-0382-4576)
- **Google Scholar:** [https://scholar.google.com/citations?user=WBW1dywAAAAJ](https://scholar.google.com/citations?user=WBW1dywAAAAJ)
- **LinkedIn:** [https://linkedin.com/in/alexpospekhov](https://linkedin.com/in/alexpospekhov)
- **X (Twitter):** [https://x.com/alexpospekhov](https://x.com/alexpospekhov)
- **Substack:** [https://alexpospekhov.substack.com](https://alexpospekhov.substack.com)
- **Medium:** [https://medium.com/@alexpospekhov](https://medium.com/@alexpospekhov)
- **Crunchbase:** [https://www.crunchbase.com/person/alex-pospekhov](https://www.crunchbase.com/person/alex-pospekhov)
- **Stack Overflow:** [https://stackoverflow.com/users/33190208/alex-pospekhov](https://stackoverflow.com/users/33190208/alex-pospekhov)
- **GitLab:** [https://gitlab.com/alexpospekhov](https://gitlab.com/alexpospekhov)
