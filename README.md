# 🌳 TreeSight — Forest Detection Model

## 📌 Overview
TreeSight is a **YOLO-based object detection project** built on the **EuroSAT dataset** to detect and classify **forest cover and land use types** from satellite imagery.  
The model combines **Exploratory Data Analysis (EDA)**, **image preprocessing**, and **YOLO training**, followed by **Randomized Controlled Tests (RCTs)** with **30 and 300 images** to validate robustness.  

---

## 🛠️ Tech Stack
- **YOLOv8 / YOLO11** for detection  
- **PyTorch, Torchvision, Pandas, NumPy, OpenCV**  
- **LightGBM** (for supporting experiments / comparisons)  
- **FastAPI + Streamlit** (deployment-ready pipeline)  
- **Kaggle** for training environment  
- (Optional) **Google Earth Engine (GEE)** for satellite data exports  

---

## 📊 Dataset
- Source: [EuroSAT Dataset (Kaggle)](https://www.kaggle.com/datasets/apollo2506/eurosat-dataset)  
- Data Type: **Sentinel-2 Satellite Images**  
- Classes: **10 land use categories** (e.g., Forest, Residential, River, Highway, Agricultural)  
- Resolution: **64 × 64 px RGB images**  
- Dataset Size: **~27,000 labeled images**  

---

## 🔍 Methodology
### 1. **EDA**
- Distribution of images across 10 categories  
- Resampled dataset to ensure **balanced class splits**  
- Visualization of representative samples for each class  

### 2. **Preprocessing**
- Normalization of pixel values  
- Augmentations: flips, rotations, brightness/contrast shifts  
- Dataset split into **train, validation, test**  

### 3. **Model Training**
- YOLO11L model trained on satellite imagery  
- Experimented with **LightGBM** for tabular EDA-based comparisons  
- Hyperparameter tuning + early stopping  

### 4. **Evaluation**
- Standard metrics: **Precision, Recall, mAP50, mAP50-95**  
- Validation with **RCT-30 and RCT-300** images for small-scale & large-scale reliability  

---

## 📈 Results (Placeholder — To Be Updated)
Once training is completed, results will be reported here:

| Class       | Precision | Recall | mAP@50 | mAP@50-95 |
|-------------|-----------|--------|--------|-----------|
| Forest      | ...       | ...    | ...    | ...       |
| Agricultural| ...       | ...    | ...    | ...       |
| River       | ...       | ...    | ...    | ...       |
| ...         | ...       | ...    | ...    | ...       |
| **Overall** | **...**   | **...**| **...**| **...**   |

### RCT-30 & RCT-300 (Placeholder)
- **Precision:** ...  
- **Recall:** ...  
- **F1-score:** ...  
- **Accuracy:** ...  

---

## 🚀 Features
- End-to-end **satellite image classification & detection pipeline**  
- Validated with **controlled experiments (RCTs)**  
- Flexible deployment via **FastAPI/Streamlit apps**  
- Dataset extendable to **Google Earth Engine (GEE)** exports  

---

## 📂 Project Structure
TreeSight-Forest-Detection/
│── data/
│ ├── train/
│ ├── test/
│ └── valid/
│── eda_notebook.ipynb
│── train.py
│── best.pt
│── runs/
│── README.md
│── requirements.txt

yaml
Copy code

---

## ▶️ Usage
```bash
# Run inference on a sample satellite image
!yolo task=detect mode=predict model=best.pt source="forest_sample.jpg"
