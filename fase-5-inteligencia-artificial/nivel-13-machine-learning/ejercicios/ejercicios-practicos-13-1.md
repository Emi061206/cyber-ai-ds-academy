---
title: "Ejercicios Prácticos 13.1: Machine Learning"
description: "Actividades prácticas locales y reproducibles para aplicar los temas del Nivel 13."
phase: 5
level: 13
lesson: 1
difficulty: "intermediate"
estimatedTime: "60 minutos"
type: "exercise"
status: "available"
objectives:
  - "Aplicar en un entorno local controlado los comandos, herramientas o código del Nivel 13."
  - "Generar evidencias verificables y versionarlas en Git."
prerequisites:
  - "Lección 13.1: Fundamentos de Machine Learning, Evaluación y Scikit-learn"
  - "Ejercicios Teóricos 13.1: Machine Learning"
resources: []
---

# Ejercicios Prácticos 13.1: Machine Learning

> **Entorno autorizado:** Realiza todas las prácticas exclusivamente en tu equipo local, WSL2, máquinas virtuales propias, contenedores Docker o datos sintéticos.  
> **Dónde guardar evidencias:** `fase-5-inteligencia-artificial/nivel-13-machine-learning/recursos/`

---

## Ejercicio 1 — Clasificación con Scikit-learn y matriz de confusión

Entrena Regresión Logística y Random Forest sobre un dataset clásico/sintético de Scikit-learn (`make_classification`), compara F1-Score y valida con `cross_val_score`.

---

## Ejercicio 2 — Experimento de overfitting controlado

Entrena un `DecisionTreeClassifier` variando `max_depth` de 1 a 20 y grafica la curva de error en entrenamiento vs validación.

---

## Ejercicio 3 — Clustering no supervisado

Aplica `KMeans` sobre datos sintéticos (`make_blobs`) y evalúa distintos valores de `k` usando el método del codo y Silhouette Score.

---

## Evidencia de entrega

Registra en el **Buzón de Entregas del Nivel 13**:
- Tu archivo `respuestas-practicas-13-1.md` con capturas o salidas de consola.
- Los scripts, configuraciones o notebooks generados en `recursos/`.
