# Affective Targets & Corpora

> **Foundations tier** — What the recording is, and what the label means.

Why a measurable proxy stands in for emotion, and what it then means.

Emotion cannot be observed directly, so every study uses a measurable proxy
as its target. A stimulus-elicited target is assigned by the experimenter, a
self-reported target comes from the participant, and an expression-observed
target is read from behaviour. The three are related but not
interchangeable, and a model trained on one can succeed by recognising the
clip rather than the state.

**31 references** are listed here; 21 of them are filed primarily under this area.

## What to look for

- Target validity and time scale
- Annotation protocols
- Corpus size and subject coverage
- Cross-corpus comparability

## References

| Paper | Year | Venue | Note | Links |
| --- | ---: | --- | --- | --- |
| [Cross-subject intracranial EEG reconstruction from scalp recordings using multi-scale cross-attention transformers](https://doi.org/10.48550/arxiv.2605.18897) | 2026 |  | Reconstructing intracranial activity from scalp recordings. | [DOI](https://doi.org/10.48550/arxiv.2605.18897) [arXiv](https://arxiv.org/abs/2605.18897) |
| [MAD: A multimodal and multi-perspective affective dataset with hierarchical annotations](https://doi.org/10.48550/arxiv.2603.06206) | 2026 |  | Records all three target sources separately, and defines the annotation levels used throughout. | [DOI](https://doi.org/10.48550/arxiv.2603.06206) [arXiv](https://arxiv.org/abs/2603.06206) |
| [PeakFlow: Peak-guided coarse-to-refined modeling for EEG-based dynamic affective trajectory prediction](https://doi.org/10.48550/arxiv.2607.18671) | 2026 |  | Handles the case where the peak in a rating does not mark the peak in the signal. | [DOI](https://doi.org/10.48550/arxiv.2607.18671) [arXiv](https://arxiv.org/abs/2607.18671) [code](https://github.com/jukebox333/PeakFlow) |
| [REFS: Robust EEG feature selection with incomplete labels for multi-dimensional emotion recognition](https://doi.org/10.1088/1741-2552/aeb97e) | 2026 | J. Neural Eng. | Feature selection when part of the annotation is missing. | [DOI](https://doi.org/10.1088/1741-2552/aeb97e) |
| [SA-HGNN: Sample-adaptive hyperbolic graph neural network for EEG-based depression recognition](https://doi.org/10.48550/arxiv.2607.02063) | 2026 |  | Hyperbolic geometry for depression recognition. | [DOI](https://doi.org/10.48550/arxiv.2607.02063) [arXiv](https://arxiv.org/abs/2607.02063) |
| [Evaluation in EEG emotion recognition: State-of-the-art review and unified framework](https://doi.org/10.48550/arxiv.2505.18175) | 2025 |  | A survey of 216 papers on how the split was chosen. | [DOI](https://doi.org/10.48550/arxiv.2505.18175) [arXiv](https://arxiv.org/abs/2505.18175) [code](https://github.com/EmotionLab/EEGain) |
| [SEED-VII: A multimodal dataset of six basic emotions with continuous labels for emotion recognition](https://doi.org/10.1109/taffc.2024.3485057) | 2025 | IEEE Trans. Affect. Comput. | Six emotions plus neutral with continuous intensity, and four sessions. | [DOI](https://doi.org/10.1109/taffc.2024.3485057) |
| [A large finer-grained affective computing EEG dataset](https://doi.org/10.1038/s41597-023-02650-w) | 2023 | Sci. Data | The largest stimulus-elicited corpus here: 123 participants, nine classes. | [DOI](https://doi.org/10.1038/s41597-023-02650-w) |
| [Comparing recognition performance and robustness of multimodal deep learning models for multimodal emotion recognition](https://doi.org/10.1109/tcds.2021.3071170) | 2022 | IEEE Trans. Cogn. Dev. Syst. | Adds eye tracking to SEED-V, so the label has an independent behavioural channel. | [DOI](https://doi.org/10.1109/tcds.2021.3071170) |
| [Visual-to-EEG cross-modal knowledge distillation for continuous emotion recognition](https://doi.org/10.1016/j.patcog.2022.108833) | 2022 | Pattern Recognit. | Knowledge distilled from visual stimuli into EEG representations. | [DOI](https://doi.org/10.1016/j.patcog.2022.108833) |
| [AMIGOS: A dataset for affect, personality and mood research on individuals and groups](https://doi.org/10.1109/taffc.2018.2884461) | 2021 | IEEE Trans. Affect. Comput. | Self-report plus external annotation, which makes target substitution visible. | [DOI](https://doi.org/10.1109/taffc.2018.2884461) |
| [A mutual information based adaptive windowing of informative EEG for emotion recognition](https://doi.org/10.1109/taffc.2018.2840973) | 2020 | IEEE Trans. Affect. Comput. | Choosing the analysis window from the data instead of by hand. | [DOI](https://doi.org/10.1109/taffc.2018.2840973) |
| [EmotionMeter: A multimodal framework for recognizing human emotions](https://doi.org/10.1109/tcyb.2018.2797176) | 2019 | IEEE Trans. Cybern. | Four emotion classes, three sessions, the standard benchmark for cross-session work. | [DOI](https://doi.org/10.1109/tcyb.2018.2797176) |
| [MPED: A multi-modal physiological emotion database for discrete emotion recognition](https://doi.org/10.1109/access.2019.2891579) | 2019 | IEEE Access | Seven emotion categories with three questionnaires, the hardest categorical corpus here. | [DOI](https://doi.org/10.1109/access.2019.2891579) |
| [Stop explaining black box machine learning models for high stakes decisions and use interpretable models instead](https://doi.org/10.1038/s42256-019-0048-x) | 2019 | Nat. Mach. Intell. | The case for perturbing inputs instead of reading saliency maps. | [DOI](https://doi.org/10.1038/s42256-019-0048-x) |
| [DREAMER: A database for emotion recognition through EEG and ECG signals from wireless low-cost off-the-shelf devices](https://doi.org/10.1109/jbhi.2017.2688239) | 2018 | IEEE J. Biomed. Health Inform. | Valence, arousal and dominance with ECG, widely used for cross-subject comparison. | [DOI](https://doi.org/10.1109/jbhi.2017.2688239) |
| [Building better biomarkers: Brain models in translational neuroimaging](https://doi.org/10.1038/nn.4478) | 2017 | Nat. Neurosci. | Defines a biomarker backwards from its intended use, the basis of the governance rules. | [DOI](https://doi.org/10.1038/nn.4478) |
| [Resting-state connectivity biomarkers define neurophysiological subtypes of depression](https://doi.org/10.1038/nm.4246) | 2017 | Nat. Med. | Resting-state subtypes of depression, and their response to treatment. | [DOI](https://doi.org/10.1038/nm.4246) |
| [Investigating critical frequency bands and channels for EEG-based emotion recognition with deep neural networks](https://doi.org/10.1109/tamd.2015.2431497) | 2015 | IEEE Trans. Auton. Ment. Dev. | The reference corpus for stimulus-elicited emotion labels. | [DOI](https://doi.org/10.1109/tamd.2015.2431497) |
| [A multimodal database for affect recognition and implicit tagging](https://doi.org/10.1109/t-affc.2011.25) | 2012 | IEEE Trans. Affect. Comput. | Valence, arousal and dominance with peripheral channels and predictability ratings. | [DOI](https://doi.org/10.1109/t-affc.2011.25) |
| [DEAP: A database for emotion analysis using physiological signals](https://doi.org/10.1109/t-affc.2011.15) | 2012 | IEEE Trans. Affect. Comput. | The standard continuous valence and arousal corpus. | [DOI](https://doi.org/10.1109/t-affc.2011.15) |
| [Context-aware tokenization for cross-subject emotion decoding from EEG](https://doi.org/10.48550/arxiv.2606.00884) | 2026 |  | Same data, pre-trained and task-specific, with the gap between them measured. | [DOI](https://doi.org/10.48550/arxiv.2606.00884) [arXiv](https://arxiv.org/abs/2606.00884) |
| [SSAS: Cross-subject EEG-based emotion recognition through source selection with adversarial strategy](https://doi.org/10.1016/j.eswa.2025.130843) | 2026 | Expert Syst. Appl. | Source selection across subjects, so the target uses the closest source. | [DOI](https://doi.org/10.1016/j.eswa.2025.130843) |
| [Multi-scale hyperbolic contrastive learning for cross-subject EEG emotion recognition](https://doi.org/10.1109/taffc.2025.3535542) | 2025 | IEEE Trans. Affect. Comput. | MSHCL: MPED, Seven-class emotion recognition | [DOI](https://doi.org/10.1109/taffc.2025.3535542) [code](https://github.com/JiangChang-BRAIN/MSHCL) |
| [Cross-task, explainable and real-time decoding of human emotion states by integrating gray and white matter intracranial neural activity](https://doi.org/10.1038/s43588-026-01021-w) | 2026 | Nat. Comput. Sci. | Personalised intracranial prediction during a live task, with online participants. | [DOI](https://doi.org/10.1038/s43588-026-01021-w) |
| [Cingulate dynamics track depression recovery with deep brain stimulation](https://doi.org/10.1038/s41586-023-06541-3) | 2023 | Nature | A marker that follows recovery without ever triggering stimulation. | [DOI](https://doi.org/10.1038/s41586-023-06541-3) |
| [Decoding depression severity from intracranial neural activity](https://doi.org/10.1016/j.biopsych.2023.01.020) | 2023 | Biol. Psychiatry | Prefrontal intracranial coverage for depression severity. | [DOI](https://doi.org/10.1016/j.biopsych.2023.01.020) |
| [Neural modulation enhancement using connectivity-based EEG neurofeedback with simultaneous fMRI for emotion regulation](https://doi.org/10.1016/j.neuroimage.2023.120320) | 2023 | NeuroImage | Connectivity neurofeedback: Emotion regulation, EEG with concurrent fMRI | [DOI](https://doi.org/10.1016/j.neuroimage.2023.120320) |
| [Decoding naturalistic affective behaviour from spectro-spatial features in multiday human iEEG](https://doi.org/10.1038/s41562-022-01310-0) | 2022 | Nat. Hum. Behav. | 116 hours over 11 participants, and a gap between per-person and group accuracy. | [DOI](https://doi.org/10.1038/s41562-022-01310-0) |
| [Mood variations decoded from multi-site intracranial human brain activity](https://doi.org/10.1038/nbt.4200) | 2018 | Nat. Biotechnol. | Multiday intracranial mood tracking, the basis for the Lab level. | [DOI](https://doi.org/10.1038/nbt.4200) |
| [Intracranial neural biomarkers of psychiatric symptoms and their utility for guiding neuromodulation therapy: A systematic review](https://doi.org/10.1016/j.biopsych.2025.10.005) | 2026 | Biol. Psychiatry | Which intracranial biomarkers could actually guide stimulation. | [DOI](https://doi.org/10.1016/j.biopsych.2025.10.005) |

## Elsewhere in the Foundations tier

**[Signal Acquisition & Quality](signal.md)** — What the recording measures, and how much of it can be trusted.

All nine areas: [research-area index](README.md) · back to the [resource index](../README.md).
