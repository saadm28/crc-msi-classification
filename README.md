# Predicting MSI in colorectal cancer from tissue slides and clinical data

**Can routine pathology slides, combined with a patient's clinical record, flag the colorectal cancers that respond to immunotherapy?** This project trains deep-learning models on 193,000 tissue images from The Cancer Genome Atlas (TCGA), then combines each patient's image-based score with their clinical data in a hybrid model. On held-out patients, the hybrid model identified every MSI case.

This was my MSc Data Science research project at the University of Sheffield (2024).

## Why it matters

About 15% of colorectal cancers are **microsatellite instable (MSI)**. MSI matters clinically: these tumours respond well to immunotherapy and are a marker for Lynch syndrome. MSI status is normally confirmed with lab tests (immunohistochemistry or PCR) that aren't run for every patient everywhere. The tissue slides, on the other hand, are made for almost every patient. A model that reads MSI from those slides could be a cheap first-pass screen for who should be tested.

## Approach

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/pipeline_dark.svg">
  <img alt="Pipeline: 193k H&amp;E tissue tiles go through a ResNet-50 to give a per-patient image score; that score and the patient's clinical record (age, stage, lymph nodes, location) feed a Random Forest that predicts MSI or MSS for each patient." src="figures/pipeline_light.svg" width="100%">
</picture>

1. **Image models.** Compared three ImageNet-pretrained CNNs: ResNet-50, VGG-19 and EfficientNet-B0. Each had a frozen backbone and a trainable head with dropout and L2 regularisation, trained on 74,728 tiles with balanced classes, with a further 18,681 held out.
   - Training used early stopping and learning-rate scheduling.
   - ResNet-50 was tuned across 6 configurations of learning rate, dropout, layer width, L2 strength and optimiser.
2. **Patient-level scores.** Tile predictions from the best model (ResNet-50) are averaged into one image score per patient, linked to the patient's TCGA record through the tile filenames.
3. **Hybrid model.** A Random Forest combines the image score with cleaned and encoded clinical features: age, stage, lymph nodes removed and invaded, tumour location and more. It was trained on the 128 patients who have both slides and clinical records.

## Results

### Image models (tile level)

ResNet-50 was clearly the strongest of the three architectures. The scores below are on 18,681 held-out tiles.

| Model | Accuracy | F1 | MCC |
|---|---|---|---|
| **ResNet-50** | **87.9%** | **0.88** | **0.76** |
| EfficientNet-B0 | 83.2% | 0.83 | — |
| VGG-19 | 79.9% | 0.80 | — |

### Hybrid model (patient level)

Adding clinical data to the image score, the hybrid model classified **25 of 26 held-out patients correctly**:

- **all 7 MSI patients were identified**, with no MSI cancer missed
- **18 of 19 MSS patients were classified correctly**, with one flagged as MSI
- **MCC 0.91**, a balanced measure that accounts for MSI being the rarer class

Missing an MSI patient is the costly error, because they would miss out on immunotherapy and Lynch syndrome screening. A screening tool should be built to catch every MSI case, which is how this model behaved.

### What drives the prediction

<img src="figures/feature_importance.png" alt="Random Forest feature importance: the image score is by far the most important feature, followed by age at diagnosis, lymph nodes removed, overall stage and tumour location" width="640">

- **The image score carries about half of the model's decision.** The slides hold most of the signal.
- **Next come age at diagnosis, lymph nodes removed, overall stage and tumour location** (right colon and caecum). These match MSI tumours' known clinical profile: they are more often right-sided, tend to be found at an earlier stage, and usually have more lymph nodes removed at surgery. That suggests the model is picking up real clinical signal rather than noise.

### Caveats

- **Small test set.** The patient-level results come from a single split of 128 patients, so each test patient is worth about 4 points of accuracy. Treat them as promising rather than conclusive.
- **Tile scores may be optimistic.** The tile-level held-out set was split by tile, not by patient, so the same patients' tissue appears in training. The per-patient scores also average over all of a patient's tiles, including ones the model trained on. The comparison between architectures is still like-for-like.
- **Next step:** re-evaluate on the dataset's official patient-level test split with cross-validation. That would also separate how much of the gain comes from clinical data versus from averaging tiles per patient.

## Data

<img src="figures/msi_tile_example.png" alt="Example H&E tissue tile from an MSI colorectal tumour" width="160" align="right">

- **Tissue images:** [Kather, 2019, *Histological images for MSI vs. MSS classification in gastrointestinal cancer, FFPE samples*](https://doi.org/10.5281/zenodo.2530835) (Zenodo, CC BY 4.0). These are 224×224 tiles of TCGA colorectal tumour slides, tumour-detected and colour-normalised.
- **Clinical data:** public TCGA colon adenocarcinoma (COAD) patient records, available from the [GDC data portal](https://portal.gdc.cancer.gov/projects/TCGA-COAD).

No data is included in this repo.

## Repository

| Notebook | What it does |
|---|---|
| [`01_resnet50.ipynb`](notebooks/01_resnet50.ipynb) | Trains and evaluates the ResNet-50 tile classifier, the final configuration from tuning |
| [`02_vgg19.ipynb`](notebooks/02_vgg19.ipynb) | VGG-19 baseline |
| [`03_efficientnet_b0.ipynb`](notebooks/03_efficientnet_b0.ipynb) | EfficientNet-B0 baseline |
| [`04_patient_data_and_image_scores.ipynb`](notebooks/04_patient_data_and_image_scores.ipynb) | Cleans the clinical data and builds per-patient image scores |
| [`05_hybrid_model.ipynb`](notebooks/05_hybrid_model.ipynb) | Trains the hybrid Random Forest, then runs evaluation and feature importance |

To run them:

```bash
pip install -r requirements.txt
```

Then place the data where the notebooks expect it:
- `Data/Training_Data/{MSI,MSS}/` for the training tiles
- `Data/ALL_IMAGES/{MSI,MSS}/` for all tiles
- `Data/tcga-clinical patient metadata_COAD.xlsx` for the clinical data

The notebooks are kept as they were originally run, with Python 3.9 and TensorFlow 2.17 on an Apple-silicon GPU.

## Acknowledgements

Supervised by Dr Zeyneb Kurt at the University of Sheffield. The tissue dataset is from Kather et al., [*Deep learning can predict microsatellite instability directly from histology in gastrointestinal cancer*](https://doi.org/10.1038/s41591-019-0462-y), Nature Medicine (2019). Clinical data comes from The Cancer Genome Atlas.

## License

MIT for the code. The data remains under its original licenses.
