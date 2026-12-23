---
title: "Ejercicios Teóricos 14.1: Redes Neuronales desde Cero"
description: "Preguntas conceptuales, selección múltiple con justificación y casos de análisis para el Nivel 14."
phase: 5
level: 14
lesson: 1
difficulty: "advanced"
estimatedTime: "45 minutos"
type: "exercise"
status: "available"
objectives:
  - "Consolidar los fundamentos teóricos obligatorios del Nivel 14."
  - "Aplicar criterio técnico en escenarios realistas."
prerequisites:
  - "Lección 14.1: Perceptrón, Activaciones, Forward Propagation y Backpropagation"
resources: []
---

# Ejercicios Teóricos 14.1: Redes Neuronales desde Cero

> **Cómo entregar:** Guarda tus respuestas en `fase-5-inteligencia-artificial/nivel-14-redes-neuronales/ejercicios/respuestas-teoricas-14-1.md` y regístralas en el **Buzón de Entregas** del Nivel 14.

---

## Parte A — Preguntas de desarrollo conceptual

Responde con tus propias palabras y rigor técnico:

1. ¿Por qué un perceptrón simple de una sola capa no puede resolver la compuerta lógica XOR?
2. ¿Qué ocurre si inicializas todos los pesos de una red neuronal en `0.0` (problema de simetría)?
3. Explica qué es el problema del *vanishing gradient* (gradiente desvanecido) y por qué ReLU ayuda a mitigarlo.
4. Describe con ecuaciones o pasos claros cómo funciona backpropagation en una red de 2 capas.
5. ¿Cuándo se usa *Binary Cross-Entropy* frente a *Mean Squared Error (MSE)*?

---

## Parte B — Análisis de escenarios

1. **Escenario 1:** Tu red neuronal en NumPy entrena 1 000 épocas pero la pérdida permanece fija en `0.6931` (entropía de azar binario). ¿Qué 3 errores de implementación revisas primero?

2. **Escenario 2:** Al calcular gradientes analíticos, quieres estar 100% seguro de que no hay un error de signo. ¿Cómo usas *gradient checking* numérico para validarlo?

---

## Rúbrica de autoevaluación (sobre 100)

| Criterio | Puntos |
| :--- | :---: |
| Parte A — Precisión conceptual con explicación propia | 60 pts |
| Parte B — Análisis técnico y justificación en escenarios | 40 pts |
| **Mínimo esperado** | **80 / 100** |
