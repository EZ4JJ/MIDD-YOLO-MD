# MIDD-YOLO-MD

Dataset and experimental weights for micro-nano structured surface defect detection.

This repository provides the MIDD dataset and experimental weights used for YOLO-MD-based defect detection on micro-nano structured surfaces.

## Dataset

The MIDD dataset can be downloaded from the Release page:

- `MIDD_dataset_v1.0.zip`

## YOLO26n data-scale weights

The YOLO26n baseline weights trained with different data scales and random seeds can be downloaded from the Release page:

- `YOLO26n_data_scale_weights.zip`

The weight files are named as:

```text
{data_scale}_seed{seed}.pt
```

Examples:

```text
500_seed42.pt
500_seed3407.pt
500_seed9527.pt
1000_seed42.pt
1000_seed3407.pt
1000_seed9527.pt
```

where `500`, `1000`, `1500`, etc. indicate the training data scale, and `seed42`, `seed3407`, `seed9527` indicate the random seed.

## Ablation study weights

The weights used for the ablation study of YOLO-MD can be downloaded from the Release page:

- `Ablation_study_of_YOLO-MD_weights.zip`

The ablation study weights include:

```text
YOLO26n_baseline.pt
YOLO26n_prune.pt
YOLO26n_KD.pt
YOLO26n_SIDFA.pt
YOLO26n_prune_SIDFA.pt
YOLO-MD_SIDFA.pt
```

These weights correspond to the YOLO26n baseline model, pruning model, knowledge distillation model, SIDFA-augmented model, and the final YOLO-MD model.

## Usage

After downloading the dataset and weights, unzip the files and run validation or prediction using Ultralytics YOLO.

Validation example:

```bash
yolo detect val model=YOLO-MD_SIDFA.pt data=MIDD/data.yaml imgsz=640
```

Prediction example:

```bash
yolo detect predict model=YOLO-MD_SIDFA.pt source=your_image_path imgsz=640
```

## Repository contents

```text
MIDD-YOLO-MD
├── README.md
└── Releases
    ├── MIDD_dataset_v1.0.zip
    ├── YOLO26n_data_scale_weights.zip
    └── Ablation_study_of_YOLO-MD_weights.zip
```

## Note

The released dataset and weights are provided for reproducibility of the experiments.
