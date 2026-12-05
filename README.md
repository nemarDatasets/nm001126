[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001126-blue)](https://doi.org/10.82901/nemar.nm001126)

# Neural synchronization is strongest to the spectral flux of slow music and depends on familiarity and beat salience

## What this dataset is

BIDS (raw) EEG dataset: Neural synchronization is strongest to the spectral flux of slow music and depends on familiarity and beat salience. This deposit contains 34 participant(s); 135 EEG recording(s); task(s): musentrain. Source record: https://osf.io/y5xhs/.
Neural activity in the auditory system synchronizes to sound rhythms, and brain–environment synchronization is thought to be fundamental to successful auditory perception. Sound rhythms are often operationalized in terms of the sound’s amplitude envelope. We hypothesized that – especially for music – the envelope might not best capture the complex spectro-temporal fluctuations that give rise to beat perception and synchronized neural activity. This study investigated 1) neural synchronization to different musical features, 2) tempo-dependence of neural synchronization, and 3) dependence of synchronization on familiarity, enjoyment, and ease of beat perception. In this electroencephalography study, 37 human participants listened to tempo-modulated music (1–4 Hz). Independent of whether the analysis approach was based on temporal response functions (TRFs) or reliable components analysis (RCA), the spectral flux of music – as opposed to the amplitude envelope – evoked strongest neural synchronization. Moreover, music with slower beat rates, high familiarity, and easy-to-perceive beats elicited the strongest neural response. Our results demonstrate the importance of spectro-temporal fl

This BIDS dataset contains 135 recordings (135 BrainVision) from 34 subject labels, 58.6 h of data in total (measured from the file headers).


## Citation and contact

Molly J. Henry, Olivia Wen, Kristin Weineck. "Neural synchronization is strongest to the spectral flux of slow music and depends on familiarity and beat salience". https://osf.io/y5xhs/. This deposit is a signal-identical BIDS conversion of that release.

## Source
Upstream record: Neural synchronization is strongest to the spectral flux of slow music and depends on familiarity and beat salience, https://doi.org/10.17605/osf.io/y5xhs (CC-BY-4.0), retrieved 2026-12-05.
Associated publication: https://doi.org/10.1101/2021.11.29.470396

## What was converted
- Every EEG/physiological recording in EDF, BDF, BrainVision or WFDB format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names.
- BrainVision files (header, marker and data file) are copied unmodified apart from file renaming and the references between the three files; the markers are also listed in `events.tsv`.

## What was left out
Everything that is not a raw recording: stimulus files, analysis code, derived or preprocessed data, documents, spreadsheets and archives. See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars without altering the underlying signal values. Sidecar sampling frequency: 1000.0 Hz.

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The study was approved by the Ethics Council of the Max Planck Society Ethics Council in compliance with the Declaration of Helsinki (Application No: 2019_04).

## At a glance

- 34 participant(s); 135 EEG recording(s); task(s): musentrain; device (sidecar): Brain Products; sampling 1000.0 Hz (conversion is signal-identical; details in Conversion above).
