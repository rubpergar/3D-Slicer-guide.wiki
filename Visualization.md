# 👀 Visualization  

In this section, you will learn how to visualize a **CT scan** along with its segmentation in **3D Slicer**.  

## 📂 Loading the Image  
To visualize an image set, follow these steps:  

1. **Open the "DICOM" section** in **3D Slicer**.  
2. **Double-click** on the patient folder you want to view.  
    <img src="https://github.com/user-attachments/assets/f1453b3e-ff0c-431d-b18c-a18047519ddf" width="600">  
3. Wait a few seconds for the images to load into the scene.  

## 🔍 Exploring the Visualization  
Once the data is loaded, **four visualization windows** will appear in the scene:  

- 🟥 **Red window**: Axial view.  
- 🟩 **Green window**: Coronal view.  
- 🟨 **Yellow window**: Sagittal view.  
- 🔵 **Blue window**: Segmentation representation based on **RTSTRUCT**.  

  <div style="display: flex; align-items: center; gap: 20px;">
      <img src="https://github.com/user-attachments/assets/ceebb293-d72a-441e-9d9f-2802a439511d" width="500"> &#8195;
      <img src="https://github.com/user-attachments/assets/4e3ea5d1-d679-4662-93d7-b69dc7dc1b08" width="322">
  </div>

> **Note:** In some cases, the **RTSTRUCT** segmentation will appear centered in the blue window. However, in other cases, such as for patient **LUNG1-001**, the segmentation may appear shifted downward. If this happens, **zoom out** until the segmented region is visible.  
>  
> <img src="https://github.com/user-attachments/assets/78f01b48-659a-4834-b6de-fc533d6f0d96" width="350">
  

## 👁️ Switching Between Segmentations  
There are **two main ways** to visualize images depending on the selected segmentation. By default, both are active, but you can choose which one to display:  

1️⃣ **Viewing RTSTRUCT**  
   - To **view only the RTSTRUCT segmentation**, hide the **SEG** segmentation by clicking the eye icon 👁️.  
     ![image](https://github.com/user-attachments/assets/89ff4726-dbb0-4314-bf4b-5b8b33c0372e) Visible  
     ![image](https://github.com/user-attachments/assets/f5d01db1-aea2-4807-9efb-3f5f1b6d514e) Hidden  
   - In this mode, the **blue window will show the segmented volume**.  
     <img src="https://github.com/user-attachments/assets/300f0d90-c41f-4608-8f5c-5a9b0e61fb72" width="600">

2️⃣ **Viewing SEG**  
   - To switch to the **SEG** segmentation, hide the **RTSTRUCT** segmentation and activate **SEG** by clicking the eye icon 👁️.  
   - In this case, **the blue window will not display the segmented volume**.  
     <img src="https://github.com/user-attachments/assets/3964aad8-524e-4d89-abbf-07abb6442fb0" width="600">


🚀 Now you know how to visualize and switch between segmentations in **3D Slicer**.  

---

⏮️ [**🚀 Start**](https://github.com/rubpergar/3D-Slicer-guide/wiki/Start)

⬅️ [**Previous: 📥 Importing images**](https://github.com/rubpergar/3D-Slicer-guide/wiki/Importing-images)

➡️ [**Next: 📊 Radiomics Extraction**](https://github.com/rubpergar/3D-Slicer-guide/wiki/Radiomics-extraction)
