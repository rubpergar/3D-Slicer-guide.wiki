# 📥 Importación de Imágenes

En esta sección aprenderás a importar imágenes médicas en **3D Slicer**, utilizando imágenes DICOM de pacientes con **cáncer de pulmón de célula no pequeña (NSCLC)**.

## 🔍 Datos de los Pacientes  

En la carpeta [`images`](https://github.com/rubpergar/3D-Slicer-guide/tree/main/images) de este repositorio, encontrarás imágenes correspondientes a **dos pacientes** de la base de datos pública **NSCLC-Radiomics**, disponible en [The Cancer Imaging Archive (TCIA)](https://www.cancerimagingarchive.net/collection/nsclc-radiomics/).  

Estas imágenes han sido extraídas del siguiente estudio:  

> Aerts, H. J. W. L., Wee, L., Rios Velazquez, E., Leijenaar, R. T. H., Parmar, C., Grossmann, P., Carvalho, S., Bussink, J., Monshouwer, R., Haibe-Kains, B., Rietveld, D., Hoebers, F., Rietbergen, M. M., Leemans, C. R., Dekker, A., Quackenbush, J., Gillies, R. J., Lambin, P. (2014). *Data From NSCLC-Radiomics (version 4) [Data set]. The Cancer Imaging Archive.*  
> 📎 [https://doi.org/10.7937/K9/TCIA.2015.PF0M9REI](https://doi.org/10.7937/K9/TCIA.2015.PF0M9REI)  

Esta base de datos contiene imágenes de **422 pacientes** con **NSCLC**, donde se incluyen **escaneos CT (tomografía computarizada) previos al tratamiento**, junto con **segmentaciones manuales realizadas por un oncólogo radioterapeuta** del volumen tumoral.  

### ⚠️ Uso de los Datos  

El conjunto de datos **NSCLC-Radiomics** se encuentra bajo la licencia **Creative Commons Attribution-NonCommercial 3.0 (CC BY-NC 3.0)**. Esto significa que:  

✔️ **Se permite el uso, distribución y modificación** del contenido, siempre que se otorgue el crédito adecuado a los autores originales.  
❌ **No se permite el uso comercial** del contenido sin permiso explícito de los propietarios de los datos.  

Este material se ha utilizado **exclusivamente con fines educativos y de investigación** en el contexto de esta guía.  

📜 Más información sobre la licencia:  
🔗 [Creative Commons BY-NC 3.0](https://creativecommons.org/licenses/by-nc/3.0/)  

## 📂 Contenido de las Carpetas
Dentro de la carpeta `images`, encontrarás dos subcarpetas, **LUNG1-001** y **LUNG1-006**, cada una correspondiente a un paciente. En cada una de estas carpetas hay tres directorios:

- **CT/** 📸 → Contiene las imágenes de la tomografía computarizada en formato **DICOM**.
- **RTSTRUCT/** 🎯 → Archivos DICOM que almacenan las estructuras anatómicas y segmentaciones manuales del tumor.
- **SEG/** 🧩 → Archivos DICOM SEG, que contienen segmentaciones procesadas en un formato más estructurado.

También se incluye un archivo **ZIP** que comprime estas tres carpetas para facilitar la descarga.

## 📜 ¿Qué es DICOM?
**DICOM (Digital Imaging and Communications in Medicine)** es el formato estándar para el almacenamiento y transmisión de imágenes médicas. Este formato permite incluir información del paciente, metadatos de adquisición y segmentaciones dentro del mismo archivo. **3D Slicer** tiene un gestor DICOM integrado que facilita la importación y visualización de estas imágenes.

## 🖥️ Importar Imágenes en 3D Slicer
Para importar las imágenes correctamente en **3D Slicer**, sigue estos pasos:

### 📂 1. Descargar y Extraer los Archivos
1. Descarga el archivo ZIP del paciente deseado (**ejemplo: LUNG1-006.zip**).
2. Extrae el contenido del ZIP, obteniendo las tres carpetas **CT, RTSTRUCT y SEG**.

### 📥 2. Importar Archivos DICOM en 3D Slicer
1. Abre **3D Slicer**.
2. En la pestaña superior, selecciona **DCM** para acceder al gestor de imágenes.

   <img src="https://github.com/user-attachments/assets/ae8613b7-3b3d-4adf-9ee8-42dbad623282" width="">

3. Haz clic en **Import DICOM files...** y selecciona la carpeta raíz con las 3 subcarpetas **CT, RTSTRUCT y SEG**.

   <img src="https://github.com/user-attachments/assets/b4bde838-0b18-4e8a-a14b-0379dcbc730c" width="">

### ✅ 3. Verificar la Importación
1. En la sección **DICOM Database**, deberías ver las imágenes importadas correctamente.

   <img src="https://github.com/user-attachments/assets/a73921a4-4238-486d-8c40-6420544b4445" width="">

2. Una vez verificadas, ya puedes proceder a su visualización y análisis en **3D Slicer**.

🎯 ¡Ahora estás listo para explorar y analizar las imágenes médicas en 3D Slicer! 🚀

---

⏮️ [**🚀 Inicio**](https://github.com/rubpergar/3D-Slicer-guide/wiki/Inicio)

⬅️ [**Anterior: 🛠️ Preparación del Entorno**](https://github.com/rubpergar/3D-Slicer-guide/wiki/Preparaci%C3%B3n-entorno)

➡️ [**Siguiente: 👀 Visualización**](https://github.com/rubpergar/3D-Slicer-guide/wiki/Visualizaci%C3%B3n)
