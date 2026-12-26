[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001118-blue)](https://doi.org/10.82901/nemar.nm001118)

# Polysomnography Dataset for Sleep Analysis in Indian Stroke Patients

This raw BIDS dataset contains 39 distinct overnight polysomnography (PSG) recordings from patients with ischemic stroke at the National Institute of Mental Health and Neurosciences (NIMHANS), Bengaluru, India. One of the 40 EDF files in the Zenodo release duplicates another recording. The 39 recordings total 306.05 hours and range from 3.93 to 9.31 hours each.

The SOMNOscreen plus system (SOMNOmedics GmbH) recorded scalp EEG, two EOG channels, EMG, ECG and other sleep measures. All 39 recordings include C3, C4, O1 and O2. Of these, 27 also include F3 and F4. The EEG labels identify the mastoid reference (M1 or M2). Each channel table lists 20 to 28 signals. The EEG, EOG, ECG, EMG and MISC counts in the EEG sidecar sum to 17 to 22 signals per recording. The other 3 to 6 are respiratory signals labelled RESP in the channel table. The EDF+ annotation channel carries timing and lighting markers and is excluded from these counts.

## Source

This dataset converts the Zenodo record "Polysomnography Dataset for Sleep Analysis in Indian Stroke Patients" (Maiti, Suvadeep; S, Mythirayee; Bapi, Raju Surampudi; Srijithesh, PR; Sharma, Shivam; published 2025-02-15; doi:10.5281/zenodo.14873844; https://zenodo.org/records/14873844). The record has a single version (v1) and states no version number of its own. The data are described in the data descriptor "Polysomnography Dataset for Sleep Analysis in Ischemic Stroke Patients" (Scientific Data, 2026, doi:10.1038/s41597-026-06747-w); "iSLEEPS" is the acronym the descriptor gives to the full 100-patient dataset.

## Participants and recordings

- The data descriptor reports 100 recordings of 100 patients (the iSLEEPS dataset). The Zenodo record holds 40 recordings, `SN1.edf` to `SN40.edf`, each with one annotation workbook `SN1.xlsx` to `SN40.xlsx` (80 data files; the record also lists two temporary Excel lock files, `~$SN1.xlsx` and `~$SN2.xlsx`, which were not used). The other 60 recordings of the full release are not in the record and not in this dataset.
- Each participant has one recording. There are 39 participant rows and 39 subject directories. The gap in the numbering reflects the removal of one duplicate in release 1.1.0.
- The conversion omitted `SN28.edf` and its workbook `SN28.xlsx`. The EDF has the same signal samples, channel list, record count and start time as another recording in the release. The two workbooks agree on the sleep profile and event times, names and values, although one lacks a sleep-stage column.
- The paper describes anonymised case numbers in the file names. Some patient labels in the original EDF headers recur across distinct recordings of different lengths and start times. Those header labels were excluded from the BIDS files.
- The Zenodo description mentions a clinical workbook (`subject_description.xlsx`) for the full cohort. The 82 files in this release do not include that workbook. The participant table records a BIDS label, species, clinical group and recording duration. The study enrolled patients diagnosed with ischemic stroke within one month of onset.

## Task label

There is one task, `task-sleep`: the overnight PSG recording of a patient, with sleep stages manually scored in 30-second epochs according to the AASM 2017 guidelines (TaskName and TaskDescription in each `*_eeg.json` repeat this from the data descriptor). There are no run, session or acquisition labels.

## What the signals are (raw or preprocessed)

- The EDF+ files retain the raw signals from Zenodo. The conversion replaced identifying header fields and recording timestamps as described below. According to the data descriptor, the SOMNOmedics system stored the signals in EDF+ "preserving raw signals", and the files were then converted to EDF with Dominos software. `DatasetType` is therefore `raw`.
- Filters. The data descriptor states hardware band-pass filters of 0.2 to 35 Hz with a 50 Hz notch for EEG, EOG and EMG, 0.3 to 70 Hz with a notch for ECG, and 0.1 to 15 Hz for respiratory channels; these are written in `HardwareFilters` of each `*_eeg.json`. `SoftwareFilters` is `n/a` because neither the descriptor nor the headers name a software filter applied to the stored signals. The `prefilter` field of the EDF headers is filled for some channels only and does not always agree with the descriptor (for example `HP:10.0Hz N:50.0Hz` on EMG, `HP:0.2Hz LP:1000.0Hz N:50.0Hz` on ECG); for the 37 recordings other than `sub-01` and `sub-02` the header values are given as written in the `low_cutoff`, `high_cutoff` and `notch` columns of `channels.tsv`, and `n/a` is written where the header is empty. In `sub-01` and `sub-02` every header signal reads the generic text `HP:10.0Hz LP:1000.0Hz N:NoneHz` (see the last bullet of this section); that text was not copied, and the three columns are `n/a` for all channels of these two recordings.
- The downsampling to 100 Hz and the `.npz` epoch files described in the descriptor's "Data preprocessing" section belong to the authors' benchmark code and are not in the record, so they are not in this dataset.
- The paper gives nominal acquisition rates of 128 Hz for EEG, EOG and respiratory channels, 256 Hz for EMG, ECG and snore, and 4 Hz for SpO2. Actual rates vary across files. Respiratory channels in the deposited files use 32 or 256 Hz. Sampling rates are those of the EDF headers and are listed per channel in `channels.tsv`: EEG and EOG are 128 Hz in 35 recordings and 256 Hz in `sub-01`, `sub-02`, `sub-13` and `sub-17`; in `sub-01` and `sub-02` every channel is sampled at 256 Hz; in the other recordings the remaining channels range from 4 Hz (SpO2, pulse, position, light) to 256 Hz, and the ECG, the two chin EMG channels and the snore channel of `sub-13` and `sub-17` are 512 Hz. The `SamplingFrequency` field of each `*_eeg.json` is the highest EEG sampling rate of the recording. The recordings have between 20 and 28 channels (20 recordings have 28).
- Channel types in `channels.tsv` follow the channel names and the descriptor's Table 1: EEG, EOG, EMG (chin EMG, and the two periodic-limb-movement channels `PLMl`/`PLMr`, which the descriptor describes only as "periodic limb movements"), ECG, RESP (airflow, thermistor, thorax and abdomen effort belts, summed effort) and MISC (snore, SpO2, pulse, plethysmography, body position, light, and the channels named `Battery`, `Accu`, `Move.` and `Activit`, whose function the descriptor does not define). Units are those of the EDF headers (uV for the biopotentials, % for SpO2, bpm for pulse, lux for light, mV for `Battery` and `Accu`, and mg for `Move.` and `Activit`); the column reads `n/a` where the header gives no unit, where the header gives a label that is not a unit (`position` for `Pos.` in 37 recordings), and for the non-biopotential channels of `sub-01` and `sub-02` (see the next bullet).
- `sub-01` and `sub-02` (the first two files of the record) carry the same generic calibration (microvolts, filter text `HP:10.0Hz LP:1000.0Hz N:NoneHz`) on every signal, including SpO2, position and light, so the physical units of their non-biopotential channels are not documented and are written `n/a`; 14 channels of `sub-01` and the channel `PLMr` of `sub-02` hold one constant value for the whole recording, and the second EMG channel `EMG2` of `sub-20` is flat for more than 99.99 % of its samples. These channels are marked `bad` in `status` with the reason in `status_description`.

## Events

Each `sub-XX_task-sleep_events.tsv` holds the sleep-stage epochs and events of the recording, 47,430 rows in total: 36,693 sleep-profile epochs (30 s each), 5,502 events from the sheet "Flow Events" (apnea, hypopnea and related respiratory events), 3,649 from "PLM Events", 1,274 from "Classification Arousals", 247 from "SpO2 Events" (desaturations) and 65 markers (lights off/on) stored in the EDF+ annotation channel of the recordings. `event_source` says which of these a row comes from, `trial_type` is the epoch label or event name exactly as written in the workbook or in the EDF+ annotation (including its capitalisation, such as `Lights Off` and `lights off`), `event_value` is the content of the workbook's "Value" column and `sleep_stage` is the sleep stage written beside the event in the workbook. `task-sleep_events.json` describes the columns and every value; values that the Zenodo record and the data descriptor do not define (for example the first-epoch label `A`, and `I-Marker`/`P-Marker`) are described as "not documented upstream", and `code/events_code_table.json` lists the upstream sources used for the descriptions.

The onsets are in seconds from the first data point of the EDF recording: the time of day of each workbook row minus the start time of day written in the original upstream EDF header. Epochs that began before the first data point (the workbook start time precedes the EDF start by up to 29 seconds in some recordings) are shortened to start at 0; in other recordings the first scored epoch starts up to 266 seconds after the first data point. For eight recordings (`sub-05`, `sub-12`, `sub-24`, `sub-26`, `sub-30`, `sub-31`, `sub-36`, `sub-38`) the SpO2 channel was correlated with the workbook's SpO2 sheet at shifts of -300 to +300 seconds; the best alignment was consistent with the one used within the 30-second resolution of the workbook's SpO2 sheet. This check did not determine the onsets; they come from the time-of-day clock shared by the workbook and the EDF header. The other sheets of the workbooks (traces such as heart rate, SpO2, light, position, pulse-transit time and heart-rate variability, and the event tables "Snore Events", "Cardiac Events", "Autonomic arousals", "Phase Angle Events", "Effort Ext1/Ext2 Events", "Cardio complex" and the PLM variants) were not converted. The workbooks themselves are not part of this dataset.

## What was changed relative to the upstream files

- The EDF files contain the upstream signal data unchanged. Compared with the upstream files, only bytes 8 to 183 of the EDF header differ (patient identification, recording identification, start date and start time), which in the deposited files read `X X X X`, `Startdate X X X X`, `01.01.85` and `00.00.00` (anonymisation). The deposited files therefore carry no recording date or time of day, and `acq_time` in `scans.tsv` is `n/a`. For each of the 39 retained recordings, replacing those header fields in the Zenodo file reproduces the SHA-256 digest of the deposited EDF. The EDF+ annotation channel is unchanged.
- The channel table, the `*_eeg.json` sidecars, the events and the participants table were written from the upstream EDF headers, the annotation workbooks and the data descriptor (see CHANGES, version 1.1.0).
- Left out: `SN28.edf`/`SN28.xlsx` (duplicate, see above), the `.xlsx` workbooks as files (five of their sheets, "Sleep profile", "Flow Events", "PLM Events", "Classification Arousals" and "SpO2 Events", are converted to `events.tsv`), the two Excel lock files, and the 60 recordings of the full release that are not in the Zenodo record.

## Ethics

The data descriptor (Methods, "Ethical consideration") states: "Approval was obtained from the NIMHANS Institutional Ethics Committee [No. NIMHANS/34th IEC (BS&NS DIV.)/2022 dated 05.02.2022]." This sentence is the value of `EthicsApprovals`. The descriptor adds that all participating patients gave written informed consent, including permission for anonymised data to be deposited in public repositories.

## Licence and citation

The Zenodo record is licensed CC-BY-4.0, and this dataset carries the same licence. Please cite the Zenodo record (doi:10.5281/zenodo.14873844) and the data descriptor (doi:10.1038/s41597-026-06747-w).

## Room lighting markers

The 65 text annotations in the EDF+ files mark changes in room lighting. In each event table, filter `event_source` to `EDF+ annotation` to recover these markers and their onsets. The spelling in `trial_type` matches the EDF+ text.

| Marker | Count | Meaning |
| --- | ---: | --- |
| `Lights Off` | 23 | Room lights switched off |
| `lights off` | 9 | Room lights switched off |
| `Lights On` | 27 | Room lights switched on |
| `lights on` | 6 | Room lights switched on |

A name detector can flag the two capitalised words in `Lights Off`. This label describes the room lighting. The sleep stages and scored clinical events come from the annotation workbooks.

## Directory layout

- `dataset_description.json`, `README.md`, `CHANGES`, `LICENSE`, `participants.tsv`, `participants.json`, `task-sleep_events.json`: BIDS root metadata and official CC-BY-4.0 license text.
- `sub-01/` .. `sub-40/` (excluding `sub-28`, 39 subject folders, `sub-*/eeg/`): 39 overnight clinical PSG recordings (`*_task-sleep_eeg.edf`) with per-recording `*_eeg.json`, `*_channels.tsv`, and `*_events.tsv` sidecars.
- `code/events_code_table.json`: event label table used for BIDS event encoding.
- `derivatives/neuralreport/`: automated metadata and timeline QC summary (`report.html`, `summary.json`, `dataset_description.json`, `README.md`). The HTML report is stored directly in Git. The QC summary covers 39 recordings. The light report uses a three-subject subset for its study overview. The sampling frequencies it lists (256 and 512 Hz) are the highest channel rate of each file, not the EEG rate given above.
