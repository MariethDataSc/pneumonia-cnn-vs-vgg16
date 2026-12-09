# Diagnóstico asistido de neumonía en radiografías de tórax

CNN desde cero vs. Transfer Learning con VGG16 sobre PneumoniaMNIST.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MariethDataSc/pneumonia-cnn-vs-vgg16/blob/main/notebooks/01_pneumonia_cnn_vs_vgg16.ipynb)

## Resumen

Este proyecto compara dos enfoques de deep learning para clasificar radiografías de tórax como **Normal** o **Neumonía**: una red convolucional (CNN) entrenada desde cero y un modelo con transfer learning basado en VGG16 con ajuste fino. El análisis sigue un enfoque de Design Thinking, desde la definición del problema hasta la evaluación y la interpretación de errores.

> **Aviso:** proyecto académico con fines educativos. No es una herramienta de diagnóstico clínico.

## Dataset

Se usa **PneumoniaMNIST** (colección MedMNIST v2), derivado del dataset de radiografías pediátricas de Kermany et al. Las imágenes están en escala de grises y a 28×28 píxeles.

| Partición     | Imágenes                             |
| ------------- | ------------------------------------ |
| Entrenamiento | 4.708                                |
| Validación    | 524                                  |
| Prueba        | 624 (234 normales, 390 con neumonía) |

El conjunto de entrenamiento está desbalanceado (aproximadamente 74 % neumonía), por lo que se aplicaron **pesos de clase** durante el entrenamiento.

![Distribución de clases](reports/figures/01_distribucion_clases.png)

## Enfoque

1. **Exploración de datos** y preparación (normalización, pesos de clase, aumento de datos).
2. **Baseline:** CNN entrenada desde cero, con _early stopping_.
3. **Transfer learning:** base VGG16 preentrenada (imágenes reescaladas), primero con la base congelada y luego con **ajuste fino** de las últimas capas.
4. **Evaluación** en el conjunto de prueba: matriz de confusión, curva ROC, precisión, recall y F1.
5. **Análisis de errores** sobre imágenes mal clasificadas.

## Resultados

Métricas en el conjunto de prueba (clase positiva: Neumonía):

| Modelo              | Accuracy | Precisión | Recall | F1    | AUC   |
| ------------------- | -------- | --------- | ------ | ----- | ----- |
| CNN baseline        | 0,917    | 0,910     | 0,962  | 0,935 | 0,970 |
| VGG16 + fine-tuning | 0,901    | 0,874     | 0,982  | 0,925 | 0,968 |

- **VGG16 detecta más casos de neumonía** (solo 7 falsos negativos frente a 15), lo que es deseable en un contexto médico donde omitir un caso es costoso.
- A cambio, genera **más falsas alarmas** (55 falsos positivos frente a 37) y su accuracy global es algo menor.
- En AUC los dos modelos están prácticamente empatados (0,970 vs. 0,968).

![Matrices de confusión](reports/figures/05_matrices_confusion.png)

![Curvas ROC](reports/figures/06_curvas_roc.png)

Todas las figuras, con su explicación, están en [`docs/resultados.md`](docs/resultados.md).

## Estructura del repositorio

```
├── notebooks/        Notebook con el análisis completo
├── reports/figures/  Gráficos generados por el notebook
├── docs/             Explicación de cada figura
├── models/           Reservada para modelos entrenados (no se versionan)
├── requirements.txt  Dependencias
└── README.md
```

## Cómo ejecutarlo

**Opción 1: Google Colab (recomendada, usa GPU gratuita).** Pulsa el botón "Open in Colab" de arriba y ejecuta las celdas en orden.

**Opción 2: local.**

```bash
git clone https://github.com/MariethDataSc/pneumonia-cnn-vs-vgg16.git
cd pneumonia-cnn-vs-vgg16
pip install -r requirements.txt
jupyter notebook notebooks/01_pneumonia_cnn_vs_vgg16.ipynb
```

El entrenamiento de VGG16 es lento en CPU; se recomienda GPU. El notebook se ejecutó con TensorFlow 2.20.0.

## Limitaciones

- Las imágenes de PneumoniaMNIST son de **baja resolución (28×28)**; una posible explicación del rendimiento de VGG16 es que reescalarlas no recupera detalle perdido, pero esta hipótesis no fue probada experimentalmente.
- Los resultados corresponden a **una sola ejecución** por modelo; no se midió la variabilidad entre semillas.
- Se usó únicamente el conjunto de prueba oficial del dataset, sin validación externa.

## Referencias

- Kermany, D. et al. (2018). _Identifying Medical Diagnoses and Treatable Diseases by Image-Based Deep Learning._ Cell.
- Yang, J. et al. (2023). _MedMNIST v2: A large-scale lightweight benchmark for 2D and 3D biomedical image classification._ Scientific Data.
- Simonyan, K. & Zisserman, A. (2015). _Very Deep Convolutional Networks for Large-Scale Image Recognition._ ICLR.

## Autora

[MariethDataSc](https://github.com/MariethDataSc), estudiante de maestría en Ciencia de Datos y Machine Learning. Proyecto final de la materia de Deep Learning.
