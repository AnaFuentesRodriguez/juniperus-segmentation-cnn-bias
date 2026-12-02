# Juniperus Segmentation and CNN Bias Analysis

Deep learning segmentation of polymorphic *Juniperus* shrubs in high-mountain satellite imagery, comparing semantic, instance and panoptic architectures and studying CNN texture bias.

> **Repository note.** This is the complete, extended version of the project. The code used in the master's thesis (TFM) was published in a separate repository that only contains the model configurations and training code: [AnaFueRo/TFM-Juniper_Models](https://github.com/AnaFueRo/TFM-Juniper_Models). This repository also includes the binary mask generation code, the notebooks for the full pipeline, the figures, and the presentation. Please use this one as the main reference.

---

## Overview

Monitoring long-lived shrubs such as *Juniperus* helps to track vegetation change in high-mountain ecosystems. Manual field surveys are slow and limited in area, so this project studies whether deep learning can delineate individual shrubs in high-resolution satellite imagery.

The main question is how well different segmentation architectures generalise when the shrubs have very different shapes and the terrain is complex. A particular focus is the **texture bias of CNNs**: the tendency of convolutional networks to rely on texture rather than shape, which matters because *Juniperus* has a highly polymorphic morphology.

This work builds on Khaldi et al. (2024), *International Journal of Applied Earth Observation and Geoinformation*, 134, 104191, which introduced the dataset and the Mask R-CNN baseline: [doi:10.1016/j.jag.2024.104191](https://doi.org/10.1016/j.jag.2024.104191).

---

## Dataset

The dataset is *JuniperMapper: AI for Shrub Delineation (DATA)*, released on Zenodo: [https://zenodo.org/records/10058715](https://zenodo.org/records/10058715). It is not included in this repository. See [`data/README.md`](data/README.md) for the folder layout.

| Subset | Description | Use |
|---|---|---|
| **PI** (Photo Interpretation) | 6,809 *Juniperus* individuals in 712 patches, digitised by experts on satellite imagery | Training, validation and internal test |
| **FW** (Field Work) | 1,771 shrubs in 124 patches from three field sites, located with differential GPS | External evaluation of generalisation |

The imagery is Google Earth RGB at 13 cm per pixel, over Sierra Nevada in southern Spain. Together the two subsets contain 8,580 shrubs.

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

The thesis results on the FW set (Table 5 of the thesis, score threshold 0.50):

| Model | F1 (S-IoU@0.5) | mIoU | Coverage RMSE | Density R² |
|---|---|---|---|---|
| Mask R-CNN | 77.87 % | 0.82 | 6.62 % | 0.91 |
| PointRend-Instances | 74.17 % | 0.83 | 4.49 % | 0.83 |
| Panoptic FPN | 72.66 % | 0.81 | 5.45 % | 0.85 |
| DeepLabV3+ | 70.19 % | 0.83 | 2.96 % | 0.63 |
| PointRend-Semantic | 67.49 % | 0.79 | 6.19 % | 0.44 |

- Mask R-CNN gives the best individual detection and the best density estimate, and it is the most stable between PI and FW.
- PointRend-Instances and DeepLabV3+ give the most spatially coherent masks (highest mIoU). DeepLabV3+ has a lower per-shrub F1, which the thesis attributes to its tendency to merge neighbouring crowns.
- The texture of *Juniperus* crowns, with rough surfaces and sharp irregular edges, shapes which architectures do best. The thesis discusses this under CNN texture bias.
- Limitations include a single region, a single dominant species, a fixed set of hyperparameters, and uncertainty in the ground truth where crowns overlap.

---

## Figures

![Dataset annotations](images/triptych_dataset_annotations.png)

*Satellite patch, polygon annotations and binary mask.*

![Radar comparison on FW](images/radar_model_comparison_FW.png)

*Normalised metrics on the FW set. 1 is the best model on each axis.*

![Best qualitative result for Mask R-CNN](images/qualitative_maskrcnn_best_Img15.png)

*Predictions of the six model configurations on one FW patch.*

![Challenging case](images/challenging_case_water_boundary.png)

*A coastal scene where the models produce false positives or miss shrubs at the edge of the water.*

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
data/          -> how to obtain the dataset and the expected folder layout
images/        -> figures and comparison plots (see images/README.md)
presentation/  -> slides for the oral defence of the thesis (see presentation/README.md)
report/        -> master's thesis report (see report/README.md)
```

---

## Author

Ana Fuentes Rodríguez
MSc in Data Science and Computer Engineering (Máster en Ciencia de Datos e Ingeniería de Computadores), University of Granada

Supervisor: Siham Tabik Ouled Hrour

---

## Citation

If you use this work, please cite the original dataset and paper:

> Khaldi, R., Tabik, S., Puertas-Ruiz, S., Peña de Giles, J., Hódar Correa, J. A., Zamora, R., & Alcaraz Segura, D. (2024). Individual mapping of large polymorphic shrubs in high mountains using satellite images and deep learning. *International Journal of Applied Earth Observation and Geoinformation*, 134, 104191. https://doi.org/10.1016/j.jag.2024.104191
