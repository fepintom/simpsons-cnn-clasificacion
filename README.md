# Clasificación de personajes de Los Simpson con CNN

![Entrenamiento y predicciones del modelo](simpsons_cnn.gif)

Modelo de visión por computador que reconoce **18 personajes de Los Simpson** a partir de imágenes. Es un ejercicio que trabajé en el curso de Inteligencia Artificial que dicto en el Instituto Profesional San Sebastián.

## Problema

- **Datos:** unas 19.000 imágenes de entrenamiento y 890 de test, redimensionadas a 64×64 píxeles.
- **Desbalance:** Homero tiene más de 2.200 imágenes y Nelson solo 358, así que se usó una partición estratificada (80/20) y pesos por clase.
- **Meta:** al menos 85 % de accuracy en test.

## Modelos comparados

| Modelo | Idea | Accuracy validación | Accuracy test |
|---|---|---|---|
| Fully Connected | Aplana la imagen; punto de partida | 35,83 % | 34,83 % |
| CNN simple | 2 bloques Conv + MaxPooling | 76,73 % | 95,06 % |
| CNN profunda | 3 bloques dobles con BatchNorm y Dropout | 93,37 % | 98,31 % |
| **CNN profunda + augmentation + pesos** | Variantes de imagen al entrenar y compensación del desbalance | **94,29 %** | **97,75 %** |

El mejor modelo se elige por **accuracy de validación**. El test se usa una sola vez al final para confirmar. Por eso el modelo elegido es la CNN profunda con augmentation y pesos, aunque la CNN profunda sin augmentation obtuvo un test levemente mayor (98,31 % frente a 97,75 %): elegir según el test sería usarlo para ajustar el modelo y su resultado dejaría de ser una estimación honesta.

## Evaluación

- Precision, recall y F1 por personaje.
- Matriz de confusión y pares de personajes que más se confunden.
- Análisis visual de las imágenes mal clasificadas.

## Aprendizajes

1. **Más parámetros no significa mejor modelo.** La red Fully Connected es la más grande y la que peor rinde, porque al aplanar la imagen pierde la relación entre píxeles vecinos.
2. **El desbalance importa.** La accuracy global no basta; hay que mirar el rendimiento de cada personaje.
3. **La regularización y el data augmentation** son lo que más reduce el sobreajuste.

## Cómo ejecutarlo

1. Abre `Entregable_Imagenes_resuelto.ipynb` en Google Colab con GPU (Entorno de ejecución → Cambiar tipo de entorno → GPU).
2. Ejecuta todas las celdas. El notebook descarga el dataset por su cuenta y el entrenamiento completo toma entre 15 y 25 minutos.
3. La última celda genera `simpsons_cnn.gif` con las curvas de entrenamiento y predicciones del modelo.

Para correrlo en local: `pip install -r requirements.txt`.

## Stack

Python · TensorFlow / Keras 3 · OpenCV · scikit-learn · pandas · Matplotlib

## Dataset

[The Simpsons Characters Data](https://www.kaggle.com/datasets/alexattia/the-simpsons-characters-dataset) (Kaggle). Las imágenes no se incluyen en este repositorio.

---

**Fernando Pinto Montecinos** · [LinkedIn](https://linkedin.com/in/fernando-pintom) · [GitHub](https://github.com/fepintom)
