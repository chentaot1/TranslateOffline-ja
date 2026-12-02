<div align="center">

# ⚡ TranslateOffline-ja

**100% Offline, Zero-Network Japanese Manga & Screen Translator for Android.**  
Real-time speech bubble detection, ultra-fast single-pass Japanese OCR (`36.7 ms` / crop on CPU), and on-device neural translation — with zero internet permissions.

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Android%2012%2B%20(API%2031%2B)-3DDC84?logo=android&logoColor=white)](https://developer.android.com)
[![Architecture](https://img.shields.io/badge/Architecture-ARM64--v8a-E4572E)](https://en.wikipedia.org/wiki/AArch64)
[![Zero Permissions](https://img.shields.io/badge/android.permission.INTERNET-0%20(Offline)-brightgreen.svg)](#privacy--zero-network-guarantee)
[![Release](https://img.shields.io/badge/Download-v1.0.0%20APK-orange.svg)](https://github.com/chentaot1/TranslateOffline-ja/releases/latest)

</div>

---

## 🌟 Why TranslateOffline-ja?

Most translation tools for Android rely on cloud servers (requiring \$5–\$15/month subscriptions or API keys), send your private screen captures over the wire, fail completely on flights and subways, or bottleneck on multi-step OCR and 12–18 second local LLMs.

**TranslateOffline-ja** runs entirely on your phone's CPU with bundled ONNX models:

* **🔒 Zero Network Permissions (`INTERNET = 0`):** The app manifest does not request internet access. It is physically impossible for the app to send data anywhere. Works completely offline on flights, subways, or off-grid.
* **⚡ Ultra-Fast Single-Pass Manga OCR (`36.7 ms` median / crop on CPU):** Ships dual Japanese OCR engines with an instant toggle — a 29.9 MB non-autoregressive model (`NAR`) that decodes all 65 character slots in one forward pass (`36.7 ms` at 160 patches, `102.7 ms` at max 324 patches on PC CPU ONNX) alongside an autoregressive (`AR`) engine (`96.01%+` EM on `JMangaBench_Read`) for stylized text and handwriting.
* **📖 Built for Raw Manga & Screens:**
  * **Vertical & Horizontal Japanese OCR:** Handles vertical comic text, furigana, handwritten margin notes, and stylized lettering.
  * **Full Dialogue & Commentary Coverage:** Combines YOLO26 speech-balloon detection with PP-OCRv6 DBNet scene detection for unenclosed captions and side notes.
  * **Sound Effect (SFX) Filtering:** Built-in SFX classifier identifies sound effects and translates matched entries with translucent typography over artwork.
  * **Recursive Gutter Reading Order:** Decomposes manga panels right-to-left and top-to-bottom directly from drawn page gutters.
  * **Bundled Offline Translation:** Translates extracted dialogue completely offline via the quantized **Fumeto 350M int8** encoder-decoder (`ModernBERT-ja` encoder + 4-layer decoder).
* **🖤 Contrast-Matched & AMOLED-Ready Overlays:** Samples bubble interiors (`PageColors`) with WCAG relative luminance contrast switching and clean typography.
* **📱 Works Over Any Screen:** Floating overlay UI works over manga readers, web browsers, visual novels, e-readers, or image viewers (Chrome, Mihon, Tachiyomi, Shonen Jump, Kindle, etc.).

---

## 🎯 Product Strategy & Core Problem

> 📖 **Deep-Dive Available:** Read the [**Product Case Study & Technical Evaluations**](docs/PRODUCT_CASE_STUDY.md) for user personas, hardware trade-offs, layout detector evals, and the v2.0 roadmap.

### The Problem: Why Existing Mobile Manga Translators Break Flow
Reading untranslated Japanese manga on a phone exposes a gap between three competing constraints:

1. **Cloud APIs & Commercial Translators:** While raw LLM tokens are inexpensive, uploading full screen framebuffers over cellular adds network latency, fails on flights and subways, leaks sensitive on-screen notifications/tabs to external servers, and pushes either \$5–\$15/month commercial subscriptions or high-friction API-key setups.
2. **Legacy Autoregressive OCR Loops:** Standard ViT-BERT manga OCR models decode one character at a time on CPU (~242–471 ms/page even on desktop RTX 2080 Ti GPU per `JMangaBench_Read`, and much slower sequentially across 8–10 bubbles on mobile CPU).
3. **Our OCR-First Solution:** Replaces token-by-token OCR bottlenecks for live reading with a **single-pass non-autoregressive OCR (`NAR`)** paired with **YOLO26 (`284 ms`) + DBNet (`179 ms`)** detection, while keeping high-accuracy **autoregressive (`AR`) OCR** one tap away on the floating overlay. Translation runs completely locally via **Fumeto 350M int8** *(end-to-end on-device translation benchmarks will be added after S24 Ultra profiling)*.

### Target Users & Personas
* **Primary: "The Manga Power Reader"** — Reads raw manga across Mihon, Shonen Jump+, and web viewers during daily subway/flight commutes. Values fast recognition, accurate right-to-left panel ordering, and zero internet dependency.
* **Secondary: "The Privacy Advocate"** — Refuses screen-capture tools that hold `INTERNET` permissions or transmit display buffers externally.

---

## 📊 Evaluations & Measured Benchmarks

All latency measurements below were run directly on CPU with ONNX Runtime using the exact bundled `.onnx` weights in this release; end-to-end S24 Ultra translation timings are omitted until measured directly on-device via the upstream Yomu protocol ([Discussion #423](https://github.com/artsaraiva/yomu/issues/423)).

### 1. OCR & Vision Pipeline Latency (PC CPU, ONNX Runtime)

| Pipeline Stage | Bundled Model | Weight Size | Configuration | Median Latency | Min Latency |
| :--- | :--- | ---:| :--- | ---:| ---: |
| **Bubble & Panel Detection** | YOLO26-nano (`manga_panel_detector.onnx`) | 10.1 MB | `1024×1024`, 8 threads | **284.0 ms** | 251.0 ms |
| **Caption & Scene Detection** | DBNet (`text_detection.onnx`) | 9.4 MB | `704×960`, 2 threads | **178.6 ms** | 162.5 ms |
| **Multimodal SFX Classifier** | `sfx-filter-v0.3.onnx` | 16.7 MB | `224×224` + 21 feats, 2 threads | **10.6 ms** | 10.0 ms |
| **Fast OCR (Single-Pass)** | `manga_ocr_nar.onnx` (`NAR`, typical crop) | 29.9 MB | 160 patches, 4 threads | **36.7 ms** | 33.2 ms |
| **Fast OCR (Single-Pass)** | `manga_ocr_nar.onnx` (`NAR`, max crop) | 29.9 MB | 324 patches, 4 threads | **102.7 ms** | 76.4 ms |
| **High-Accuracy OCR** | `manga_ocr_ar` (`AR`, encoder + 12 steps) | 519.3 MB | 324 patches, 4 threads | **510.5 ms** | 491.2 ms |

*Why NAR OCR is so fast:* Instead of running an autoregressive Transformer step for every kanji/kana character, `NarOcrEngine` decodes all 65 output token slots in a single parallel pass — **~5× faster at max 324-patch budget** (`102.7 ms` vs `510.5 ms`) and **`36.7 ms` median on typical 160-patch crops** on PC CPU, at `29.9 MB` instead of `519.3 MB`.

### 2. OCR Accuracy & Desktop Baseline (`JMangaBench_Read v1.3`, 7,789 boxes)
Upstream evaluation metrics reported by the model authors (`muscgab`):

| Model | Role in App | Params | Exact Match (EM ↑) | CER % (↓) | Non-Printed EM ↑ | Benchmark Source |
| :--- | :--- | ---:| ---:| ---:| ---: | :--- |
| **`AR` (`manga-ocr-ar-experimental`)** | Default accuracy mode | 131M | **96.01–96.23%** | **0.73–0.78%** | **92.10–92.63%** | `JMangaBench_Read v1.3` |
| **`NAR` (`manga-ocr-nar-small`)** | One-tap fast mode | 54M | **91.09%** | **1.73%** | **80.81%** | `JMangaBench_Read v1.3` |
| Reference: Original `mangaOCR` | Prior baseline | 111M | 78.25% | 4.84% | 48.17% | `JMangaBench_Read v1.3` |

*Speed context from upstream (`JMangaBench_Read`):* On an RTX 2080 Ti (fp16), `manga-ocr-nar-small` runs at **9.1 ms/crop** (**35.5 ms page p50**, vs **242 ms** for original `mangaOCR`); on Xeon Gold 6148 CPU (ONNX fp32, 8 threads), **75.4 ms/crop p50**.

### 3. Layout Detector Trade-Off Evaluation: YOLO26 vs. Koharu (`RF-DETR Seg 2XL`)
We exported and quantized [`mayocream/koharu-layout-highres`](https://huggingface.co/mayocream/koharu-layout-highres) (46.6M params, 185.5 MB FP32) to test whether a transformer layout detector could replace YOLO26 directly (PC CPU, ONNX Runtime, 8 threads):

| Layout Detector | Size | Median CPU Latency | Observed Behaviour on 3 *Pepper&Carrot* Pages |
| :--- | ---:| ---:| :--- |
| **YOLO26 `1024` FP32 (Shipped)** | **10.1 MB** | **284 ms** | Fast, compact; missed some bottom panels on `E03P01` and merged 1 adjacent pair on `E03P02`. |
| Koharu `384` INT8 (boxes-only, `K=100`) | 40.0 MB | 1,212 ms (**4.3× slower**) | Cleaner panel boundaries & split adjacent balloons using `text` (`0`) + `panel` (`3`), but adds +30 MB & 4× latency. |
| Koharu `480` / `576` INT8 | 40.9 / 42.0 MB | 1,824 / 2,610 ms | Higher latency without enough incremental gain at preview scale. |
| Koharu `1920` Native FP32 | 185.5 MB | >5 min (aborted) | 25,600 DINOv2 tokens; unviable for live mobile reading on CPU. |

---

## 💡 Key Architectural Decisions

### 1. Pivoting from Mobile `llama.cpp` LLMs to Fumeto 350M (`int8` ONNX)
* **Starting Point & Bottleneck:** Early builds inherited upstream Yomu's `llama.cpp` generative LLM stack (`Qwen2.5 1.5B` at ~15 s/page on S23; `Hy-MT2-1.8B` at ~12–18 s/page for ~120 tokens across 8–10 bubbles on mobile CPU due to streaming ~1.13 GB/token from LPDDR5X RAM). Trying mobile Vulkan/OpenCL GPU acceleration made small ($\le 3\text{B}$) models slower and thermally throttled due to per-layer kernel dispatch latency and driver stalls, while progressive bubble streaming caused UI layout/redraw clashes and was reverted.
* **Decision:** Removed the C++/`llama.cpp` translation stack and moved to **Fumeto 350M int8** — a specialized `ModernBERT-ja` 25-layer encoder + 4-layer 16k-vocab decoder running in pure Kotlin + ONNX Runtime with an engine-scoped reusable KV `ByteBuffer` pool (`reusableKvBuffers` in `EncDecEngine.kt`) to eliminate inner-loop allocations.

### 2. Dual-Engine OCR (`NAR` + `AR`) Instead of Single Heavy OCR
* **Trade-Off:** Standard autoregressive OCR scales poorly per character on mobile CPUs, whereas pure lightweight OCR struggles on handwritten/stylized text.
* **Decision:** Bundle both `NarOcrEngine` (`36.7 ms` at 160 patches, single-pass parallel decoding) for instant reading and `ArOcrEngine` (`96%+` EM) behind a single **AR / NAR** button on the floating overlay.

### 3. ARM NEON CPU Execution vs. Mobile GPU (`Adreno 750`)
* **Trade-Off:** For models $\le 3\text{B}$ parameters on mobile Snapdragon GPUs, per-layer Vulkan/OpenCL kernel dispatch latency and driver memory stalls degrade speed and cause thermal throttling.
* **Decision:** Execute all ONNX graphs synchronously on ARM NEON CPU cores.

### 4. Untrusted Touch Security Compliance (`alpha = 0.78f`)
* **Trade-Off:** Android 12+ (API 31+) blocks touches passed through untrusted `TYPE_APPLICATION_OVERLAY` windows whose opacity reaches `0.80f`.
* **Decision:** [`ReadingOverlay.kt`](offline/src/main/java/io/github/ilovephos/translate/ReadingOverlay.kt#L149) fixes overlay window opacity at `alpha = 0.78f`, preserving touch-through scrolling inside any manga app.

### 5. Multimodal SFX Filtering (`SfxFilterEngine`) vs. Dictionary-Only / LLM Passthrough
* **Previous Behavior:** Upstream `TranslationPipeline` had no visual SFX classifier, and `MangaSfxDictionary` only acted as an exact-string lookup shortcut before sending everything else to the LLM. Once DBNet began picking up unenclosed captions and sound effects outside balloons, text-only matching could not distinguish artwork SFX from narrative commentary — either cluttering artwork with opaque MT boxes or wasting translation cycles on untranslatable brush SFX.
* **Decision:** Added [`SfxFilterEngine`](pipeline/src/main/java/com/yomu/pipeline/sfx/SfxFilterEngine.kt) (`sfx-filter-v0.3.onnx`, `16.7 MB`, **10.6 ms** on CPU) combining a `224×224` padded RGB crop with 21 layout/script features (`SFX_THRESHOLD = 0.8672f`). Confirmed SFX bypass the dialogue MT queue (`dialogueOnlyIds`) — dictionary matches render with transparent backgrounds (`0xE6FFFFFF` ink) over artwork, unlisted SFX drop cleanly, and real unenclosed captions proceed to translation.

### 6. Keeping YOLO26 Default Over Trimmed Koharu for v1.0.0
* **Decision:** Ship YOLO26 (`10.1 MB`, `284 ms` on PC CPU) for v1.0.0 speed, and defer Koharu either to an optional high-precision toggle or offline student distillation in v2.0.0.

---

## 🗺️ Product Roadmap & Prioritization (v1.0.0 → v2.0.0)

* **[Shipped in v1.0.0] Air-Gapped Overlay Core:** `INTERNET = 0`, dual `NAR`/`AR` MangaOCR, YOLO26 + DBNet detection, SFX filter, Fumeto 350M int8 translation, contrast-matched overlay.
* **[Planned for v2.0.0] End-to-End S24 Ultra Benchmark:** Complete on-device stage timing & PSS run using upstream Yomu's protocol ([Discussion #423](https://github.com/artsaraiva/yomu/issues/423)) once translation benchmarks are captured.
* **[Planned for v2.0.0] In-App WebView Mode & Comic Lettering:** Dedicated browser with DOM-anchored opaque translation patches (removing the `0.78f` overlay opacity limit on webcomics) and comic fonts.
* **[Exploration] Koharu Layout Distillation:** Distill Koharu RF-DETR's cleaner panel/borderless-text predictions into a compact YOLO student without sacrificing detector latency.
* **[Planned for v2.0.0] Flavor Split:** Keep an air-gapped `ZeroNet` build separate from any `Browser` build so `INTERNET = 0` remains verifiable for privacy-first users.

---

## 📦 Download & Installation

1. Download the latest release APK from [**GitHub Releases**](https://github.com/chentaot1/TranslateOffline-ja/releases/latest):
   * **`TranslateOffline-ja-arm64-v1.0.0.apk`** (~1.01 GiB, includes all 12 bundled offline ONNX models).
2. Install the APK on your device:
   * **OS:** Android 12+ (API 31+), 64-bit ARM (`arm64-v8a`).
   * **RAM:** $\ge 6\text{ GB}$ recommended (models keep ~1.0 GiB of weights resident in RAM while the reading service is active; 4 GB devices may experience background termination under memory pressure).
3. Open the app and grant the two required Android permissions:
   * **Display Over Other Apps** (for the floating reading button and translation overlay).
   * **MediaProjection** (for reading screen content locally when you tap the button).
4. Tap **Start reading**. Open your manga reader, browser, or visual novel and tap **Translate** (or scroll and pause in automatic mode) to translate!

---

## 🛠️ Architecture & ML Pipeline

```
  Screen Capture (MediaProjection)
                │
                ▼
      YOLO26-nano Detector  ───►  Speech Balloons & Panel Frames
                │
                ▼
        DBNet Scene Finder   ───►  Supplemental Text (Notes & Unenclosed)
                │
                ▼
     Autoregressive MangaOCR ───►  Japanese Text Extraction (AR / Fast NAR)
                │
                ▼
       SFX Filter Engine    ───►  Sound Effect Match & Dictionary
                │
                ▼
       Context Assembler    ───►  Recursive Physical Gutter Reading Order
                │
                ▼
       Fumeto 350M int8     ───►  ModernBERT-ja 25L Encoder + 4L Decoder
                │
                ▼
      Contrast Typesetter   ───►  Page Color Sampling & High-Contrast Fill
```

---

## 📜 Third-Party Licenses & Disclosures

TranslateOffline-ja is licensed under the **GNU Affero General Public License version 3 (AGPL-3.0)**.

This project incorporates and builds upon the following open-source works:

| Component | Upstream Author / Project | License | Usage |
| :--- | :--- | :--- | :--- |
| **Pipeline & Baseline** | [Yomu](https://github.com/artsaraiva/yomu) by artsaraiva | **AGPL-3.0** | Pipeline abstractions, typesetting, and OCR decoding base. |
| **Color Matching** | [manga-translator-android](https://github.com/jedzqer/manga-translator-android) by jedzqer | **AGPL-3.0** | Page background sampling and high-contrast text color logic. |
| **Layout & Bubble Detector** | [manga-panel-detector-yolo26n-onnx](https://huggingface.co/mednasserallah/manga-panel-detector-yolo26n-onnx) by mednasserallah (Ultralytics YOLO26) | **AGPL-3.0** | Dual-class panel and speech bubble layout detection. |
| **Fumeto 350M MT** | [fumetotranslate-manga-ja-translator](https://huggingface.co/fumetodev/fumetotranslate-manga-ja-translator) by fumetodev / [ModernBERT-ja](https://huggingface.co/lightonai/modernbert-ja) (AnswerDotAI / LightOn) | **Apache-2.0** | 25-layer ModernBERT encoder + 4-layer 16k-vocab decoder in int8 ONNX. |
| **Japanese OCR** | [MangaOCR](https://github.com/kha-white/manga-ocr) by kha-white / jzhang533 | **Apache-2.0** | Vision encoder-decoder models (`AR` and `NAR`) for Japanese comic text. |
| **Supplemental OCR** | [PaddlePaddle PP-OCRv6](https://github.com/PaddlePaddle/PaddleOCR) | **Apache-2.0** | DBNet scene text detection (`text_detection.onnx`) for un-enclosed side text. |
| **Inference Runtime** | [ONNX Runtime Android](https://github.com/microsoft/onnxruntime) (Microsoft) | **MIT** | On-device model execution and ARM NEON CPU tensor operations. |

All full license texts are preserved under [`offline/src/main/assets/licenses/`](offline/src/main/assets/licenses/) and bundled in the distributed application.

---

## 🔒 Privacy & Zero-Network Guarantee

- **Zero Network Code:** The Android permission `android.permission.INTERNET` is completely absent.
- **Zero Disk Logging:** Screen frames captured during translation exist only in transient memory (`Bitmap`) and are recycled immediately after rendering.
- **Self-Contained:** All neural weights, tokenizers, and dictionaries are stored locally within private application storage.

---

## 🔨 Building from Source

Prerequisites:
- JDK 17
- Android SDK 34–36 with build-tools 34.0.0
- Local ONNX model cache bundle

Run the automated offline build script:
```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\build-offline.ps1 `
    -JavaHome "<path-to-jdk-17>" `
    -SdkRoot "<path-to-android-sdk>" `
    -VisionCache "<path-to-bundled-models>" `
    -GradleCache "<path-to-gradle-cache>" `
    -Language Japanese `
    -SkipLint
```

Output APK will be generated at:
`offline/build/outputs/apk/japanese/debug/offline-japanese-debug.apk`
