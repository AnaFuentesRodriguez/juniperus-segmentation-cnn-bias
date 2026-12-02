# Images

Figures used in the README and the thesis analysis.

| File | What it shows |
|---|---|
| `triptych_dataset_annotations.png` | A satellite patch (a), the COCO polygon annotations drawn over it (b), and the resulting binary mask, with 0 as background and 1 as juniper (c). |
| `radar_model_comparison.png` | Radar chart of the global metrics on the FW set for Mask R-CNN, PointRend-Instances, Panoptic FPN, DeepLabV3+ and PointRend-Semantic. The axes are mIoU, F1 (S-IoU@0.5), R2 for density and an inverted RMSE, so that larger values are better on every axis. |
| `model_comparison_best_case.png` | Predictions of the six model configurations on a single FW patch (`Img_15.tif`), with the ground truth and the S-IoU@0.5 score and shrub count of each model. Mask R-CNN is the best result on this patch. |
| `challenging_case_water_boundary.png` | A coastal scene where the models produce false positives or miss the single shrub at the edge of the water. |

## Suggestions

**Fix before publishing**

- `radar_model_comparison.png`: the PointRend-Semantic line is in the legend, but I could not see it in the chart, so check that its values are plotted. The axis labels overlap the title and the F1 label, so re-render at a larger size.
- `model_comparison_best_case.png`: the file name and the README caption call this the best case in general. It is the best result for Mask R-CNN on one patch. Rename it or change the caption to say that.
- `challenging_case_water_boundary.png`: at this resolution the labels and the outlines are hard to read. Export it at a higher resolution.

**Add, if you have the data**

- A map of the study area in Sierra Nevada showing the PI and FW patches. This would make the spatial separation between the two sets visible. It needs the patch coordinates.
- The F1 against score-threshold curves for PI and FW. The thesis has them as Figure 7, and they can be regenerated from the notebook outputs.
- A figure of the polymorphic shapes of *Juniperus*, which the README mentions in the motivation.

**Licensing**

Several figures contain Google Earth imagery, and the satellite patches come from the same source. Check the terms of use before publishing them.
