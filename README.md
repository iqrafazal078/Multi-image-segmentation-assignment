RMDS Semantic Segmentation Project
About
This project uses deep learning to identify and label four objects in images: person, car, chair and clock.
Dataset
The RMDS dataset contains 700 images. The images are divided into:
- 489 training images
- 105 validation images
- 106 test images
Models Used
- U-Net with ResNet-34: Trained using different loss functions.
- SegFormer-B0: A pretrained model tested without additional training.
Main Results
SegFormer-B0 achieved a test mIoU of 0.622, while the best U-Net achieved 0.402.
Tools and Technologies
Python, PyTorch, Google Colab, Hugging Face Transformers, NumPy, Pandas and Matplotlib.
