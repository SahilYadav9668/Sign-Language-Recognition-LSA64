# Evaluating the Impact of Inter-Hand Spatial Features on Sign Language Recognition for Unseen Signers Using the LSA64 Dataset

## 1. Project Overview

This project investigates the impact of inter-hand spatial features on isolated sign language recognition using the LSA64 dataset.

The main objective is to evaluate whether incorporating information about the spatial relationship between both hands improves sign recognition performance, particularly when the model encounters signers whose data was not used during training.

The project compares three feature configurations using three machine learning approaches: Support Vector Machine (SVM), Random Forest (RF), and Gated Recurrent Unit (GRU).

The experiments focus on signer-independent recognition, where the model is evaluated on unseen signers to assess its ability to generalise beyond the individuals represented in the training data.

## 2. Research Objectives

The main research objectives are:

- Investigate the contribution of right-hand movement features to sign language recognition.
- Evaluate whether incorporating both-hand information improves recognition performance.
- Examine the additional contribution of explicit inter-hand spatial features.
- Compare the performance of SVM, Random Forest, and GRU models.
- Evaluate model generalisation using signer-held-out testing.
- Analyse recognition performance for one-handed and two-handed signs.
- Identify frequently confused sign classes and investigate model misclassification patterns.

## 3. Dataset

This project uses the LSA64 dataset, which contains isolated Argentine Sign Language videos.

Dataset characteristics:

| Property | Description |
|---|---|
| Dataset | LSA64 |
| Language | Argentine Sign Language |
| Total videos | 3,200 |
| Sign classes | 64 |
| Signers | 10 |
| Repetitions | 5 per class per signer |
| Video format | MP4 |
| Original resolution | 1920 × 1080 |
| Frame rate | Approximately 59.94 FPS |
| Average video duration | Approximately 2.13 seconds |

Each video represents an isolated sign performed by one of the ten signers.

Dataset source:

https://facundoq.github.io/datasets/lsa64/
## 4. Data Preprocessing and Feature Extraction

The project uses hand landmark information extracted from the videos.

Each detected hand contains 21 landmarks. The landmark information is processed to represent hand movement across video frames.

The extracted sequences are resampled to 32 frames to provide a consistent temporal representation across videos.

Three feature configurations are investigated.

### E1: Right-Hand Features

This configuration uses:

- Right-hand landmark trajectory information.
- Right-hand detection mask.

Feature shape: (3200, 32, 4)

### E2: Both-Hand Features

This configuration incorporates information from both hands.

It includes:

- Right-hand trajectory information.
- Left-hand trajectory information.
- Detection masks for both hands.

Feature shape: (3200, 32, 8)

### E3: Both-Hand Features with Inter-Hand Spatial Information

This configuration extends E2 by incorporating explicit spatial relationships between the hands.

Additional information includes:

- Relative displacement between hands.
- Inter-hand distance.
- Relative orientation.
- Temporal changes in spatial relationships.

Feature shape: (3200, 32, 16)

The purpose of E3 is to investigate whether these additional spatial relationships provide useful information for distinguishing signs.

## 5. Machine Learning Models

Three machine learning approaches are implemented.

### 5.1 Support Vector Machine (SVM)

SVM is used as a traditional machine learning baseline. It identifies decision boundaries that distinguish between different sign classes.

### 5.2 Random Forest (RF)

Random Forest combines multiple decision trees to perform classification. It is used to evaluate how effectively an ensemble-based approach handles the extracted hand movement and spatial features.

### 5.3 Gated Recurrent Unit (GRU)

GRU is a recurrent neural network designed to learn patterns in sequential data.

It processes hand movement features across time and learns temporal relationships that help distinguish different signs.

The implemented GRU architecture includes a GRU layer with 64 units, dropout, and a dense classification layer with 64 output classes.

## 6. Experimental Methodology

The project uses signer-held-out evaluation to assess generalisation to unseen individuals.

The dataset contains ten signers. Each evaluation fold holds out a signer for testing while the remaining signers provide training data.

The evaluation process is repeated across all ten signers.

For the SVM and Random Forest experiments, nine signers are used for training and one signer is held out for testing.

For the GRU experiments, eight signers are used for training, one signer is used for validation, and one signer is held out for testing.

The same three feature configurations are evaluated across the models.

The primary evaluation metric is Macro-F1 because it provides equal importance to each sign class. Accuracy and balanced accuracy are also considered.

## 7. Experimental Results

The following table presents the overall experimental results.

| Model | Configuration | Accuracy | Macro-F1 |
|---|---|---:|---:|
| GRU | E1 | 58.44% | 54.47% |
| GRU | E2 | 61.84% | 58.25% |
| GRU | E3 | 62.53% | 58.91% |
| Random Forest | E1 | 68.59% | 64.90% |
| Random Forest | E2 | 73.16% | 70.22% |
| Random Forest | E3 | 74.03% | 71.13% |
| SVM | E1 | 63.97% | 61.33% |
| SVM | E2 | 67.28% | 64.71% |
| SVM | E3 | 65.31% | 63.26% |

