 # Cats vs Dogs Image Classification using YOLOv8

# Project Overview

This project implements a binary image classification
model using YOLOv8n-cls to classify images into two
categories: Cat and Dog.

The model was trained and evaluated using Google Colab
and achieved a test accuracy of 95%.

# Objective

- To classify images as cats or dogs.
- To implement deep learning-based image classification.
- To train and evaluate a YOLOv8 classification model.
- To predict new images with confidence scores.

# Dataset

The dataset consists of two classes:

- Cat
- Dog

| Dataset | Number of Images |
|---------|-----------------:|
| Training | 501 |
| Validation | 56 |
| Testing | 140 |
| Total | 697 |

The original training folder was split into
training and validation sets using a 90:10 ratio.
The existing test folder was retained for evaluation.

# Technologies Used

- Python
- YOLOv8
- Ultralytics
- Google Colab
- Split Folders

# Project Workflow

1. Upload and extract the dataset.
2. Inspect the dataset folders.
3. Install the required libraries.
4. Split the training dataset into training and validation sets.
5. Load the pretrained YOLOv8n-cls model.
6. Train the model.
7. Load the best trained weights.
8. Evaluate the model on the test dataset.
9. Predict new cat and dog images.

# Model Configuration

| Parameter | Value |
|-----------|-------|
| Model | YOLOv8n-cls |
| Task | Image Classification |
| Number of Classes | 2 |
| Epochs | 10 |
| Image Size | 224 × 224 |
| Batch Size | 16 |
| Random Seed for Dataset Split | 42 |

# Model Performance

| Metric | Result |
|--------|--------|
| Test Accuracy (Top-1) | 95% |
| Test Images | 140 |

# Prediction Results

The trained model was tested on individual cat and dog
images.

| Input Image | Predicted Class | Confidence |
|-------------|-----------------|------------|
| Dog Image | Dog | 100.00% |
| Cat Image | Cat | 99.94% |

# How to Run

1. Open the notebook in Google Colab.
2. Install the required libraries.
3. Upload the dataset ZIP file.
4. Run the cells in sequence.
5. Train and evaluate the model.
6. Upload a new image for prediction.

# Repository Structure

```text
Cats-vs-Dogs-Classification-YOLOv8/
├── README.md
├── Cats_vs_Dogs_YOLOv8.ipynb
├── best.pt
└── results/
```

# Conclusion

The YOLOv8n-cls model successfully classified cat
and dog images, achieving 95% accuracy on the
test dataset.

The model also correctly classified the individual
cat and dog sample images with high confidence.


<img width="797" height="562" alt="image" src="https://github.com/user-attachments/assets/5d8cb5b6-0e22-4a64-815c-bab08aa3dfd6" />
<img width="681" height="573" alt="image" src="https://github.com/user-attachments/assets/db482ed6-da11-4edf-9c1f-a9106fd1a61a" />


