[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001816-blue)](https://doi.org/10.82901/nemar.nm001816)

# Reconstructing sources location of visual color cortex by the Task-irrelevant visual stimuli through machine learning decoding

## Overview

This BIDS dataset contains one EEG recording (BDF format) from one participant, about 0.259 h (931.999 s) long. It was converted from the Science Data Bank dataset V1 (`data.bdf`, DOI `10.57760/sciencedb.02167`). The signals were not altered by the conversion. The upstream event-marker file `evt.bdf` is **not** bundled in this deposit, and there are no `events.tsv` files.

The study is described in Wu et al. (2022), *Heliyon*, doi:[10.1016/j.heliyon.2022.e12287](https://doi.org/10.1016/j.heliyon.2022.e12287) (PubMed Central: [PMC9792758](https://pmc.ncbi.nlm.nih.gov/articles/PMC9792758/)). Its aim is to reconstruct the source locations of the visual color cortex from EEG recorded during task-irrelevant visual color stimuli, using machine learning decoding.

## Participants

- One participant, `sub-01`.
- Participant information is in `participants.tsv`; `participants.json` describes the `participant_id` column only. No demographic variables are provided in this deposit.

## Recording

| Property | Value | Source |
|---|---|---|
| Task label | `color` | `sub-01_task-color_eeg.json` |
| File | `sub-01/eeg/sub-01_task-color_eeg.bdf` | file layout |
| Manufacturer | Biosemi | `sub-01_task-color_eeg.json` |
| Sampling frequency | 1000 Hz | `sub-01_task-color_eeg.json`, channel TSV |
| Duration | 931.999 s (about 0.259 h) | `RecordingDuration` in the sidecar |
| Channels | 64 in total: 63 EEG (`EEGChannelCount`) and 1 ECG (`ECGChannelCount`) | sidecar and channel TSV |
| Recording type | continuous | `RecordingType` in the sidecar |
| EEG reference | not specified (`n/a`) | `EEGReference` in the sidecar |
| Power-line frequency | not specified (`n/a`) | `PowerLineFrequency` in the sidecar |
| Software filters | not specified (`n/a`) | `SoftwareFilters` in the sidecar |

The channel list is in `sub-01_task-color_channels.tsv`. Every row has units of µV, the cutoff columns read 0.0 (low) and 250.0 (high), and the sampling frequency is 1000 Hz. The status column is `good` for every channel in that file. The sidecar and channel TSV are the authoritative sources for these values.

**Note on the data file:** in this clone the `.bdf` file is a git-annex pointer; its content is stored in the annex and was not available when this README was written. The values above come from the sidecars, which were checked against the upstream record, and from the derivative QC summary described below. They were not re-measured from the raw signal.

## Paradigm and stimuli

The study concerns visual color cortex responses to **task-irrelevant** visual color stimuli, and uses machine learning decoding to reconstruct the source locations of those responses from EEG. The stimulus parameters (colors, durations, presentation order) are not described in this deposit; see the associated paper for the protocol.

## Task timing and why there are no `events.tsv` files

The upstream record provides event markers in a separate file, `evt.bdf`. That file is not part of this deposit, so the onset and label of each stimulus are not available here, and no `events.tsv` files are included. Users who need trial timing should obtain `evt.bdf` from the upstream record (DOI `10.57760/sciencedb.02167`) and align it with the recording. This deposit does not claim that event markers are present in this copy.

## Acquisition and reference

Acquisition used a Biosemi system, as recorded in the sidecar. The sidecar records no EEG reference, no power-line frequency, and no software filters (all `n/a`), so no reference or filtering is asserted here. The signals are the raw recording, as converted from the upstream BDF.

## Source and provenance

- Upstream dataset: Science Data Bank, V1, `data.bdf`, DOI [10.57760/sciencedb.02167](https://doi.org/10.57760/sciencedb.02167); URL https://www.scidb.cn/detail?dataSetId=0f354a00c97a4d45bfb6ddf2afc9bbd9
- Associated paper: Wu, Y., Zhang, Y., Mao, Y., Feng, K., Wei, D., & Song, L. (2022). *Heliyon*, doi:[10.1016/j.heliyon.2022.e12287](https://doi.org/10.1016/j.heliyon.2022.e12287), PMC9792758.
- License: CC-BY-4.0 (see `LICENSE`), matching the upstream record.
- Dataset author as listed in `dataset_description.json`: Jia, Wu Yi.

## Ethics

The experimental procedure is described in the associated paper. The approval sentence from the paper, quoted verbatim, is:

> "The experimental was approved by the Ethical Committee of the Graduate school, Fudan University."

It is also recorded in the `EthicsApprovals` field of `dataset_description.json`. The paper's consent statement says that written informed consent was obtained from all participants.

## Derivatives

`derivatives/neuralreport/` contains an automated quality-control and feasibility summary produced by NeuralReport 0.1.0. It is a derivative and is not a processed version of the recording. Its summary reports: QC passed, one recording loaded of one, 0.2589 h total duration, 1000.0 Hz sampling frequency, 64 channels, and a bad-channel fraction of 0.0469. The HTML report `report.html` is also an annex pointer in this clone.

## Directory layout

```
.
├── CHANGES                                   # version history
├── LICENSE                                   # CC-BY-4.0 license text
├── README.md                                 # this file
├── dataset_description.json                  # BIDS dataset metadata
├── participants.json                         # column description for participants.tsv
├── participants.tsv                          # participant list (sub-01)
├── sub-01/
│   ├── sub-01_scans.tsv                      # scan list (acq_time n/a)
│   └── eeg/
│       ├── sub-01_task-color_eeg.bdf         # EEG recording (git-annex pointer in this clone)
│       ├── sub-01_task-color_eeg.json        # EEG sidecar
│       └── sub-01_task-color_channels.tsv    # channel list (63 EEG, 1 ECG)
└── derivatives/
    └── neuralreport/                         # QC and feasibility summary (derivative)
        ├── README.md
        ├── dataset_description.json
        ├── summary.json
        └── report.html                       # HTML report (git-annex pointer in this clone)
```

Files that are not in this deposit: `evt.bdf` from the upstream record.
