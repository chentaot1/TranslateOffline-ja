# 📊 TranslateOffline-ja: Product Case Study & Technical Evaluations

> **Target Device:** Samsung Galaxy S24 Ultra (Snapdragon 8 Gen 3 for Galaxy, arm64-v8a, Android 14 / One UI 6.1+)  
> **Release Scope:** v1.0.0 Production Core (Air-Gapped Android Overlay) → v2.0.0 Roadmap  
> **Status:** Shipped (`v1.0.0` on GitHub Releases)

---

## 1. Executive Summary & Product Vision

**TranslateOffline-ja** is an air-gapped screen translation overlay built for reading raw Japanese manga, comics, and light novels on Android without internet permissions or cloud dependencies.

### The Product Vision
> *"Make reading raw Japanese manga on mobile fast, legible, and strictly private — with zero network permissions, zero subscription fees or API-key setup, and sub-second on-device OCR."*

While on-device end-to-end translation benchmarks are still being collected on target phone hardware, the vision and OCR stack is already engineered around a **fast, heterogeneous CPU pipeline** (`YOLO26-nano` + `PP-OCRv6 DBNet` + dual `NAR`/`AR` MangaOCR) paired with `android.permission.INTERNET = 0`.

| Core Dimension | Shipped `v1.0.0` Specification |
| :--- | :--- |
| **Network Privacy** | `android.permission.INTERNET` omitted (`0` network permissions; verified via `aapt2`) |
| **APK & Bundle Footprint** | `1,080,388,516 bytes` (~1.01 GiB) bundling 12 local ONNX/tokenizer assets (`0.99 GiB` raw) |
| **Fast OCR Mode (`NAR`)** | `29.9 MB` (`manga_ocr_nar.onnx`) — **36.7 ms** median (160 patches) / **102.7 ms** (324 patches) on PC CPU |
| **Accuracy OCR Mode (`AR`)** | `519.3 MB` (`manga_ocr_ar`) — **96.01–96.23% EM** on `JMangaBench_Read v1.3` |
| **Target Platform** | Android 12+ (`minSdk 31`, `targetSdk 36`), `arm64-v8a` |

---

## 2. Problem Statement & User Personas

### Target Personas
* **Primary — "The Manga Power Reader":** Reads raw chapters across Mihon, Shonen Jump+, ComicWalker, or mobile browsers during daily commutes and travel. Needs instant recognition of vertical Japanese, furigana, and margin notes without waiting for cloud round-trips or needing cellular service.
* **Secondary — "The Privacy-Strict Reader":** Unwilling to grant screen-capture apps `INTERNET` permission when reading alongside private notifications, messages, and open tabs.

### Why Existing Solutions Break Reading Flow
1. **Cloud APIs & Commercial Screen Translators:** Raw LLM API tokens themselves are inexpensive (a few cents per thousand pages on modern flash models), so cost at the token layer is not the main barrier. The real friction is:
   - **Cellular Latency & Connectivity Dead Zones:** Uploading full screen captures breaks flow in subways, flights, or poor reception.
   - **Commercial Subscriptions vs. BYOK Onboarding Churn:** Commercial Play Store translators typically charge \$5–\$15/month to cover server proxies, support, and legacy OCR APIs, while free "Bring-Your-Own-Key" tools push non-technical users through cloud console setup and billing forms.
   - **Framebuffer Exposure:** Continuous screen capture combined with network access creates an inherent trust risk for everyday phone use.
2. **Legacy Autoregressive OCR Bottlenecks:** Standard ViT-BERT manga OCR generates one character per decoder step. Even on a desktop RTX 2080 Ti GPU, `JMangaBench_Read` measures baseline `mangaOCR` at **242 ms page p50** (`84.9 ms` per crop mean); sequential multi-bubble decoding on a mobile CPU degrades reading responsiveness quickly.
3. **Monolithic Edge LLMs (`~1.5B–1.8B`):** Upstream Yomu's community benchmark ([`artsaraiva/yomu` Discussion #423](https://github.com/artsaraiva/yomu/issues/423)) recorded **~15 seconds** per page (second run) and **~2.0 GB** peak memory on a Galaxy S23 running `Qwen2.5 1.5B Q4_K_M`, consistent with the ~12–18 s/page memory-bandwidth limit observed with `Hy-MT2-1.8B` on mobile CPU.

