# OfflinePocketAI model/runtime attribution

This release packages only model/runtime files used by the current 0.7.0-dev
Android source line. Confirm all applicable licences and redistribution rights
before public distribution.

## Moonshine Medium Streaming (live ASR)
- Official asset mirror: https://huggingface.co/moonshine-ai/moonshine-voice-assets
- Asset path: model/medium-streaming-en/quantized_26_08_21
- Pinned repository revision: e318117203f245fda2ca0142db6b8c057d86671c
- Upstream project: https://github.com/moonshine-ai/moonshine
- The model mirror reports MIT; Moonshine LICENSE is attached to the GitHub Release.
- Files are SHA-256 checked against the model card mirror values.
- Architecture 5, English Medium Streaming; live captions are produced while recording.

## Parakeet TDT v2 INT8 (optional offline ASR)
- Source release: https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-nemo-parakeet-tdt-0.6b-v2-int8.tar.bz2
- Base model: https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2 (CC-BY-4.0)
- sherpa-onnx converted model reference:
  https://huggingface.co/csukuangfj/sherpa-onnx-nemo-parakeet-tdt-0.6b-v2-int8 (CC-BY-4.0)
- The CC-BY-4.0 legal text is included in the Parakeet ZIP and as a release asset.
- Contains encoder, decoder, joiner and tokens.

## MiniCPM5-2B INT4 LiteRT-LM
- Source: https://huggingface.co/litert-community/MiniCPM5-2B/resolve/ad9c1b589c56dd3f442788ac4271d43983de6fb3/MiniCPM5-2B_int4.litertlm?download=true
- Repository: https://huggingface.co/litert-community/MiniCPM5-2B
- Revision: ad9c1b589c56dd3f442788ac4271d43983de6fb3
- Model repository reports Apache-2.0. Its LICENSE text is attached to the GitHub Release.
- The bundle requires LiteRT-LM 0.18.0+.

## Optional live speaker attribution
- Moonshine community-1 segmentation and embedding models are fetched from the official Moonshine CDN.
- These are separate from the streaming ASR package; live captions do not depend on them.
- Include only when INCLUDE_LIVE_SPEAKER=1; review upstream licence and redistribution terms before publishing.

## Optional speaker diarization
- Segmentation: https://github.com/k2-fsa/sherpa-onnx/releases/download/speaker-segmentation-models/sherpa-onnx-pyannote-segmentation-3-0.tar.bz2
- Embedding: https://github.com/k2-fsa/sherpa-onnx/releases/download/speaker-recongition-models/3dspeaker_speech_eres2net_base_sv_zh-cn_3dspeaker_16k.onnx
- The segmentation archive's included licence file is retained in the speaker package.
- The 3D-Speaker repository is Apache-2.0; its LICENSE is retained beside the embedding model.
- Verify the exact converted embedding model asset's redistribution terms before rehosting.

## Android runtime (not a downloadable model)
- sherpa-onnx v2.0.1 Android API and JNI runtime, patched with an ARM64
  statically linked JNI binary to avoid duplicate ONNX Runtime libraries.
- Source: https://github.com/k2-fsa/sherpa-onnx
- The upstream sherpa-onnx LICENSE is attached to the GitHub Release.
- The AAR is uploaded as a separate developer build asset and is not included
  in the app's model manifest.

## Not distributed
Whisper ONNX, Zipformer streaming, GGUF/llama.cpp and ExecuTorch/PTE are not implemented in this source line.
