# LumbarSpineData

Data and code for the article **"Modality Contributions in Multilabel Classification of Lumbar Spine Pathologies Using MRI and Radiology Remarks"** by Zara, Huma Tauseef, Shahan Yamin Siddiqui, Abdul Khader Jilani Saudagar, Modhi Al Alshaikh, Muhammad Adnan Khan, and Muhammad Amir Khan (submitted to *Diagnostics*, MDPI).

The study asks how much the MRI and the radiologist's remarks each contribute when a model classifies five lumbar-spine findings for each patient. A DINOv3 + BioClinicalBERT fusion model is compared with image-only, text-only, and lexical (keyword and TF-IDF) models on the same patients, and the comparison is repeated in a five-fold patient-level cross-validation.

The dataset is also published on figshare: <https://doi.org/10.6084/m9.figshare.35003527.v4>

## Contents

| Path | Contents | In the article |
|---|---|---|
| `Data/` | De-identified lumbar-spine MRI images (the same files as the figshare release) | Section 2.1 |
| `LumbarSpineData_radiology_remarks.csv` | The radiology remark and diagnostic labels of each patient, keyed by `public_id`; see `README_radiology_remarks.txt` | Section 2.1 |
| `notebooks/File_S1_Analysis_Notebook.ipynb` | Main analysis: data preparation, feature extraction, training, evaluation, and robustness analyses | File S1 |
| `notebooks/File_S3_Lexical_Baselines_and_Cross_Validation.ipynb` | Keyword and TF-IDF baselines and the five-fold cross-validation, with their printed results | File S3 |
| `results/Table_S1_Split_and_Test_Predictions.csv` | Partition of each of the 435 analysed patients, and the reference labels and model outputs for the 44 test patients | Table S1 |
| `requirements.txt` | Python packages, with the versions used in the study | Section 2.13 |

## Data

- 459 lumbar-spine MRI examinations from Rabia Welfare Hospital, Lahore, Pakistan, acquired during routine clinical care on a 0.3-T Hitachi AIRIS II system. Each examination contains T1- and T2-weighted axial and sagittal series.
- Each patient has the reporting radiologist's remark and diagnostic labels in 10 categories. The study modelled five of them: Normal Spine, Diffuse Disc Bulge, Disc Bulge, Disc Protrusion, and Spinal Canal Stenosis.
- After the inclusion criteria were applied, 435 patients were analysed: 348 for training, 43 for validation, and 44 for the held-out test. `results/Table_S1_Split_and_Test_Predictions.csv` lists each of them with their partition.
- Every file uses study identifiers (`public_id`). No hospital identifiers are included.

### Columns of Table S1

| Column | Meaning |
|---|---|
| `public_id` | Study identifier |
| `split` | `train`, `validation`, or `test` |
| `true__<label>` | Reference label (0 or 1) |
| `image_prob__<label>` | Probability from the image-only DINOv3 ensemble |
| `text_linear_prob__<label>` | Probability from the linear BioClinicalBERT model |
| `fusion_prob__<label>` | Probability from the DINOv3 + BioClinicalBERT fusion ensemble |
| `keyword_pred__<label>` | Prediction of the keyword rules (0 or 1) |
| `tfidf_lr_prob__<label>` | Probability from the TF-IDF + logistic regression model |

`<label>` is one of `Normal_Spine`, `Diffuse_Disc_Bulge`, `Disc_Bulge`, `Disc_Protrusion`, and `Spinal_Canal_Stenosis`. All columns except `public_id` and `split` are filled for the 44 test patients only.

## Reproducing the analyses

You will need:

- Google Colab with a GPU (the study used an A100) and Google Drive.
- A Hugging Face account with access to the gated DINOv3 model `facebook/dinov3-vits16-pretrain-lvd1689m`. Request access on the model page, then save your access token as a Colab secret named `HF_TOKEN`. BioClinicalBERT (`emilyalsentzer/Bio_ClinicalBERT`) is public.

Steps:

1. Copy `Data/` and `LumbarSpineData_radiology_remarks.csv` to your Google Drive.
2. Open `notebooks/File_S1_Analysis_Notebook.ipynb` in Colab. Its first cell lists the Google Drive paths the notebook uses; change them to your own folders.
3. Run File S1 from top to bottom. Each section reads the files saved by the sections before it, so run a section within one Colab session.
4. Run `notebooks/File_S3_Lexical_Baselines_and_Cross_Validation.ipynb`. Part 1 runs on a CPU in a few minutes and reproduces the keyword and TF-IDF results in Table 6. Part 2 needs a GPU and took about four hours in our run; it reproduces Table 13 and Figure 6. Part 2 saves its progress after every model, so if Colab disconnects, run it again and it continues where it stopped.

**Starting from the public files.** The first data-preparation cells of File S1 read the hospital's internal spreadsheet, which also contains hospital identifiers and is therefore not shared. The public remarks file holds the same remarks and labels under `public_id`. To start from the public data, point those cells to `LumbarSpineData_radiology_remarks.csv` and use Table S1 for the analysed patients and their partitions. Some column names may need to be mapped.

**Random seeds.** Model development used seeds 42, 52, and 62. The cross-validation used seed 42 for the fold assignment and for training.

## Ethics

The study was approved by the Research Ethics Institutional Review Board, Office of Research Innovation and Commercialization, Lahore College for Women University, Lahore, Pakistan (Research Ethics Certificate No. ORIC/LCWU/595, 18 December 2025). The Board waived patient consent, including for public release of the de-identified data (letter No. ORIC/LCWU/378, 24 November 2026). Rabia Welfare Hospital permitted the use of its records for this research and the public sharing of the de-identified dataset.

## Licence

- Code (`notebooks/`): MIT licence, see `LICENSE`.
- Data (`Data/`, `LumbarSpineData_radiology_remarks.csv`, and `results/`): Creative Commons Attribution 4.0 International (CC BY 4.0), the same licence as the figshare release.

## Citation

The article citation will be added here after publication. Please also cite the dataset:

> Zara. LumbarSpineData [Dataset]. figshare, 2026. <https://doi.org/10.6084/m9.figshare.35003527.v4>

## Contact

Muhammad Adnan Khan (corresponding author): adnan@gachon.ac.kr
