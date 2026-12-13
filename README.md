<p align="center">
  <img src="./assets/header.svg" alt="Bernard Marfo Adjei — ML Researcher &amp; Software Engineer" width="100%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/bernardmarfoadjei"><img src="https://img.shields.io/badge/LinkedIn-bernardmarfoadjei-0F172A?style=flat-square&logo=linkedin&logoColor=38BDF8" alt="LinkedIn" /></a>
  <a href="mailto:bernard.m.adjei@gmail.com"><img src="https://img.shields.io/badge/Email-bernard.m.adjei@gmail.com-0F172A?style=flat-square&logo=gmail&logoColor=34D399" alt="Email" /></a>
  <img src="https://img.shields.io/badge/MPhil-Ashesi%20University-0F172A?style=flat-square&color=1E293B" alt="Ashesi University" />
  <img src="https://img.shields.io/badge/Scholar-Mastercard%20Foundation-0F172A?style=flat-square&color=1E293B" alt="Mastercard Foundation Scholar" />
</p>

---

### Research Focus

I am an MPhil candidate in **Intelligent Computing Systems** at **Ashesi University** (Mastercard Foundation Scholar) and a Software Engineer at **Adaptive Computer Solutions** (working on enterprise platforms for **MTN Ghana**). My work sits at the intersection of scientific machine learning, grounded language/speech systems, and resource-constrained deployment:

- **Physics-Informed Graph Learning:** Predicting real-time power-grid states (AC-PF / AC-OPF) under variable renewables, topology shifts, and sensor noise while enforcing exact physical laws.
- **African Speech & Grounded NLP:** Fine-tuning speech models for African-accented clinical English and benchmarking retrieval-augmented generation (RAG) against parametric memory on real public archives.
- **Embedded Edge AI (TinyML):** Pushing modern models toward severely compute-, memory-, and power-constrained hardware.

---

### Featured Research & Systems

| Project | Domain | Key Results & Engineering |
| :--- | :--- | :--- |
| [**Physics-Informed Spatiotemporal GNNs for Real-Time OPF**](https://github.com/MajidMalori/Optimal-Power-Flow-Prediction-Using-Physics-Informed-Spatiotemporal-Graph-Neural-Network-) | Graph ML · Energy | 7 PyTorch Geometric models (`Standard/Dynamic GCN`, `PIGC-LSTM/GRU`, `PIResnetGC-LSTM/GRU`, `PIMLP`), differentiable <i>Y</i><sub>bus</sub> physics loss, 60k-step/case IEEE 33/57/118-bus datasets, **240+ `pytest` checks**, and upstream bug report (**pandapower #3185**). |
| [**African-Accented Clinical Speech Recognition**](https://github.com/ASU-MICS-2028/nlp-group-1-prosit-3) | Speech · ASR | Trained a **23.7M-param** 4-layer BiLSTM+CTC model from scratch with SpecAugment on AfriSpeech-200 (~9.2 T4 GPU hrs; 61.2% → 49.6% WER, 34.2% w/ 4-gram LM); benchmarked against wav2vec 2.0 (37.3%), LoRA (17.4%, 14 MB adapters), and fine-tuned Whisper-small (**15.6% WER**) across 104 accents. |
| [**What Did My MP Say?**](https://github.com/ASU-MICS-2028/nlp-group-1-capstone) | NLP · RAG vs. MeMo | Cited QA over **56,135 Ghanaian Parliamentary speeches** (88.9% speaker-to-MP linking); lifted retrieval `nDCG@10` from 0.426 to **0.641** and showed RAG grounded **75–82%** of claims vs. **2–3%** for parametric memory (MeMo, 2026). |
| [**Responsible Credit Scoring for NkwaPay**](https://github.com/ASU-MICS-2028/mle-group-2-prosit-2) | Applied ML · Fairness | Led a 4-person team training 16 default-risk & loan-limit models on **68,654 Kenyan loans** with leakage audits, Platt calibration (**0.30 → 0.002**), Kenya-to-Ghana domain-shift audit, and **163 passing tests**. |
| [**SmartCity Accra: IoT, State Estimation & MapReduce**](https://github.com/ASU-MICS-2028/cc-group-1-prosit-3) | Cloud · Systems | Lambda-architecture analytics over **3.5M+ simulated IoT readings** on AWS EMR MapReduce, paired with WLS grid state estimation, Kalman filtering, and a C# .NET 10 serving API. |

---

### Publications & Manuscripts

- **End to End Prediction of Optimal Power Flow in Sustainable Power System Using Physics-Informed Spatiotemporal Graph Neural Network.** *Electrical Engineering and Energy (ELENE)*, pp. 241–271, 2026. [doi:10.64470/elene.2026.33](https://doi.org/10.64470/elene.2026.33)
- **Warm-Starting Conventional Solver for ACOPF Prediction Using Modified Seagull Optimization Algorithm and Physics-Informed Spatiotemporal Graph Neural Network.** *Electrical Engineering and Energy (ELENE)*, pp. 284–315, 2026. [doi:10.64470/elene.2026.34](https://doi.org/10.64470/elene.2026.34)
- **Impact of Renewable Energy Penetration on ACPF Prediction Using Physics Informed Spatiotemporal Graph Neural Network Initializer and Newton-Raphson Method.** *Under Revision, Frontiers in Energy Research (Smart Grids)*, 2026.
- **Optimal Power Flow Prediction Using Physics-Informed Spatiotemporal Graph Neural Network Initializer and Newton-Raphson Method.** *Under Review, IEEE PEDES*, 2026.

---

### Technical Stack

| Category | Tools & Technologies |
| :--- | :--- |
| **Languages** | `Python` · `C/C++` · `C#` · `TypeScript` · `JavaScript` · `Java` · `MATLAB` · `SQL` |
| **ML & Scientific Libraries** | `PyTorch` · `PyTorch Geometric` · `PyTorch Lightning` · `TensorFlow` · `Hugging Face` · `Scikit-learn` · `LightGBM` · `NumPy` · `SciPy` · `pandapower` |
| **Research Areas** | `Physics-Informed ML` · `GNNs` · `ASR (Whisper, wav2vec 2.0)` · `NLP & RAG` · `LoRA/PEFT` · `Calibration & Fairness` · `Edge AI / TinyML` |
| **Systems, Cloud & Web** | `React` · `.NET` · `FastAPI` · `Webpack Module Federation` · `Docker` · `AWS (EMR, S3, Terraform)` · `GCP` · `Linux` · `Git` · `pytest` · `W&B` |

<p align="center">
  <img src="./assets/footer.svg" alt="Signal wave divider" width="100%" />
</p>
