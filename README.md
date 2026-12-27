# Speech model

A copy of the English speech recognition model **Parakeet TDT 0.6B v2** by NVIDIA, for on-device use. Nothing else is here.

- Model: [nvidia/parakeet-tdt-0.6b-v2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2), © NVIDIA, licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/).
- Converted to ONNX int8 by the [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) project ([source files](https://huggingface.co/csukuangfj/sherpa-onnx-nemo-parakeet-tdt-0.6b-v2-int8/tree/84b478d541cdbf0c296a7ab5f1e20a6f8f998114)).
- Changes here: only packed again (`tar.gz`), without the sample recording. The files themselves are unchanged; see `SHA256SUMS`.

The file is in [Releases](../../releases). A published version is never replaced: a change gets a new version.
