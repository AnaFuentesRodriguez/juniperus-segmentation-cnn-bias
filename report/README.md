# Report

Master's thesis (Trabajo Fin de Máster) submitted to the Master's in Data Science and Computer Engineering (Máster en Ciencia de Datos e Ingeniería de Computadores), University of Granada, academic year 2025/2026.

**Title:** *Segmentación de especies de arbustos polimorfos de alta montaña en imágenes aéreas: explotar los sesgos de las CNNs*
(English: *Segmentation of polymorphic high-mountain shrub species in aerial imagery: exploiting CNN biases*)

**Author:** Ana Fuentes Rodríguez
**Supervisor:** Siham Tabik Ouled Hrour

## Contents

The thesis covers:

- Ecological background and the motivation for automatic mapping of *Juniperus*
- Literature review of Mask R-CNN, DeepLabV3+, PointRend and Panoptic FPN
- The study area in Sierra Nevada and the two datasets (PI and FW)
- Methodology: data preparation, model configuration and evaluation metrics
- Results for each architecture, comparisons between PI and FW, and a qualitative error analysis
- Conclusions and limitations

The thesis is in Spanish. The file is the version as submitted.

## Key results

On the FW set (the external evaluation), Mask R-CNN gives the best per-shrub F1 (77.87 % with S-IoU at 0.5 and score threshold 0.50) and the best density estimate (R² = 0.91). PointRend-Instances and DeepLabV3+ have the highest mIoU (0.83). See the conclusions of the thesis for the full analysis.

## Errata

Figure 5 of the submitted thesis (the radar chart of normalised FW metrics) contains errors. The corrected chart is [`images/radar_model_comparison_FW.png`](../images/radar_model_comparison_FW.png). It is built from the values in Table 5, so the table and the text of the thesis are not affected.

## Related material

- Dataset and original paper: see the main [README](../README.md).
- Code and configurations: see the `notebooks/` folder.
- Earlier repository with the model code only, cited in the thesis: [AnaFueRo/TFM-Juniper_Models](https://github.com/AnaFueRo/TFM-Juniper_Models).

## Rights

The thesis is the work of its author. Ask the author before reusing the text or figures.
