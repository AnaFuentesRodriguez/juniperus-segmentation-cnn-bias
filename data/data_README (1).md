# Data

The dataset is **not stored in this repository**. Download it from its original source and place it in the folder layout described below.

## Source

*JuniperMapper: AI for Shrub Delineation (DATA)*, released by Khaldi et al. (2024) on Zenodo:
[https://zenodo.org/records/10058715](https://zenodo.org/records/10058715)

Check the licence and terms of use on the Zenodo record before redistributing any part of the data.

## Subsets

**PI (Photo Interpretation)** contains 712 image patches of 448 × 448 pixels, about 3,582 m² each, taken from high-resolution RGB imagery at 13 cm per pixel. Experts digitised the outline of every *Juniperus* in each patch by hand, as polygons. The patches are split into three spatially and temporally independent partitions:

| Partition | Images | Shrubs |
|---|---|---|
| Train | 570 | 5,459 |
| Validation | 67 | 660 |
| Test | 75 | 690 |

**FW (Field Work)** contains 124 image patches of 420 × 336 pixels, about 2,551 m² each, from the same kind of RGB imagery. The patches cover three areas where the team carried out a detailed field survey. Field staff recorded the position of every shrub with centimetric differential GPS, and the outlines were then adjusted by hand on the image. FW contains 1,771 annotated shrubs and is used only as an independent test set. Its patches do not overlap spatially with the PI patches, and the mean distance between the two sets is 433 m.

Both subsets store their annotations in COCO format (`.json`). The two subsets together contain 8,580 shrubs.

## Expected folder layout

The notebooks read and write inside a base folder in Google Drive, set by the `BASE` variable at the top of each notebook:

```text
MyDrive/juniper_mapper/JuniperMapper/
├── Photo_Interpretation_Data/
│   └── Test/
│       └── Annotations/Test.json     # COCO annotations for the PI test set
├── Field_Work_Data/                  # folder name to confirm against the Zenodo archive
├── DeepLabV3/output_PI/              # written by DeepLabV3.ipynb
├── PointRend/output_PI/              # written by Semantic_PointRend.ipynb
├── PointRend/output_FW/              # written by Semantic_PointRend.ipynb
└── PointRend_instance/output_PI/     # written by Instances_PointRend.ipynb
```

The paper and the thesis do not name the FW folder, and the notebooks do not read it directly from the paths above. Check the folder name in the Zenodo archive. The other subfolders also depend on the archive and on the notebook configuration. If your Drive layout differs, change `BASE` in each notebook.

## Derived data

The binary semantic masks are not included. Each mask is a GeoTIFF with the same size and format as its source image, where 1 marks juniper and 0 marks background. The notebook `notebooks/Generacion_masks_binarias.ipynb` creates them from the COCO polygons. Run it before the semantic models.

## Notes

- Do not commit the dataset, the masks or the model outputs to this repository. The `.gitignore` is set up to keep them out.
- If you want to share the generated masks, publish them separately with their own citation and licence.
