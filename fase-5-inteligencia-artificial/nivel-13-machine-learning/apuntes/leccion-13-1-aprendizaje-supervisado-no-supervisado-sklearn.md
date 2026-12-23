---
title: "Lección 13.1: Fundamentos de Machine Learning, Evaluación y Scikit-learn"
description: "Regresión, clasificación, clustering, árboles de decisión, Random Forest, validación cruzada, overfitting/underfitting y pipelines con Scikit-learn."
phase: 5
level: 13
lesson: 1
difficulty: "intermediate"
estimatedTime: "90 minutos"
type: "lesson"
status: "available"
objectives:
  - "Diferenciar aprendizaje supervisado (regresión/clasificación) y no supervisado (clustering)."
  - "Evaluar modelos correctamente evitando fuga de datos (*data leakage*) y sobreajuste (*overfitting*)."
  - "Construir pipelines reproducibles de preprocesamiento y entrenamiento con Scikit-learn."
prerequisites:
  - "Nivel 12: Matemáticas para inteligencia artificial"
resources: []
---

# Lección 13.1: Fundamentos de Machine Learning, Evaluación y Scikit-learn

## 1. Contexto y objetivos

El Machine Learning clásico resuelve gran parte de los problemas reales en ciencia de datos y ciberseguridad con alta interpretabilidad y bajo costo computacional.

### Mapa de temas del Nivel 13

- Fundamentos de aprendizaje automático
- Aprendizaje supervisado
- Aprendizaje no supervisado
- Regresión
- Clasificación
- Clustering
- Árboles de decisión
- Random Forest
- Evaluación de modelos
- Overfitting y underfitting
- Scikit-learn

---

## 2. Fundamentos técnicos clave

- **División de datos:** Entrenamiento (*train*), validación (*validation* / *cross-validation*) y prueba (*test*) estrictamente separados.
- **Overfitting vs Underfitting:** Un modelo sobreajustado memoriza el entrenamiento (error train bajo, test alto); subajustado no captura el patrón (ambos altos).
- **Métricas clave:** Regresión (MAE, RMSE, $R^2$); Clasificación (Matriz de confusión, Precision, Recall, F1-Score, ROC-AUC).

### Tabla de referencia rápida

| Tipo de problema | Algoritmos base | Métrica recomendada |
| :--- | :--- | :--- |
| Regresión | Regresión lineal, Random Forest Regressor | RMSE / MAE / $R^2$ |
| Clasificación | Regresión logística, Árboles, Random Forest | Precision, Recall, F1, AUC |
| Clustering | K-Means, DBSCAN | Silhouette Score |

---

## 3. Ejemplos prácticos y comandos / código

```python
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report

# Ejemplo de estructura de pipeline limpio (sin fuga de datos)
# X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42, stratify=y)
# modelo = make_pipeline(StandardScaler(), RandomForestClassifier(n_estimators=100, random_state=42))
```

---

## 4. Enfoque de ingeniería y ciberseguridad

Evitar *data leakage* (no escalar usando estadísticas del conjunto de prueba) y analizar Precision vs Recall es vital cuando el modelo clasifica alertas de seguridad o fraude.

---

## 5. Siguiente paso en el Nivel 13

1. Resuelve los **Ejercicios Teóricos 13.1** para validar comprensión conceptual.
2. Ejecuta los **Ejercicios Prácticos 13.1** y guarda tus evidencias en `fase-5-inteligencia-artificial/nivel-13-machine-learning/recursos/`.
3. Completa el **Laboratorio 13.1** y el **Proyecto del Nivel 13**.
4. Registra tus entregas y calificación (mínimo **80/100**) en el panel del Nivel 13.
