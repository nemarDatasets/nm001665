[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001665-blue)](https://doi.org/10.82901/nemar.nm001665)

# Raw EEG data for 'Enhanced conflict monitoring via deep breathing'

This is a raw EEG BIDS conversion of the complete `Raw data` directory from Figshare version 1 (10.6084/m9.figshare.5188030.v1, https://figshare.com/articles/dataset/Raw_EEG_data_for_Enhanced_conflict_monitoring_via_deep_breathing_/5188030/1), licensed CC BY 4.0. The source archive contains 320 tab-delimited 32-channel EEG blocks from 56 participant/group folders (Control: 13, DB5: 13, DB7: 13, DB9: 17), and all 320 blocks are converted here. The upstream spreadsheet and archive copies are omitted from this BIDS release.

## Participants and labels

The paper reports 56 recruited participants, five dropouts, and 51 protocol completers. The source tree contains 56 participant/group folders. Because source number 12 occurs once in DB5 and once in the mutually exclusive DB7 group, group prefixes are retained in BIDS subject labels so those source folders are not merged. Aggregate counts only are given here; no participant crosswalk is included.

All recordings use `task-gonogo`. Source T1 is represented as `acq-preintervention`, T2 as `acq-postintervention`, and T3 as `acq-followup`. Source visit 1 is `ses-initial`; source visit 2, conducted one week later, is `ses-followup`. Each source block becomes BIDS `run-01` or `run-02`.

## Signals and events

The 32 columns are assigned in the exact electrode order reported by Cheng et al. (2017): Fp1, Fp2, AF3, AF4, F7, F3, Fz, F4, F8, FT7, FC3, FC4, FT8, T3, C3, Cz, C4, T4, CP7, CP3, CP4, CP8, P3, Pz, P4, PO3, PO4, T5, O1, Oz, O2, T6. Acquisition was at 256 Hz with Cz reference, Fpz ground, and a 50 Hz power-line environment. Values are represented in microvolts. The source deposit describes these files as raw EEG; paper-reported FASTER filtering, rereferencing, artifact removal, interpolation, and epoching were analysis steps and were not applied during this conversion.

One source file, `DB9/10-1-T1-2.txt`, uniquely contains a leading time column whose 0.004-second increments match the documented 256 Hz sampling rate. That verified time column was omitted, leaving the same 32 EEG columns as the other 319 files.

There are 306 upstream eventlists, converted to `events.tsv` using the original labels and codes. Fourteen recordings have no upstream eventlist; their required `events.tsv` files contain only the column header: 16-2-T3-1.txt, 16-2-T3-2.txt, 20-1-T1-1.txt, 20-1-T1-2.txt, 20-1-T2-1.txt, 20-1-T2-2.txt, 22-1-T1-1.txt, 22-1-T1-2.txt, 22-1-T2-1.txt, 22-1-T2-2.txt, 53-1-T1-1.txt, 53-1-T1-2.txt, 53-1-T2-1.txt, 53-1-T2-2.txt.

Header-measured duration from all converted sample counts is 27.034495443 hours. All 320 recording binaries have distinct MD5 checksums.

## Ethics

Exact paper statement: “The research procedures were approved by the local university scientific and ethical review committee (Reference no: U/SERC/04/2017).”

## Sources

- Dataset: https://figshare.com/articles/dataset/Raw_EEG_data_for_Enhanced_conflict_monitoring_via_deep_breathing_/5188030/1 (`10.6084/m9.figshare.5188030.v1`, version 1, CC BY 4.0)
- Paper: https://doi.org/10.7717/peerj.3857
