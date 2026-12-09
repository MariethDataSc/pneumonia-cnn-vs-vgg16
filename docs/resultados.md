# Resultados y explicación de las figuras

Este documento describe cada figura generada por el notebook `notebooks/01_pneumonia_cnn_vs_vgg16.ipynb`. Los modelos se comparan sobre el conjunto de prueba de PneumoniaMNIST (624 imágenes: 234 normales y 390 con neumonía).

## 1. Distribución de clases

![Distribución de clases](../reports/figures/01_distribucion_clases.png)

**Qué muestra:** el número de imágenes Normal y Neumonía en cada partición (entrenamiento, validación y prueba).

**Cómo leerla:** cada panel es una partición; la altura de las barras es el número de imágenes.

**Hallazgo:** el dataset está desbalanceado. En entrenamiento hay 1.214 imágenes normales frente a 3.494 con neumonía (aprox. 74 %), y la validación mantiene una proporción similar. El conjunto de prueba es algo más equilibrado (234 vs. 390, aprox. 62 % neumonía). Por eso se usaron pesos de clase durante el entrenamiento, y por eso no basta mirar la accuracy: un modelo que predijera siempre "Neumonía" ya acertaría en la mayoría de los casos.

## 2. Muestras representativas

![Muestras por clase](../reports/figures/02_muestras_por_clase.png)

**Qué muestra:** seis radiografías de cada clase (fila superior: Normal; fila inferior: Neumonía).

**Cómo leerla:** se compara el aspecto de los campos pulmonares entre ambas filas.

**Hallazgo:** en varias muestras de neumonía los pulmones se ven más opacos y difusos, mientras que en las normales aparecen más oscuros y definidos. Sin embargo, a 28×28 píxeles la diferencia es sutil y varía mucho entre imágenes, lo que anticipa que algunas clasificaciones serán difíciles incluso para una persona.

## 3. Curvas de entrenamiento: CNN baseline

![Curvas del baseline](../reports/figures/03_curvas_baseline.png)

**Qué muestra:** la evolución de la pérdida (izquierda) y de la accuracy (derecha) por época, en entrenamiento y validación.

**Cómo leerla:** si la pérdida de entrenamiento baja pero la de validación sube, el modelo empieza a sobreajustarse. Una curva de validación muy irregular indica inestabilidad.

**Hallazgo:** la pérdida de entrenamiento baja de forma constante, pero la de validación fluctúa bastante (la accuracy de validación oscila entre aproximadamente 0,83 y 0,96). El entrenamiento se detuvo en la época 22 por _early stopping_ y se restauraron los pesos de la época 14, donde la validación fue mejor. Esa irregularidad es razonable con una validación pequeña (524 imágenes) y es una razón para no depender de una sola época.

## 4. Curvas de entrenamiento: Transfer Learning con VGG16

![Curvas de VGG16](../reports/figures/04_curvas_transfer_vgg16.png)

**Qué muestra:** pérdida y accuracy por época durante la **primera fase** del transfer learning, con la base VGG16 congelada y solo la cabeza clasificadora entrenándose (25 épocas).

**Cómo leerla:** igual que la figura anterior.

**Hallazgo:** las curvas son mucho más suaves y estables que las del baseline, y las de entrenamiento y validación se mantienen cercanas (accuracy de validación en torno a 0,92). No hay señales claras de sobreajuste en esta fase.

> **Nota:** esta figura no incluye la segunda fase (ajuste fino de las últimas capas de la base, 15 épocas). El modelo evaluado en las figuras siguientes es el que resulta después de ese ajuste fino.

## 5. Matrices de confusión

![Matrices de confusión](../reports/figures/05_matrices_confusion.png)

**Qué muestra:** cuántas imágenes de prueba cayeron en cada combinación de clase real (filas) y clase predicha (columnas), para cada modelo.

**Cómo leerla:** la diagonal son los aciertos. Fuera de la diagonal: arriba a la derecha están los falsos positivos (normales clasificadas como neumonía) y abajo a la izquierda los falsos negativos (neumonías no detectadas).

|                     | Verdaderos negativos | Falsos positivos | Falsos negativos | Verdaderos positivos |
| ------------------- | -------------------- | ---------------- | ---------------- | -------------------- |
| CNN baseline        | 197                  | 37               | 15               | 375                  |
| VGG16 + fine-tuning | 179                  | 55               | 7                | 383                  |

**Hallazgo:** los dos modelos tienen perfiles de error distintos. VGG16 deja pasar muchos menos casos de neumonía (7 frente a 15), a costa de más falsas alarmas (55 frente a 37). En un contexto de cribado, donde omitir un caso es más grave que repetir un examen, ese perfil puede ser preferible, aunque su accuracy global sea menor (0,901 vs. 0,917).

## 6. Curvas ROC

![Curvas ROC](../reports/figures/06_curvas_roc.png)

**Qué muestra:** la relación entre la tasa de verdaderos positivos y la de falsos positivos al variar el umbral de decisión de cada modelo. La línea punteada es un clasificador aleatorio.

**Cómo leerla:** cuanto más pegada esté la curva a la esquina superior izquierda, mejor. El AUC resume la curva en un número (1,0 es perfecto; 0,5 es azar).

**Hallazgo:** las dos curvas son casi indistinguibles (AUC de 0,970 para el baseline y 0,968 para VGG16). Es decir, **la capacidad de separar las dos clases es prácticamente la misma**; lo que cambia es el punto de operación (umbral) en el que cada modelo trabaja, como muestran las matrices de confusión.

## 7. Casos mal clasificados

![Errores de clasificación](../reports/figures/07_errores_clasificacion.png)

**Qué muestra:** ocho imágenes de prueba que el **modelo baseline** clasificó mal, con su etiqueta real y la predicha.

**Cómo leerla:** el título de cada imagen indica "Real" y "Pred". Seis de las ocho son normales predichas como neumonía y dos son neumonías predichas como normales.

**Hallazgo:** muchas de las imágenes erróneas son radiografías con pulmones de aspecto claro o con poco contraste, donde la diferencia visual entre clases es difícil a esta resolución. Esto apunta a que parte de los errores se debe a la calidad de la imagen y no solo al modelo.

## Conclusión

Ambos modelos discriminan bien entre las dos clases (AUC cercano a 0,97). El baseline es ligeramente mejor en accuracy y precisión; VGG16 es mejor en recall, es decir, detecta más casos de neumonía a cambio de más falsas alarmas. La elección depende del costo relativo de cada tipo de error.
