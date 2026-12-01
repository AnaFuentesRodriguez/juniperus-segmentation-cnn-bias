# Juniperus Segmentation and CNN Bias Analysis

Deep learning segmentation of polymorphic *Juniperus* shrubs in high-mountain satellite imagery, comparing semantic, instance and panoptic architectures and studying CNN texture bias.

> **Repository note.** This is the complete, extended version of the project. The code used in the master's thesis (TFM) was published in a separate repository that only contains the model configurations and training code: [AnaFueRo/TFM-Juniper_Models](https://github.com/AnaFueRo/TFM-Juniper_Models). This repository also includes the binary mask generation code, the notebooks for the full pipeline, the figures, and the presentation. Please use this one as the main reference.

---

## Overview

Monitoring long-lived shrubs such as *Juniperus communis* and *Juniperus sabina* helps to track vegetation change in high-mountain ecosystems. Manual field surveys are slow and limited in area, so this project studies whether deep learning can delineate individual shrubs in high-resolution satellite imagery.

The main question is how well different segmentation architectures generalise when the shrubs have very different shapes and the terrain is complex. A particular focus is the **texture bias of CNNs**: the tendency of convolutional networks to rely on texture rather than shape, which matters because *Juniperus* has a highly polymorphic morphology.

This work builds on Khaldi et al. (2024), *International Journal of Applied Earth Observation and Geoinformation*, 134, 104191, which introduced the dataset and the Mask R-CNN baseline: [doi:10.1016/j.jag.2024.104191](https://doi.org/10.1016/j.jag.2024.104191).

---

## Dataset

The dataset is *JuniperMapper: AI for Shrub Delineation (DATA)*, released on Zenodo: [https://zenodo.org/records/10058715](https://zenodo.org/records/10058715). It is not included in this repository.

| Subset | Description | Use |
|---|---|---|
| **PI** (Photo Interpretation) | 8,580 digitised *Juniperus* individuals, annotated by botanists from satellite imagery | Training, validation and internal test |
| **FW** (Field Work) | Shrubs measured in the field with differential GPS | External evaluation of generalisation |

The study area is the Sierra Nevada National Park (Granada and Almería, Spain). The imagery is Google Earth satellite imagery with approximately 13 cm resolution.

---

## Models

| Model | Paradigm | Backbone | Iterations | Learning rate / optimizer |
|---|---|---|---|---|
| Mask R-CNN (baseline from Khaldi et al., 2024) | Instance | ResNet-101-C4 | 4,000 | 0.0025 / SGD |
| PointRend (instance) | Instance | ResNet-50-FPN | 10,000 | 1e-3 / SGD |
| DeepLabV3+ | Semantic | ResNet-103-OS16 | 12,000 | 2e-4 / SGD |
| PointRend (semantic) | Semantic | ResNet-101-FPN | 6,500 | 2e-4 / SGD |
| Panoptic FPN | Panoptic | ResNet-101-FPN | 12,000 | 0.0025 / SGD |

Each model uses the training configuration that was tuned for it. All of them are evaluated under the same protocol.

---

## Pipeline

1. **Binary mask generation.** The polygon annotations are converted into binary masks (1 = juniper, 0 = background) for the semantic models. See `notebooks/Generacion_masks_binarias.ipynb`.
2. **Dataset registration.** The COCO-format annotations are registered in Detectron2.
3. **Training and evaluation.** One notebook per model in `notebooks/`.
4. **Post-processing.** Watershed-based separation of touching shrubs for the semantic outputs.
5. **Analysis.** Instance and pixel metrics, shrub density and canopy cover, and error analysis.

---

## Evaluation

- **Pixel level:** F1, precision, recall.
- **Instance level:** IoU at 0.5 and 0.75, soft IoU (S-IoU) at 0.5 and 0.75, detection accuracy.
- **Ecological variables:** shrub density error and canopy cover error.

The original paper reports an F1 of 87.87 % on PI and 76.86 % on FW for its Mask R-CNN model, and R² values of 0.63 for canopy cover and 0.90 for shrub density.

---

## Main findings

- Mask R-CNN gave the most consistent results across both datasets.
- Semantic models produced smoother global masks but separated individual shrubs less well.
- Instance-based approaches delineated isolated shrubs better.
- Performance dropped in heterogeneous terrain and in regions with many boundaries.

---

## Figures

![Dataset annotations](images/triptych_dataset_annotations.png)

*Satellite imagery, polygon annotations and binary masks.*

![Radar comparison](images/radar_model_comparison.png)

*Comparison of the evaluated architectures.*

![Model comparison](images/model_comparison_best_case.png)

*Qualitative comparison in the best case.*

![Challenging case](images/challenging_case_water_boundary.png)

*A challenging scene with complex terrain and water boundaries.*

---

## Installation

The experiments were run on Google Colab. The notebooks install their dependencies with `pip` and clone Detectron2 from the official repository.

```bash
git clone https://github.com/facebookresearch/detectron2
python -m pip install -e detectron2
pip install -r requirements.txt
```

Detectron2 has no versioned release on PyPI, so it is installed from its GitHub source, following the [official installation guide](https://detectron2.readthedocs.io/en/latest/tutorials/install.html). The notebooks do not record the exact commit used. Package versions that could be recovered are listed in `requirements.txt`.

### Environment used for the experiments

- **GPU:** NVIDIA L4, Google Colab high-RAM runtime. Recorded in the notebook metadata of the five training notebooks. The mask generation notebook has no GPU recorded.
- **PyTorch:** 2.6, built for CUDA 12.4 (cu124). Recorded in the saved output of `Generacion_masks_binarias.ipynb`.
- **CUDA toolkit:** 12.5 (`nvcc` output in the same notebook).
- **Python:** 3.11 in the mask generation notebook and 3.12 in the PointRend notebook, which shows that the Colab sessions were not identical.
- **Detectron2:** version string `0.6` is printed by the mask generation notebook. The commit is not recorded.
- **Not recorded:** exact versions of most packages (rasterio, geopandas, albumentations, scikit-image and others), the `panopticapi` commit, and the torchvision version.

Because the environment was not fully recorded, the results may not be reproducible bit for bit. The code and configurations are those of the thesis.

---

## Repository structure

```text
notebooks/     -> mask generation, training and evaluation notebooks (see notebooks/README.md)
images/        -> figures and comparison plots
presentation/  -> slides for the oral presentation of the project
report/        -> master's thesis report
```

---

## Author

Ana Fuentes Rodríguez
BSc in Physics | MSc in Data Science and Computer Engineering, University of Granada

Supervisor: Siham Tabik Ouled Hrour

---

## Citation

If you use this work, please cite the original dataset and paper:

> Khaldi, R., Tabik, S., Puertas-Ruiz, S., Peña de Giles, J., Hódar Correa, J. A., Zamora, R., & Alcaraz Segura, D. (2024). Individual mapping of large polymorphic shrubs in high mountains using satellite images and deep learning. *International Journal of Applied Earth Observation and Geoinformation*, 134, 104191. https://doi.org/10.1016/j.jag.2024.104191
