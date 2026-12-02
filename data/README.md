# Data

The dataset is **not stored in this repository**. Download it from its original source and place it in the folder layout described below.

## Source

*JuniperMapper: AI for Shrub Delineation (DATA)*, released by Khaldi et al. (2024):
[https://zenodo.org/records/10058715](https://zenodo.org/records/10058715)

The dataset has two subsets:

- **PI (Photo Interpretation):** 8,580 *Juniperus* individuals digitised by botanists on satellite imagery. Used for training, validation and internal testing.
- **FW (Field Work):** 1,771 shrubs measured in the field with differential GPS. Used for external evaluation.

Check the licence and terms of use on the Zenodo record before redistributing any part of the data.

## Expected folder layout

The notebooks read and write inside a base folder in Google Drive, defined by the `BASE` variable at the top of each notebook:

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

Only the paths above are confirmed by the notebooks. Other subfolders depend on the Zenodo archive and on the notebooks' configuration. If your Drive layout differs, change `BASE` in each notebook.

## Derived data

The binary masks used by the semantic models are not included. They are generated from the polygon annotations by `notebooks/Generacion_masks_binarias.ipynb`. Run that notebook before the semantic models.

## Notes

- Do not commit the dataset, the masks or the model outputs to this repository. The `.gitignore` is set up to keep them out.
- If you want to share the generated masks, publish them separately with their own citation and licence.
