# AgriVisionNet
CNN-based deep learning model for plant disease classification using 50k+ images

---

## Overview  
AgriVision-CNN is a Convolutional Neural Network (CNN)-based deep learning project designed to detect and classify plant diseases from leaf images.  
The project leverages the PlantVillage dataset (50k+ images across multiple crops and diseases) and fine-tunes MobileNetV2 for efficient and highly accurate image classification.  

---

## Features  
- Works on 50,000+ images of plant leaves  
- Uses MobileNetV2 (pretrained on ImageNet) as the base CNN  
- Achieves **95%+ validation accuracy** on multi-class disease classification  
- Data augmentation, class rebalancing, and fine-tuning for robustness  
- Pretrained model available for download  

---

## Dataset  
- Source: [PlantVillage Dataset](https://www.kaggle.com/datasets/abdallahalidev/plantvillage-dataset)  
- Structure: Segmented images of healthy and diseased leaves  
- Total Classes: **38**  

### Crops Covered  
- **Apple**: Scab, Black rot, Cedar apple rust, Healthy  
- **Blueberry**: Healthy  
- **Cherry (including sour cherry)**: Powdery mildew, Healthy  
- **Corn (maize)**: Cercospora leaf spot (Gray leaf spot), Common rust, Northern Leaf Blight, Healthy  
- **Grape**: Black rot, Esca (Black measles), Leaf blight (Isariopsis Leaf Spot), Healthy  
- **Orange**: Huanglongbing (Citrus greening)  
- **Peach**: Bacterial spot, Healthy  
- **Pepper (bell)**: Bacterial spot, Healthy  
- **Potato**: Early blight, Late blight, Healthy  
- **Raspberry**: Healthy  
- **Soybean**: Healthy  
- **Squash**: Powdery mildew  
- **Strawberry**: Leaf scorch, Healthy  
- **Tomato**:  
  - Bacterial spot  
  - Early blight  
  - Late blight  
  - Leaf mold  
  - Septoria leaf spot  
  - Spider mites (Two-spotted)  
  - Target Spot  
  - Mosaic virus  
  - Yellow Leaf Curl Virus  
  - Healthy  

---

## Model Architecture  
- Base model: MobileNetV2 (ImageNet pretrained weights)  
- Custom layers:  
  - Global Average Pooling  
  - Dense(256, ReLU) + Dropout(0.5)  
  - Dense(#classes, Softmax)  

Training pipeline:  
1. Train classification head (frozen base)  
2. Fine-tune last 30 layers of MobileNetV2  

---

## Results  
| Metric              | Score       |
|----------------------|-------------|
| Validation Accuracy  | **95%+**    |
| Validation Loss      | ~0.20–0.25  |

---

## Pretrained Model  
Due to GitHub’s file size limit, the trained model is hosted on Google Drive.  

[Download `best_mobilenetv2.h5`](https://colab.research.google.com/drive/1baix7YPBl_wfxxsa5iUaZE7BK2c3twZG?usp=sharing)  

---

## Installation & Usage  

### 1. Clone this repository  
```bash
git clone https://github.com/YOUR_USERNAME/AgriVision-CNN.git
cd AgriVision-CNN
```

```
pip install -r requirements.txt
```

```
python train.py
```

```
python predict.py --image path_to_leaf.jpg
```




