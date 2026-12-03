# Spinal neuron modelling and neuropathic pain

**Computational neuroscience · NEURON · Python · Biophysical modelling**

[Research portfolio](PORTFOLIO.md) | [Model documentation](L796/README.md) | [Validation report](L796/reports/L796_final_v2_completion_report.md) | [Related machine-learning project](https://github.com/nikitameena305/breast-cancer-morphology-ml)

## Research question

How can a morphology-based model of a spinal projection neuron help investigate neuronal excitability and synaptic integration in the context of neuropathic pain?

This is an ongoing computational neuroscience project. The current documented module focuses on L796, a rat lamina I anterolateral-tract projection neuron. The broader circuit model is still under development.

## Model overview

The workflow includes morphology inspection, passive membrane fitting, active conductance tuning, somatic and proximal-dendritic sodium conductance correction, ligand-gated receptor testing, and normal versus neuropathic synaptic manipulation.

![Action potential comparison across model versions](L796/figures/final_model_v2/L796_final_v2_before_after_AP_overlay.png)

*Model development: comparison of action potential waveforms across tuning stages. See the [v2 report](L796/reports/L796_final_v2_completion_report.md) for methods and interpretation.*

## Selected validation results

Reported v2 results from the repository's [validation report](L796/reports/L796_final_v2_completion_report.md):

| Electrophysiological feature | Model | Literature-based acceptance range | Result |
| --- | ---: | ---: | --- |
| Resting membrane potential | −72.43 mV | −76 to −70 mV | Pass |
| Input resistance | 0.890 GΩ | 0.6–1.0 GΩ | Pass |
| Rheobase | 40 pA | 20–60 pA | Pass |
| Action potential overshoot | 27.96 mV | 5–30 mV | Pass |
| Action potential amplitude | 70.26 mV | 70–78 mV | Pass |
| Action potential half-width | 1.450 ms | 0.87–1.14 ms | Outside range |

No spontaneous firing at 0 pA was reported in the existing model summary. The model remains feature-tuned rather than an exact biological reconstruction. Its action potential width is approximate; it should not be treated as fully validated for precise waveform kinetics.

## Where to start

| Resource | Purpose |
| --- | --- |
| [L796 model](L796/) | Main documented single-cell module |
| [Master report](L796/reports/L796_MASTER_REPORT.md) | Detailed project overview |
| [V2 completion report](L796/reports/L796_final_v2_completion_report.md) | Tuning, validation and remaining limitations |
| [Scripts](L796/scripts/) | Python/NEURON simulation and analysis |
| [Morphology](L796/morphology/) | SWC/HOC morphology |
| [Mechanisms](L796/mechanisms/mods/) | MOD mechanism source files |
| [Parameters](L796/parameters/) | Fitted parameter sets |
| [Results](L796/results/) and [figures](L796/figures/) | Numerical and visual outputs |
| [Literature targets](L796/literature_targets/) | Literature-based validation targets |
| [Environment](L796/environment.yml), [requirements](L796/requirements.txt), [validation script](L796/run_validation.sh) | Existing setup and validation resources |

The remaining top-level directories preserve earlier modelling work, notes, results and project materials. Start with L796 for the current documented module.

## Next steps

Build and validate a separate excitatory interneuron model and connect it to L796 through AMPA/NMDA and Substance P/NK1 signalling. Further validation of waveform kinetics remains necessary.

## Research context

Academic research project in computational neuroscience. This documentation summarizes the repository's existing results; it does not imply independent experimental or clinical validation.
