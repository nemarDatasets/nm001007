[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001007-blue)](https://doi.org/10.82901/nemar.nm001007)

# A Multimodal Dataset for Investigating Working Memory in Presence of Music

NEMAR BIDS-NIRS copy of a public data release (PhysioNet multimodal-nback-music 1.0.0), converted to SNIRF. Please cite the original release and paper.

## Dataset type: derivative

- The release holds hemoglobin concentrations processed with nirsLAB, not raw intensities.
- dataset_description.json therefore says DatasetType "derivative".

## Processing applied before release (as described by the source)

- Quoted from fNIRS_data/readme.txt of the release: "fNIRS data collected via NIRSport 2 and processed with Nirslab software ... The processed total hemoglobin (tothb), oxygenated hemoglobin (ohb), deoxygenated hemoglobin (dohb), and saturated oxygen level (O2) data in millimole (mmol) for each subject collected from 44 channels (channel 1 - 44) are available through folders in CSV format. ... The recording start time is 0 and the sampling frequency is 7.6294 Hz."
- The nirsLAB settings (filters, baseline, path-length factors) are not given in the release.

## Contents of this copy

- 5 recordings from 5 participants (release subjects 3F, 4F, 6M, 8M, 11F), one continuous recording each of about 42 to 49 minutes, task `nbackmusic`. participants.tsv sex is the letter in the release's subject label.
- Each recording holds oxygenated hemoglobin (ohb, 44 channels) and total hemoglobin (tothb, 44 channels). The release's dohb files are byte-identical to its ohb files (same SHA-256), so no deoxygenated signal is included rather than repeating the HbO values under another name.
- events.tsv comes from the release's Subject*_Triggers.csv files.
- Not included: Empatica, Biopac, FaceReader and behavioural data, and the O2 saturation files of the PhysioNet release.

## Channels, optodes and units

- The release numbers its channels 1 to 44 and gives the source-detector layout only as a picture (channel configuration PDF). In this copy channel <k> is written as S<k>_D1: S<k>/D<k> are placeholder labels, not physical optodes, and the optode counts in the sidecars (44/1) count placeholders.
- optodes.tsv coordinates are n/a.
- Units: the release says "in millimole (mmol)". channels.tsv units are n/a because that is not a concentration unit; the dataUnit inside the SNIRF files reads "mmol/l", which is the converter's reading of that sentence.

## Source and licence

- Repository: PhysioNet, https://physionet.org/content/multimodal-nback-music/1.0.0/ (doi:10.13026/6vh4-dk68)
- Creators: Saman Khazaei, Srinidhi Parshi, Samiul Alam, Md Rafiul Amin, Rose T Faghih
- Licence stated by PhysioNet: Open Data Commons Attribution License v1.0 (ODC-By-1.0)
- Associated paper: doi:10.3389/fnins.2024.1406814

## Ethics

- "The experimental procedures in this study were approved by the institutional review board at the University of Houston, TX, USA (STUDY00002013)." (paper, section 2.2)
- "The studies involving humans were approved by Institutional Review Board at the University of Houston, TX, USA. The studies were conducted in accordance with the local legislation and institutional requirements. The participants provided their written informed consent to participate in this study." (paper, Ethics statement)

## Conversion notes

- CSV tables were written to SNIRF as processed HbO and HbT (dataType 99999); values are unchanged.
- Acquisition dates are not kept (SNIRF MeasurementDate is the placeholder 1900-01-01).
## SNIRF container notes
- `/nirs/probe/wavelengths` holds `[0, 0]`. The source does not state the wavelengths. The two zeros are a placeholder, not acquisition values; they are present only because some readers (for example `mne.io.read_raw_snirf`) require the field before they open a file of concentrations.
- Optode positions are stored as NaN in the SNIRF probe: the conversion kept only positions stored inside the original recording files, and these carried none (earlier versions of these files held zeros, which are not positions). Positions kept elsewhere in the original release (for example probe or layout files) may still be recovered.
- `mne.io.read_raw_snirf` (MNE-Python 1.13.2) still does not open these files because of their content (a data type or chromophore set the released reader does not accept; see mne-tools/mne-python pull requests 14562 and 14608). h5py or a SNIRF library reads them; they pass the pysnirf2 validator.