---

## 3. Product Requirements & Constraints

| Requirement | Specification | Rationale |
| :--- | :--- | :--- |
| **Zero Data Egress** | `android.permission.INTERNET = 0` | Enforced in `AndroidManifest.xml`; eliminates telemetry, logging, and accidental capture uploads. |
| **Fast OCR Option (`NAR` + `AR`)** | One-tap single-pass NAR toggle | Gives readers fast live OCR without trapping every crop in a multi-step autoregressive loop. |
| **Execution Backend** | ONNX Runtime on ARM NEON CPU | Avoids mobile GPU Vulkan/OpenCL kernel-launch latency and thermal spikes seen on $\le 3\text{B}$ models. |
| **Vertical & Unenclosed Coverage** | YOLO26 + DBNet + `SFX` filter | Captures both speech balloons and unboxed margin commentary/captions, ordered right-to-left by gutter. |
| **OS Touch Security** | `alpha = 0.78f` overlay window | Complies with Android 12+ (`API 31+`) untrusted-touch opacity threshold (`0.80f`) so page scrolling stays responsive. |

---

## 4. Key Architectural Decisions

### Decision 1: Moving from `llama.cpp` Mobile LLMs (`1.5B–1.8B`) to Fumeto 350M (`int8` ONNX)
* **Starting Point:** The app began on upstream Yomu's `llama.cpp` LLM translation architecture (`Qwen2.5 1.5B` at ~15 s/page on S23; `Hy-MT2-1.8B` taking ~12–18 s on mobile CPU for a ~120-token, 8–10 bubble manga page).
* **Why Mobile LLMs Hit a Wall:**
  - *LPDDR5X Memory Bandwidth:* Autoregressive decoding requires streaming ~1.13 GB of model weights from RAM per generated token.
  - *GPU Offload Failure:* Attempting Vulkan/OpenCL acceleration on Adreno 750 for $\le 3\text{B}$ models proved slower than ARM NEON CPU due to per-layer kernel dispatch latency and driver memory stalls, while causing severe thermal throttling.
  - *Streaming UX Clash:* Progressive bubble streaming was tried to mask the 12–18 s wait, but caused overlay layout/redraw clashes and was reverted.
* **Choice:** Removed the native C++/`llama.cpp`/Jinja LLM stack completely (eliminating NDK/CMake build complexity) and migrated to **Fumeto 350M int8** — a dedicated `ModernBERT-ja` 25-layer encoder + 4-layer 16k-vocab decoder in ONNX Runtime (`encoder.int8.onnx` + `decoder.int8.onnx`). [`EncDecEngine.kt`](../ml/src/main/java/com/yomu/ml/encdec/EncDecEngine.kt) reuses an engine-scoped direct buffer pool (`reusableKvBuffers`) so zero direct `ByteBuffer` allocations occur inside the token loop, while [`EncDecTokenizer.kt`](../ml/src/main/java/com/yomu/ml/encdec/EncDecTokenizer.kt) converts ASCII spaces without stripping native Japanese ideographic whitespace (`\u3000`).

### Decision 2: Dual OCR (`NAR` Single-Pass + `AR` Fallback) Over Autoregressive-Only OCR
* **Context:** Japanese manga contains both clean printed vertical dialogue and difficult handwritten notes, furigana, and stylized lettering.
* **Choice:** Ship both [`NarOcrEngine`](../pipeline/src/main/java/com/yomu/pipeline/ocr/NarOcrEngine.kt) (`muscgab/manga-ocr-nar-small`, `29.9 MB`) and [`ArOcrEngine`](../pipeline/src/main/java/com/yomu/pipeline/ocr/ArOcrEngine.kt) (`muscgab/manga-ocr-ar-experimental`, `519.3 MB`), switchable directly on the floating overlay.
* **Trade-Off:** Bundling both models increases APK size (+29.9 MB for NAR on top of AR), in exchange for **~5×–14× faster OCR per crop on CPU** in fast mode without giving up `96%+` EM accuracy when a page has messy handwriting.

