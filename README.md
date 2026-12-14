# Brain Tumor MRI Classification Using YOLOv8 & PyTorch

## Project Overview

This project presents a deep learning approach to brain tumor classification using Magnetic Resonance Imaging (MRI) scans. It leverages a pretrained YOLOv8 classification model combined with PyTorch, transfer learning, and fine-tuning techniques.

The primary objective is to develop an image classification model capable of distinguishing between different types of brain tumors and MRI scans without tumors.

By utilizing pretrained neural network weights, the project aims to improve classification performance while reducing computational requirements and training time.

## Classification Categories

The model classifies MRI images into four categories:

- **Glioma** — tumors originating from glial cells.
- **Meningioma** — tumors developing in the membranes surrounding the brain and spinal cord.
- **Pituitary** — tumors developing in the pituitary gland.
- **No Tumor** — MRI images labelled as containing no tumor.

## Dataset

The dataset is obtained from Kaggle and contains brain MRI images organized into four classification categories.

**Dataset source:** [Brain Tumor MRI Dataset for Deep Learning](https://www.kaggle.com/datasets/alamshihab075/brain-tumor-mri-dataset-for-deep-learning)

The original training dataset is divided into training and validation subsets, while the original test dataset is retained for independent model evaluation.

- Training: 80% of the original training dataset
- Validation: 20% of the original training dataset
- Testing: Separate original test dataset

## Technologies and Libraries

- Python
- PyTorch
- Ultralytics YOLOv8
- NumPy
- Pandas
- OpenCV
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Model Architecture

The project utilizes YOLOv8n-cls, a lightweight image classification architecture initialized with pretrained weights.

Unlike traditional YOLO object detection models, YOLOv8n-cls predicts the class of an entire image rather than generating bounding boxes.

The architecture consists of a pretrained feature extraction backbone and a classification head adapted to the four target categories.

## Transfer Learning

Transfer learning enables the model to reuse visual features learned during previous training on a large-scale image dataset.

During the initial training phase, selected pretrained layers are frozen, allowing the remaining layers to adapt to brain MRI classification.

This approach offers several advantages:

- Reduced computational requirements
- Faster model convergence
- Effective reuse of pretrained visual features
- Potentially improved performance on limited datasets
- Reduced risk of overfitting

## Fine-Tuning

After the initial transfer learning phase, the model is further optimized through fine-tuning.

The previously frozen layers are unfrozen, allowing the network to adapt its feature representations to the specific characteristics of brain MRI images.

A lower learning rate is applied to preserve useful pretrained knowledge while improving task-specific performance.

## Training Configuration

| Parameter | Transfer Learning | Fine-Tuning |
|---|---|---|
| Architecture | YOLOv8n-cls | YOLOv8n-cls |
| Framework | PyTorch | PyTorch |
| Image Size | 224 × 224 | 224 × 224 |
| Epochs | 15 | 25 |
| Batch Size | 16 | 16 |
| Optimizer | AdamW | AdamW |
| Learning Rate | 0.001 | 0.0001 |
| Frozen Layers | 5 | 0 |
| Early Stopping Patience | 5 | 7 |
| Random Seed | 42 | 42 |

The implementation supports both CPU and CUDA-enabled GPU training.

## Project Workflow

1. Dataset exploration and analysis
2. Image preprocessing and dataset organization
3. Training and validation split
4. Pretrained YOLOv8 model initialization
5. Transfer learning with frozen layers
6. Fine-tuning with unfrozen layers
7. Independent test dataset evaluation
8. Classification report generation
9. Confusion matrix visualization
10. Model saving and image prediction

## Model Evaluation

The model evaluation pipeline uses several performance metrics to assess classification quality:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

These metrics provide insight into overall classification performance and the model's ability to distinguish between individual tumor categories.

The final test dataset is reserved for independent evaluation rather than model optimization.

## Image Prediction

The trained model can classify previously unseen MRI images and provide:

- Predicted classification category
- Model confidence score
- Visualization of the input MRI image

The trained weights are saved in a `.pt` file, allowing the model to perform predictions without repeating the training process.

## Key Features

- Multiclass medical image classification
- Pretrained YOLOv8 architecture
- PyTorch-based deep learning implementation
- Transfer learning and fine-tuning
- Automated dataset preparation
- CPU and GPU compatibility
- Model performance visualization
- Saved model inference
- Confidence-based classification output

## Future Improvements

Potential directions for further development include:

- Hyperparameter optimization
- Comparison with alternative architectures such as ResNet, EfficientNet, and MobileNet
- Class imbalance handling
- Patient-level dataset splitting
- External dataset validation
- Model explainability using Grad-CAM
- Development of an interactive prediction interface
- Model confidence calibration

## Conclusion

This project demonstrates the application of modern deep learning techniques to brain MRI image classification. By combining YOLOv8, PyTorch, transfer learning, and fine-tuning, it establishes a structured pipeline for medical image classification, model evaluation, and inference.

## Disclaimer

This project is developed exclusively for educational and research purposes. The model is not clinically validated and must not be used as a substitute for professional medical diagnosis. Model confidence scores do not represent clinically established probabilities of disease.

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/438b5002-db94-44b8-a465-d37042e592df" />

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/c2e242bc-c0b7-4184-a032-e966a126b45b" />

