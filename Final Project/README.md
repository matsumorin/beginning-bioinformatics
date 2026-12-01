# MicrobeID: Bacterial Species Classification Using Petri-Dish Images

## Project Overview

MicrobeID is a bioinformatics project that uses machine learning to classify bacterial species based on images of bacterial colonies grown on petri dishes. The project investigates whether visual characteristics of bacterial colonies, growth-medium information, or a combination of both can be used to distinguish between three bacterial species:

- *Escherichia coli*
- *Klebsiella pneumoniae*
- *Pseudomonas aeruginosa*

Three models were developed and evaluated: an image-only model, a medium-only model, and a combined model using both image and growth-medium information.

## Datasets

The project uses two publicly available datasets obtained from Mendeley Data. The datasets contain images of bacterial colonies grown on different culture media.

The notebook downloads the datasets directly from Mendeley Data and extracts them into the Google Colab environment. The images are then organized into manifests and processed for model training and evaluation.

The main comparison dataset contains 18,432 images representing the three bacterial species. *Staphylococcus aureus* was excluded from the main comparison because it was only represented on BHI medium.

Dataset sources and additional information are provided in the references/dataset_sources.md file and the project notebook.

## Methods and Workflow

The project follows these main steps:

1. **Dataset Preparation:** Downloading and extracting the datasets.
2. **Manifest Generation:** Organizing image information, identifying species and growth media, and handling duplicates.
3. **Train/Test Splitting:** Creating training and testing sets while keeping images from the same petri dish in the same split.
4. **Image Preprocessing:** Resizing and preparing images for model input.
5. **Image-Only Model:** Using MobileNetV2 to classify bacterial species based on colony images.
6. **Medium-Only Model:** Using logistic regression to classify species based only on growth-medium information.
7. **Combined Model:** Combining image features with growth-medium information.
8. **Model Comparison:** Comparing the performance of all three models using testing accuracy and classification metrics.

## Results

The final testing accuracies were:

| Model | Testing Accuracy |
|---|---:|
| Image-only | 93.43% |
| Medium-only | 37.83% |
| Combined | 94.00% |

The combined model achieved the highest accuracy, although its improvement over the image-only model was relatively small. The medium-only model performed considerably worse, suggesting that visual characteristics of bacterial colonies provided more useful information for distinguishing the species than growth-medium information alone.

Confusion matrices and classification reports are included in the notebook.

## Repository Contents

- `Final Project/MicrobeID_Complete_Working_Notebook_v3_(1) (1).ipynb` — Main notebook containing dataset preparation, preprocessing, model development, evaluation, and results.
- `README.md` — Project overview and instructions.
- `ai_usage.md` — Description of AI assistance used during the project.
- `results/model_comparison.csv` — CSV file containing the testing accuracy results for all three models.
- `results/model_results.md` — Summary of the model performance results.
- `references/dataset_sources.md` — Information and sources for the datasets used in the project.

## How to Run the Notebook

The notebook is designed to run in Google Colab.

1. Open the notebook using Google Colab.
2. Select a runtime and run the notebook cells in order.
3. The notebook downloads the public datasets directly into the Colab environment.
4. Follow the dataset preparation and preprocessing steps before training the models.
5. Run the model evaluation and comparison sections to examine the results.

The image-only model training process can take a considerable amount of time, depending on the available hardware. Previously trained models and checkpoint files can also be used to restore progress without repeating completed training steps.

## Limitations

The project focuses on three bacterial species and two growth media. The results may not apply to other bacterial species, culture conditions, or image datasets. Additionally, the models classify species based on the available dataset and should not be considered a replacement for laboratory identification methods.

## Reproducibility

The notebook contains the code needed to download and process the datasets, train the models, and evaluate their performance. The datasets are publicly available through Mendeley Data, and the notebook includes checkpoint instructions for restoring previously completed work.
