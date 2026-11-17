# Generalization & Transfer

> **Methods tier** — How a recording becomes a prediction.

The unit held out during testing states how far a result can travel.

Recordings change across people, across sessions, and across devices. The
amount of target-side data available for adaptation is part of the method
rather than a detail of the protocol, and a method that needs a labelled
target is a method that has to be re-run for every new user.

**36 references** are listed here; 32 of them are filed primarily under this area.

## What to look for

- Within-subject to cross-dataset
- Domain generalization
- Unsupervised and source-free adaptation
- Personalization

## References

| Paper | Year | Venue | Note | Links |
| --- | ---: | --- | --- | --- |
| [One model for all: Universal pre-training for EEG based emotion recognition across heterogeneous datasets and paradigms](https://arxiv.org/abs/2511.08444) | 2025 |  | A shared channel vocabulary, and a subject-specific encoder on top of it. | [arXiv](https://arxiv.org/abs/2511.08444) |
| [EEG emotion recognition using dynamical graph convolutional neural networks](https://doi.org/10.1109/taffc.2018.2817622) | 2020 | IEEE Trans. Affect. Comput. | The dynamic graph convolution most cross-subject work is compared against. | [DOI](https://doi.org/10.1109/taffc.2018.2817622) [code](https://github.com/xueyunlong12589/DGCNN) |
| [Group resonance network: Learnable prototypes and multi-subject resonance for EEG emotion recognition](https://doi.org/10.1007/978-3-032-38398-3_10) | 2027 | Lecture Notes in Computer Science | Learnable prototypes instead of one model per subject. | [DOI](https://doi.org/10.1007/978-3-032-38398-3_10) [arXiv](https://arxiv.org/abs/2603.11119) |
| [An enhanced source-free unsupervised domain adaptation framework for cross-dataset EEG emotion recognition via predictive coding and test-time training](https://doi.org/10.48550/arxiv.2606.28202) | 2026 |  | Domain adaptation with no source data at hand, which is the realistic case. | [DOI](https://doi.org/10.48550/arxiv.2606.28202) [arXiv](https://arxiv.org/abs/2606.28202) |
| [Boundary-aware prototype-driven adversarial alignment for cross-corpus EEG emotion recognition](https://doi.org/10.48550/arxiv.2603.26713) | 2026 |  | PAA-L: SEED-IV $ $ SEED, Three-class emotion recognition on unified labels | [DOI](https://doi.org/10.48550/arxiv.2603.26713) [arXiv](https://arxiv.org/abs/2603.26713) [code](https://github.com/WuCB-BCI/PAA) |
| [Context-aware tokenization for cross-subject emotion decoding from EEG](https://doi.org/10.48550/arxiv.2606.00884) | 2026 |  | Same data, pre-trained and task-specific, with the gap between them measured. | [DOI](https://doi.org/10.48550/arxiv.2606.00884) [arXiv](https://arxiv.org/abs/2606.00884) |
| [Cross-domain EEG-based emotion recognition with contrastive learning](https://doi.org/10.1109/icassp55912.2026.11460520) | 2026 | Proc. IEEE Int. Conf. Acoust., Speech Signal Process. | EEG matched against text, and the small annotated set it needs. | [DOI](https://doi.org/10.1109/icassp55912.2026.11460520) [code](https://github.com/Xeaver/EmotionCLIP) |
| [Cross-modal consistency-guided active learning for affective BCI systems](https://doi.org/10.1109/bci69045.2026.11435036) | 2026 | Proc. 14th Int. Conf. Brain-Computer Interface | Active learning that chooses which samples to label next. | [DOI](https://doi.org/10.1109/bci69045.2026.11435036) |
| [Cross-subject EEG emotion recognition based on temporal asynchronous alignment contrastive learning](https://doi.org/10.48550/arxiv.2605.22379) | 2026 |  | TA2CL: SEED; FACED, Emotion classification with three, nine, and two classes | [DOI](https://doi.org/10.48550/arxiv.2605.22379) [arXiv](https://arxiv.org/abs/2605.22379) |
| [EMOD: A unified EEG emotion representation framework leveraging V-A guided contrastive learning](https://doi.org/10.1609/aaai.v40i21.38796) | 2026 | Proc. AAAI Conf. Artif. Intell. | Making discrete classes and continuous ratings share one target space. | [DOI](https://doi.org/10.1609/aaai.v40i21.38796) |
| [Graph-regularized deep learning for EEG-based emotion recognition with psychologically-grounded label structure](https://doi.org/10.48550/arxiv.2607.07773) | 2026 |  | Graph regularisation on the electrode adjacency structure. | [DOI](https://doi.org/10.48550/arxiv.2607.07773) [arXiv](https://arxiv.org/abs/2607.07773) |
| [HEDN: A hard-easy dual network with source reliability assessment for cross-subject EEG emotion recognition](https://doi.org/10.1109/jbhi.2026.3708734) | 2026 | IEEE J. Biomed. Health Inform. | The clearest example of how much target-side data changes the reported score. | [DOI](https://doi.org/10.1109/jbhi.2026.3708734) |
| [Local-global feature fusion for subject-independent EEG emotion recognition](https://arxiv.org/abs/2601.08094) | 2026 | Proc. IEEE Eng. Med. Biol. Soc. Annu. Conf. | Local and global features together, which is what generalisation needs. | [arXiv](https://arxiv.org/abs/2601.08094) [code](https://github.com/Danielz-z/LGF-EEG-Emotion) |
| [PRISM: Prioritized channel importance with semi-supervised domain adaptation for cross-subject EEG emotion recognition](https://doi.org/10.48550/arxiv.2607.00358) | 2026 |  | A state-space backbone with expert-routed channel gating. | [DOI](https://doi.org/10.48550/arxiv.2607.00358) [arXiv](https://arxiv.org/abs/2607.00358) |
| [RECTOR: Masked region-channel-temporal modeling for affective and cognitive representation learning](https://doi.org/10.48550/arxiv.2606.15278) | 2026 |  | RECTOR: SEED, Three-class valence classification | [DOI](https://doi.org/10.48550/arxiv.2606.15278) [arXiv](https://arxiv.org/abs/2606.15278) |
| [Region-aware spatiotemporal modeling with collaborative domain generalization for cross-subject EEG emotion recognition](https://doi.org/10.48550/arxiv.2601.15615) | 2026 |  | Collaborative domain alignment over brain regions. | [DOI](https://doi.org/10.48550/arxiv.2601.15615) [arXiv](https://arxiv.org/abs/2601.15615) [code](https://github.com/RyanLi-X/RSM-CoDG) |
| [SSAS: Cross-subject EEG-based emotion recognition through source selection with adversarial strategy](https://doi.org/10.1016/j.eswa.2025.130843) | 2026 | Expert Syst. Appl. | Source selection across subjects, so the target uses the closest source. | [DOI](https://doi.org/10.1016/j.eswa.2025.130843) |
| [Adaptive domain alignment neural networks for cross-domain EEG emotion recognition](https://doi.org/10.1109/taffc.2024.3480355) | 2025 | IEEE Trans. Affect. Comput. | Adaptive alignment, where the amount of alignment is learned. | [DOI](https://doi.org/10.1109/taffc.2024.3480355) |
| [EEG-Based graph-guided domain adaptation for robust cross-session emotion recognition](https://doi.org/10.48550/arxiv.2512.23526) | 2025 |  | EGDA: SEED-IV, Four-class emotion recognition | [DOI](https://doi.org/10.48550/arxiv.2512.23526) [arXiv](https://arxiv.org/abs/2512.23526) |
| [ELPG-DTFS: Prior-guided adaptive time-frequency graph neural network for EEG depression diagnosis](https://doi.org/10.48550/arxiv.2509.24860) | 2025 |  | ELPG-DTFS: MODMA, Depression versus healthy control classification | [DOI](https://doi.org/10.48550/arxiv.2509.24860) [arXiv](https://arxiv.org/abs/2509.24860) |
| [FreqDGT: Frequency-adaptive dynamic graph networks with transformer for cross-subject EEG emotion recognition](https://doi.org/10.1109/mind67540.2025.11351599) | 2025 | Proc. Int. Conf. Mach. Intell. Nature-Inspired Comput. | Frequency-adaptive graph construction. | [DOI](https://doi.org/10.1109/mind67540.2025.11351599) |
| [Hierarchical dynamic graph convolutional network with interpretability for EEG-based emotion recognition](https://doi.org/10.1109/tnnls.2022.3225855) | 2025 | IEEE Trans. Neural Netw. Learn. Syst. | HD-GCN: DREAMER, High/low valence and arousal classification | [DOI](https://doi.org/10.1109/tnnls.2022.3225855) |
| [Multi-dataset joint pre-training of emotional EEG enables generalizable affective computing](https://doi.org/10.52202/085713-5515) | 2025 | Proc. Adv. Neural Inf. Process. Syst. | Mixed label spaces across five corpora, the hardest cross-dataset setting. | [DOI](https://doi.org/10.52202/085713-5515) |
| [Multi-scale hyperbolic contrastive learning for cross-subject EEG emotion recognition](https://doi.org/10.1109/taffc.2025.3535542) | 2025 | IEEE Trans. Affect. Comput. | MSHCL: MPED, Seven-class emotion recognition | [DOI](https://doi.org/10.1109/taffc.2025.3535542) [code](https://github.com/JiangChang-BRAIN/MSHCL) |
| [SDA-DDA semi-supervised domain adaptation with dynamic distribution alignment network for emotion recognition using EEG signals](https://doi.org/10.48550/arxiv.2502.16485) | 2025 |  | Semi-supervised domain adaptation with a changing distribution. | [DOI](https://doi.org/10.48550/arxiv.2502.16485) [arXiv](https://arxiv.org/abs/2502.16485) [code](https://github.com/XuanSuTrum/SDA-DDA) |
| [TAHAG: Two-stage domain adaptation with hybrid adaptive graph learning for EEG emotion recognition](https://doi.org/10.1109/taffc.2025.3580787) | 2025 | IEEE Trans. Affect. Comput. | Two-stage alignment with a hybrid graph structure. | [DOI](https://doi.org/10.1109/taffc.2025.3580787) |
| [A domain generative graph network for EEG-based emotion recognition](https://doi.org/10.1109/jbhi.2023.3242090) | 2023 | IEEE J. Biomed. Health Inform. | A generative step that produces target-like data for alignment. | [DOI](https://doi.org/10.1109/jbhi.2023.3242090) |
| [Contrastive learning of subject-invariant EEG representations for cross-subject emotion recognition](https://doi.org/10.1109/taffc.2022.3164516) | 2023 | IEEE Trans. Affect. Comput. | Contrastive training that removes subject-specific variation. | [DOI](https://doi.org/10.1109/taffc.2022.3164516) |
| [Towards subject agnostic affective emotion recognition](https://ceur-ws.org/Vol-3566/paper4.pdf) | 2023 | Proc. 2nd Int. Workshop Multimodal Human Understanding Web Social Media | Subject-agnostic representations across several affect corpora. | [link](https://ceur-ws.org/Vol-3566/paper4.pdf) |
| [PARSE: Pairwise alignment of representations in semi-supervised EEG learning for emotion recognition](https://doi.org/10.1109/taffc.2022.3210441) | 2022 | IEEE Trans. Affect. Comput. | Semi-supervised alignment with a small labelled target set. | [DOI](https://doi.org/10.1109/taffc.2022.3210441) |
| [Transfer learning for EEG-based brain-computer interfaces: A review of progress made since 2016](https://doi.org/10.1109/tcds.2020.3007453) | 2022 | IEEE Trans. Cogn. Dev. Syst. | A review of transfer learning for EEG-based BCIs. | [DOI](https://doi.org/10.1109/tcds.2020.3007453) |
| [A prototype-based SPD matrix network for domain adaptation EEG emotion recognition](https://doi.org/10.1016/j.patcog.2020.107626) | 2021 | Pattern Recognit. | Prototypes in the SPD manifold, where covariance is the natural representation. | [DOI](https://doi.org/10.1016/j.patcog.2020.107626) |
| [A review on transfer learning in EEG signal analysis](https://doi.org/10.1016/j.neucom.2020.09.017) | 2021 | Neurocomputing | A review of transfer learning in EEG analysis. | [DOI](https://doi.org/10.1016/j.neucom.2020.09.017) |
| [Transfer learning for brain-computer interfaces: A euclidean space data alignment approach](https://doi.org/10.1109/tbme.2019.2913914) | 2020 | IEEE Trans. Biomed. Eng. | Transfer that works in the SPD space of covariance matrices. | [DOI](https://doi.org/10.1109/tbme.2019.2913914) |
| [Decoding naturalistic affective behaviour from spectro-spatial features in multiday human iEEG](https://doi.org/10.1038/s41562-022-01310-0) | 2022 | Nat. Hum. Behav. | 116 hours over 11 participants, and a gap between per-person and group accuracy. | [DOI](https://doi.org/10.1038/s41562-022-01310-0) |
| [Intracranial neural biomarkers of psychiatric symptoms and their utility for guiding neuromodulation therapy: A systematic review](https://doi.org/10.1016/j.biopsych.2025.10.005) | 2026 | Biol. Psychiatry | Which intracranial biomarkers could actually guide stimulation. | [DOI](https://doi.org/10.1016/j.biopsych.2025.10.005) |

## Elsewhere in the Methods tier

**[Decoding Architectures](architectures.md)** — How a recording is organised, and which objective decides what the model keeps.

All nine areas: [research-area index](README.md) · back to the [resource index](../README.md).
