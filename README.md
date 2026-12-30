# Speech models

Copies of two open models, for on-device use. Nothing else is here. The files are in [Releases](../../releases). A published version is never replaced: a change gets a new version.

## Parakeet TDT 0.6B v2 (`v1`)

English speech recognition by NVIDIA.

- Model: [nvidia/parakeet-tdt-0.6b-v2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2), © NVIDIA, licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/).
- Converted to ONNX int8 by the [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) project ([source files](https://huggingface.co/csukuangfj/sherpa-onnx-nemo-parakeet-tdt-0.6b-v2-int8/tree/84b478d541cdbf0c296a7ab5f1e20a6f8f998114)).
- Changes here: only packed again (`tar.gz`), without the sample recording. The files themselves are unchanged; see `SHA256SUMS`.

## VoxLingua107 ECAPA-TDNN (`voxlingua-v1`)

Tells which of 107 languages is spoken.

- Model: [speechbrain/lang-id-voxlingua107-ecapa](https://huggingface.co/speechbrain/lang-id-voxlingua107-ecapa) by SpeechBrain, trained on VoxLingua107 (TalTech), licensed under [Apache-2.0](LICENSE-voxlingua.txt).
- Converted to ONNX int8 by [jiangzhuo9357](https://huggingface.co/jiangzhuo9357/lang-id-voxlingua107-ecapa-onnx-int8/tree/5088cde9e2fe60759b69ab506a83e78e0f0dacf3), under the same licence.
- Changes here: none. The file is unchanged; see `SHA256SUMS-voxlingua`.
