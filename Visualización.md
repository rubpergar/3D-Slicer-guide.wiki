# 👀 Visualización 

En esta sección aprenderás cómo visualizar un **TAC** junto con su segmentación en **3D Slicer**.  

## 📂 Cargando la imagen  
Para visualizar un conjunto de imágenes, sigue estos pasos:  

1. **Abre la sección "DICOM"** en **3D Slicer**.  
2. **Haz doble clic** en la carpeta del paciente que deseas visualizar.  
    <img src="https://github.com/user-attachments/assets/f1453b3e-ff0c-431d-b18c-a18047519ddf" width="700">  
3. Espera unos segundos hasta que las imágenes sean cargadas en la escena.  

## 🔍 Explorando la visualización  
Una vez cargados los datos, aparecerán **cuatro ventanas de visualización** en la escena:  

- 🟥 **Ventana roja**: Vista transversal.  
- 🟩 **Ventana verde**: Vista coronal.  
- 🟨 **Ventana amarilla**: Vista sagital.  
- 🔵 **Ventana azul**: Representación de la segmentación basada en **RTSTRUCT**.  

  <div style="display: flex; align-items: center; gap: 20px;">
      <img src="https://github.com/user-attachments/assets/177a13e5-afe1-41dd-84cc-2edaaed2698f" width="700"> &#8195;
      <img src="https://github.com/user-attachments/assets/876b0c9e-74d5-437d-8f93-433a1ddc2a5e" width="350">
  </div>

> **Nota:** En algunos casos, la segmentación **RTSTRUCT** aparecerá centrada en la ventana azul. Sin embargo, en otros casos, como en el paciente **LUNG1-001**, la segmentación puede aparecer desplazada hacia abajo. Si esto ocurre, **haz zoom hacia atrás** hasta que la región segmentada sea visible.  
>  
> <img src="https://github.com/user-attachments/assets/78f01b48-659a-4834-b6de-fc533d6f0d96" width="350">
  

## 👁️ Alternando entre segmentaciones  
Existen **dos formas principales** de visualizar las imágenes según la segmentación seleccionada. Por defecto, ambas están activas, pero se puede seleccionar la que se quiere visionar:  

1️⃣ **Visualización con RTSTRUCT**  
   - Para **ver solo la segmentación RTSTRUCT**, oculta la segmentación **SEG** haciendo clic en el icono del ojo 👁️.  
     ![image](https://github.com/user-attachments/assets/89ff4726-dbb0-4314-bf4b-5b8b33c0372e) Visible  
     ![image](https://github.com/user-attachments/assets/f5d01db1-aea2-4807-9efb-3f5f1b6d514e) Invisible
   - En este modo, la **ventana azul mostrará el volumen segmentado**.  
     <img src="https://github.com/user-attachments/assets/300f0d90-c41f-4608-8f5c-5a9b0e61fb72" width="700">

2️⃣ **Visualización con SEG**  
   - Para cambiar a la segmentación **SEG**, oculta la segmentación **RTSTRUCT** y activa la **SEG** haciendo clic en el icono del ojo 👁️.  
   - En este caso, **la ventana azul no mostrará el volumen segmentado**.  
     <img src="https://github.com/user-attachments/assets/3964aad8-524e-4d89-abbf-07abb6442fb0" width="700">


🚀 Ahora ya sabes cómo visualizar y alternar entre las segmentaciones en **3D Slicer**.  

---

⏮️ [**🚀 Inicio**](https://github.com/rubpergar/3D-Slicer-guide/wiki/Inicio)

⬅️ [**Anterior: 📥 Importación de Imágenes**](https://github.com/rubpergar/3D-Slicer-guide/wiki/Importaci%C3%B3n-de-im%C3%A1genes)

➡️ [**Siguiente: 📊 Obtención de radiómicas**](https://github.com/rubpergar/3D-Slicer-guide/wiki/Obtenci%C3%B3n-de-radi%C3%B3micas)
