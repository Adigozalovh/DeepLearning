# Deep Learning Projects

Computer vision and deep learning projects built with **PyTorch** and **Ultralytics YOLO**, run on Google Colab. Each notebook has an "Open in Colab" badge at the top.

## Projects

| Notebook | Task | Model | Dataset | Result |
|---|---|---|---|---|
| [UNet_Medical_Image_Segmentation](UNet_Medical_Image_Segmentation.ipynb) | Biomedical image segmentation | U-Net (from scratch), Adam + ReduceLROnPlateau | ISBI 2012 Challenge | **Val Dice 0.85** |
| [Flood_Area_Segmentation](Flood_Area_Segmentation.ipynb) | Segmenting flooded areas | U-Net (from scratch), 128x128 inputs | Flood Area Segmentation (Kaggle) | **Val Dice 0.76** |
| [Cityscapes](Cityscapes.ipynb) | Urban scene segmentation | U-Net-based | Cityscapes | Val Dice 0.62 |
| [Object_Counting](Object_Counting.ipynb) | Vehicle detection and counting in video | Ultralytics YOLO, 10 epochs, 640px | Vehicle datasets (Kaggle) | Applied to sample videos |
| [Building_Inception_using_PyTorch](Building_Inception_using_PyTorch.ipynb) | X-ray fracture classification | Inception blocks built from scratch | Fracture Multi-Region X-ray (Kaggle) | - |
| [FaceRecognitionAI](FaceRecognitionAI.ipynb) | Facial emotion recognition | CNN, 224x224 inputs | Emotion Recognition Dataset (Kaggle) | - |
| [Cosine_SImilarity_with_Fine_Tuning](Cosine_SImilarity_with_Fine_Tuning.ipynb) | Image embeddings and similarity | Pretrained ResNet34, fine-tuned | Dogs vs Cats (Kaggle) | - |

## Learning notebooks
- Introduction_to_Deep_Learning_with_PyTorch
- Training_Deep_Neural_Networks / Training_Deep_Neural_Networks_with_PyTorch
- Deep_Computer_Vision_With_CNNs
- Get_Started_With_Computer_Vision_With_Pytorch

## Tech stack
Python, PyTorch, torchvision, Ultralytics YOLO, OpenCV, NumPy, Pillow, Matplotlib

## How to run
Open any notebook in Google Colab using the badge at the top. Datasets are downloaded automatically from Kaggle inside the notebook.
