---
title: "Ejercicios Teóricos 13.1: Machine Learning"
description: "Preguntas conceptuales, selección múltiple con justificación y casos de análisis para el Nivel 13."
phase: 5
level: 13
lesson: 1
difficulty: "intermediate"
estimatedTime: "45 minutos"
type: "exercise"
status: "available"
objectives:
  - "Consolidar los fundamentos teóricos obligatorios del Nivel 13."
  - "Aplicar criterio técnico en escenarios realistas."
prerequisites:
  - "Lección 13.1: Fundamentos de Machine Learning, Evaluación y Scikit-learn"
resources: []
---

# Ejercicios Teóricos 13.1: Machine Learning

> **Cómo entregar:** Guarda tus respuestas en `fase-5-inteligencia-artificial/nivel-13-machine-learning/ejercicios/respuestas-teoricas-13-1.md` y regístralas en el **Buzón de Entregas** del Nivel 13.

---

## Parte A — Preguntas de desarrollo conceptual

Responde con tus propias palabras y rigor técnico:

1. ¿Qué diferencia hay entre aprendizaje supervisado y no supervisado? Da dos ejemplos de cada uno.
2. Explica qué es el *overfitting*, cómo lo detectas y 3 técnicas para reducirlo.
3. ¿Por qué ocurre *data leakage* si aplicas `StandardScaler().fit_transform(X)` antes de `train_test_split`?
4. Explica la diferencia entre Precision y Recall usando la matriz de confusión.
5. ¿Cómo reduce Random Forest la varianza respecto a un solo árbol de decisión?

---

## Parte B — Análisis de escenarios

1. **Escenario 1:** Tu árbol de decisión logra 99.8% de exactitud en entrenamiento y 68% en prueba. ¿Qué diagnóstico haces y qué hiperparámetros (`max_depth`, `min_samples_leaf`) ajustarías?

2. **Escenario 2:** Debes elegir un modelo para detectar transacciones fraudulentas donde solo el 0.5% son fraude. ¿Por qué `accuracy` es mala métrica y qué métrica priorizas?

---

## Rúbrica de autoevaluación (sobre 100)

| Criterio | Puntos |
| :--- | :---: |
| Parte A — Precisión conceptual con explicación propia | 60 pts |
| Parte B — Análisis técnico y justificación en escenarios | 40 pts |
| **Mínimo esperado** | **80 / 100** |
