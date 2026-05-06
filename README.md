# BhashaBridge — Model Packs

This repository hosts the downloadable ML model artefacts ("language packs") for the [BhashaBridge](https://github.com/thelearnq/BhashaBridge) Android app — a fully offline voice-to-voice translator across 13 languages (12 Indic + English).

The app's source lives at the link above. **This repo only holds binary artefacts** (`.tar.gz` packs + an `index.json` manifest) served via GitHub Releases.

## Why a separate repo?

Model artefacts are 200-400 MB each. Keeping them out of the source repo keeps clone times sane, lets the source repo stay manageable, and decouples the publish cadence (artefacts can be re-quantised independently of code releases).

## Layout

Each release tag (e.g. `manifest-v1`) carries:

| File | Purpose |
|---|---|
| `index.json` | Conformant to [`RemoteManifest`](https://github.com/thelearnq/BhashaBridge/blob/main/android_project_stub/app/src/main/java/com/bhashabridge/app/data/model/RemoteManifest.kt) — the running app fetches this first, then downloads only the packs the user requests |
| `nmt_en_indic.tar.gz` | IndicTrans2 distilled 200M, English → 22 Indic languages |
| `nmt_indic_en.tar.gz` | IndicTrans2 distilled 200M, 22 Indic → English |
| `nmt_indic_indic.tar.gz` | IndicTrans2 distilled 320M, 22 Indic ↔ 22 Indic |

Future releases will add per-language TTS (FastPitch/HiFiGAN or VITS) and possibly per-language IndicConformer STT.

## How packs are produced

Source: HuggingFace AI4Bharat checkpoints + Microsoft ONNX Runtime quantization.

```
HF checkpoint
   ↓ torch.onnx.export
ONNX FP32 (~800 MB)
   ↓ onnxruntime.quantization.quantize_dynamic (MatMul + Gemm + Gather)
ONNX INT8 (~200 MB)
   ↓ onnxruntime.tools.convert_onnx_models_to_ort --optimization_style Fixed
ORT mobile (~200 MB)
```

Conversion script (BSD-style reproducible):
[`scripts/convert_nmt_manual.py`](https://github.com/thelearnq/BhashaBridge/blob/main/scripts/convert_nmt_manual.py)

Manifest generation + release packaging:
[`scripts/generate_index_json.py`](https://github.com/thelearnq/BhashaBridge/blob/main/scripts/generate_index_json.py)

## Integrity

Every artefact's SHA-256 is recorded in `index.json`. The Android client streams the download through a `DigestInputStream`, aborts on mismatch, and never extracts a corrupted pack.

The manifest itself is **not yet signed** — see [BhashaBridge#80](https://github.com/thelearnq/BhashaBridge/issues/80) for the Ed25519 signing plan landing pre-Play-Store-launch.

## Licenses

| Artefact | License |
|---|---|
| BhashaBridge source code | Apache 2.0 |
| IndicTrans2 weights (AI4Bharat) | Apache 2.0 — verify per release at [AI4Bharat HF](https://huggingface.co/ai4bharat) |
| openai/whisper-base (used in the source repo's bundled STT, not here) | MIT |

## Reporting issues

File issues against the **source repo** at https://github.com/thelearnq/BhashaBridge/issues. This repo's issues are kept disabled to keep the conversation in one place.
