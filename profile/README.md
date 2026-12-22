# Hypothesa

An open, reproducible path from **time-resolved PTM and omics data to mechanistic models of cell signalling**.

Phosphoproteomics, proteomics and RNA-seq time courses show *that* a signalling network responds; Hypothesa's tools
aim to explain *how*, by turning those measurements into models that can be simulated, fitted, compared and shared.
What the ecosystem works towards:

- **Any PTM, any data set.** Nothing biological is hard-coded: species, forms, mechanisms and parameter bounds are
  declared in mechanism files, so the same engine serves phosphorylation or another modification, any disease,
  condition or time grid.
- **Models with and without data.** A network and a mechanism are enough to build and simulate a model; data, when
  they exist, fit it. Both are first-class.
- **Knowledge you can trace.** Prior networks come from curated sources with their licences; predictions are
  calibrated and labelled as predictions; sparse data are smoothed with their uncertainty, never silently filled in.
- **Results you can re-run.** One id per entity, data that describe their own units and value types, and run
  bundles that record every input's sha256, tool version and licence.
- **Small tools, shared contracts.** Each step is its own package with a documented format, so any piece can be
  used alone or swapped.

The repositories here are **read-only mirrors**, synced daily from their sources under
[bibymaths](https://github.com/bibymaths). Issues, pull requests and releases live at the source: follow the
*source* link in the table. Each tool's documentation is linked as the website of its repository.

## The ecosystem

```mermaid
flowchart LR
  chronosptm["chronosptm<br/>curated time series"] --> ptmcurve["ptmcurve<br/>sparse-series smoothing"]
  chronosptm --> models["phoskintime-models<br/>registered models"]
  ptmlink["ptmlink<br/>enzyme→site predictions"] --> ptmweave["ptmweave<br/>prior networks, canonical ids"]
  ptmcurve --> pkt["PhosKinTime<br/>ODE models from mechanism files"]
  ptmweave --> pkt
  ptmweave --> kinopt["KinOpt<br/>kinase weights"]
  ptmweave --> tfopt["TFOpt<br/>TF weights"]
  kinopt --> pkt
  tfopt --> pkt
  pkt --> models
  pkt --> vis["phoskintime-vis<br/>run viewer"]
  models --> vis
  pkt -.- ude["phoskintime-ude<br/>neural-ODE / UDE"]
```

| Stage | Repository | What it does | Source |
|---|---|---|---|
| Data | [chronosptm](https://github.com/Hypothesa/chronosptm) | Database and API for curated, time-resolved PTM, protein and RNA measurements | [bibymaths/chronosptm](https://github.com/bibymaths/chronosptm) |
| Data | [ptmcurve](https://github.com/Hypothesa/ptmcurve) | Rust smoother for very sparse PTM time series (2–3 points): curves with uncertainty | [bibymaths/ptmcurve](https://github.com/bibymaths/ptmcurve) |
| Networks | [ptmlink](https://github.com/Hypothesa/ptmlink) | Calibrated enzyme–site predictions: Kinase Library motif scores with OmniPath and STRING context | [bibymaths/ptmlink](https://github.com/bibymaths/ptmlink) |
| Networks | [ptmweave](https://github.com/Hypothesa/ptmweave) | PTM, kinase and TF prior networks from curated sources, restricted to your entities; canonical ids | [bibymaths/ptmweave](https://github.com/bibymaths/ptmweave) |
| Weights | [KinOpt](https://github.com/Hypothesa/KinOpt) | Kinase contributions (α, β) from time-resolved phosphoproteomics | [bibymaths/KinOpt](https://github.com/bibymaths/KinOpt) |
| Weights | [TFOpt](https://github.com/Hypothesa/TFOpt) | Transcription-factor contributions to mRNA time series | [bibymaths/TFOpt](https://github.com/bibymaths/TFOpt) |
| Models | [phoskintime](https://github.com/Hypothesa/phoskintime) | Mechanistic ODE models from mechanism files: SBML, simulation, fitting, run bundles | [bibymaths/phoskintime](https://github.com/bibymaths/phoskintime) |
| Models | [phoskintime-ude](https://github.com/Hypothesa/phoskintime-ude) | Neural-ODE and universal-differential-equation models beside PhosKinTime | [bibymaths/phoskintime-ude](https://github.com/bibymaths/phoskintime-ude) |
| Models | [phoskintime-models](https://github.com/Hypothesa/phoskintime-models) | Fitted and unfitted models built as study folders on PhosKinTime | [bibymaths/phoskintime-models](https://github.com/bibymaths/phoskintime-models) |

Viewers for run bundles live in [BioVisForge](https://github.com/BioVisForge):
[phoskintime-vis](https://github.com/BioVisForge/phoskintime-vis),
[kinopt-vis](https://github.com/BioVisForge/kinopt-vis),
[tfopt-vis](https://github.com/BioVisForge/tfopt-vis).

## Shared conventions

- **One id per entity**, from ptmweave: UniProt accessions for proteins, `P04637-S-15-phospho` for sites. Gene symbols are for display.
- **Data describe themselves**: named time columns with a declared time unit and value type.
- **Provenance travels with results**: every bundle records its inputs' sha256, tool versions and the licence of every data source.
- **Licences are checked before data are used.** Some sources (for example the Kinase Library, CC BY-NC-SA 3.0) are non-commercial; tools never bundle such data and mark results derived from it.

## Talk to us

- Questions and ideas about the ecosystem as a whole: [Discussions](https://github.com/orgs/Hypothesa/discussions).
- A bug or a feature request for one tool: open an issue in that tool's **source** repository.

## Maintainer

[Abhinav Mishra](https://github.com/bibymaths).

## Retired

[pynetphorest](https://github.com/bibymaths/pynetphorest) and [pynetworkin](https://github.com/bibymaths/pynetworkin)
are retired, succeeded by ptmlink and ptmweave. Their READMEs credit the people whose work they built on.
