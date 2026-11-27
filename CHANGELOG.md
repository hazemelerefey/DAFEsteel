# Changelog

## [1.0.0] - 2026-11-27

First tagged release of DAFEsteel, the steel-surface defect detector built as a six-person graduation project and submitted with its paper and poster assets.

### Model

- DAFEGate inserted at the P3 stage of YOLOv11n (80x80 feature maps, 256 channels): an edge-tuned branch, a texture-tuned branch, squeeze-and-excite channel attention and an additive residual that keeps gradients reaching the backbone.
- Trained and evaluated on NEU-DET: six defect classes, 1,800 images, clean 70/20/10 split with no cross-dataset augmentation.
- 18 experiments recorded under experiments/.

### Results

- mAP@0.5 81.98 against 79.35 for the tuned YOLOv11n baseline and 75.8 for the stock model.
- mAP@0.5:0.95 46.80 against 45.83, and recall 79.79 against 76.24.
- Crazing AP 49.1 against 43.6, pitted surface AP 85.0 against 79.3.
- 2.69M parameters at 145 FPS.

### Product

- Dockerized FastAPI service that takes an image and returns boxes with confidences.
- CLIP zero-shot domain guard that rejects images which are not steel.
- Gradio demo on Hugging Face: https://huggingface.co/spaces/hazemelerefy/DAFEsteel

### Repository

- Architecture figures, evaluation records, experiment notebooks, paper and poster assets, and tests.
- MIT license.
