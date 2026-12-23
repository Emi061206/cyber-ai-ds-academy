---
title: "Ejercicios Teóricos 16.1: Optimización e Implementación IA"
description: "Preguntas conceptuales, selección múltiple con justificación y casos de análisis para el Nivel 16."
phase: 5
level: 16
lesson: 1
difficulty: "advanced"
estimatedTime: "45 minutos"
type: "exercise"
status: "available"
objectives:
  - "Consolidar los fundamentos teóricos obligatorios del Nivel 16."
  - "Aplicar criterio técnico en escenarios realistas."
prerequisites:
  - "Lección 16.1: Regularización, Transfer Learning, Cuantización, MLflow y Despliegue"
resources: []
---

# Ejercicios Teóricos 16.1: Optimización e Implementación IA

> **Cómo entregar:** Guarda tus respuestas en `fase-5-inteligencia-artificial/nivel-16-optimizacion-ia/ejercicios/respuestas-teoricas-16-1.md` y regístralas en el **Buzón de Entregas** del Nivel 16.

---

## Parte A — Preguntas de desarrollo conceptual

Responde con tus propias palabras y rigor técnico:

1. ¿Cómo funciona `Dropout` durante el entrenamiento frente a la inferencia?
2. ¿Qué diferencia práctica existe entre SGD con momentum y AdamW?
3. ¿Por qué el *Transfer Learning* suele superar al entrenamiento desde cero cuando el dataset es pequeño?
4. Explica qué compromiso (*trade-off*) existe al cuantizar un modelo de `FP32` a `INT8`.
5. ¿Qué información mínima debe registrar MLflow para garantizar que un experimento sea reproducible meses después?

---

## Parte B — Análisis de escenarios

1. **Escenario 1:** Un modelo pesa 420 MB y tarda 380 ms por inferencia en CPU, pero tu presupuesto es < 60 ms. ¿Qué 3 técnicas de optimización evalúas primero?

2. **Escenario 2:** Un compañero entrenó un modelo con 94% de F1 la semana pasada pero nadie recuerda qué hiperparámetros ni qué versión del dataset usó. ¿Cómo resuelve MLflow este problema?

---

## Rúbrica de autoevaluación (sobre 100)

| Criterio | Puntos |
| :--- | :---: |
| Parte A — Precisión conceptual con explicación propia | 60 pts |
| Parte B — Análisis técnico y justificación en escenarios | 40 pts |
| **Mínimo esperado** | **80 / 100** |
