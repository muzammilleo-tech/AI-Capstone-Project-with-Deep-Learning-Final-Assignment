# AI Capstone: Land Classification using Keras and PyTorch

## Project Overview

This capstone project implements a comprehensive machine learning pipeline for satellite image classification, distinguishing between agricultural and non-agricultural land. The project compares different deep learning frameworks (Keras and PyTorch) and explores advanced architectures including Vision Transformers (ViT).

**Total Points: 100**
**Passing Score: 70%**

---

## Project Structure

```
JupiterNotebooksAICAPCTONE/
├── Module_1_Data_Loading/
│   ├── Lab_1_Memory_vs_Generator_Data_Loading.ipynb
│   ├── Lab_2_Data_Augmentation_Keras.ipynb
│   └── Lab_3_Data_Augmentation_PyTorch.ipynb
├── Module_2_Model_Training/
│   ├── Lab_4_Keras_Classifier.ipynb
│   ├── Lab_5_PyTorch_Classifier.ipynb
│   └── Lab_6_Comparative_Analysis.ipynb
├── Module_3_Vision_Transformers/
│   ├── Lab_7_ViT_Keras.ipynb
│   ├── Lab_8_ViT_PyTorch.ipynb
│   └── Lab_9_Integration_Evaluation.ipynb
├── data/
│   └── images_dataSAT/
│       ├── class_0_non_agri/
│       └── class_1_agri/
├── utils/
│   ├── data_loader.py
│   ├── model_utils.py
│   └── visualization.py
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Course Labs and Requirements

### **Module 1: Data Loading and Augmentation**

#### **Question 1: Comparison of Memory-Based and Generator-Based Data Loading (10 points)**
**File:** `Module_1_Data_Loading/Lab_1_Memory_vs_Generator_Data_Loading.ipynb`

- **Task 1:** Determine the shape (dimensions) of a single image in the `image_data` variable
- **Task 2:** Display the first four images from `./images_dataSAT/class_0_non_agri/` directory
- **Task 3:** Create a sorted list named `agri_images_paths` containing full file paths of all images in the agricultural directory
- **Task 4:** Count the total number of images in `./images_dataSAT/class_1_agri/` directory

---

#### **Question 2: Data Loading and Augmentation Using Keras (8 points)**
**File:** `Module_1_Data_Loading/Lab_2_Data_Augmentation_Keras.ipynb`

- **Task 1:** Create `all_image_paths` list containing paths from both `class_0_non_agri` and `class_1_agri` folders
- **Task 2:** Create temporary list `temp` binding image paths and labels; print 5 random samples
- **Task 3:** Generate a data batch (batch size = 8) using `custom_data_generator` function
- **Task 4:** Create validation data with batch size of 8

---

#### **Question 3: Data Loading and Augmentation Using PyTorch (10 points)**
**File:** `Module_1_Data_Loading/Lab_3_Data_Augmentation_PyTorch.ipynb`

- **Task 1:** Define `custom_transform` pipeline with:
  - Image size: 64 x 64 pixels
  - RandomHorizontalFlip: probability 0.5
  - RandomVerticalFlip: probability 0.2
  - RandomRotation: 45 degrees
- **Task 2:** Load dataset using `datasets.ImageFolder` with `custom_transform`
- **Task 3:** Print class names and indices from `imagefolder_dataset`
- **Task 4:** Retrieve and display image shapes from a batch in `imagefolder_loader`
- **Task 5:** Display images in the custom loader batch

---

### **Module 2: Model Training and Evaluation**

#### **Question 4: Train and Evaluate a Keras-Based Classifier (12 points)**
**File:** `Module_2_Model_Training/Lab_4_Keras_Classifier.ipynb`

- **Task 1:** Walk through `dataset_path` to create `fnames` list of all image files
- **Task 2:** Create `validation_generator`
- **Task 3:** Count total number of CNN model layers
- **Task 4:** Create and compile a CNN with 4 Conv2D and 5 Dense layers
- **Task 5:** Define checkpoint callback with maximum accuracy monitoring
- **Task 6:** Plot training and validation loss curves

---

#### **Question 5: Implement and Test a PyTorch-Based Classifier (20 points)**
**File:** `Module_2_Model_Training/Lab_5_PyTorch_Classifier.ipynb`

- **Task 1:** Explain the usefulness of random initialization
- **Task 2:** Define `train_transform` pipeline
- **Task 3:** Define `val_transform` pipeline
- **Task 4:** Create `val_loader` for validation dataset
- **Task 5:** Explain the purpose of `tqdm`
- **Task 6:** Explain why `train_loss`, `train_correct`, and `train_total` are reset every epoch
- **Task 7:** Explain why `torch.no_grad()` is used in validation loop
- **Task 8:** List two metrics used to evaluate training performance
- **Task 9:** Plot model training loss
- **Task 10:** Retrieve predictions `all_preds` and ground truth `all_labels` from `val_loader`

---

#### **Question 6: Comparative Analysis of Keras and PyTorch Models (10 points)**
**File:** `Module_2_Model_Training/Lab_6_Comparative_Analysis.ipynb`

- **Task 1:** Explain what `preds > 0.5` does in: `preds = (preds > 0.5).astype(int).flatten()`
- **Task 2:** Print Keras model metrics using `print_metrics`
- **Task 3:** Explain the significance of the F1-score
- **Task 4:** Print PyTorch model metrics using `print_metrics`
- **Task 5:** Count false negatives in the PyTorch confusion matrix

---

### **Module 3: Vision Transformers**

#### **Question 7: Vision Transformers in Keras (10 points)**
**File:** `Module_3_Vision_Transformers/Lab_7_ViT_Keras.ipynb`

- **Task 1:** Load and summarize a pre-trained CNN model using `load_model()` and `summary()`
- **Task 2:** Identify the feature extraction layer in `feature_layer_name`
- **Task 3:** Define hybrid model using `build_cnn_vit_hybrid`
- **Task 4:** Compile the `hybrid_model`
- **Task 5:** Set training configuration

---

#### **Question 8: Vision Transformers in PyTorch (12 points)**
**File:** `Module_3_Vision_Transformers/Lab_8_ViT_PyTorch.ipynb`

- **Task 1:** Define `train_transform`
- **Task 2:** Define `val_transform`
- **Task 3:** Create `train_loader` and `val_loader`
- **Task 4:** Train CNN-ViT model with parameters:
  - epochs: 5
  - attention heads: 12
  - embedding dimension: 768
  - transformer block depth: 12
- **Task 5:** Plot validation loss comparison between model and model_test
- **Task 6:** Plot training time comparison

---

#### **Question 9: Land Classification - CNN-Transformer Integration Evaluation (8 points)**
**File:** `Module_3_Vision_Transformers/Lab_9_Integration_Evaluation.ipynb`

- **Task 1:** Define dataset directory, data loader, and model hyperparameters
- **Task 2:** Instantiate the PyTorch model
- **Task 3:** Print evaluation metrics for KerasViT model (label: "Keras CNN-ViT Hybrid Model")
- **Task 4:** Print evaluation metrics for PyTorchViT model (label: "PyTorch CNN-ViT Hybrid Model")

---

## Getting Started

### Prerequisites
- Python 3.8+
- Jupyter Notebook
- TensorFlow/Keras
- PyTorch
- All dependencies listed in `requirements.txt`

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd JupiterNotebooksAICAPCTONE
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

### Running the Labs

1. Navigate to the project directory:
```bash
cd JupiterNotebooksAICAPCTONE
```

2. Start Jupyter Notebook:
```bash
jupyter notebook
```

3. Open the desired `.ipynb` file from the module folders and run the cells sequentially.

---

## Dataset

The project uses satellite imagery data organized into two classes:
- **class_0_non_agri**: Non-agricultural land images
- **class_1_agri**: Agricultural land images

Place your dataset in the `data/images_dataSAT/` directory maintaining the folder structure above.

---

## Utilities

### `utils/data_loader.py`
Utility functions for loading and processing image data.

### `utils/model_utils.py`
Functions for building and managing Keras and PyTorch models.

### `utils/visualization.py`
Plotting and visualization utilities for images and metrics.

---

## Evaluation Criteria

- **Data Loading (28 points):** Proper handling of images, correct transformations, and efficient data pipelines
- **Model Training (42 points):** Model architecture design, training procedures, validation strategies
- **Vision Transformers (20 points):** Implementation of hybrid CNN-ViT models and integration evaluation
- **Code Quality & Documentation (10 points):** Clear code, proper comments, and explanation cells

---

## Submission Guidelines

For the AI-graded assignment submission:

1. Ensure all 9 lab notebooks are completed with required tasks
2. All notebooks should be runnable without errors
3. Include explanations and analysis where required
4. Maintain consistent code style throughout
5. Document any assumptions or modifications made

---

## References

- Keras Documentation: https://keras.io/
- PyTorch Documentation: https://pytorch.org/
- Vision Transformers: https://arxiv.org/abs/2010.11929
- TensorFlow Image Documentation: https://www.tensorflow.org/tutorials/images

---

## License

This project is part of an educational capstone and follows institutional guidelines.

---

## Author

Student Name: [Your Name]
Date: March 2026

---

**Good luck with your capstone project!** 🚀
