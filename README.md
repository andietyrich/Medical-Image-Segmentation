# Medical Image Segmentation using SegFormer

## Project Overview
Advanced medical image segmentation project using HuggingFace's SegFormer transformer model for gastrointestinal tract segmentation.

## Technologies Used
- PyTorch & PyTorch Lightning
- HuggingFace Transformers
- Albumentations (data augmentation)
- TorchMetrics
- Weights & Biases (experiment tracking)
- Gradio (deployment)

## Model
- **SegFormer-B4** from NVIDIA (pre-trained on ADE20K)
- Fine-tuned on UW-Madison GI Tract dataset
- Input size: 288x288 pixels

## Dataset Classes
1. Background
2. Stomach
3. Small Bowel
4. Large Bowel

## Key Features
- Custom LightningDataModule for data management
- Data augmentation: HorizontalFlip, VerticalFlip, ShiftScaleRotate, RandomBrightnessContrast
- Custom loss: Dice Loss + Cross-Entropy
- Metric: Dice Coefficient (F1-Score)
- Mixed precision training (16-bit)

## Training Configuration
- Batch size: 48
- Epochs: 100
- Optimizer: AdamW
- Learning rate: 3e-4
- Scheduler: MultiStepLR

## Results
- Comprehensive evaluation on validation set
- Visual results with ground truth vs predictions
- Deployed on HuggingFace Spaces with Gradio interface

## Files
- `Segformer_medical_lightning.ipynb` - Complete implementation notebook

## References
- UW-Madison GI Tract Image Segmentation Challenge
- SegFormer: Simple and Efficient Design for Semantic Segmentation with Transformers
