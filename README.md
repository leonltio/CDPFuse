# CDPFuse

**Cross-Domain Prompt-Controlled Infrared and Visible Image Fusion**

Tong Liu, Xuewei Li, Mei Yu, Yujie Diao, ZiJian Zhang, Zhiqiang Liu, and Ruiguo Yu

Tianjin University

CDPFuse uses a text prompt to control where thermal information appears in a visible image. Given the same aligned infrared and visible images, you can switch the enhancement from one car to another or fuse the entire scene with a single model.

**Release status** — This repository currently contains the project overview. The implementation and pretrained weights have not yet been released.

## Example prompts

| Prompt | Requested output |
| --- | --- |
| `Emphasize the leftmost car.` | Enhance the car on the far left. |
| `Emphasize the rightmost car.` | Move the enhancement to the car on the far right. |
| `Highlight all pedestrians in the fused image.` | Enhance pedestrians across the scene. |
| `Perform standard faithful fusion: Perform complete infrared-visible fusion across the entire scene.` | Integrate thermal information throughout the image. |

## How it works

**Where to fuse.** A spatial selector combines frozen CLIP features with cues from both source images. During training, pairs of prompts refer to different objects in the same scene. Each prompt learns to produce a stronger response than the competing prompt in the region unique to its target.

**How to fuse.** The resulting response map controls intensity mixing across frequency bands at each pixel and gradient estimates between neighboring pixels. A graph solver combines these constraints to reconstruct a luminance adjustment relative to the visible image.

## Results

We trained the fusion model on 1,083 MSRS image pairs and used the same checkpoint for every evaluation, without downstream fine-tuning.

### Instance switching

We keep the source images fixed and switch the prompt between the leftmost and rightmost object of the same category. A pair passes only if both the spatial response and the change from the visible image favor the requested object for **both** prompts.

| Dataset | Successful pairs | Success rate |
| --- | ---: | ---: |
| MSRS | 275 / 292 | 94.2% |
| M3FD (unseen during fusion training) | 299 / 347 | 86.2% |
| **Overall** | **574 / 639** | **89.8%** |

### Whole-scene fusion and downstream tasks

With a fixed whole-scene prompt, CDPFuse ranked first in 11 of 16 dataset–metric comparisons across MSRS, M3FD, TNO, and LLVIP. We also evaluated the fused images with two frozen models.

| Task | Dataset | Evaluator | Result |
| --- | --- | --- | ---: |
| Semantic segmentation | MSRS | BiSeNet | 77.84% mIoU |
| Object detection | M3FD | YOLOv8s | 0.829 mAP@50 |
