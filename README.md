# HornetHive-2K

HornetHive-2K is a YOLO-format object detection dataset for real-world hornet detection near honey bee hives. The dataset contains ordinary RGB hive-monitoring images with small moving hornets, motion blur, occlusion, and cluttered natural backgrounds.

## Dataset Structure

```text
.
|-- mydataset.yaml
|-- split_summary.csv
|-- split_manifest.csv
|-- train/
|   |-- images/
|   `-- labels/
|-- val/
|   |-- images/
|   `-- labels/
`-- test/
    |-- images/
    `-- labels/
```

## Split Strategy

The dataset uses a video-independent split. Frames were first grouped manually by source video/background segment, and each complete group was assigned to only one of train, validation, or test. The files remain in flat YOLO folders for training-script compatibility, but filenames include the group identifier, for example:

```text
video_010_frame1870.jpg
video_010_frame1870.txt
```

## Summary

| Split | Video groups | Images | Labels | Hornet instances | Image ratio |
| --- | ---: | ---: | ---: | ---: | ---: |
| train | 16 | 1,560 | 1,560 | 2,463 | 79.8% |
| val | 3 | 201 | 201 | 435 | 10.3% |
| test | 5 | 193 | 193 | 334 | 9.9% |
| total | 24 | 1,954 | 1,954 | 3,232 | 100.0% |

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
