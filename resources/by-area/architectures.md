# Decoding Architectures

> **Methods tier** — How a recording becomes a prediction.

How a recording is organised, and which objective decides what the model keeps.

A multichannel recording can be arranged as a grid, a graph, or a sequence,
and the arrangement decides what the model is able to see. The training
objective is the more consequential choice: it determines whether the
representation is tied to a task, a subject, or a device.

**29 references** are listed here; 23 of them are filed primarily under this area.

## What to look for

- Architectures: CNN, GNN, Transformer, SSM
- Self-supervised pre-training
- Cross-dataset and cross-signal pre-training
- Device-agnostic representations

## References

| Paper | Year | Venue | Note | Links |
| --- | ---: | --- | --- | --- |
| [Masked generative-contrastive representation learning for cross-dataset EEG-based emotion recognition](https://doi.org/10.1016/j.neucom.2026.135030) | 2027 | Neurocomputing | Masked and generative objectives combined for cross-subject learning. | [DOI](https://doi.org/10.1016/j.neucom.2026.135030) |
| [A novel Fourier adjacency transformer for advanced EEG emotion recognition](https://doi.org/10.1007/978-3-032-05162-2_2) | 2026 | Proc. Int. Conf. Med. Image Comput. Comput.-Assist. Interv. | Builds the periodic and aperiodic distinction into the architecture. | [DOI](https://doi.org/10.1007/978-3-032-05162-2_2) |
| [B[FM]$^2$: Brain foundation model via flow matching with SplitUNet](https://doi.org/10.48550/arxiv.2606.20812) | 2026 |  | A flow-matching formulation of the brain foundation model. | [DOI](https://doi.org/10.48550/arxiv.2606.20812) [arXiv](https://arxiv.org/abs/2606.20812) |
| [BrainBench: Benchmarking large language models for comprehensive EEG understanding](https://doi.org/10.48550/arxiv.2608.04156) | 2026 |  | Instruction-conditioned benchmarks for language models that analyse EEG. | [DOI](https://doi.org/10.48550/arxiv.2608.04156) [arXiv](https://arxiv.org/abs/2608.04156) |
| [CoCoT-EEG: Contrastive-pretrained multiscale convolutional transformer for EEG decoding](https://doi.org/10.48550/arxiv.2607.09543) | 2026 |  | Contrastive pre-training before the task-specific stage. | [DOI](https://doi.org/10.48550/arxiv.2607.09543) [arXiv](https://arxiv.org/abs/2607.09543) |
| [Implicit behavioral decoding from next-step spike forecasts at population scale](https://doi.org/10.48550/arxiv.2605.12999) | 2026 |  | Behaviour decoded implicitly, from the next step of the signal. | [DOI](https://doi.org/10.48550/arxiv.2605.12999) [arXiv](https://arxiv.org/abs/2605.12999) |
| [Learning aligned EEG representations with subject-specific encoders](https://doi.org/10.1038/s41598-026-69220-z) | 2026 | Sci. Rep. | Shared representations with a subject-specific encoder on top. | [DOI](https://doi.org/10.1038/s41598-026-69220-z) |
| [Learning from brain topography: A hierarchical local-global graph-transformer network for EEG emotion recognition](https://doi.org/10.48550/arxiv.2601.10525) | 2026 |  | Topography as the structure the model builds on. | [DOI](https://doi.org/10.48550/arxiv.2601.10525) [arXiv](https://arxiv.org/abs/2601.10525) |
| [MSCGC-KAN: Multi-scale causal graph convolution and KAN-inspired analytic-basis mapping for EEG emotion recognition](https://doi.org/10.48550/arxiv.2605.26624) | 2026 |  | Causal graph convolution with a Kolmogorov-Arnold parameterisation. | [DOI](https://doi.org/10.48550/arxiv.2605.26624) [arXiv](https://arxiv.org/abs/2605.26624) |
| [NeuroShield: A device-agnostic foundation model for EEG authentication](https://doi.org/10.48550/arxiv.2606.20673) | 2026 |  | Representations that identify the person who produced a recording. | [DOI](https://doi.org/10.48550/arxiv.2606.20673) [arXiv](https://arxiv.org/abs/2606.20673) |
| [SPOTR: Spatio-temporal pooling one-token reconstruction for universal physiological signal self-supervised learning](https://doi.org/10.24963/ijcai.2026/612) | 2026 | Proc. 35th Int. Joint Conf. Artif. Intell. | One-token reconstruction as the pre-training objective. | [DOI](https://doi.org/10.24963/ijcai.2026/612) [arXiv](https://arxiv.org/abs/2606.21973) [code](https://github.com/5GYYYYY/SPOTR) |
| [STST-JEPA: Shallow-target spatio-temporal joint embedding prediction architecture for EEG self-supervised learning](https://doi.org/10.48550/arxiv.2607.06629) | 2026 |  | Joint embedding prediction for spatio-temporal structure. | [DOI](https://doi.org/10.48550/arxiv.2607.06629) [arXiv](https://arxiv.org/abs/2607.06629) |
| [The RG-flow transformer: Encoding scale-free dynamics in scarce EEG](https://doi.org/10.48550/arxiv.2607.11950) | 2026 |  | Scale-free dynamics, for corpora where there are few subjects. | [DOI](https://doi.org/10.48550/arxiv.2607.11950) [arXiv](https://arxiv.org/abs/2607.11950) |
| [Transformer based model for spatiotemporal feature learning in EEG emotion recognition](https://doi.org/10.48550/arxiv.2606.10718) | 2026 |  | A transformer over the spatio-temporal dimension of the recording. | [DOI](https://doi.org/10.48550/arxiv.2606.10718) [arXiv](https://arxiv.org/abs/2606.10718) |
| [Learning the relative composition of EEG signals using pairwise relative shift pretraining](https://openreview.net/forum?id=kk8EUOiILZ) | 2025 | Proc. Workshop Found. Models Brain Body (BrainBodyFM) | Pairwise relations instead of absolute values, so amplitude shifts do not matter. | [link](https://openreview.net/forum?id=kk8EUOiILZ) |
| [MiMamba: EEG-Based emotion recognition with multi-scale inverted mamba models](https://doi.org/10.1109/taffc.2025.3587443) | 2025 | IEEE Trans. Affect. Comput. | A state-space backbone that scales to long sequences. | [DOI](https://doi.org/10.1109/taffc.2025.3587443) |
| [One model for all: Universal pre-training for EEG based emotion recognition across heterogeneous datasets and paradigms](https://arxiv.org/abs/2511.08444) | 2025 |  | A shared channel vocabulary, and a subject-specific encoder on top of it. | [arXiv](https://arxiv.org/abs/2511.08444) |
| [Brant-X: A unified physiological signal alignment framework](https://doi.org/10.1145/3637528.3671953) | 2024 | Proc. 30th ACM SIGKDD Conf. Knowl. Discov. Data Min. | One alignment model across several physiological signals. | [DOI](https://doi.org/10.1145/3637528.3671953) |
| [Brant: Foundation model for intracranial neural signal](https://doi.org/10.52202/075280-1144) | 2023 | Proc. Adv. Neural Inf. Process. Syst. | Pre-training on intracortical signals, where data is scarce but channels are dense. | [DOI](https://doi.org/10.52202/075280-1144) |
| [EEG-Based emotion recognition via channel-wise attention and self attention](https://doi.org/10.1109/taffc.2020.3025777) | 2023 | IEEE Trans. Affect. Comput. | Channel-wise attention combined with self-attention over time. | [DOI](https://doi.org/10.1109/taffc.2020.3025777) |
| [Multi-channel EEG emotion recognition through residual graph attention neural network](https://doi.org/10.3389/fnins.2023.1135850) | 2023 | Front. Neurosci. | A graph network with an adaptive receptive field. | [DOI](https://doi.org/10.3389/fnins.2023.1135850) |
| [EEG-Based emotion recognition using regularized graph neural networks](https://doi.org/10.1109/taffc.2020.2994159) | 2022 | IEEE Trans. Affect. Comput. | Regularisation that keeps a graph model from overfitting the training subjects. | [DOI](https://doi.org/10.1109/taffc.2020.2994159) |
| [EEG emotion recognition using dynamical graph convolutional neural networks](https://doi.org/10.1109/taffc.2018.2817622) | 2020 | IEEE Trans. Affect. Comput. | The dynamic graph convolution most cross-subject work is compared against. | [DOI](https://doi.org/10.1109/taffc.2018.2817622) [code](https://github.com/xueyunlong12589/DGCNN) |
| [Context-aware tokenization for cross-subject emotion decoding from EEG](https://doi.org/10.48550/arxiv.2606.00884) | 2026 |  | Same data, pre-trained and task-specific, with the gap between them measured. | [DOI](https://doi.org/10.48550/arxiv.2606.00884) [arXiv](https://arxiv.org/abs/2606.00884) |
| [EMOD: A unified EEG emotion representation framework leveraging V-A guided contrastive learning](https://doi.org/10.1609/aaai.v40i21.38796) | 2026 | Proc. AAAI Conf. Artif. Intell. | Making discrete classes and continuous ratings share one target space. | [DOI](https://doi.org/10.1609/aaai.v40i21.38796) |
| [RECTOR: Masked region-channel-temporal modeling for affective and cognitive representation learning](https://doi.org/10.48550/arxiv.2606.15278) | 2026 |  | RECTOR: SEED, Three-class valence classification | [DOI](https://doi.org/10.48550/arxiv.2606.15278) [arXiv](https://arxiv.org/abs/2606.15278) |
| [Multi-dataset joint pre-training of emotional EEG enables generalizable affective computing](https://doi.org/10.52202/085713-5515) | 2025 | Proc. Adv. Neural Inf. Process. Syst. | Mixed label spaces across five corpora, the hardest cross-dataset setting. | [DOI](https://doi.org/10.52202/085713-5515) |
| [Cross-task, explainable and real-time decoding of human emotion states by integrating gray and white matter intracranial neural activity](https://doi.org/10.1038/s43588-026-01021-w) | 2026 | Nat. Comput. Sci. | Personalised intracranial prediction during a live task, with online participants. | [DOI](https://doi.org/10.1038/s43588-026-01021-w) |
| [Closed-loop neuromodulation in an individual with treatment-resistant depression](https://doi.org/10.1038/s41591-021-01480-w) | 2021 | Nat. Med. | A personalised biomarker that did trigger stimulation, and reached remission. | [DOI](https://doi.org/10.1038/s41591-021-01480-w) |

## Elsewhere in the Methods tier

**[Generalization & Transfer](generalization.md)** — The unit held out during testing states how far a result can travel.

All nine areas: [research-area index](README.md) · back to the [resource index](../README.md).
