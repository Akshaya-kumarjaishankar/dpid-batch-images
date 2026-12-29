# DigitizePID batch images (temporary, for one experiment)

This repository holds **100 cropped drawings from Dataset-P&ID** (the public synthetic P&ID dataset of the
Digitize-PID paper). They are here only so that OpenRouter's Batch API can fetch them by URL during one
experiment of a Master's thesis (Akshaya Kumar Jaishankar, Radboud University / ELLIS, 2026–2027):
repeated graph extraction with a vision–language model (GPT-6.2 Sol) and scoring against the ground truth.

The repository may be made private or deleted after the experiment.

## Source and credit

All drawings come from **Dataset-P&ID**, released for public research use by:

> S. Paliwal, A. Jain, M. Sharma, L. Vig. *Digitize-PID: Automatic Digitization of Piping and
> Instrumentation Diagrams.* TCS Research, 2021. arXiv:2109.03794.

All rights to the drawings remain with the dataset authors. No ASML or other confidential material is included.

## What is in it

| File | What it is |
| --- | --- |
| `images/N_crop.png` | Drawing N of the dataset (`image_2/N.jpg`), cropped to the drawing area: box x 372–5652, y 250–4370 of the original 7168 × 4561 image → 5280 × 4120 px PNG, not resized. Title and notes panel removed. |
| `images.csv` | Drawing number, file, size, MD5 checksum, source image and crop box for every file. |

The 100 drawings were picked at random from drawings 1–499 (Python `random.Random(2026).sample`).
The scripts that made the crops and run the experiment (`prepare_dpid_batch.py`,
`run_dpid_openrouter_batch.py`, `analyze_dpid_batch.py`) are kept in the thesis handover folder.
