---
title: "Ejercicios Teóricos 18.1: Ingeniería de Datos y MLOps"
description: "Preguntas conceptuales, selección múltiple con justificación y casos de análisis para el Nivel 18."
phase: 6
level: 18
lesson: 1
difficulty: "advanced"
estimatedTime: "45 minutos"
type: "exercise"
status: "available"
objectives:
  - "Consolidar los fundamentos teóricos obligatorios del Nivel 18."
  - "Aplicar criterio técnico en escenarios realistas."
prerequisites:
  - "Lección 18.1: Pipelines ETL/ELT, Versionamiento de Datos/Modelos, Docker y MLOps"
resources: []
---

# Ejercicios Teóricos 18.1: Ingeniería de Datos y MLOps

> **Cómo entregar:** Guarda tus respuestas en `fase-6-ciencia-datos/nivel-18-data-engineering-mlops/ejercicios/respuestas-teoricas-18-1.md` y regístralas en el **Buzón de Entregas** del Nivel 18.

---

## Parte A — Preguntas de desarrollo conceptual

Responde con tus propias palabras y rigor técnico:

1. ¿Qué diferencia existe entre un pipeline ETL y uno ELT, y cuándo conviene cada enfoque?
2. ¿Qué significa que un pipeline de datos sea *idempotente* y por qué es vital ante reintentos?
3. Explica la diferencia entre *data drift* y *concept drift* con ejemplos concretos.
4. ¿Por qué no se deben subir datasets de varios gigabytes directamente al historial de Git?
5. ¿Qué pruebas automatizadas debería ejecutar un pipeline CI/CD de MLOps antes de promover un modelo?

---

## Parte B — Análisis de escenarios

1. **Escenario 1:** Un pipeline nocturno falló a la mitad y al re-ejecutarse duplicó 10 000 filas en PostgreSQL. ¿Cómo rediseñas la carga (upsert / staging table / transacciones) para hacerlo idempotente?

2. **Escenario 2:** Un modelo en producción lleva 6 meses sin reentrenarse y su precisión cayó 15% sin errores de código. ¿Cómo diagnosticas si es *data drift*?

---

## Rúbrica de autoevaluación (sobre 100)

| Criterio | Puntos |
| :--- | :---: |
| Parte A — Precisión conceptual con explicación propia | 60 pts |
| Parte B — Análisis técnico y justificación en escenarios | 40 pts |
| **Mínimo esperado** | **80 / 100** |
