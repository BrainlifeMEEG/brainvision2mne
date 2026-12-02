<h1 align="center">Convert BrainVision EEG to MNE Raw Data</h1>

<p align="center">
  Converts a BrainVision EEG recording to MNE-Python raw FIF format with mne.io.read_raw_brainvision, with a QC report.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.636"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.636-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Converts a BrainVision EEG recording to MNE-Python raw FIF format with mne.io.read_raw_brainvision, with a QC report.**

Reads the BrainVision header (`.vhdr`) given by the `vhdr` config key with `mne.io.read_raw_brainvision`, saves the recording as `raw.fif`, builds an HTML report (`mne.Report`) with a raw data summary and the channel information, and writes a `product.json` summary of the recording (channel types, sampling frequency, duration, digitized points, filters, projectors). Use it as the import step for BrainVision EEG data before MNE-based processing. It needs the `.vhdr` header together with the `.eeg` data and `.vmrk` marker files it references.

| | |
|---|---|
| **Inputs** | `neuro/eeg/brainvision` |
| **Outputs** | `neuro/meeg/mne/raw` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 8 CPUs · 0.17 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.636](https://doi.org/10.25663/brainlife.app.636) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `vhdr` | `neuro/eeg/brainvision` | yes | BrainVision header (`.vhdr`) file of the recording to convert. MNE reads the `.eeg` data and `.vmrk` marker files referenced by the header from the same folder. The datatype's other files (`eeg`, `vmrk`, `channels`, `electrodes`, `coordsystem`, `events`, `events_json`) are not read by the code as config keys. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/raw` | Converted data (`raw.fif`). |
| `out_report` | `report/html` | HTML QC report (`report.html`) with a raw data summary and the channel information. |

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.636](https://doi.org/10.25663/brainlife.app.636), choose a `neuro/eeg/brainvision` dataset from your project as the `vhdr` input and press **Execute**. The converted data are saved to your project as `neuro/meeg/mne/raw` (`out_dir/raw.fif`); the HTML report is written to `out_report/report.html`.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/) (the App runs in `brainlifemeeg/mne:1.12.1`).

1. Clone this repository with its submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/brainvision2mne.git
   cd brainvision2mne
   ```

2. Create `config.json` with the path to the BrainVision header (the matching `.eeg` and `.vmrk` files must sit next to it):

   ```json
   {
       "vhdr": "/path/to/sub-01_task-example_eeg.vhdr"
   }
   ```

3. Run the App:

   ```bash
   ./main
   ```

## Configuration Parameters

The App has no processing parameters; its only config key is the input file.

| key | type | default | description |
|---|---|---|---|
| `vhdr` | string | required | Path to the BrainVision header (`.vhdr`) file, passed to `mne.io.read_raw_brainvision`. |

## Local Testing

With MNE-Python and matplotlib available in your Python environment, create `config.json` as above, then run from the app directory:

```bash
python3 main.py
```

## Technical Details

- Execution: Singularity container with the `brainlifemeeg/mne:1.12.1` Docker image
- Format conversion: BrainVision to MNE `.fif` via `mne.io.read_raw_brainvision`, with MNE's default arguments
- Report generation: `mne.Report` with the raw data summary (`report.add_raw`) and the text of `raw.info`
- `product.json`: a conversion message plus a summary of the recording from `add_raw_info_to_product`

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Convert BrainVision EEG to MNE Raw Data. brainlife.io App. [doi:10.25663/brainlife.app.636](https://doi.org/10.25663/brainlife.app.636)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Guiomar Niso (https://github.com/guiomar)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
