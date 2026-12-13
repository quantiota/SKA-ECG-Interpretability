# SKA-ECG-Interpretability

## AI-Assisted ECG Interpretation in Virtual Reality Using Structured Knowledge Accumulation

An interdisciplinary research project for a team of five master's students, in collaboration with a cardiologist.

## 1. Scientific motivation

Electrocardiogram (ECG) interpretation remains a challenging task in medicine. The conventional ECG representation requires medical professionals to recognize waveform morphology, temporal relationships, rhythm abnormalities and subtle variations associated with cardiac pathologies.

Structured Knowledge Accumulation (SKA) offers a different approach. Instead of training a conventional machine learning model to classify cardiac pathologies, SKA learns the ECG data stream to reveal its probability structure in a multidimensional knowledge space.

At the first order, the existing SKA-ECG research framework represents the five successive transitions of the cardiac cycle:

**P → Q → R → S → T → P**

The learning process produces probability values associated with these transitions. In existing experimental results, the five transitions form distinct probability bands. The number of bands, their organization and the trajectory across them provide a geometric representation of cardiac activity.

The research challenge is to investigate whether these geometric structures carry clinically meaningful information and make complex cardiac activity easier to interpret.

## 2. Central scientific question

**Can the intrinsic structure revealed by SKA make complex cardiac activity more interpretable to medical professionals?**

The project aims to develop an interactive, AI-assisted environment for ECG interpretation in virtual reality, investigate the structural signatures of cardiac pathologies, and evaluate the clinical relevance of this representation.

The objective is not to replace the cardiologist with an automated diagnostic system, but to investigate a new way of making cardiac activity accessible to medical interpretation.

## 3. Existing research foundation

The team will not start from scratch. Ten existing SKA-ECG repositories provide a research foundation spanning heart rate variability, cardiac pathology, arrhythmia, successive orders of learning, athletes, aging, sudden cardiac death and ECG wave detection validation. The same SKA real-time learner is applied to these different ECG datasets and research problems.

The existing VR libraries contain numerous interactive ECG cubes from both healthy subjects and patients with documented cardiac pathologies. They cover healthy aging, athletes, myocardial infarction, arrhythmias and recordings associated with sudden cardiac death. The Heart Rate Variability library alone includes 38 healthy women aged 18 to 92 years from the PhysioNet Autonomic Aging dataset.

Depending on the dataset, complementary representations are available:

| Coordinates | Representation |
|---|---|
| $(z, \dot{z}, P)$ | Probability structure |
| $(z, \dot{z}, \Delta t)$ | Temporal structure |
| $(z, \dot{z}, H)$ | Entropy structure |

Here, $z$ is the norm of the learner's state vector, $\dot{z}$ its time derivative, $P$ the learned probability, $\Delta t$ the time since the previous wave event, and $H$ the entropy.

A further representation tags transitions into or out of missing waves. These representations can be explored on a desktop or with a VR headset.

### SKA ECG repositories

The same SKA real-time learner, applied to the ECG:

