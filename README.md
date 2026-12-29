# 5aksara-note

Research notes from a project to build one small OCR model for five Indonesian scripts:
Sundanese, Javanese, Balinese, Lontara, and Batak.

| Day | Date | Topic | Main result | Report |
|---|---|---|---|---|
| 1 | 28 Dec 2026 | Sundanese text-line baseline | 3.93% CER on 432 real scanned lines | [PDF](day-01/report.pdf) · [LaTeX](day-01/report.tex) |
| 2 | 29 Dec 2026 | Five-script data and start of joint training | 1,000,000 synthetic lines; joint training in progress, no accuracy yet | [PDF](day-02/report.pdf) · [LaTeX](day-02/report.tex) |
| 3 | 30 Dec 2026 | Joint training, fine-tuning, and first test results | 4.80% mean normalised CER (5.67% raw) on 1,666 real lines; Batak still above the 10% target | [PDF](day-03/report.pdf) · [LaTeX](day-03/report.tex) |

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
- `fonts/`: Noto Sans Sundanese, under the [SIL Open Font License](fonts/OFL.txt)

Images and transcriptions from [NusaAksara](https://huggingface.co/datasets/NusaAksara/NusaAksara) are not
included because the dataset has a non-commercial licence.

## License

© 2026 Ditya Athallah. The report, figures, and aggregate results are licensed under
[CC BY 4.0](LICENSE): you may share and adapt them if you give credit.

The font in `fonts/` is not covered by this license. It remains under the
[SIL Open Font License](fonts/OFL.txt).
