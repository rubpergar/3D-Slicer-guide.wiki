# 🛠️ Preparación del Entorno  

En esta sección aprenderás cómo configurar **3D Slicer** y las extensiones necesarias para la extracción de características radiómicas.  

## 📌 ¿Qué es 3D Slicer?  
[3D Slicer](https://www.slicer.org/) es un software de código abierto diseñado para la visualización, segmentación y análisis de imágenes médicas. Es ampliamente utilizado en investigación médica y soporta múltiples formatos de imagen, incluyendo **DICOM**.  

## 📥 Descarga e instalación de 3D Slicer  
Para comenzar, descarga e instala la última versión estable de 3D Slicer desde el siguiente enlace:  

🔗 **[Descargar 3D Slicer](https://download.slicer.org/)**  

Una vez instalado, abre el programa para continuar con la configuración de las extensiones necesarias.  

## 🧩 Instalación de Extensiones  
Para extraer características radiómicas y trabajar con estructuras segmentadas, es necesario instalar las siguientes extensiones:  

1. **SlicerRadiomics** 📊  
   - Permite la extracción de características radiómicas a partir de imágenes médicas utilizando la biblioteca **PyRadiomics**.  
   - Esencial para el análisis cuantitativo de las imágenes.  

2. **SlicerRT** ⚡  
   - Proporciona herramientas avanzadas para el manejo de datos de radioterapia.  
   - Permite trabajar con estructuras **RSTRUCT**, fundamentales en la segmentación médica.  

3. **QuantitativeReporting** 📑  
   - Facilita la conversión y manipulación de segmentaciones en el estándar **DICOM SEG**.  
   - Permite exportar los resultados en formatos compatibles con otras herramientas médicas.  

### 🔧 Pasos para instalar las extensiones:  
1. Abre **3D Slicer**.  
2. Dirígete a `Extensions Manager` haciendo clic en el icono de la caja en la barra superior.  
   <img src="https://github.com/user-attachments/assets/783696c3-58ad-4734-8267-2c832e1736e2" width="700">  

3. En la barra de búsqueda, ingresa el nombre de cada extensión (**SlicerRadiomics**, **SlicerRT**, **QuantitativeReporting**).  
![SlicerRadiomics](https://github.com/user-attachments/assets/acf181c4-2e11-489b-91d9-76daf17a46b9)
![SlicerRT](https://github.com/user-attachments/assets/ccb700e7-92b7-4fcb-ae38-163f1fcdeacf)
![QuantitativeReporting](https://github.com/user-attachments/assets/9c3b49f8-5dc6-49d9-b14c-9679b1b69e25)

4. Haz clic en el botón **Install** en cada una de ellas.  

## 🔄 Reiniciar 3D Slicer  
Una vez instaladas todas las extensiones, es **obligatorio** reiniciar **3D Slicer** para que los cambios se apliquen correctamente.  

✅ ¡Ahora tu entorno está listo para empezar a trabajar con imágenes médicas y extraer características radiómicas! 🚀  

---

⏮️ [**🚀 Inicio**](https://github.com/rubpergar/3D-Slicer-guide/wiki/Inicio)

➡️ [**Siguiente: 📥 Importación de Imágenes**](https://github.com/rubpergar/3D-Slicer-guide/wiki/Importaci%C3%B3n-de-im%C3%A1genes)
