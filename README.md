# 🌍 Semantic Segmentation of Satellite Images     
### UNet vs DeepLabV3+ on DeepGlobe Land Cover Dataset      
      
This repository contains the report, code, and results of the Computer Vision project dedicated to the semantic segmentation of satellite images.     

The primary objective was to compare the performance of UNet and DeepLabV3+ in analyzing the DeepGlobe Land Cover Classification dataset.          

---

## 📁 Repository Contents         

- **The pdf**         
Complete document with theoretical description, methodology, analysis of results, and conclusions.            

- **Colab Notebook**           

Full code for training, evaluation, and exporting results:          
👉 https://colab.research.google.com/drive/1LiO7TSsPSMCVzdbdqZPFXGrBZ73Y1i6u?usp=sharing       

---

## 🛰️ Project Description         

The goal is the **semantic segmentation of satellite images** for environmental monitoring using **deep learning** techniques.             

Two models were compared:          

### 🔹 UNet
Encoder–decoder architecture with skip connections, simple and fast, widely used for biomedical segmentation and remote sensing tasks.      

### 🔹 DeepLabV3+      
Advanced model that combines:        
- Atrous Spatial Pyramid Pooling (ASPP)     
- Decoder refinement          
It is designed to achieve more precise and robust segmentations.       

---

## 📊 Dataset: DeepGlobe Land Cover Classification         

- High-resolution RGB images      
- Pixel-wise annotated masks        
- Classes included:         
*urban land, agriculture, rangeland, forest, water, barren land, unknown*       
 
The dataset shows a strong class imbalance, particularly for the *urban land* class (~0.0034% of the analyzed pixels).        

---
 
## ⚙️ Setup and Configuration     

The experiment was run in Google Colab using:      

- GPU: NVIDIA T4      
- Optimizer: AdamW       
- Learning rate: 1e-4        
- Weight decay: 1e-4           
- Scheduler: ReduceLROnPlateau (factor=0.5, patience=3)           
- Loss function: CombinedLoss = 0.7 × Focal Loss + 0.3 × Dice Loss

---   

## 📈 Key Findings     
      
### ⭐ First Training        
| Model | IoU | Accuracy | F1 |     
|----------------|--------|---------|---------|       
| **UNet** | 0.4510 | 81.03% | 0.5789 |         
| **DeepLabV3+** | 0.5208 | 82.07% | 0.6297 |         

📌 *DeepLabV3+ improves performance by 15.5% compared to UNet.*         

---       

### ⭐ Second Training       
| Model | IoU | Accuracy | F1 |      
|----------------|---------|---------|---------|         
| **UNet** | 0.3095 | 65.91% | 0.3977 |         
| **DeepLabV3+** | 0.4264 | 75.15% | 0.5401 |       

📌 *DeepLabV3+ achieves a 37.8% improvement in IoU.*        

---

## 🚀 Conclusions         

DeepLabV3+ demonstrates greater robustness and generalization ability than UNet, especially with complex or poorly represented classes in the dataset.  
Despite the increased training time (+19%), it achieves significant improvements in terms of:   

- **IoU**    
- **Accuracy**       
- **F1-score**     
- **Boundary definition**      
- **Segmentation consistency**       

---

## 👩‍💻 Author

**Angela Rossi**      
Project for the *Computer Vision – Academic Year 2024/25* course       
University of Udine       

---

## 📚 Webography           

- IBM – Semantic Segmentation      
- MathWorks – Image Segmentation        
- UNet (Wikipedia)        
- Google Model Garden – DeepLabV3+      
- Dataset: DeepGlobe Land Cover Classification      

---      

## 📄 License        

This project is distributed for academic and educational purposes.    
