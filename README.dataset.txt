# Brain Tumor MRI Image Classification

## Contribution
- Team Member 1: Abhishek Kumar Singh
- Team Member 2: NA
- Team Member 3: NA
- Team Member 4: NA

## 1. Project Overview

This project aims to classify brain tumor MRI images using an end-to-end deep learning pipeline. The workflow includes comprehensive exploratory data analysis (EDA), data preprocessing, and the development of powerful classification models, including a custom Convolutional Neural Network (CNN) and a transfer learning model using ResNet50.

The data comprises a collection of brain MRI images, which are preprocessed by resizing them to a uniform dimension, normalizing pixel values, and applying data augmentation (such as rotation, zoom, and flips) to improve model generalization.

A total of 20+ charts were created for a thorough EDA. These visualizations reveal class distributions, sample images from each category, and inherent image properties like brightness and textural complexity, which are crucial for understanding the dataset.

Two advanced deep learning models were trained and evaluated. The training process was optimized using callbacks like EarlyStopping to prevent overfitting. Performance was assessed with detailed classification metrics, including precision, recall, F1-score, confusion matrices, and ROC/AUC curves.

Finally, insights are derived from these model metrics to understand the model's diagnostic capabilities and identify which tumor types are most accurately classified, supporting the critical goal of early and effective detection. In summary, this project not only classifies brain tumors effectively but also offers a replicable, end-to-end deep learning pipeline suitable for medical image analysis applications.

## 2. Data Loading and Preprocessing

The dataset consists of MRI images of brain tumors. Data loading involves uploading and extracting zip files containing the training and testing images. Preprocessing steps include resizing images to 224x224 pixels, normalization of pixel values, and applying data augmentation techniques such as rotation, shear, zoom, horizontal flip, and shifts. Validation data is split from the training data (typically 20%).

Data generators (`ImageDataGenerator`) are used to efficiently load and augment image batches during model training.

**Note:**  
Users must upload their *training* and *testing* datasets as zip files when prompted by the notebook. These files should be organized with subfolders per tumor class. Validation data is created via a split from training data.

## 3. Exploratory Data Analysis (EDA)

Key analyses and visualizations performed include:

- Class distribution of tumor types (bar plots and pie charts)
- Sample image visualization per class
- Original image dimension distributions
- Pixel intensity distributions in grayscale and RGB channels
- Data augmentation effects on images
- Image file size statistics
- Image complexity via edge detection (Canny)
- Brightness and aspect ratio distributions
- Pixel values after normalization
- Training and validation loss and accuracy trends across epochs

These insights help diagnose dataset quality and inform model design choices.

## 4. Model Building and Training

### 4.1 Custom CNN Model
- A convolutional neural network built from scratch using layers of convolutions, pooling, dropout, and dense classification layers.
- Trained on augmented training data.
- Validated using a hold-out validation split from training data.

### 4.2 Transfer Learning Model (ResNet50)
- Uses pretrained ResNet50 architecture (ImageNet weights) as a fixed feature extractor initially.
- Top classification layers are trained on brain tumor data.
- Fine-tuning performed by unfreezing top ResNet layers with a low learning rate to refine features.
- Training controlled by callbacks (EarlyStopping, ReduceLROnPlateau) for efficiency and performance.

## 5. Model Evaluation

- Confusion matrices (raw counts and normalized recall percentages) to visualize classification correctness per class.
- Receiver Operating Characteristic (ROC) curves and Area Under Curve (AUC) scores for multi-class performance.
- Precision-Recall curves to evaluate positive prediction trade-offs.
- Class-wise accuracy charts highlight strengths and weaknesses on individual tumor types.
- Visualization of model predictions vs true labels on sample images.

These evaluations confirm model strengths and guide further enhancements.

## 6. Conclusion and Future Work

This project successfully implements and evaluates deep learning models for brain tumor MRI classification. Both custom CNN and transfer learning models demonstrate promising diagnostic capabilities.

Future extensions may include:
- Advanced data augmentation methods
- Testing other pretrained models (VGG16, InceptionV3, EfficientNet)
- Ensemble methods combining multiple approaches
- Explainable Artificial Intelligence (XAI) to interpret model decisions
- Larger, more diverse brain MRI datasets for improved generalization

## How to Use

1. Clone or download this project.
2. Ensure necessary dependencies are installed (`tensorflow`, `numpy`, `matplotlib`, `seaborn`, `opencv-python`, etc.).
3. Run the notebook. When prompted, upload your zipped training and testing data files, organized by tumor classes.
4. Execute through the notebook to preprocess data, train models, and evaluate results.
5. Modify parameters or augmentations as needed for experimentation.

---

## Contact

**Abhishek Kumar Singh**  
*Email:* your.email@example.com  
*LinkedIn:* your-linkedin-url

---

## Acknowledgments

- Thanks to the dataset providers and contributors.
- Utilized open-source libraries: TensorFlow, Keras, OpenCV, Matplotlib, Seaborn.
- Inspiration drawn from medical imaging and deep learning research communities.