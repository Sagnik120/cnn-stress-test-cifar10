# Stress-Testing of Convolutional Neural Networks on CIFAR-10

## Course
Deep Learning – Assignment: Stress-Testing of Convolutional Neural Networks

---

## Team Members

- Prapti Halder (M25CSA022)
- Chirugudu Noah Sujiv Raj (M25CSE011)
- Sagnik Chandra (M25CSE027)

---

## Objective

The objective of this project is to critically analyze the behavior of Convolutional Neural Networks (CNNs) beyond simple accuracy evaluation. 

Instead of focusing only on improving performance, we systematically investigate:

- Where the CNN succeeds
- Where it fails
- Why it fails
- Whether its decisions are reliable
- How robust it is under controlled improvements

---

## Dataset

**CIFAR-10** (official train–test split only)

- 50,000 training images
- 10,000 test images
- 10 classes
- Image resolution: 32 × 32 × 3

No external data was used.

---

## Model Architecture

We implemented a custom **SimpleCNN** trained from scratch.

Architecture:

- Conv2D (3 → 32, kernel=3, padding=1)
- ReLU
- MaxPool
- Conv2D (32 → 64)
- ReLU
- MaxPool
- Conv2D (64 → 128)
- ReLU
- MaxPool
- Fully Connected (2048 → 256)
- ReLU
- Fully Connected (256 → 10)

Loss Function: Cross-Entropy Loss  
Optimizer: Adam  
Training Epochs: 30  
Input Resolution: 32×32 (unchanged from dataset)

No pretrained weights were used.

---

## Random Seed

All experiments were conducted using a fixed random seed:

Seed = 123

This ensures reproducibility.

---

## Baseline Model Results

Baseline test accuracy: ~75%

Observations:

- Training accuracy approaches ~98%
- Test accuracy plateaus around ~75%
- Validation loss increases after ~10 epochs

This indicates strong overfitting.

---

## Failure Case Analysis

We identified three high-confidence failure cases (confidence ≈ 1.0):

1. Truck misclassified as Ship  
2. Airplane misclassified as Ship  
3. Deer misclassified as Bird  

Each case includes:

- Input image
- True label
- Predicted label
- Confidence score
- Hypothesis explaining failure

---

## Explainability

We applied **Grad-CAM** to analyze model attention.

Findings:

- Model often focuses on background regions
- Vehicle confusion is influenced by structural similarity
- Some explanations align with intuition
- Some show attention to spurious regions

---

## Constrained Improvement

Exactly ONE modification was applied:

### Data Augmentation

- Random Crop
- Horizontal Flip

No architectural changes were made.
No optimizer modifications were made.

Augmented model test accuracy: ~82.8%

---

## Comparative Evaluation

We compared baseline and augmented models using:

- Training and testing curves
- Failure case prediction comparison
- Confusion matrices
- Wrong prediction confidence distribution

Findings:

- Reduced inter-class confusion among vehicle categories
- Lower extreme overconfidence in wrong predictions
- Improved generalization performance

---

## Reflection and Insights

Key insights:

- CNNs can be extremely overconfident even when wrong.
- Overfitting does not always appear obvious from accuracy alone.
- Data augmentation significantly improves robustness.
- Despite improved accuracy, some high-confidence errors remain.

We would not fully trust this model in safety-critical real-world deployment without further robustness evaluation.

---

## How to Run the Project

1. Open the notebook:

   cnn_stress_test_cifar10.ipynb

2. Run all cells sequentially.

The notebook automatically:

- Downloads CIFAR-10
- Trains baseline model
- Evaluates performance
- Extracts failure cases
- Generates Grad-CAM visualizations
- Trains augmented model
- Generates comparative plots

All figures in the report are generated directly from this notebook.

---

## Dependencies

Install required packages:
