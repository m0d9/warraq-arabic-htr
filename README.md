# Warraq (الورّاق) — Arabic HTR · Evaluation Report

[![model](https://img.shields.io/badge/🤗%20weights-mabdulaziz499%2FWarraq--Arabic--HTR--7B-blue)](https://huggingface.co/mabdulaziz499/Warraq-Arabic-HTR-7B)
[![license](https://img.shields.io/badge/license-Apache--2.0-green)](https://www.apache.org/licenses/LICENSE-2.0)
[![base](https://img.shields.io/badge/base-Fanar--2--Oryx--IVU-teal)](https://huggingface.co/QCRI/Fanar-2-Oryx-IVU)

This repository is the **evaluation record** for the Warraq Arabic
handwritten-text-recognition adapter. Weights, usage and the model card
live on Hugging Face: **https://huggingface.co/mabdulaziz499/Warraq-Arabic-HTR-7B**. There is no training code and there
are no weights here — this page exists so the numbers can be inspected.

## Protocol — one ruler for every model

Every model below saw **the same 1038 images**
(KHATT v1.0 held-out test split), the same prompt, the same greedy decoding
(`do_sample=False`), the same pixel budget and the same text normalization
(NFC, logical order, whitespace-collapsed, **diacritics counted**). All
models run 4-bit quantized. Differences in the table are differences
between models, not between test setups.

Two kinds of entries are compared, and the distinction matters:

- **Warraq** trains on the KHATT training split → its score is
  **in-domain**.
- Every other model is **zero-shot** on KHATT — including strong community
  Arabic-handwriting models that were trained on *other* handwriting data.

So the table answers: *"given this real handwriting, which available model
reads it best today?"*

## Results — all models, ranked

| # | model | CER ↓ | WER ↓ | exact | median line CER | lines ≤5% CER | notes |
|---|---|---|---|---|---|---|---|
| 1 | **Ours — Fanar + LoRA v2 (multi-source)** | 3.86% | 16.55% | 29.29% | 1.85% | 77.8% | KHATT + OnlineKhatt + Muharaf + hard-degraded synthetic — built for ANY handwriting |
| 2 | **Ours — Fanar-2-Oryx-IVU + LoRA** | 4.11% | 15.96% | 31.70% | 1.85% | 79.2% | fine-tuned on KHATT train (in-domain) |
| 3 | Arabic-English-handwritten-OCR-v3 | 5.86% | 18.30% | 28.81% | 2.74% | 69.1% | community Arabic/English handwriting model |
| 4 | Arabic-handwritten-OCR-4bit-Qwen2.5-VL-3B-v3 | 5.96% | 18.88% | 28.90% | 2.43% | 70.5% | community model, trained on Muharaf — never saw KHATT |
| 5 | **Ours — Qwen2.5-VL-3B + LoRA** | 6.12% | 18.43% | 29.29% | 2.10% | 74.1% | fine-tuned on KHATT train (in-domain) |
| 6 | Qwen2.5-VL-7B-Instruct | 50.85% | 82.56% | 0.10% | 43.80% | 0.5% | general-purpose VLM |
| 7 | Fanar-2-Oryx-IVU (base, zero-shot) | 50.98% | 82.58% | 0.10% | 44.16% | 0.5% | our base model, before fine-tuning |
| 8 | Qwen2.5-VL-3B-Instruct | 73.35% | 93.92% | 0.10% | 70.80% | 0.1% | general-purpose VLM |
| 9 | Qari-OCR-v0.3 (Arabic OCR) | 235.55% | 126.10% | 0.00% | 239.88% | 0.0% | Arabic OCR specialist — built for PRINTED text |

Raw per-model numbers: [`benchmark.json`](benchmark.json) ·
compact table: [`results_table.md`](results_table.md)

## Charts

**Ranked accuracy.** Character error rate on the shared test set.

![CER comparison](assets/cer_comparison.png)

**Quality profile.** For each threshold, the share of test lines transcribed
at or below that per-line CER — this is the "how much of my document is
actually usable" view.

![Quality CDF](assets/quality_cdf.png)

**Accuracy vs model size.** Log-scale CER; above the orange line a model's
output contains more errors than characters.

![Size vs CER](assets/size_vs_cer.png)

**Three metrics side by side.**

![Grouped metrics](assets/metrics_grouped.png)

## Reading the numbers honestly

- CER counts diacritics: a missing *shadda* is an error. Diacritic-
  insensitive numbers are systematically lower for all models.
- The >100% CER entry is real, not a bug: a printed-text OCR model
  hallucinates more characters than the reference contains when shown
  cursive handwriting.
- Cross-session GPU nondeterminism moves 4-bit results by roughly ±0.3pp;
  every number in this table was measured under the same conditions, so
  rankings and margins are meaningful even where absolute digits wobble.

## Beyond the benchmark

The benchmark is line-level KHATT. Field behavior on phone photos
(multi-line splitting, cheque amounts with grammar-constrained decoding,
robustness to rulings/watermarks/low resolution) is demonstrated with real
transcripts on the [model card](https://huggingface.co/mabdulaziz499/Warraq-Arabic-HTR-7B).

*Every number on this page was produced by a single benchmarking harness
under the protocol above; the page is regenerated from `benchmark.json`,
never edited by hand.*
