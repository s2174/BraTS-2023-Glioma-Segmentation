# Brain Tumour Segmentation Using 2D U-Net | BraTS 2023

## About the Project
This project focuses on segmenting gliomas from brain MRI scans using deep learning. I worked with the BraTS 2023 dataset and implemented a 2D U-Net model to identify tumour regions in MRI images.
The main aim was to understand how medical images can be processed and used to train a segmentation model. I also explored whether applying different data augmentation techniques could improve the model's performance.

## Dataset
The project uses the BraTS 2023 glioma dataset. Each patient scan includes four MRI modalities:
- FLAIR: Helps identify abnormalities and oedema.
- T1: Provides anatomical details of the brain.
- T1CE: Shows contrast-enhancing regions.
- T2: Provides information about fluid and tissue abnormalities.
All four modalities are used as input channels to the model. The corresponding segmentation masks provide the ground-truth tumour labels.
The dataset is not included in this repository and must be obtained separately through the official BraTS data access process.

## What I Did
The work in this notebook covers the following:
1. Inspected the dataset and checked the available MRI scans and segmentation masks.
2. Normalised MRI intensities and prepared the images for model training.
3. Checked spatial alignment between the different MRI modalities.
4. Prepared 2D image slices from the MRI volumes.
5. Divided patients into training, validation and test sets.
6. Built and trained a 2D U-Net model.
7. Tested different data augmentation methods.
8. Evaluated the segmentation predictions using Dice scores.

## Model
I used a 2D U-Net for segmentation. It has an encoder-decoder structure, with skip connections that help retain spatial information while reconstructing the segmentation map.
The model takes four MRI channels as input and predicts the tumour segmentation for each image slice.

## Experiments
I compared four experimental settings to study the effect of data augmentation:
Experiment A – Baseline: Model trained without data augmentation.
Experiment B – Flipping: Random horizontal and vertical flipping was applied to the training images.
Experiment C – Flipping + Rotation: Random flipping and rotation were used to increase the variation in training images.
Experiment D – Flipping + Rotation + Intensity Scaling: Along with flipping and rotation, MRI intensity scaling was applied.
The experiments use the same general model setup so that the effect of the augmentation strategy can be studied.

## Evaluation
The model is evaluated using Dice-based metrics to measure the overlap between predicted tumour regions and the ground-truth masks.
The notebook also includes training curves and visual comparisons of MRI images, actual segmentation masks and model predictions.

## Tools and Libraries
- Python
- PyTorch
- NumPy
- Pandas
- Matplotlib
- SciPy
- NiBabel
- Scikit-learn
- Jupyter Notebook

## Running the Project
Clone the repository:
```bash
git clone https://github.com/s2174/BraTS-2023-Glioma-Segmentation.git
cd BraTS-2023-Glioma-Segmentation
```
Install the required libraries, download the BraTS 2023 dataset separately, and arrange the data according to the paths used in the notebook.
Open the notebook using Jupyter:
```bash
jupyter notebook Medical_Image_Segmentation.ipynb
```
Run the cells in order after configuring the dataset location and ensuring the required files are available.

## Limitations and Future Work
This project uses 2D slices rather than processing complete 3D MRI volumes. A possible next step would be to explore 3D U-Net models and compare their results with the current approach.
Other areas worth exploring include attention-based segmentation, better generalisation across datasets and explainability methods for medical image analysis.

## Acknowledgement
The BraTS 2023 dataset was used for this project. The dataset and its associated publications should be cited according to the official usage guidelines.

+++
This project was developed as part of my learning in medical image analysis and deep learning.