### Decision 3: ARM NEON CPU Execution Over Mobile GPU (`Adreno 750`)
* **Context:** Mobile GPUs appear attractive on paper for neural inference.
* **Finding:** On Snapdragon mobile GPUs, per-layer Vulkan/OpenCL kernel dispatch overhead and driver memory stalls make small/medium transformer models slower than ARM NEON CPU cores while causing heavy thermal throttling.
* **Choice:** Run ONNX Runtime sessions strictly on CPU threads (`4` threads for OCR encoders/decoders and Fumeto MT, `2` threads for DBNet and SFX filtering).

### Decision 4: Empirical Layout Detector Evaluation — YOLO26 vs. Koharu (`RF-DETR Seg 2XL`)
* **Context:** Evaluated whether [`mayocream/koharu-layout-highres`](https://huggingface.co/mayocream/koharu-layout-highres) (46.6M parameters, Apache-2.0) could directly replace YOLO26 (`10.1 MB`), DBNet, and the SFX filter.
* **Findings (PC CPU, ONNX Runtime, 8 threads):**
  - *Native `1920×1920` FP32 (`185.5 MB`):* Required 25,600 backbone tokens and did not finish one frame within 5+ minutes on PC CPU. Profiling at `768 px` showed nearly 100% of compute was spent inside the DINOv2 backbone (`aten::addmm` + self-attention).
  - *Trimmed boxes-only (`segmentation_head = None`, `K = 100`) + INT8 quantization:* Reduced weight size from **185.5 MB → 40.0 MB** at `384 px`. Latency dropped to **1,212 ms median** (`840 ms` min) — still **4.3× slower** than shipped **YOLO26 `1024` (`284 ms` median)**.
  - *Visual Comparison (3 Japanese Pepper&Carrot pages `E03P01`–`E03P03`):* Koharu's `bubble` class missed borderless dialogue (`7/8` on `E03P02`, `3/3` on `E03P03`), whereas mapping its `text` (`0`) + `panel` (`3`) classes produced cleaner panel boundaries and separated adjacent bubbles that YOLO26 merged.
* **Decision:** Keep **YOLO26** as the default detector in `v1.0.0` to protect latency and binary size (`+30 MB` saved), and earmark **Koharu** either for an opt-in accuracy toggle or offline teacher-student distillation into a compact 2-class YOLO detector in `v2.0.0`.

### Decision 5: Android Untrusted Touch Compliance (`alpha = 0.78f`)
* **Context:** Starting in Android 12 (`API 31`), `WindowManager` blocks touches passed through `FLAG_NOT_TOUCHABLE` overlays at or above `0.80f` opacity (`MAXIMUM_OBSCURING_OPACITY_FOR_TOUCH`).
* **Choice:** [`ReadingOverlay.kt`](../offline/src/main/java/io/github/ilovephos/translate/ReadingOverlay.kt#L149) sets window `alpha = 0.78f` and adapts fill/text contrast locally via [`PageColors.kt`](../offline/src/main/java/io/github/ilovephos/translate/PageColors.kt) and [`PageColorSampler.kt`](../offline/src/main/java/io/github/ilovephos/translate/PageColorSampler.kt).

### Decision 6: Multimodal SFX Filtering (`SfxFilterEngine`) vs. Dictionary-Only / LLM Passthrough
* **Previous Behavior:** Upstream [`TranslationPipeline.kt`](../pipeline/src/main/java/com/yomu/pipeline/TranslationPipeline.kt) had no SFX classifier and no DBNet unenclosed pass, while [`MangaSfxDictionary.kt`](../core/src/main/java/com/yomu/core/MangaSfxDictionary.kt) was designed purely as an exact-string shortcut before falling back to the `1.8B` LLM. Once DBNet started extracting unenclosed regions outside speech balloons, text-only matching could not separate stylized sound effects drawn on top of artwork from real narrator captions or side notes — pushing noisy SFX fragments into translation and painting opaque boxes over art.
* **Choice:** Added [`SfxFilterEngine.kt`](../pipeline/src/main/java/com/yomu/pipeline/sfx/SfxFilterEngine.kt) (`sfx-filter-v0.3.onnx`, `16.7 MB`, **10.6 ms** median on PC CPU) for unenclosed DBNet candidates (`bubble.id >= firstCaption`) in [`ReadingSession.kt`](../offline/src/main/java/io/github/ilovephos/translate/ReadingSession.kt#L153-L249). It fuses two inputs at threshold `SFX_THRESHOLD = 0.8672f`:
  1. A `224×224` letterboxed RGB crop expanded by `12%` padding (`computePaddedBounds`).
  2. A 21-feature vector (`computeFeatures`) capturing OCR/detector confidence, aspect ratio, page area fraction, relative glyph size vs. page median, position, 5-way `LayoutKind` one-hot, and script ratios (`katakana_ratio`, `hiragana_ratio`, `kanji_ratio`, `small_tsu`, punctuation/emphasis).
* **Product Impact:** Regions scoring $\ge 0.8672$ are excluded from Fumeto dialogue translation (`dialogueOnlyIds`): `MangaSfxDictionary` hits render with `Color.TRANSPARENT` background and `0xE6FFFFFF` translucent text directly over artwork, unlisted SFX/halftone noise drop cleanly without garbled MT output, and real captions below threshold still receive full translation.

---

## 5. System Evaluations & Measured Benchmarks

> **Scope Note:** All local timing numbers below were measured directly with ONNX Runtime on PC CPU (`8` threads session cap, `4` threads OCR, `2` threads DBNet) using the shipped `.onnx` files. End-to-end phone benchmarks (including the `Fumeto 350M int8` translation pass on Galaxy S24 Ultra) are intentionally omitted until captured directly on device.

### 5.1 Bundled OCR & Vision Latency (PC CPU, ONNX Runtime)

| Component | File in Bundle | Size | Input / Config | Median | Min |
| :--- | :--- | ---:| :--- | ---:| ---:|
| **NAR OCR (Single-Pass)** | `manga_ocr_nar.onnx` | 29.9 MB | 160 patches, 4 threads | **36.7 ms** | **33.2 ms** |
| **NAR OCR (Max Crop)** | `manga_ocr_nar.onnx` | 29.9 MB | 324 patches, 4 threads | **102.7 ms** | **76.4 ms** |
| **AR OCR (High Accuracy)** | `manga_ocr_ar_{encoder,decoder}.onnx` | 519.3 MB | 324 patches + 12 steps, 4 threads | **510.5 ms** | **491.2 ms** |
| **DBNet Text Finder** | `text_detection.onnx` | 9.4 MB | `704×960`, 2 threads | **178.6 ms** | **162.5 ms** |
| **Multimodal SFX Classifier** | `sfx-filter-v0.3.onnx` | 16.7 MB | `224×224` + 21 feats, 2 threads | **10.6 ms** | **10.0 ms** |
| **YOLO26 Bubble & Panel** | `manga_panel_detector.onnx` | 10.1 MB | `1024×1024`, 8 threads | **284.0 ms** | **251.0 ms** |

### 5.2 Upstream OCR Benchmarks (`JMangaBench_Read v1.3` & `JMangaBench_Hard v1.0`)
Published accuracy & reference speed from the upstream OCR model releases (`muscgab`):

| Model | Params | `Read` EM ↑ | `Read` CER ↓ | `Hard` EM ↑ | Upstream Speed Reference |
| :--- | ---:| ---:| ---:| ---:| :--- |
| **`manga-ocr-ar-experimental`** | 131M | **96.01–96.23%** | **0.73–0.78%** | **89.35–89.98%** | ~200 crops/s (RTX 4070, bf16 batch 128) |
| **`manga-ocr-nar-small`** | 54M | **91.09%** | **1.73%** | — | **75.4 ms/crop p50** (Xeon Gold 6148 ONNX) / **35.5 ms page p50** (RTX 2080 Ti) |
| Baseline `mangaOCR` | 111M | 78.25% | 4.84% | — | **242 ms page p50** (RTX 2080 Ti) |

### 5.3 Layout Detector Benchmark: Shipped YOLO26 vs. Trimmed Koharu (PC CPU, ONNX Runtime)

| Variant | Size | Median Latency | Min Latency | Notes |
| :--- | ---:| ---:| ---:| :--- |
| **YOLO26 `1024` FP32** | **10.1 MB** | **284 ms** | **251 ms** | Shipped default in `v1.0.0` |
| Koharu `384` FP32 (boxes-only, `K=100`) | 131.3 MB | 982 ms | 873 ms | Mask head dropped |
| Koharu `384` INT8 (boxes-only, `K=100`) | 40.0 MB | 1,212 ms | 840 ms | Slower than FP32 on x86 ORT due to `DynamicQuantizeMatMul` (`52%` of time) |
| Koharu `480` INT8 (boxes-only, `K=100`) | 40.9 MB | 1,824 ms | 1,116 ms | — |
| Koharu `576` INT8 (boxes-only, `K=100`) | 42.0 MB | 2,610 ms | 2,105 ms | — |

### 5.4 Upstream Reference Baseline (`artsaraiva/yomu` Discussion #423)
To compare future on-device S24 Ultra end-to-end runs apples-to-apples, we align with upstream Yomu's community benchmark schema (`Page time (second run)` + `Peak memory`):
* **Upstream Yomu Reference (Galaxy S23, Snapdragon 8 Gen 2, 8 GB RAM, `Qwen2.5 1.5B Q4_K_M`):** **~15 s** second-run page time, **~2.0 GB** peak memory.
* **TranslateOffline-ja S24 Ultra Full-Pipeline Capture (including Translation):** Pending direct on-device timing via ADB / Yomu's second-run protocol.

### 5.5 Packaged Artifact Footprint (`v1.0.0`)
* **Release APK:** `outputs/TranslateOffline-ja-arm64-v1.0.0.apk` — **`1,080,388,516 bytes`** (~1.01 GiB), SHA-256 verified:
  - Fumeto 350M int8 (`encoder.int8.onnx` `341.8 MB` + `decoder.int8.onnx` `85.9 MB`)
  - MangaOCR AR (`encoder` `447.7 MB` + `decoder` `71.6 MB`) + NAR (`29.9 MB`)
  - `sfx-filter-v0.3.onnx` (`16.7 MB`), `manga_panel_detector.onnx` (`9.6 MiB`), `text_detection.onnx` (`9.4 MB`), tokenizers & vocabularies (`~4 MB`)

---

## 6. Product Roadmap (v1.0.0 → v2.0.0)

Prioritized qualitatively using Reach, Impact, Confidence, and Effort:

| Initiative | Goal | Effort | Priority / Status |
| :--- | :--- | :---: | :--- |
| **v1.0.0 Air-Gapped Core** | Fast NAR/AR OCR, YOLO26 + DBNet, Fumeto 350M MT, `INTERNET = 0` | — | **Shipped (`v1.0.0`)** |
| **On-Device S24 Ultra E2E Timing** | Log real phone latency per stage + PSS memory under Yomu #423 protocol | Low | **Next** |
| **In-App WebView + DOM Patching** | Scroll-locked opaque bubbles on raw comic sites without `0.80f` overlay alpha limits | Med | **v2.0 Target** |
| **Comic Lettering & Auto-Fit** | Replace system `sans-serif-medium` with comic typography & bubble-fit scaling | Low | **v2.0 Target** |
| **ZeroNet vs. Browser Flavor Split** | Keep strict `INTERNET = 0` APK separate if WebView browser mode ships | Low | **v2.0 Target** |
| **Koharu → YOLO Distillation** | Train a compact 2-class student from Koharu teacher boxes for better spreads | High | **Exploration** |

---

## 7. Retrospective & Lessons Learned

1. **Single-Pass NAR Gives Instant Fast-Mode OCR:** Shipping a `29.9 MB` single-pass model behind the **AR / NAR** toggle cut typical crop OCR latency on CPU to **36.7 ms** (and **102.7 ms** at max patch budget) while preserving the `519.3 MB` AR engine as the accuracy default for difficult handwriting.
2. **Profiling Prevented a Blind Layout Model Swap:** Checking [`mayocream/koharu-layout-highres`](https://huggingface.co/mayocream/koharu-layout-highres) end-to-end showed that 90%+ of compute sat in the DINOv2 backbone rather than the mask or DETR heads — so even after trimming masks and quantizing to INT8 at `384 px`, it remained **4.3× slower** than YOLO26 on CPU.
3. **Android Touch-Through Policy Forced the Opacity Ceiling:** Android 12+ enforces `0.80f` max opacity (`alpha = 0.78f` in `ReadingOverlay.kt`) for `FLAG_NOT_TOUCHABLE` overlays, which works cleanly over native reader apps (`Mihon`, `Kindle`, `Jump+`) and motivates adding an optional WebView DOM mode in `v2.0.0` where opaque speech balloons are needed.
