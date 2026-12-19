# quickshot-models

Model files that the QuickShot screen-capture app downloads on demand. The app checks every file against a pinned SHA-256 before using it.

## Cohere Transcribe 2 Nano — ONNX (speech-to-text, "fast model")

Release tag: `cohere-transcribe-2-nano-onnx-v1`

| File | Size | What it is |
|---|---|---|
| `encoder.qd.onnx` | 754 MB | Encoder, ONNX export, dynamic int8 on part of the MatMul weights |
| `decoder.pc8.onnx` | 143 MB | Decoder, ONNX export, dynamic int8 (per-channel) on MatMul/Gemm |
| `tokenizer.json`, `tokenizer_config.json`, `special_tokens_map.json` | | Tokenizer, unchanged from the original |
| `config.json`, `processor_config.json`, `generation_config.json` | | Model and feature-extractor settings, unchanged from the original |

SHA-256 of every file: [`SHA256SUMS`](SHA256SUMS).

### Origin and license

- Original model: [CohereLabs/cohere-transcribe-2.0-nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano), revision `d99838e261282b5198596c33d7a106ca66230ff0`, © Cohere, licensed under the Apache License 2.0.
- Changes made here: exported from the original PyTorch weights to ONNX and quantized with ONNX Runtime `quantize_dynamic` (int8 weights). No retraining. The tokenizer and configuration files are copied unchanged.
- These files are distributed under the same Apache License 2.0 — see [`LICENSE`](LICENSE). This repository is not affiliated with or endorsed by Cohere.

### Measured (same PC, 40 Korean / English FLEURS sentences)

| | Korean CER | English WER |
|---|---|---|
| This ONNX (int8) | 3.08 % | 5.17 % |
| Original fp32 (transformers) | 3.08 % | — |