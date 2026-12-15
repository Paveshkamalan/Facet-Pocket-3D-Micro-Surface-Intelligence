# Facet — Handheld 3D Micro-Surface Truth & Tamper Scanner

> **Bringing ₹2,00,000+ industrial Photometric Stereo out of the factory lab and into every citizen’s pocket — 100% offline, in 2 seconds.**

**Track:** Open Innovation  
**Target Device:** iQOO 16 (On-Device NPU + GPU + Camera2 + High-Frequency IMU)

---

## 1. The Problem & Who Faces It
Every day, millions of everyday consumers, families, and small-business buyers are exposed to physical deception that looks identical in normal 2D photos:
* **Tampered & Resealed Essentials:** Heat-resealed medicine strips, baby-food/cosmetic seals, and re-glued warranty labels.
* **Flat Counterfeits:** High-resolution printed currency notes, IDs, and security holograms that mimic color perfectly but lack genuine **3D embossed intaglio relief**.
* **Hidden Second-Hand Damage:** Repainted car/two-wheeler panels, swapped smartphone displays, and hairline structural fractures masked by gloss, glare, or ambient lighting.

### Why Standard 2D Cameras & Cloud AI Fail
Normal smartphone cameras capture **2D color (albedo)**—where printed ink, surface gloss, and uneven lighting hide sub-millimeter physical geometry. Even the best cloud vision model cannot see a transparent glue ridge or distinguish flat printed ink from raised intaglio ink in a single 2D RGB photo. Historically, capturing true **3D micro-surface topology** required expensive stationary **Photometric Stereo** domes with calibrated multi-angle light rigs.

---

## 2. Our Solution: Facet
**Facet** turns a single handheld smartphone into a **scientific-grade 3D micro-surface truth detector**.

In a **2-second handheld scan**, Facet mathematically decouples **surface color (albedo)** from **3D surface geometry (normal vectors)**—stripping away deceptive prints and glare to expose pure physical truth:
1. **3D Micro-Relief Reconstruction:** Reveals sub-millimeter glue ridges, heat-reseal seams, micro-scratches, and raised ink embossing invisible to the naked eye.
2. **Interactive Virtual Relighting:** Users drag a virtual light source across the scanned surface on-screen to inspect micro-topology from any angle in real time.
3. **On-Device Authenticity & Defect Verdict:** An NPU-accelerated classifier evaluates the reconstructed normal map for abnormal ridges, surface fractures, or flat-print counterfeits **100% offline** in under 3 seconds.

---

## 3. Technical Architecture (How It Works)

```text
[1. Guided 2s Capture]       Camera2 Locked-Exposure Burst (5–6 frames) + LED Flash
                                     + Synchronized MEMS Gyroscope & Accelerometer
                                                │
                                                ▼
[2. Frame Registration]      OpenCV ORB / Homography Alignment (compensates hand jitter)
                                                │
                                                ▼
[3. Light-Vector Estimation] IMU Quaternion Orientation → 3D Light Direction Matrix (L)
                                                │
                                                ▼
[4. GPU Normal-Map Solver]   Linear Least-Squares Photometric Stereo: I = ρ (L · N)
                             Outputs: 3D Surface Normal Map (N) + Albedo-Free Relief Map
                                                │
                                                ▼
[5. On-Device NPU & UI]      TFLite/ONNX Defect & Flatness Classifier + Vulkan/GL Relighting
                             + Offline Voice Guidance & Haptic Tamper Alerts
```

---

## 4. Why *Only* This Device (iQOO Hardware Choreography)
Facet is **impossible on a laptop, web app, or cloud-only pipeline**—it relies on tight, sub-millisecond synchronization of smartphone-exclusive hardware:
* **Camera2 API + Calibrated LED Flash:** Locked ISO/shutter high-speed burst capturing multi-angle illumination in ~2 seconds.
* **High-Frequency MEMS IMU (Gyroscope + Accelerometer):** Guides user micro-tilt via an on-screen target ring and computes exact 3D light-source vectors per frame—eliminating stationary lab rigs.
* **GPU Compute (OpenGL/Vulkan Shaders):** Executes frame alignment and Photometric Stereo normal-map reconstruction locally with high FPS.
* **On-Device NPU (TFLite / ONNX):** Runs anomaly/flatness inference directly on the normal map with **zero cloud latency, zero internet dependency, and minimal battery/thermal load** (burst-only compute instead of continuous heavy video).
* **Voice & Haptics:** Hands-free audio cues during capture and immediate haptic/voice alerts when tampering or flat counterfeiting is detected.

---

## 5. Real-World Impact & Consumer Use Cases
* **Consumer & Family Safety:** Verify medicine blister packs, baby-food seals, and cosmetics before use.
* **Currency & Document Verification:** Instantly separate genuine 3D intaglio-printed currency/IDs from flat color photocopies.
* **Used-Goods & Auto Commerce:** Spot repainted panels, replaced screens, and hairline glass/frame cracks before buying second-hand.
* **Field & Small-Business QA:** Pocket-sized surface inspection for mechanics, pharmacists, and local retailers with zero extra hardware.

---

## 6. 5-Day Prototype Roadmap (Dec 16–20)
* **Days 1–2:** Camera2 locked-exposure burst capture + IMU quaternion logging + OpenCV homography alignment.
* **Days 3–4:** On-device Photometric Stereo normal-map solver + interactive 3D virtual-flashlight relighting UI.
* **Day 5:** Lightweight TFLite normal-map defect/flatness classifier + voice/haptic alerts + iQOO 16 thermal, FPS, and battery profiling.

---

## 7. 60-Second Live Stage Demo
1. **Real Currency Note vs. Color Photocopy:** Scan both in 2 seconds—the real note’s **3D raised ink** lights up in crisp relief while the photocopy renders **completely flat**.
2. **Genuine vs. Resealed Pack:** Scan an untouched pack vs. a re-glued/taped pack—the hidden **tamper ridge** glows in high-contrast 3D even though both look identical in 2D.