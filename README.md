# GPSD: Grain Pile Segmentation Dataset

A pixel-level annotated instance segmentation dataset for grain pile perception in intelligent granary and grain-handling machinery.

## Dataset Description

GPSD (Grain Pile Segmentation Dataset) contains **8,996 images** with pixel-level instance segmentation annotations, collected from real granary environments using three imaging devices:

- **Handheld cameras** - close-range inspection scenarios
- **Surveillance cameras** - fixed monitoring viewpoints  
- **Onboard fisheye cameras** - machinery-mounted perception

The dataset captures grain piles under various conditions including different pile geometries, lighting conditions, background clutter, and camera viewpoints commonly encountered in practical granary operations.

## Dataset Structure

```
GPSD/
├── images/
│   ├── train/
│   ├── val/
│   └── test/
├── annotations/
│   ├── train.json    # COCO format
│   ├── val.json
│   └── test.json
└── README.md
```

## Statistics

| Split | Images | Instances |
|-------|--------|-----------|
| Train | 7,196 | - |
| Val | 900 | - |
| Test | 900 | - |
| **Total** | **8,996** | - |

## Annotation Format

Annotations follow the [COCO instance segmentation format](https://cocodataset.org/#format-data). Each grain pile instance is annotated with:
- Bounding box (`[x, y, width, height]`)
- Segmentation mask (polygon format)
- Category ID (single class: grain pile)

## Download

> **Note**: Download links will be added upon publication.

- **Baidu Pan**: [To be added]
- **Google Drive**: [To be added]

## License

This dataset is released under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

## Citation

If you use GPSD in your research, please cite:

```bibtex
@article{gpseg_yolo_2026,
  title     = {GPSeg-YOLO: Onboard-Capable Grain Pile Instance Segmentation for Intelligent Granary Machinery Perception},
  author    = {[Author names to be added]},
  journal   = {Applied Engineering in Agriculture},
  year      = {2026},
  note      = {Under review}
}
```

## Contact

For questions about the dataset, please open an issue in this repository.

## Acknowledgments

This work was supported by [funding sources to be added].
