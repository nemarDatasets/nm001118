# Polysomnography Dataset for Sleep Analysis in Indian Stroke Patients

## What this dataset is

BIDS (raw) EEG dataset: Polysomnography Dataset for Sleep Analysis in Indian Stroke Patients. This deposit contains 40 participant(s); 40 EEG recording(s); task(s): sleep. Source record: https://zenodo.org/records/14873844.
Whole-night clinical polysomnography (PSG) recordings from 40 stroke patients (313.38 total recording hours), including AASM scalp EEG (F3/F4/C3/C4/O1/O2 referenced to M1/M2), EOG, chin/limb EMG, ECG, respiratory effort/airflow, SpO2 oximetry, and 30-second sleep-stage scoring events.

## Citation and contact

Maiti, Suvadeep, S, Mythirayee, Bapi, Raju Surampudi, Srijithesh, PR, Sharma, Shivam. "Polysomnography Dataset for Sleep Analysis in Indian Stroke Patients". https://zenodo.org/records/14873844. This deposit is a signal-identical BIDS conversion of that release.

## Conversion

Converted to BIDS EEG (`DatasetType`: `raw`) using MNE-BIDS without altering the underlying signal values. Sidecar sampling frequency: 256.0 Hz.

## Licence and ethics status (2026-12-04)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: Approval was obtained from the NIMHANS Institutional Ethics Committee [No. All participating patients provided written informed consent, ensuring they were fully aware of the study procedures and objectives. (PMC13004959, Ethics statement).

## At a glance

- 40 participant(s); 40 EEG recording(s); task(s): sleep; device (sidecar): n/a; sampling 256.0 Hz (conversion is signal-identical; details in Conversion above).

## Events
The `*_events.tsv` files hold the event markers and scored annotations of the recordings. The `*_events.json` files document the columns and the event codes. Every code meaning is taken from the upstream record, paper or files listed in `code/events_code_table.json`, which quotes the sentence or file each meaning comes from; a code whose meaning the upstream material does not state is kept as recorded and described as "not documented upstream".
<!-- enrich_events -->
