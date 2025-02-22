# 🛠️ Environment Setup  

In this section, you will learn how to configure **3D Slicer** and the necessary extensions for extracting radiomic features.  

## 📌 What is 3D Slicer?  
[3D Slicer](https://www.slicer.org/) is an open-source software designed for medical image visualization, segmentation, and analysis. It is widely used in medical research and supports multiple image formats, including **DICOM**.  

## 📥 Download and Install 3D Slicer  
To get started, download and install the latest stable version of 3D Slicer from the following link:  

🔗 **[Download 3D Slicer](https://download.slicer.org/)**  

Once installed, open the program to proceed with the configuration of the required extensions.  

## 🧩 Installing Extensions  
To extract radiomic features and work with segmented structures, you need to install the following extensions:  

1. **SlicerRadiomics** 📊  
   - Enables the extraction of radiomic features from medical images using the **PyRadiomics** library.  
   - Essential for quantitative image analysis.  

2. **SlicerRT** ⚡  
   - Provides advanced tools for handling radiotherapy data.  
   - Allows working with **RSTRUCT** structures, which are fundamental in medical segmentation.  

3. **QuantitativeReporting** 📑  
   - Facilitates the conversion and manipulation of segmentations in the **DICOM SEG** standard.  
   - Allows exporting results in formats compatible with other medical tools.  

### 🔧 Steps to Install Extensions:  
1. Open **3D Slicer**.  
2. Go to `Extensions Manager` by clicking on the box icon in the top toolbar.  
   <img src="https://github.com/user-attachments/assets/783696c3-58ad-4734-8267-2c832e1736e2" width="700">  

3. In the search bar, enter the name of each extension (**SlicerRadiomics**, **SlicerRT**, **QuantitativeReporting**).  
![SlicerRadiomics](https://github.com/user-attachments/assets/acf181c4-2e11-489b-91d9-76daf17a46b9)
![SlicerRT](https://github.com/user-attachments/assets/ccb700e7-92b7-4fcb-ae38-163f1fcdeacf)
![QuantitativeReporting](https://github.com/user-attachments/assets/9c3b49f8-5dc6-49d9-b14c-9679b1b69e25)

4. Click the **Install** button for each one.  

## 🔄 Restart 3D Slicer  
Once all extensions are installed, it is **mandatory** to restart **3D Slicer** for the changes to take effect.  

✅ Your environment is now ready to start working with medical images and extracting radiomic features! 🚀  

---
---

⏮️ [**🚀 Start**](https://github.com/rubpergar/3D-Slicer-guide/wiki/Start)  

➡️ [**Siguiente: 📥 Importing images**](https://github.com/rubpergar/3D-Slicer-guide/wiki/Importing-images)
