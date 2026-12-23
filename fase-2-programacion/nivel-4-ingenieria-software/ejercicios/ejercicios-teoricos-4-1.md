---
title: "Ejercicios Teóricos 4.1: Ingeniería de Software"
description: "Preguntas conceptuales, selección múltiple con justificación y casos de análisis para el Nivel 4."
phase: 2
level: 4
lesson: 1
difficulty: "intermediate"
estimatedTime: "45 minutos"
type: "exercise"
status: "available"
objectives:
  - "Consolidar los fundamentos teóricos obligatorios del Nivel 4."
  - "Aplicar criterio técnico en escenarios realistas."
prerequisites:
  - "Lección 4.1: Arquitectura Modular, Web, APIs, PostgreSQL y Pruebas de Software"
resources: []
---

# Ejercicios Teóricos 4.1: Ingeniería de Software

> **Cómo entregar:** Guarda tus respuestas en `fase-2-programacion/nivel-4-ingenieria-software/ejercicios/respuestas-teoricas-4-1.md` y regístralas en el **Buzón de Entregas** del Nivel 4.

---

## Parte A — Preguntas de desarrollo conceptual

Responde con tus propias palabras y rigor técnico:

1. ¿Qué diferencia hay entre acoplamiento alto y bajo acoplamiento en arquitectura de software?
2. Explica las propiedades ACID en bases de datos relacionales como PostgreSQL.
3. ¿Por qué las consultas parametrizadas previenen la inyección SQL?
4. ¿Qué ventajas y compromisos tiene usar un ORM frente a SQL directo?
5. Diferencia pruebas unitarias, pruebas de integración y pruebas de regresión.

---

## Parte B — Análisis de escenarios

1. **Escenario 1:** Una API devuelve `200 OK` incluso cuando falta un campo obligatorio y guarda un registro corrupto. ¿Qué cambios de validación y códigos HTTP debes aplicar?

2. **Escenario 2:** Una consulta `SELECT` sobre 1 millón de registros tarda 4 segundos buscando por `email`. ¿Cómo analizas el plan de ejecución (`EXPLAIN`) y qué índice propones?

---

## Rúbrica de autoevaluación (sobre 100)

| Criterio | Puntos |
| :--- | :---: |
| Parte A — Precisión conceptual con explicación propia | 60 pts |
| Parte B — Análisis técnico y justificación en escenarios | 40 pts |
| **Mínimo esperado** | **80 / 100** |
