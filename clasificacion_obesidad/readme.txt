# Predicción de Niveles de Obesidad usando Machine Learning

Este proyecto desarrolla un modelo de **clasificación multiclase** para predecir los niveles de obesidad a partir de hábitos alimenticios y características físicas, usando el dataset **“Estimation of Obesity”**.

* Descripción del Dataset

- Fuente: [Estimation of Obesity Dataset](https://www.kaggle.com/datasets/ashishpatel26/estimation-of-obesity-levels)
- Número de registros: 2111
- Variables: 17 (numéricas y categóricas)
- Variable objetivo: `NObeyesdad` (niveles de obesidad como Insufficient_Weight, Normal_Weight, Overweight_Level_I, Obesity_Type_I, etc.)
- Tipo de problema: **Clasificación multiclase**

* Preprocesamiento

- **Normalización** de variables numéricas con `StandardScaler`
- **Codificación one-hot** de variables categóricas

## Modelos Evaluados

Se probaron varios modelos de machine learning:

| Modelo                 | Accuracy (aprox.) |
|------------------------|-----------------|
| SVM (kernel linear)    | 0.89            |
| KNN                    | 0.87            |
| Regresión Logística    | 0.88            |

> El modelo SVM lineal fue seleccionado como el mejor debido a su mayor precisión y capacidad de generalización.

* Evaluación

- Métricas usadas: **accuracy, precision, recall, f1-score**
- Matriz de confusión y heatmap para visualización de errores por clase
- Observación: Las clases extremas (Insufficient Weight y Obesity_Type_III) se clasifican con alta precisión, mientras que las clases intermedias muestran algunas confusiones.
