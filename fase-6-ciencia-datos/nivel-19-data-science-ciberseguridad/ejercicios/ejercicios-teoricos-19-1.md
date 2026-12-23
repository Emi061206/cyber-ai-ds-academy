---
title: "Ejercicios Teóricos 19.1: DS Aplicada a Ciberseguridad"
description: "Preguntas conceptuales, selección múltiple con justificación y casos de análisis para el Nivel 19."
phase: 6
level: 19
lesson: 1
difficulty: "advanced"
estimatedTime: "45 minutos"
type: "exercise"
status: "available"
objectives:
  - "Consolidar los fundamentos teóricos obligatorios del Nivel 19."
  - "Aplicar criterio técnico en escenarios realistas."
prerequisites:
  - "Lección 19.1: Análisis de Logs, Detección de Anomalías y ML Defensivo"
resources: []
---

# Ejercicios Teóricos 19.1: DS Aplicada a Ciberseguridad

> **Cómo entregar:** Guarda tus respuestas en `fase-6-ciencia-datos/nivel-19-data-science-ciberseguridad/ejercicios/respuestas-teoricas-19-1.md` y regístralas en el **Buzón de Entregas** del Nivel 19.

---

## Parte A — Preguntas de desarrollo conceptual

Responde con tus propias palabras y rigor técnico:

1. ¿Qué características (*features*) extraerías de un log HTTP para detectar tráfico automatizado anómalo?
2. ¿Por qué el desbalance extremo de clases es el reto número uno en detección de intrusiones y fraude?
3. ¿Cuándo conviene usar un detector no supervisado (*Isolation Forest*) frente a un clasificador supervisado?
4. Explica el impacto operativo de los falsos positivos (*alert fatigue*) vs los falsos negativos en un equipo defensivo.
5. ¿Por qué es importante que un sistema de alertas con ML sea explicable para el analista humano?

---

## Parte B — Análisis de escenarios

1. **Escenario 1:** Tu modelo de detección de anomalías genera 500 alertas diarias y el 96% son falsos positivos de respaldos programados. ¿Cómo ajustas las *features*, ventanas o umbrales?

2. **Escenario 2:** Un conjunto de datos de entrenamiento de fraude contiene el campo `ticket_investigacion_fraude` que solo se llena después de confirmar el fraude. ¿Qué error grave introduce esto?

---

## Rúbrica de autoevaluación (sobre 100)

| Criterio | Puntos |
| :--- | :---: |
| Parte A — Precisión conceptual con explicación propia | 60 pts |
| Parte B — Análisis técnico y justificación en escenarios | 40 pts |
| **Mínimo esperado** | **80 / 100** |
