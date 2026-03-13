#  Clasificador de Imágenes con ML - Flutter

Este proyecto es una aplicación móvil desarrollada en **Flutter** para el 8vo semestre, la cual implementa un modelo de Inteligencia Artificial para la clasificación de objetos y especies (MobileNet V1). La aplicación permite capturar fotos mediante la cámara o seleccionarlas de la galería y procesarlas en tiempo real.

---

##  Configuraciones Técnicas Realizadas

Para el correcto funcionamiento de la inferencia de Machine Learning y el hardware de captura, se realizaron los siguientes ajustes:

### 1. Dependencias y Plugins (`pubspec.yaml`)
Se integraron librerías específicas para el manejo de tensores y hardware:
* **`tflite_flutter: ^0.12.1`**: Motor de ejecución para el modelo `.tflite`.
* **`camera: ^0.11.0+2`**: Controlador para el acceso y gestión de la cámara física.
* **`image_picker: ^1.2.1`**: Interfaz para la selección de archivos multimedia.
* **`image: ^4.7.2`**: Herramienta para el pre-procesamiento de imágenes (redimensionamiento y normalización).

### 2. Ajustes de Compatibilidad Android
Debido a las restricciones de hardware y versiones de Android (especialmente probado en dispositivos **Xiaomi**), se modificaron los siguientes archivos nativos:

* **Permisos (`AndroidManifest.xml`):**
  Se declaró explícitamente el uso de la cámara para evitar cierres inesperados de la aplicación:
  ```xml
  <uses-permission android:name="android.permission.CAMERA" />
