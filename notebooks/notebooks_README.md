# Notebooks

Mask generation, training and evaluation notebooks for the *Juniperus* segmentation project. All notebooks were developed for **Google Colab** and expect the dataset to be mounted from Google Drive (`/content/drive`).

## Suggested order

| # | Notebook | Purpose |
|---|---|---|
| 1 | `Generacion_masks_binarias.ipynb` | Converts the polygon annotations into binary masks (1 = juniper, 0 = background) for the semantic models. |
| 2 | `MaskRCNN.ipynb` | Mask R-CNN (ResNet-101-C4) baseline from Khaldi et al. (2024). |
| 3 | `Instances_PointRend.ipynb` | PointRend for instance segmentation. |
| 4 | `Semantic_PointRend.ipynb` | PointRend for semantic segmentation. |
| 5 | `DeepLabV3.ipynb` | DeepLabV3+ for semantic segmentation. |
| 6 | `PanopticFPN.ipynb` | Panoptic FPN. |

## Before you run

- Mount Google Drive and set the dataset paths in the first cells. The paths are those of the original project and must be adapted to your own folder structure.
- Each notebook clones and installs Detectron2 from GitHub. Run the installation cells first, and restart the runtime if Colab asks you to.
- `PanopticFPN.ipynb` also installs `panopticapi` from GitHub.
- The training notebooks were run on an NVIDIA L4 GPU in Colab's high-RAM runtime, as recorded in each notebook's metadata. The mask generation notebook has no GPU recorded.

## Notes

- The semantic models (DeepLabV3+ and PointRend-Semantic) need the binary masks from notebook 1.
- The number of iterations and the learning rates are set inside each notebook and match the table in the main README.
