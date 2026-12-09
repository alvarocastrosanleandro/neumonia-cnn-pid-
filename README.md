# Detección y Clasificación de Neumonía en Radiografías de Tórax mediante CNNs

**Asignatura:** Procesamiento de Imágenes Digitales (PID)  
**Institución:** Universidad de Sevilla  
**Curso Académico:** 2024 / 2025

---

## 👥 Miembros del Equipo

- **Daniel Álvarez Corcho**
- **Diego Rodríguez Sandru**
- **Álvaro Castro Sanleandro**

---

## 📄 Descripción del Proyecto

La neumonía es una infección respiratoria caracterizada por la inflamación de los sacos alveolares y la acumulación de fluidos en los pulmones. Las radiografías de tórax (CXR) son la prueba diagnóstica principal por su bajo coste y accesibilidad, aunque su interpretación manual presenta variabilidad interobservador y requiere experiencia radiológica.

El objetivo de este proyecto es diseñar, implementar y evaluar un sistema automatizado para la **detección y clasificación binaria de neumonía** (*neumonía* vs. *no-neumonía*) mediante **técnicas de Procesamiento Digital de Imágenes (PDI)** y **Redes Neuronales Convolucionales (CNN)**.

El desarrollo del proyecto se articula de forma didáctica a lo largo de **6 cuadernos de trabajo (notebooks)** organizados de forma progresiva, acumulando una dedicación total de 50 horas individuales por integrante (150 horas de trabajo en equipo).

---

## 📊 Dataset

Se utiliza el conjunto de datos [**Neumonía X-Rays Dataset (Kaggle)**](https://www.kaggle.com/datasets/gonzajl/neumona-x-rays-dataset):

- **Total de imágenes:** 10.498 radiografías de tórax (5.249 Neumonía / 5.249 Normal).
- **Formato:** Imágenes en escala de grises redimensionadas a **180 × 180 píxeles** (1 canal), con intensidades normalizadas en el intervalo `[0, 1]`.
- **Partición estandarizada:** 65% Entrenamiento (6.823), 15% Validación (1.575) y 20% Prueba (2.100).

---

## 🛠️ Estructura de los Cuadernos (6 Notebooks)

1. **`01_eda_y_preprocesado.ipynb`**: Análisis exploratorio del dataset (10.498 imágenes equilibradas), redimensionado a 180×180, normalización float32 `[0, 1]`, partición estandarizada y guardado en archivos `.npy`.

2. **`02_cnn_propia_base.ipynb`**: Diseño e implementación desde cero de una arquitectura CNN baseline propia (2 bloques Conv2D + MaxPool + Dense 128) procesada en escala de grises.

3. **`03_data_augmentation.ipynb`**: Estudio práctico de transformaciones PDI (rotación leve, traslación, zoom, brillo/contraste) y evaluación de 3 variantes dinámicas para mitigar el sobreajuste (*overfitting*).

4. **`04_regularizacion_y_tuning.ipynb`**: Optimización de hiperparámetros mediante KerasTuner (RandomSearch) incorporando regularización L2, *Batch Normalization*, *Dropout* (0.2) y optimizador RMSprop.

5. **`05_modelo_literatura.ipynb`**: Reimplementación de una
