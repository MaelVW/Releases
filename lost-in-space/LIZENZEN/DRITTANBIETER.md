# Fremde Teile in Lost in Space

Das Spiel selbst (Code, Mechs, Schiffe, Texturen aus eigenen Skripten) ist ein Werk von Xiruprojekts. Erstellt mit Unity.
Diese Teile kommen von anderen und werden mit ihrer Lizenz weitergegeben:

## Im Spiel

| Teil | Lizenz | Quelle |
|---|---|---|
| Unity-Laufzeit | Unity-Bedingungen | https://unity.com/legal |
| Schrift Cascadia Mono | SIL OFL 1.1, `CascadiaMono-LICENSE.txt` | https://github.com/microsoft/cascadia-code |
| Texturen von ambientCG | CC0 | https://ambientcg.com |

## Zusatz «KI-Engine» (`engines/llama.cpp/`)

| Teil | Lizenz | Quelle |
|---|---|---|
| llama.cpp / ggml, Version b11960 (CUDA) | MIT, `llama.cpp-MIT.txt` | https://github.com/ggml-org/llama.cpp/releases/tag/b11960 |
| LLVM OpenMP (`libomp.dll`) | Apache 2.0 mit LLVM-Ausnahme, `LLVM-OpenMP.txt` | https://github.com/llvm/llvm-project |
| NVIDIA CUDA-Laufzeit (`cudart64_13.dll`, `cublas64_13.dll`, `cublasLt64_13.dll`) | NVIDIA CUDA Toolkit EULA, verteilbare Dateien nach Anhang A | https://docs.nvidia.com/cuda/eula/ |

## Zusätze «Sprachmodell» (`models/*.gguf`)

| Teil | Lizenz | Quelle |
|---|---|---|
| Qwen3 0.6B und Qwen3 1.7B von Alibaba Cloud (Qwen Team), nach GGUF Q8_0 umgewandelt | Apache 2.0, `Qwen3-Apache-2.0.txt` | https://huggingface.co/Qwen/Qwen3-0.6B, https://huggingface.co/Qwen/Qwen3-1.7B |

## Zusatz «Bordstimme» (`engines/piper/`, `models/voice/`)

| Teil | Lizenz | Quelle |
|---|---|---|
| Piper 2023.11.14-2 | MIT, `piper-MIT.txt` | https://github.com/rhasspy/piper |
| piper-phonemize (mit libtashkeel-Modell) | MIT, `piper-phonemize-MIT.txt` | https://github.com/rhasspy/piper-phonemize |
| espeak-ng (`espeak-ng.dll`, `espeak-ng-data/`) | GPL-3.0, `espeak-ng-GPL-3.0.txt` | Quellcode: https://github.com/rhasspy/espeak-ng (Stand, den piper-phonemize benutzt), Original: https://github.com/espeak-ng/espeak-ng |
| onnxruntime | MIT, `onnxruntime-MIT.txt` | https://github.com/microsoft/onnxruntime |
| Stimme de_DE-thorsten-medium (Thorsten Müller) | CC0 | https://huggingface.co/rhasspy/piper-voices/tree/main/de/de_DE/thorsten/medium |
| Stimme en_US-norman-medium | gemeinfrei (LibriVox) | https://huggingface.co/rhasspy/piper-voices/tree/main/en/en_US/norman/medium |
| Stimme en_GB-cori-high | gemeinfrei (LibriVox) | https://huggingface.co/rhasspy/piper-voices/tree/main/en/en_GB/cori/high |

In `de_DE-thorsten-medium.onnx.json` sind fünf mehrzeichige Einträge aus `phoneme_id_map` entfernt, damit diese Piper-Version die Stimme lädt. Sonst sind alle Dateien unverändert.
