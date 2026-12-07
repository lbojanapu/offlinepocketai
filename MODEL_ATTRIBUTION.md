# OfflinePocketAI model/runtime attribution

This release packages only model/runtime files used by the current 0.7.0-dev
Android source line. Confirm all applicable licences and redistribution rights
before public distribution.

## Parakeet TDT v2 INT8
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
Whisper ONNX, Zipformer streaming, GGUF/llama.cpp, ExecuTorch/PTE and legacy
Moonshine live model assets are not active downloadable model dependencies
in this source line.