- [SKA-ECG-Heart-Rate-Variability](https://github.com/quantiota/SKA-ECG-Heart-Rate-Variability) — 38 healthy women of the PhysioNet Autonomic Aging dataset, the first-order cube (z, ż, P), the entropic characteristic time τ_H and the BITalino stream.
- [SKA-ECG-Pathology](https://github.com/quantiota/SKA-ECG-Pathology) — PhysioNet PTB, 28 healthy controls and 76 myocardial-infarction recordings: missing waves and infarction cubes.
- [SKA-ECG-Second-Order](https://github.com/quantiota/SKA-ECG-Second-Order) — the learner reads its own first-order result, one step per cycle: the cycle that repeats, and P₂.
- [SKA-ECG-Third-Order](https://github.com/quantiota/SKA-ECG-Third-Order) — the learner reads the second-order result, one step per cycle.
- [SKA-ECG-Arrhythmia](https://github.com/quantiota/SKA-ECG-Arrhythmia) — PhysioNet MIT-BIH, 46 arrhythmic records, with the cardiologists' beat labels on the cubes.
- [SKA-ECG-Arrhythmia-Second-Order](https://github.com/quantiota/SKA-ECG-Arrhythmia-Second-Order) — the second order on MIT-BIH: Δt₂ bands registered by the learner that follow the MIT-BIH annotations.
- [SKA-ECG-Athletes](https://github.com/quantiota/SKA-ECG-Athletes) — Sport DB 2.0, the resting ECG of 23 healthy athletes (American football, running, cycling), 250 Hz.
- [SKA-ECG-Fantasia](https://github.com/quantiota/SKA-ECG-Fantasia) — PhysioNet Fantasia, 39 healthy young and elderly subjects at supine rest, 250 Hz.
- [SKA-ECG-SDDB](https://github.com/quantiota/SKA-ECG-SDDB) — PhysioNet Sudden Cardiac Death Holter, 250 Hz: the hours before and after a ventricular fibrillation, learned in successive 700-cycle loops (record 52, 60 loops).
- [SKA-ECG-Detection-Validation](https://github.com/quantiota/SKA-ECG-Detection-Validation) — the P, Q, R, S, T detection of `complex-events/` checked against the waves marked by cardiologists in PhysioNet LUDB (200 records, lead II).

### Interactive VR resources

The team already has access to numerous interactive VR cubes for comparing healthy and pathological cardiac activity.

| VR library | ECG recordings |
|---|---|
| [Heart Rate Variability](https://github.com/quantiota/SKA-ECG-Heart-Rate-Variability/tree/main/vr-library) | 38 healthy women, ages 18–92 |
| [Pathology](https://github.com/quantiota/SKA-ECG-Pathology/tree/main/vr) | 28 healthy controls and 76 myocardial-infarction recordings |
| [Arrhythmia](https://github.com/quantiota/SKA-ECG-Arrhythmia/tree/main/vr) | 46 MIT-BIH arrhythmic records with cardiologists’ beat annotations |
| [Athletes](https://github.com/quantiota/SKA-ECG-Athletes/tree/main/vr-library) | 23 healthy athletes |
| [Fantasia](https://github.com/quantiota/SKA-ECG-Fantasia/tree/main/vr-library) | 39 healthy young and elderly subjects |
| [Sudden Cardiac Death](https://github.com/quantiota/SKA-ECG-SDDB/tree/main/vr-library) | Successive learning windows from Holter recordings associated with sudden cardiac death |

These existing VR resources provide a starting point for comparative investigation of the learned geometric structures in healthy and pathological ECG recordings, without having to generate all the cubes from scratch.

### Example VR cubes and dataset

- [Example probability cube — record 0060](https://quantiota.github.io/SKA-ECG-Heart-Rate-Variability/vr-library/ska_ecg_0060_scale25_vr.html)
- [Example probability, temporal and entropy cubes side by side](https://quantiota.github.io/SKA-ECG-Heart-Rate-Variability/vr-library/ska_ecg_0060_scale25_triple_vr.html)
- [PhysioNet Autonomic Aging dataset](https://physionet.org/content/autonomic-aging-cardiovascular/1.0.0/)

## 4. What I provide

- The SKA learning engine, with optional access through an API.
- The scientific and mathematical foundations of the ECG learning process.
- The existing SKA-ECG research framework, its ten research repositories and the existing VR libraries for healthy and pathological cardiac activity.
- Scientific guidance throughout the research project.

Use of the API is optional. The team may also build on the existing SKA-ECG implementations and experimental results. API documentation, access instructions and example requests will be made available if needed.

The students will therefore concentrate on biomedical research and clinical applications rather than developing the underlying machine learning engine.

## 5. Research team

Five students will work on complementary research areas, supported by a collaborating cardiologist and academic supervision.

| Student | Research area |
|---|---|
| 1 | Biomedical signal processing and ECG wave extraction |
| 2 | SKA learning and probability band analysis |
| 3 | Cardiac pathology and structural signatures |
| 4 | Interactive virtual reality and medical visualization |
| 5 | AI assistant for cardiologist interaction and interpretation |

### Student 1 — Biomedical signal processing

- Prepare ECG recordings and extract the P, Q, R, S and T wave events with their timestamps.
- Investigate the reliability of wave extraction, including noise, missing waves and irregular cardiac cycles.
- Provide a reproducible ECG data stream for the SKA learning engine, retaining links to the original recordings.

### Student 2 — SKA learning and probability band analysis

- Process ECG data streams using the SKA learning engine, with or without the API.
- Investigate the number, organization, stability and occupancy of the probability bands.
- Analyze the trajectories across the bands and their temporal and entropy representations.
- Study the reproducibility of the learned structure across recordings and the influence of learning parameters.

### Student 3 — Cardiac pathology and structural signatures

- Select relevant cardiac conditions in collaboration with the cardiologist.
- Compare learned structures from reference ECG recordings and recordings with documented cardiac abnormalities.
- Investigate whether changes in the number of bands, their organization or trajectories correspond to specific cardiac conditions.
- Distinguish potential physiological signatures from artifacts introduced by signal processing or missing-wave detection.

### Student 4 — Interactive virtual reality and medical visualization

- Build on the existing VR libraries for healthy and pathological cardiac activity to develop an integrated interactive research environment.
- Enable navigation, selection and comparison of probability bands and trajectories.
- Integrate the probability, temporal and entropy representations with the corresponding conventional ECG waveform.
- Design the interface in collaboration with the cardiologist.

### Student 5 — AI assistant for cardiologist interaction and interpretation

- Develop an AI assistant that can interact with the geometric representation and access the associated ECG data.
- Allow the cardiologist to ask questions about selected bands, trajectories and cardiac cycles.
- Provide measurements and explanations grounded in the actual experimental data, with links to the corresponding ECG observations.
- Investigate how the assistant can support interpretation without replacing clinical judgment.

## 6. Role of the collaborating cardiologist

The cardiologist will guide the clinical investigation, help select relevant cardiac conditions and assess the medical significance of the learned structures.

A central task is to determine whether the geometric representation reveals clinically meaningful information that is difficult to identify in the conventional ECG representation.

The cardiologist will also contribute to the design and evaluation of the VR environment and the AI assistant.

## 7. Proposed research duration

An initial six-month master's team project is proposed. The five research areas will progress in parallel, with regular integration of their results.

| Month | Main research milestone |
|---|---|
| 1 | Understanding SKA, preparing ECG data and reproducing existing results |
| 2 | Probability band and trajectory analysis; selection of cardiac conditions; initial VR and assistant development |
| 3 | Experimental investigation of cardiac pathologies and structural signatures |
| 4 | Integration of the learning results, VR environment and AI assistant |
| 5 | Preliminary evaluation with the cardiologist |
| 6 | Final experiments, integrated prototype, scientific report and presentation |

The six-month period is intended for exploratory research and a functional prototype. More extensive clinical validation could form the basis of a subsequent research project.

## 8. Expected research outcomes

- A reproducible ECG processing and SKA learning pipeline.
- A comparative analysis of probability bands and trajectories across selected ECG recordings.
- A preliminary investigation of potential structural signatures associated with cardiac pathologies.
- An integrated VR environment with an AI assistant for interactive exploration of cardiac activity.
- A preliminary assessment of interpretability with a cardiologist, comparing the conventional ECG representation with the SKA-assisted representation where feasible.
- A collective scientific research report, with the possibility of a publication depending on the experimental results.

## 9. Research workspace

The proposed repository organization reflects the five complementary research missions:

```text
SKA-ECG-Interpretability/
├── README.md
├── docs/                    # Scientific foundations and technical documentation
├── 01-ecg-processing/       # ECG wave extraction and data preparation
├── 02-ska-learning/         # Probability bands and trajectory analysis
├── 03-cardiac-pathology/     # Investigation of structural signatures
├── 04-virtual-reality/       # Interactive medical visualization
├── 05-ai-assistant/          # Cardiologist–AI interaction
├── clinical-evaluation/     # Clinical evaluation protocols
├── results/                 # Reproducible, shareable experimental results
└── publication/             # Collective scientific report and manuscript
```

Each student will work on a dedicated research area while contributing to the common project through GitHub issues, branches and pull requests. Experimental methods, learning parameters, results and limitations should be documented so that the work can be reproduced by the entire team.

## 10. Scientific and clinical evaluation

The existing probability bands provide a starting point for the research, not a clinically validated diagnostic method. The association between learned structures and cardiac pathologies remains an open scientific question.

Evaluation should distinguish reproducibility of the geometric structures from clinical usefulness. Where feasible, the team should assess whether the SKA-assisted representation improves interpretation accuracy, interpretation time or the ability to explain relevant cardiac features compared with the conventional ECG alone.

The project is intended for research and education, not clinical diagnosis or patient management. ECG data must be used according to the applicable dataset terms, privacy requirements and institutional ethics procedures. Identifiable patient data and API credentials must not be committed to the repository.

## 11. Collaboration

This research project is open to discussion with master's students, academic supervisors, biomedical engineering research teams and cardiologists interested in ECG interpretability, machine learning and medical visualization.

The long-term objective is to investigate a new approach to the interpretation of complex cardiac activity through Structured Knowledge Accumulation.

**The central research challenge is to establish whether the learned geometry of cardiac activity can become a meaningful language for the cardiologist.**

---

Research initiative: **QUANTIOTA** — Structured Knowledge Accumulation (SKA)
