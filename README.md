# HornetHive-2K

This repository contains HornetHive-2K, a YOLO-format object detection dataset for real-world hornet detection near honey bee hives.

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

HornetHive-2K is released under the Creative Commons Attribution 4.0 International License (CC BY 4.0). See [LICENSE](LICENSE).

If you use this dataset, please cite:

```bibtex
@dataset{dang_hornethive_2k_2026,
  title        = {HornetHive-2K: A Real-World Hornet Detection Dataset for Honey Bee Hive Monitoring},
  author       = {Nguyen, Quang H. and Dang, Minh T. T. and Pham, Hoang H. and Hai, Pham Van},
  year         = {2026},
  publisher    = {GitHub},
  version      = {1.0.0},
  url          = {https://github.com/no1ceboy/HornetHive-2K}
}
```
