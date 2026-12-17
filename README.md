# Evaluating Speech Enhancement on Real-Time MRI Speech

[![Demo](https://img.shields.io/badge/Demo-live-0d7774?style=flat-square)](https://huangchengchou.com/rtmri-speech-enhancement/)
[![Status](https://img.shields.io/badge/JASA-accepted%20Nov%202026-0d7774?style=flat-square)](https://github.com/ag027592/rtmri-speech-enhancement)
[![License](https://img.shields.io/badge/License-MIT%20(code)-green?style=flat-square)](LICENSE)

Interactive project page for:

> Huang-Cheng Chou, Sean Foley, Haley Hsu, Kevin Huang, Szu-Jui Chen, Rong Chao,
> Louis Goldstein, Khalil Iskarous, Dani Byrd, Yu Tsao, Sudarsana Reddy Kadiri,
> John H. L. Hansen, and Shrikanth S. Narayanan,
> **"Navigating Speech Enhancement for Real-Time MRI: A Systematic Assessment of
> Signal Quality, Source Preservation, and Downstream Tasks,"** accepted to
> the *Journal of the Acoustical Society of America* (JASA).

**Live demo:** https://huangchengchou.com/rtmri-speech-enhancement/

## Why this exists

Real-time MRI (rtMRI) speech corpora pair articulatory imaging with
simultaneously recorded audio, but that audio is heavily contaminated by scanner
noise. Modern speech enhancement can raise learned quality scores — and still
alter speaker, phonetic, or time-varying cues that speech scientists care about.

This site lets you **listen and inspect** enhancement side-by-side with
synchronized rtMRI video, transcripts, spectrograms, and acoustic probes, so
"sounds cleaner" is never the only evidence.

## Demo pages

| Page | What it shows |
|---|---|
| [Overview](https://huangchengchou.com/rtmri-speech-enhancement/) | Paper framing and navigation |
| [Post-DSP Audio](https://huangchengchou.com/rtmri-speech-enhancement/dsp-comparison.html) | Released DSP audio vs DENOISER, PASE, REUSE, RT-REUSE across four rtMRI corpora |
| [Raw Audio](https://huangchengchou.com/rtmri-speech-enhancement/raw-rtmri.html) | Enhancement starting from Raw LSS scanner-contaminated audio |
| [TIMIT Acoustic Analysis](https://huangchengchou.com/rtmri-speech-enhancement/timit-analysis.html) | Clean Lab vs additive MRI-noise conditions with speaker-reference, formant, harmonic, and time-varying probes |

## Enhancement systems compared

- **DENOISER** (Meta) — causal Demucs-style denoiser
- **PASE** (Cisco) — generative phonological-anchored enhancement
- **REUSE** (NVIDIA) — bidirectional universal speech enhancement
- **RT-REUSE** (NVIDIA) — causal / real-time RE-USE (`Exit_layer=12`, `look_ahead_frames=2` in the manuscript)

Links to the upstream model cards / codebases are in the manuscript; this
repository does **not** redistribute third-party model weights.

## Repository contents

```
rtmri-speech-enhancement/
├── index.html              # overview
├── dsp-comparison.html     # Post-DSP listening page
├── raw-rtmri.html          # Raw-input listening page
├── timit-analysis.html     # acoustic-analysis page
├── demo_media/             # illustrative audio/video excerpts
├── README.md
├── CITATION.cff
└── LICENSE
```

This Phase-1 release is the **interactive demo only**. Evaluation scripts,
full enhanced-audio archives, and reproducibility manifests will be added as
they are ready for release.

## Local preview

No build step:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080/`.

## Data and licensing notes

- **Website code / HTML** in this repository: MIT License.
- **Demo media** are short illustrative excerpts derived from public USC rtMRI
  corpora (USC-TIMIT, USC 75-Speaker, USC-EMO-MRI, USC Long-form Single-Speaker).
  They remain subject to the original corpus licenses and access terms; do not
  treat this demo as a redistribution of the full corpora.
- An unreleased child-speech corpus used in parts of the manuscript is **not**
  included here.

## Citation

Please cite the paper (preprint: [arXiv:2608.16125](https://arxiv.org/abs/2608.16125)):

```bibtex
@misc{chou2026rtmri,
  title        = {Navigating Speech Enhancement for Real-Time {MRI}: A Systematic Assessment of Signal Quality, Source Preservation, and Downstream Tasks},
  author       = {Chou, Huang-Cheng and Foley, Sean and Hsu, Haley and Huang, Kevin and Chen, Szu-Jui and Chao, Rong and Goldstein, Louis and Iskarous, Khalil and Byrd, Dani and Tsao, Yu and Kadiri, Sudarsana Reddy and Hansen, John H. L. and Narayanan, Shrikanth S.},
  year         = {2026},
  note         = {Accepted to the Journal of the Acoustical Society of America},
  eprint       = {2608.16125},
  archivePrefix = {arXiv},
  url          = {https://arxiv.org/abs/2608.16125}
}
```

## Contact

[Huang-Cheng Chou](https://huangchengchou.com) · USC SAIL ·
[ag027592](https://github.com/ag027592)
