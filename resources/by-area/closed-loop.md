# Closed-Loop Systems

> **Systems tier** — What the prediction is used for, once it exists.

Sense proposes, Act decides, a harness keeps the system inside what was tested.

Sense turns the signal into a belief, Think proposes an action, Act decides
what may reach the user. A harness keeps an adaptive system inside the range
in which it was tested. Most published systems stop after Sense and report
an accuracy; the loop is where the hard problems live.

**17 references** are listed here; 9 of them are filed primarily under this area.

## What to look for

- Sense, Think and Act
- Action gating and fallbacks
- Agent harness and retained state
- Real-time operation and latency

## References

| Paper | Year | Venue | Note | Links |
| --- | ---: | --- | --- | --- |
| [Building better biomarkers: Brain models in translational neuroimaging](https://doi.org/10.1038/nn.4478) | 2017 | Nat. Neurosci. | Defines a biomarker backwards from its intended use, the basis of the governance rules. | [DOI](https://doi.org/10.1038/nn.4478) |
| [BrainBench: Benchmarking large language models for comprehensive EEG understanding](https://doi.org/10.48550/arxiv.2608.04156) | 2026 |  | Instruction-conditioned benchmarks for language models that analyse EEG. | [DOI](https://doi.org/10.48550/arxiv.2608.04156) [arXiv](https://arxiv.org/abs/2608.04156) |
| [Towards subject agnostic affective emotion recognition](https://ceur-ws.org/Vol-3566/paper4.pdf) | 2023 | Proc. 2nd Int. Workshop Multimodal Human Understanding Web Social Media | Subject-agnostic representations across several affect corpora. | [link](https://ceur-ws.org/Vol-3566/paper4.pdf) |
| [A minimalist brain-computer musical interface for real-time emotion-driven sonification: System design and preliminary evaluation](https://doi.org/10.48550/arxiv.2606.01473) | 2026 |  | A musical BCI where the control signal showed no effect on the target emotion. | [DOI](https://doi.org/10.48550/arxiv.2606.01473) [arXiv](https://arxiv.org/abs/2606.01473) |
| [MindMelody: A closed-loop EEG-driven system for personalized music intervention](https://doi.org/10.48550/arxiv.2605.01235) | 2026 |  | EEG-driven music generation, and a report without significance tests. | [DOI](https://doi.org/10.48550/arxiv.2605.01235) [arXiv](https://arxiv.org/abs/2605.01235) |
| [MindPilot: Closed-loop visual stimulation optimization for brain modulation with EEG-guided diffusion](https://doi.org/10.48550/arxiv.2602.10552) | 2026 |  | EEG-guided image generation, with a second experiment that removes the neural input. | [DOI](https://doi.org/10.48550/arxiv.2602.10552) [arXiv](https://arxiv.org/abs/2602.10552) |
| [A pilot study of closed-loop neuromodulation for treatment-resistant post-traumatic stress disorder](https://doi.org/10.1038/s41467-023-38712-1) | 2023 | Nat. Commun. | Amygdala-triggered stimulation, with a control group still missing. | [DOI](https://doi.org/10.1038/s41467-023-38712-1) |
| [Closed-loop neuromodulation in an individual with treatment-resistant depression](https://doi.org/10.1038/s41591-021-01480-w) | 2021 | Nat. Med. | A personalised biomarker that did trigger stimulation, and reached remission. | [DOI](https://doi.org/10.1038/s41591-021-01480-w) |
| [A survey on AI agent harness](https://doi.org/10.13140/rg.2.2.31393.57447) | 2026 |  | The agent harness literature the governance layer is built on. | [DOI](https://doi.org/10.13140/rg.2.2.31393.57447) [link](https://github.com/HKUST-KnowComp/Awesome-Agent-Harness) |
| [BrainAgent: A large language model-driven multi-agent framework for autonomous brain signal understanding](https://doi.org/10.48550/arxiv.2606.25400) | 2026 |  | An LLM-driven multi-agent framework over EEG. | [DOI](https://doi.org/10.48550/arxiv.2606.25400) [arXiv](https://arxiv.org/abs/2606.25400) |
| [Closed-loop EEG-based neurofeedback and brain-computer interface interventions for mental health: A review](https://doi.org/10.3389/fnins.2026.1914165) | 2026 | Front. Neurosci. | A PRISMA review of closed-loop EEG BCI interventions and their feedback designs. | [DOI](https://doi.org/10.3389/fnins.2026.1914165) |
| [Intracranial neural biomarkers of psychiatric symptoms and their utility for guiding neuromodulation therapy: A systematic review](https://doi.org/10.1016/j.biopsych.2025.10.005) | 2026 | Biol. Psychiatry | Which intracranial biomarkers could actually guide stimulation. | [DOI](https://doi.org/10.1016/j.biopsych.2025.10.005) |
| [An adaptive brain-computer interface game with blink controls and cognitive state monitoring](https://doi.org/10.1145/3708557.3716365) | 2025 | Companion Proc. 30th ACM Int. Conf. Intell. User Interfaces | An adaptive game where the interface follows the user's state. | [DOI](https://doi.org/10.1145/3708557.3716365) |
| [The NeuroBench framework for benchmarking neuromorphic computing algorithms and systems](https://doi.org/10.1038/s41467-025-56739-4) | 2025 | Nat. Commun. | A benchmark framework for neuromorphic computing. | [DOI](https://doi.org/10.1038/s41467-025-56739-4) [code](https://github.com/lava-nc/lava) |
| [A high-performance speech neuroprosthesis](https://doi.org/10.1038/s41586-023-06377-x) | 2023 | Nature | 62 words per minute from a speech neuroprosthesis. | [DOI](https://doi.org/10.1038/s41586-023-06377-x) |
| [Neuroprosthesis for decoding speech in a paralyzed person with anarthria](https://doi.org/10.1056/nejmoa2027540) | 2021 | N. Engl. J. Med. | Speech decoded in a person who cannot speak. | [DOI](https://doi.org/10.1056/nejmoa2027540) |
| [Brain-machine interfaces from motor to mood](https://doi.org/10.1038/s41593-019-0488-y) | 2019 | Nat. Neurosci. | From motor control to mood: what brain-machine interfaces could reach. | [DOI](https://doi.org/10.1038/s41593-019-0488-y) |

## Elsewhere in the Systems tier

**[Application Domains](applications.md)** — Four families of system, and what each does with an estimate once it has it.

All nine areas: [research-area index](README.md) · back to the [resource index](../README.md).
