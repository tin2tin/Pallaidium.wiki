### Image Models

| Model | Status | Notes |
|---|---|---|
| Qwen-Image-2512-Turbo | ✅ | Works as expected. |
| Qwen Multi-image Edit 2511 | ✅ | Works as expected. |
| Flux2 | ❌ | Error: Error: Python: RuntimeError: class SEQUENCER_OT_generate_image, function execute: incompatible return value , TypeError(, Function.result expected a set, not a str) Location: C:\Users\peter\Documents\Pall_51_1.blend\Text:178 |
| FLUX.2 klein 4B | ✅ | Works as expected. |
| FLUX.2 klein 9B | ✅ | Works as expected. |
| Flux Dev | ✅ | Works as expected. |
| Z-Image | ✅ | Works as expected. |
| Z-Image Turbo | ✅ | Works as expected. |
| Flux Schnell | ✅ | Works as expected. |
| Flux Kontext | ✅ | Works as expected. |
| Flux Kontext Relight | ✅ | Works as expected. |
| Flux Canny | ❌ | Error: Error: Python: Traceback (most recent call last):   File "C:\Users\peter\AppData\Roaming\Blender Foundation\Blender\5.1\extensions\user_default\pallaidium_generative_ai\__init__.py", line 11990, in execute     elif target_type == "image": sequencer.generate_image()                                  ~~~~~~~~~~~~~~~~~~~~~~~~^^ RuntimeError: Error: Python: Traceback (most recent call last):   File "C:\Users\peter\AppData\Roaming\Blender Foundation\Blender\5.1\extensions\user_default\pallaidium_generative_ai\__init__.py", line 8647, in execute     from controlnet_aux import CannyDetector ModuleNotFoundError: No module named 'controlnet_aux' Location: C:\Users\peter\AppData\Roaming\Blender Foundation\Blender\5.1\extensions\user_default\pallaidium_generative_ai\__init__.py:11990 Location: C:\Users\peter\Documents\Pall_51_1.blend\Text:198 |
| Flux Depth | ✅ | Works as expected. |
| Flux Redux | ❌ | Error: Error: Python: Traceback (most recent call last):   File "C:\Users\peter\AppData\Roaming\Blender Foundation\Blender\5.1\extensions\user_default\pallaidium_generative_ai\__init__.py", line 11990, in execute     elif target_type == "image": sequencer.generate_image()                                  ~~~~~~~~~~~~~~~~~~~~~~~~^^ RuntimeError: Error: Python: Traceback (most recent call last):   File "C:\Users\peter\AppData\Roaming\Blender Foundation\Blender\5.1\extensions\user_default\pallaidium_generative_ai\__init__.py", line 10090, in execute     pipe_prior_output = pipe_prior_redux(image)                         ^^^^^^^^^^^^^^^^ UnboundLocalError: cannot access local variable 'pipe_prior_redux' where it is not associated with a value Location: C:\Users\peter\AppData\Roaming\Blender Foundation\Blender\5.1\extensions\user_default\pallaidium_generative_ai\__init__.py:11990 Location: C:\Users\peter\Documents\Pall_51_1.blend\Text:198 |
| Chroma | ✅ | Works as expected. |
| SDXL 1.0 (1024x1024) | ✅ | Works as expected. |
| SDXL 3.5 Large | ✅ | Works as expected. |
| SDXL 3.5 Medium | ✅ | Works as expected. |
| Lumina Image 2.0 | ✅ | Works as expected. |
| Chroma | ✅ | Works as expected. |
| SDXL 1.0 (1024x1024) | ✅ | Works as expected. |
| SDXL 3.5 Large | ❌ | Error:  |
| SDXL 3.5 Medium | ✅ | Works as expected. |
| Lumina Image 2.0 | ✅ | Works as expected. |
| OmniGen | ✅ | Works as expected. |
| BiRefNet Remove Background | ✅ | Works as expected. |

### Video Models
| Model | Status | Notes |
|---|---|---|
| FramePack 960x544x(frames/4+1) | ✅ | Works as expected. |
| LTX-2 Multi-Input (Text, Audio & Image in Meta Strips) | ✅ | Works as expected. |




### Audio Models

| Model | Status | Notes |
|---|---|---|
| Speech: Chatterbox | ✅ | Works as expected. |
| Speech: ChatterboxTurbo | ✅ | Works as expected. |
| Speech: Qwen3-TTS Clone | ✅ | Works as expected. |
| Audio: Video to Audio | ✅ | Works as expected. |
| Audio: Stable Audio Open | ✅ | Works as expected. |


### Text Models

| Model | Status | Notes |
|---|---|---|
| Image Captioning: Blip | ✅ | Works as expected. |
| Image Captioning: Florence-2 | ✅ | Works as expected. |