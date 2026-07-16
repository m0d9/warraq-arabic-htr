| # | Model | Params | CER ↓ | WER ↓ | Exact ↑ | Lines ≤5% CER | Notes |
|---|-------|--------|-------|-------|---------|---------------|-------|
| 1 | **Ours — Fanar + LoRA v2 (multi-source)** | 8.29B | **3.86%** | 16.55% | 29.3% | 77.8% | KHATT + OnlineKhatt + Muharaf + hard-degraded synthetic — built for ANY handwriting |
| 2 | **Ours — Fanar-2-Oryx-IVU + LoRA** | 8.29B | **4.11%** | 15.96% | 31.7% | 79.2% | fine-tuned on KHATT train (in-domain) |
| 3 | Arabic-English-handwritten-OCR-v3 | 3.75B | **5.86%** | 18.30% | 28.8% | 69.1% | community Arabic/English handwriting model |
| 4 | Arabic-handwritten-OCR-4bit-Qwen2.5-VL-3B-v3 | 3.75B | **5.96%** | 18.88% | 28.9% | 70.5% | community model, trained on Muharaf — never saw KHATT |
| 5 | **Ours — Qwen2.5-VL-3B + LoRA** | 3.75B | **6.12%** | 18.43% | 29.3% | 74.1% | fine-tuned on KHATT train (in-domain) |
| 6 | Qwen2.5-VL-7B-Instruct | 8.29B | **50.85%** | 82.56% | 0.1% | 0.5% | general-purpose VLM |
| 7 | Fanar-2-Oryx-IVU (base, zero-shot) | 8.29B | **50.98%** | 82.58% | 0.1% | 0.5% | our base model, before fine-tuning |
| 8 | Qwen2.5-VL-3B-Instruct | 3.75B | **73.35%** | 93.92% | 0.1% | 0.1% | general-purpose VLM |
| 9 | Qari-OCR-v0.3 (Arabic OCR) | 2.21B | **235.55%** | 126.10% | 0.0% | 0.0% | Arabic OCR specialist — built for PRINTED text |
