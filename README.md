[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001476-blue)](https://doi.org/10.82901/nemar.nm001476)

# LFPs and EEGs from patients with Parkinson’s disease during neurofeedback training

## What this dataset is

BIDS (derivative) iEEG dataset: LFPs and EEGs from Parkinson's disease patients during STN beta neurofeedback (MRC BNDU) - DERIVATIVE. This deposit contains 12 participant(s); 87 iEEG recording(s); task(s): calibration, neurofeedback, pinch. Source record: https://data.mrc.ox.ac.uk/data-set/lfps-and-eegs-patients-parkinsons-disease-during-neurofeedback-training.
NEMAR BIDS release of the MRC BNDU Data Sharing Platform (University of Oxford) record doi:10.60964/bndu-4jde-7j28 (https://data.mrc.ox.ac.uk/data-set/lfps-and-eegs-patients-parkinsons-disease-during-neurofeedback-training). The record is released under CC BY-SA 4.0 behind the platform's login and download form.
## Citation and contact

He, S., Brown, P., Tan, H.. "LFPs and EEGs from Parkinson's disease patients during STN beta neurofeedback (MRC BNDU) - DERIVATIVE". https://data.mrc.ox.ac.uk/data-set/lfps-and-eegs-patients-parkinsons-disease-during-neurofeedback-training. This deposit is a BIDS-converted BIDS conversion of that release.

## Source
- He S, Brown P, Tan H. "LFPs and EEGs from patients with Parkinson's disease during neurofeedback training". University of
  Oxford (MRC Brain Network Dynamics Unit), 2024. doi:10.60964/bndu-4jde-7j28 (https://data.mrc.ox.ac.uk/data-set/lfps-and-eegs-patients-parkinsons-disease-during-neurofeedback-training). Licence: CC BY-SA 4.0 (record page and download form).
- Publication: He S, Everest-Phillips C, Clouter A, Brown P, Tan H. Subthalamic beta-targeted neurofeedback speeds up movement
  initiation but increases tremor in Parkinsonian patients. eLife 2020;9:e60979. doi:10.7554/eLife.60979.

## What the release contains (and why this is a DERIVATIVE dataset)
12 patients with Parkinson's disease with externalised STN DBS leads (21 hemispheres, 8 of them recorded on two days).
The release has only the authors' processed, epoched signals: monopolar LFPs re-referenced to bipolar pairs of neighbouring
contacts, EEG and LFP band-pass filtered 0.5-100 Hz and band-stop filtered 49-50 Hz (zero-phase 8th-order Butterworth),
force low-pass 20 Hz, EMG and accelerometer high-pass 0.5 Hz, all at 2048 Hz (release Description.txt). There is no
continuous recording of a whole session.

## Layout
- `sub-P<kk>` = release patient P<k>; `acq-stnleft|stnright` = release file suffix L/R (hemisphere/contralateral hand trained);
  `run-1|2` = release day suffix 1/2 (absent when the hemisphere was recorded once). Runs per task: task-calibration: 29, task-neurofeedback: 29, task-pinch: 29.
- `task-neurofeedback` (release `Trial`, 80 trials x 8 s, time zero = basketball movement onset), `task-pinch` (release `Pinch`,
  80 trials x 6 s, time zero = go-cue), `task-calibration` (release `Cali`, the 30 s-plus rest calibration segment(s)).
  Trials of one file are concatenated in release order into one run (RecordingType epoched); `events.tsv` has one row per
  trial plus a row at the time-zero sample. The release does not say which trials are 'training' and which 'no training'
  (40 each per file).
- Channels as labelled in the release (EEG, bipolar STN LFP L01/L12/L23/R01/R12/R23, EMG, accelerometers, force FrcL/FrcR);
  the release states no units, so `units` is `n/a`. No electrode coordinates are released (electrodes.tsv x, y, z = n/a).
- Values: float32 (each value equals the float32 cast of the release float64 value, checked for every trial). The release
  the full float64 precision. 9.84 h of epoched signal in total.

## Ethics

Local ethics committees (University of Oxford / MRC Brain Network Dynamics Unit participating centers); written informed consent in accordance with the Declaration of Helsinki (He et al. 2020, eLife, doi:10.7554/eLife.60979, PMC7695453).

## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-SA-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: Local ethics committees (University of Oxford / MRC Brain Network Dynamics Unit participating centers); written informed consent in accordance with the Declaration of Helsinki (He et al. 2020, eLife, doi:10.7554/eLife.60979, PMC7695453)..

## At a glance

- 12 participant(s); task(s): calibration, neurofeedback, pinch (conversion is BIDS-converted; details in Conversion below).

## Source files not included in this release

The original upstream files that the BIDS conversion was made from (87 x .mat) are not part of this release; only the converted BIDS data are. The exact upstream source is cited in SourceDatasets and in the Source section above.

## Conversion

Converted to BIDS iEEG (`DatasetType`: `derivative`) using Authors' processing, kmrc1022_conv_mrc.py preserving the underlying signal values. Sidecar sampling frequency: 2048.0 Hz.
