# Turbopilot models

Speech models that the Turbopilot dictation app downloads on first start. The files are in the release [models-v1](../../releases/tag/models-v1). `SHA256SUMS` lists the fingerprint of each file; the app checks every download against it.

These are copies of models published by their authors. They are shared here under the authors' licences, unchanged except where noted.

| File | Size | What it does | Licence |
|---|---|---|---|
| `parakeet-ultra-Q8_0.gguf` | 740 MB | English and 24 other European languages | CC BY 4.0 |
| `canary-1b-v2-Q8_0.gguf` | 1.14 GB | Translation between English and Slovenian | CC BY 4.0 |
| `lang-id-voxlingua107-ecapa-F16.gguf` | 45 MB | Detects which language is spoken | Apache 2.0 |
| `rsdo-2.0-sl.gguf` | 151 MB | Slovenian speech recognition | Apache 2.0 |
| `rsdo-pc-3.6-sl-q8_0.gguf` | 144 MB | Slovenian punctuation and capital letters | Apache 2.0 and CC BY-SA 4.0 |

## Credits

**Parakeet Ultra.** Based on NVIDIA Parakeet, NVIDIA Corporation. GGUF file from `handy-computer/parakeet-ultra-gguf` (revision 39eeb55181f0d354fd934f06e92fd8d5037fed8e). Licence: CC BY 4.0, https://creativecommons.org/licenses/by/4.0/

**Canary 1B v2.** NVIDIA Corporation. GGUF file from `handy-computer/canary-1b-v2-gguf` (revision 58d13c2c0102229aad45f7e19a77ddc42b41dd9a). Licence: CC BY 4.0, https://creativecommons.org/licenses/by/4.0/

**VoxLingua107 language detection.** SpeechBrain. GGUF file from `handy-computer/lang-id-voxlingua107-ecapa-gguf` (revision 41cf26039e317c6b8883bf0a61b0785dc663fc26). Licence: Apache 2.0 (`LICENSE-Apache-2.0.txt`).

**RSDO-DS2-ASR-E2E 2.0.** Iztok Lebar Bajec, Marko Bajec, Žan Bajec and Mitja Rizvič, Faculty of Computer and Information Science, University of Ljubljana, RSDO project (Development of Slovene in a Digital Environment). Source: CLARIN.SI, http://hdl.handle.net/11356/1737. Licence: Apache 2.0 (`LICENSE-Apache-2.0.txt`). Changes: converted from NeMo to GGUF and weights stored with 8-bit quantisation.

**RSDO-DS2-P&C 3.6.** Iztok Lebar Bajec, Marko Bajec, Žan Bajec and Mitja Rizvič, Faculty of Computer and Information Science, University of Ljubljana, 2022. Source: CLARIN.SI, http://hdl.handle.net/11356/1735. Licence: Apache 2.0 (`LICENSE-Apache-2.0.txt`). Based on SloBERTa 2.0 by Matej Ulčar and Marko Robnik-Šikonja, http://hdl.handle.net/11356/1397, licence CC BY-SA 4.0 (`LICENSE-CC-BY-SA-4.0.txt`). This converted file is also offered under CC BY-SA 4.0. Changes: converted from NeMo to GGUF and weights stored with 8-bit quantisation.
