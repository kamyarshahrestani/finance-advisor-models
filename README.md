# Finance Advisor — On-Device GGUF Models

Open-source quantized GGUF model weights for the offline-first multilingual Finance Advisor mobile app (`llama.cpp` / Android Kotlin).

- **Model:** `Qwen 2.5 3B` LoRA fine-tuned **100% on synthetic household data** (zero personal or real-user data).
- **Quantization:** `Q6_K` (`2.36 GiB` / `2,538,158,624` bytes)
- **Verified Benchmark:** `27 / 30` (90%) on the 30-question multilingual Brain Exam (EN / DE / FA) with `30 / 30` zero hallucinated figures (`ctx=8192`, `q8_0/q8_0` KV cache).
- **License:** MIT (this repository & fine-tuned release artifacts). Base weights originate from `Qwen/Qwen2.5-3B-Instruct` (Apache-2.0).

## Download

Because GitHub Releases cap individual assets at 2 GiB, `qwen25_3b_finance_Q6_K.gguf` is published in the `v0.8-q6k` release as two parts plus `manifest.json`:

- **In the Android APK:** Open the **Engine** tab and tap **Download** (pre-configured to fetch `manifest.json`, stream both parts, and verify SHA-256 automatically).
- **Manual CLI reassembly:**
  ```bash
  cat qwen25_3b_finance_Q6_K.gguf.part00 qwen25_3b_finance_Q6_K.gguf.part01 > qwen25_3b_finance_Q6_K.gguf
  ```