### Key Findings

- Random Forest with E3 achieved the highest overall performance, with 74.03% accuracy and 71.13% Macro-F1.
- Incorporating both-hand information generally improved recognition performance compared with E1.
- E3 provided additional improvements for Random Forest and GRU compared with E2.
- SVM achieved its best performance using E2 rather than E3.
- Explicit inter-hand spatial features did not provide consistent improvements across all models.

These findings indicate that the usefulness of inter-hand spatial information depends on the classification model.

## 8. Additional Analysis

Several supplementary analyses were conducted to investigate model performance in greater detail.

### 8.1 Signer-Level Analysis

Recognition performance was examined separately for each held-out signer to investigate variations in model generalisation.

### 8.2 One-Handed and Two-Handed Sign Analysis

The 64 sign classes were divided into:

- 42 one-handed sign classes.
- 22 two-handed sign classes.

This analysis investigates whether incorporating information from both hands provides greater benefits for two-handed signs.

### 8.3 Statistical Significance Testing

Paired Wilcoxon signed-rank tests were performed using signer-level results.

Holm correction was applied to account for multiple comparisons.

The comparison between Random Forest E2 and E1 showed statistically significant improvements in both accuracy and Macro-F1 after Holm correction.

### 8.4 Confusion Matrix Analysis

Confusion matrices were generated to examine relationships between actual and predicted sign classes.

Frequently confused sign pairs and class-wise misclassification counts were also calculated.

### 8.5 Manual Error Analysis

A structured manual error analysis was initiated to investigate representative misclassified videos.

The annotation process records visual observations, possible error categories, supporting evidence, and reviewer notes.

The manual review is intended to help identify potential reasons for classification errors rather than relying solely on numerical evaluation results.

## 9. Project Structure

The project follows the directory structure below.

Sign_Language_Recognition/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_Data_Understanding.ipynb
│   ├── 02_Data_Preprocessing.ipynb
│   ├── 03_Feature_Engineering.ipynb
│   ├── 04_SVM_Model.ipynb
│   ├── 05_Random_Forest_Model.ipynb
│   ├── 06_GRU_Model.ipynb
│   ├── 07_Model_Evaluation.ipynb
│   └── 08_Results_Comparison.ipynb
│
│
├── results/
│   ├── figures/
│   ├── metrics/
│   └── tables/   
│ 
│
└── README.md

The project structure separates raw and processed data, source code, experimental notebooks, trained models, reports, and evaluation outputs.

## 10. Technologies and Libraries

The project uses the following technologies:

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Scikit-learn
- TensorFlow / Keras
- Matplotlib
- Seaborn
- MediaPipe
- OpenCV

## 11. Running the Project

### Prerequisites

Install Python and the required libraries.

The project was developed using a Python environment containing the libraries listed in Section 10.

### Execution

1. Download the LSA64 dataset.
2. Place the original video files inside `data/raw/`.
3. Configure the project paths and environment.
4. Execute the notebooks in their numerical order.
5. Perform data preprocessing and feature extraction.
6. Train the SVM, Random Forest, and GRU models.
7. Evaluate the models using signer-held-out testing.
8. Execute the results comparison notebook.
9. Review the generated tables, metrics, and figures in the `results/` directory.

Run the notebooks using Jupyter Notebook or Visual Studio Code.

## 12. Limitations

The project has several limitations.

- Hand detection coverage is imbalanced between the two hands. The observed left-hand detection coverage is approximately 18.85%, compared with 82.13% for the right hand.
- Missing or incorrectly detected landmarks can affect feature quality.
- The experiments use isolated signs rather than continuous sign language sentences.
- The dataset contains only ten signers, which limits the diversity of signer characteristics.
- Explicit inter-hand spatial features do not improve every classification model.
- The manual error analysis requires visual inspection before conclusions about specific misclassification causes can be established.

## 13. Conclusion

This project evaluates the contribution of inter-hand spatial information to isolated sign language recognition under unseen-signer conditions.

The experimental findings show that incorporating both-hand information generally improves classification performance. However, the additional inter-hand spatial features provide model-dependent benefits.

Random Forest using E3 achieved the highest overall performance among the evaluated approaches.

The results highlight the importance of feature representation, model selection, and signer-independent evaluation when developing sign language recognition systems.

## 14. Future Work

Potential directions for future research include:

- Improving hand landmark detection and handling missing landmarks.
- Investigating additional spatial and temporal features.
- Evaluating attention-based and transformer-based sequence models.
- Testing the system on larger sign language datasets.
- Extending isolated sign recognition to continuous sign language recognition.
- Investigating robustness under different recording conditions.