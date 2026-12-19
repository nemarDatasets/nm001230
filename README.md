[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001230-blue)](https://doi.org/10.82901/nemar.nm001230)

# Gruendler2009: EEG Obsessive-Compulsive Disorder Estimation Dataset with Flanker Task

## What this dataset is

BIDS (derivative) EEG dataset: Gruendler2009: EEG Obsessive-Compulsive Disorder Estimation Dataset with Flanker Task. This deposit contains 46 participant(s); 46 EEG recording(s); task(s): flanker. Source record: https://huggingface.co/datasets/jalauer/Gruendler2009.

## Scope and conversion

Converted all 46 continuous Neuroscan `.cnt` EEG recordings (500.0 Hz, `int32`; 64 EEG + HEOG + VEOG + EKG, or 66 channels omitting EKG in `*_ready.cnt`) from https://huggingface.co/datasets/jalauer/Gruendler2009 to BIDS BrainVision (`binary_float32`) using MNE-BIDS (`DatasetType`: `derivative`). Per James F. Cavanagh's `ORIGINAL_README.rtf`, 35 subjects (`sub-901..sub-941`) are unprocessed `*flankers.cnt` recordings, while 11 subjects (`sub-945, sub-946, sub-948, sub-950, sub-952, sub-953, sub-956, sub-957, sub-958, sub-959, sub-960`) are `*flankers_ready.cnt` files previously processed in Neuroscan (`source_variant` in `participants.tsv`). For 5 `*_ready.cnt` files (`946, 950, 956, 957, 958`) whose Neuroscan header `num_samples` field overflowed (`266,336.8 s`), true sample count was restored from the exact byte offset of the event table (`(evpos - 900 - 75*nch) // (4*nch)`). Free-text medication notes (`Meds`) from `Info.xlsx` were excluded from `participants.tsv`, and acquisition timestamps were cleared (`acq_time = n/a`).

## Citation and contact

Gründler, T. O. J., Cavanagh, J. F., Figueroa, C. M., Frank, M. J., & Allen, J. J. B. (2009). Task-related dissociation in ERN amplitude as a function of obsessive–compulsive symptoms. Neuropsychologia, 47(8-9), 1978-1987. https://doi.org/10.1016/j.neuropsychologia.2009.03.010.

## Licence and ethics status (2026-12-06)

- Licence recorded for this deposit: PDDL (matching the Open Data Commons Public Domain Dedication and License in `LICENSE.txt` and the HuggingFace card).
- Ethics approvals recorded in dataset_description.json: All participants gave written informed consent and the research ethics committee of the University of Arizona approved both studies. (doi:10.1016/j.neuropsychologia.2009.03.010, Methods)

## At a glance

- 46 participant(s); 46 EEG recording(s); task(s): flanker; device: Neuroscan; sampling 500.0 Hz; total measured duration 15.29 hours.
