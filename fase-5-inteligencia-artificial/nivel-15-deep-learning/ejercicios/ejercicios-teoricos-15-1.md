---
title: "Ejercicios Teóricos 15.1: Deep Learning"
description: "Preguntas conceptuales, selección múltiple con justificación y casos de análisis para el Nivel 15."
phase: 5
level: 15
lesson: 1
difficulty: "advanced"
estimatedTime: "45 minutos"
type: "exercise"
status: "available"
objectives:
  - "Consolidar los fundamentos teóricos obligatorios del Nivel 15."
  - "Aplicar criterio técnico en escenarios realistas."
prerequisites:
  - "Lección 15.1: Redes Profundas: CNN, RNN/LSTM/GRU, Transformers y PyTorch/Keras"
resources: []
---

# Ejercicios Teóricos 15.1: Deep Learning

> **Cómo entregar:** Guarda tus respuestas en `fase-5-inteligencia-artificial/nivel-15-deep-learning/ejercicios/respuestas-teoricas-15-1.md` y regístralas en el **Buzón de Entregas** del Nivel 15.

---

## Parte A — Preguntas de desarrollo conceptual

Responde con tus propias palabras y rigor técnico:

1. ¿Por qué una CNN tiene muchos menos parámetros que una red densa para procesar imágenes de alta resolución?
2. ¿Qué problema de las RNN clásicas resuelven las celdas LSTM y GRU?
3. Explica conceptualmente cómo funciona el mecanismo de *Self-Attention* (Q, K, V) en un Transformer.
4. ¿Para qué sirve `model.train()` vs `model.eval()` y `torch.no_grad()` en PyTorch?
5. ¿Por qué los archivos `.safetensors` son más seguros que los checkpoints tradicionales basados en `pickle`?

---

## Parte B — Análisis de escenarios

1. **Escenario 1:** Tu red en PyTorch consume toda la RAM de GPU tras cada época de validación. Revisas el código y olvidaste `with torch.no_grad():`. Explica por qué se agotó la memoria.

2. **Escenario 2:** Necesitas clasificar mensajes cortos de texto en 4 categorías. ¿Cuándo conviene ajustar un modelo preentrenado tipo Transformer vs entrenar una CNN/RNN desde cero?

---

## Rúbrica de autoevaluación (sobre 100)

| Criterio | Puntos |
| :--- | :---: |
| Parte A — Precisión conceptual con explicación propia | 60 pts |
| Parte B — Análisis técnico y justificación en escenarios | 40 pts |
| **Mínimo esperado** | **80 / 100** |
