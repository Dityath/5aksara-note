# 5aksara-note

Research notes from a project to build one small OCR model for five Indonesian scripts:
Sundanese, Javanese, Balinese, Lontara, and Batak.

| Day | Date | Topic | Main result | Report |
|---|---|---|---|---|
| 1 | 28 Dec 2026 | Sundanese text-line baseline | 3.93% CER on 432 real scanned lines | [PDF](day-01/report.pdf) · [LaTeX](day-01/report.tex) |
| 2 | 29 Dec 2026 | Five-script data and start of joint training | 1,000,000 synthetic lines; joint training in progress, no accuracy yet | [PDF](day-02/report.pdf) · [LaTeX](day-02/report.tex) |
| 3 | 30 Dec 2026 | Joint training, fine-tuning, and first test results | 4.80% mean normalised CER (5.67% raw) on 1,666 real lines; Batak still above the 10% target | [PDF](day-03/report.pdf) · [LaTeX](day-03/report.tex) |
| 4 | 30 Dec 2026 | Historical print corpora, silver labels, constrained CTC, and ONNX release | `5aksara-v0.1` & `v0.2` published as ONNX (7.8–20.9 MB, ~90 ms/line CPU); unseen Makassar/Bugis pilot 0.29%/0.47%, Batak van der Tuuk 1.33%, Lontara val 4.86% | [PDF](day-04/report.pdf) · [LaTeX](day-04/report.tex) |
| 5 | 1 Jan 2027 | New print sources, a 64-pixel model family, and corrections to Day 4 | `v0.2.6` is clearly better than `v0.2` on four printed-book benchmarks, but not on NusaAksara; `v0.3` Tiny and Small do not clearly beat it; Base still training | [PDF](day-05/report.pdf) · [LaTeX](day-05/report.tex) |

> **Correction to Day 4 (1 Jan 2027).** The Batak van der Tuuk result for `v0.2` (1.33%) was measured on images
> compressed by a metadata error. At the correct width it is **1.67%**. Its lines also came mostly from pages that
> supplied training lines, so it is not an unseen-page result. See Section 6 of the [Day 5 report](day-05/report.pdf).

Public ONNX model weights (`v0.1`, `v0.2`, and `v0.2.6`, `CC BY-NC-SA 4.0`): [huggingface.co/Dityath/5aksara](https://huggingface.co/Dityath/5aksara).

These are working notes, not peer-reviewed papers. Please read the limitations section of each report
before citing a number.

## Build

Install [Tectonic](https://tectonic-typesetting.github.io), then run:

```bash
cd day-01
tectonic report.tex
```

## Contents

- `day-01/data/`: aggregate results used in the report (training curves, per-page scores, summary)
- `day-01/figures/`: synthetic text lines generated for this project
- `day-02/data/`: dataset statistics and hardware speed-test results
- `day-02/figures/`: synthetic text lines in all five scripts
- `day-03/data/`: training curves, validation comparison, and test results
- `day-04/data/`: `v0.2` iteration progression, constrained CTC decoding, unseen book pilots, and ONNX CPU benchmarks
- `day-05/data/`: new sources, 16 benchmarks, training curves, paired intervals, and the frame and width checks
- `fonts/`: Noto Sans Sundanese, under the [SIL Open Font License](fonts/OFL.txt)

Images and transcriptions from [NusaAksara](https://huggingface.co/datasets/NusaAksara/NusaAksara) are not
included because the dataset has a non-commercial licence.

## License

© 2026 Ditya Athallah. The report, figures, and aggregate results are licensed under
[CC BY 4.0](LICENSE): you may share and adapt them if you give credit.

The font in `fonts/` is not covered by this license. It remains under the
[SIL Open Font License](fonts/OFL.txt).
