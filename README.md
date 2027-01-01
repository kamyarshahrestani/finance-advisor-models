# Finance Advisor — On-Device GGUF Models

**Improved using Qwen.** For non-commercial use only, see [License](#license).

Quantized GGUF model weights for the offline-first multilingual Finance Advisor mobile app (`llama.cpp` / Android Kotlin).

- **Model:** `Qwen 2.5 3B` LoRA fine-tuned **100% on synthetic household data** (zero personal or real-user data).
- **Quantization:** `Q6_K` (`2.36 GiB` / `2,538,158,624` bytes)
- **Verified Benchmark:** `27 / 30` (90%) on the 30-question multilingual Brain Exam (EN / DE / FA) with `30 / 30` zero hallucinated figures (`ctx=8192`, `q8_0/q8_0` KV cache).
- **License:** [Qwen Research License](LICENSE), non-commercial use only.

## Download

Because GitHub Releases cap individual assets at 2 GiB, `qwen25_3b_finance_Q6_K.gguf` is published in the `v0.8-q6k` release as two parts plus `manifest.json`:

- **In the Android APK:** Open the **Engine** tab and tap **Download** (pre-configured to fetch `manifest.json`, stream both parts, and verify SHA-256 automatically).
- **Manual CLI reassembly:**
  ```bash
  cat qwen25_3b_finance_Q6_K.gguf.part00 qwen25_3b_finance_Q6_K.gguf.part01 > qwen25_3b_finance_Q6_K.gguf
  ```

## License

These weights are a modified version of [`Qwen/Qwen2.5-3B-Instruct`](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct), which is licensed under the [Qwen Research License Agreement](LICENSE). The same license applies to this repository and to the release files:

- Use is allowed for **non-commercial purposes only** (research or evaluation). For commercial use, ask Alibaba Cloud for a license.
- If you pass the weights on, include [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE).

[`NOTICE`](NOTICE) lists what was changed compared to the original model.

**Correction:** Until January 2027 this README said that the base model was Apache-2.0 and that these weights were MIT. That was wrong.
