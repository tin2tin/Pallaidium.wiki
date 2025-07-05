# macOS Compatibility Status

This table tracks the current working status of different models on macOS.

**Environment:**
*   **Blender:** 4.5
*   **macOS:** (Specify your version, e.g., Sonoma 14.5)
*   **Hardware:** (Specify your Mac model, e.g., M2 Pro)

### Status Legend
*   ✅ **Working**: The model generates an image as expected.
*   ⚠️ **Works with Issues**: The model works, but has performance or stability problems.
*   ⛔ **Not Working / Crashes**: The model fails to generate, throws an error, or crashes Blender.

---

### Working Models
| Model | Status | Notes |
| :--- | :---: | :--- |
| **Standard Diffusion XL** | ✅ | Works as expected. |
| **Flux [Dev]** | ⚠️ | **Memory Leak**. Works, but leaves ~15GB of RAM in use after 35+ runs, requiring a restart. |
| **Illustrious XL** | ✅ | Works as expected. |
| **Cyber-realistic XL** | ✅ | Works as expected. |
| **CogView4** | ✅ | Works as expected. |
| **PixArt Sigma XL** | ✅ | Works as expected. |
| **OpenDalle** | ✅ | Works as expected. |
| **Proteus 0.4** | ✅ | Works as expected. |
| **RealVisXL** | ✅ | Works as expected. |

---

### Models with Known Issues

| Model | Status | Reason for Failure / Notes |
| :--- | :---: | :--- |
| **Flux Schnell** | ⛔ | **Major Memory Leak**. The process runs away with memory and hangs the application. |
| **Lumina 2.0** | ⛔ | **Outdated Library Call**. The `diffusers` library was updated, but the addon is still using an old, deprecated function name (`Lumina2Text2ImgPipeline` instead of `Lumina2Pipeline`). This requires a code fix in the addon. |
| **Chroma** | ⛔ | **Requires NVIDIA GPU**. The model uses `bitsandbytes` for quantization, which requires a CUDA-enabled GPU. This will not work on macOS with Apple Silicon or AMD GPUs. |
| **Sana** | ⛔ | **Requires NVIDIA GPU**. Fails with a `bitsandbytes` error, which requires a CUDA-enabled GPU. |
| **Omnigen** | ⛔ | **Hard Crash**. Selecting this model causes Blender to crash immediately. The root cause is under investigation. |