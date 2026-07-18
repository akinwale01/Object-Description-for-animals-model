This notebook implements the full assignment pipeline end to end:

Data Acquisition — download an object-detection dataset (bounding boxes, multiple classes) in YOLO format from Roboflow Universe.
Model Training — fine-tune a pretrained YOLOv8 model on the custom dataset.
Evaluation — measure Precision, Recall, mAP50, and mAP50-95 on the held-out test split.
Video Inference — run the trained model on a video it has never seen, and save the output with bounding boxes and class labels drawn on every frame.
Dataset used: Animals Detection from Roboflow Universe (workspace: machine-train-ur3hn, project: animals-detection-bsbbi, version 3). It contains 29 classes (a mix of wild animals like Bear, Tiger, Elephant, Leopard, WildBoar, and some overlapping/duplicate-style labels contributed by different sources, e.g. both Bear and bear), across roughly 9,000+ images with bounding box annotations.

Note on folder paths: during training, Ultralytics' own default runs/detect folder combined with the project='runs/detect' argument passed into model.train(), causing outputs to land one level deeper than expected, at runs/detect/runs/detect/train/... instead of runs/detect/train/.... This is purely a path-nesting quirk, not a training issue — best.pt and all metrics are unaffected and fully valid. Every path reference below has been corrected to match where the files actually live on disk for this run.
