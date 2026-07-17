# Hornet Detection Dataset

This repository contains a YOLO-format object detection dataset for hornet detection.

## Dataset Structure

```text
.
├── mydataset.yaml
├── train/
│   ├── images/
│   └── labels/
├── val/
│   ├── images/
│   └── labels/
└── test/
    ├── images/
    └── labels/
```

## Summary

| Split | Images | Labels |
| --- | ---: | ---: |
| train | 1,407 | 1,407 |
| val | 356 | 356 |
| test | 191 | 191 |
| total | 1,954 | 1,954 |

## Annotation Format

Annotations are stored as YOLO bounding-box label files. Each image has a matching `.txt` file with rows in this format:

```text
class_id x_center y_center width height
```

All coordinates are normalized to the image width and height. The dataset has one class:

```text
0 hornet
```

## Usage

Use `mydataset.yaml` as the dataset configuration file for YOLO training or evaluation.

Example:

```bash
yolo detect train data=mydataset.yaml model=yolov8n.pt
```

## License and Citation

License and citation details should be added before publication.
