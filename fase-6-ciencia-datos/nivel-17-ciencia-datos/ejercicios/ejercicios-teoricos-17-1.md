---
title: "Ejercicios Teóricos 17.1: Ciencia de Datos y EDA"
description: "Preguntas conceptuales, selección múltiple con justificación y casos de análisis para el Nivel 17."
phase: 6
level: 17
lesson: 1
difficulty: "intermediate"
estimatedTime: "45 minutos"
type: "exercise"
status: "available"
objectives:
  - "Consolidar los fundamentos teóricos obligatorios del Nivel 17."
  - "Aplicar criterio técnico en escenarios realistas."
prerequisites:
  - "Lección 17.1: Análisis Exploratorio (EDA), Limpieza de Datos, Pandas y Visualización"
resources: []
---

# Ejercicios Teóricos 17.1: Ciencia de Datos y EDA

> **Cómo entregar:** Guarda tus respuestas en `fase-6-ciencia-datos/nivel-17-ciencia-datos/ejercicios/respuestas-teoricas-17-1.md` y regístralas en el **Buzón de Entregas** del Nivel 17.

---

## Parte A — Preguntas de desarrollo conceptual

Responde con tus propias palabras y rigor técnico:

1. ¿Por qué el Análisis Exploratorio (EDA) debe realizarse antes de entrenar cualquier modelo predictivo?
2. ¿Cuándo prefieres imputar valores faltantes con la mediana en lugar de la media?
3. Explica la diferencia entre correlación y causalidad con un ejemplo técnico.
4. ¿Qué malas prácticas visuales pueden distorsionar la interpretación de una gráfica (ej. ejes truncados)?
5. ¿Por qué los archivos `.parquet` suelen ser preferibles a `.csv` para datasets medianos y grandes?

---

## Parte B — Análisis de escenarios

1. **Escenario 1:** Recibes un CSV con fechas en 3 formatos distintos, precios con símbolo `$` como texto y 8% de filas duplicadas. Describe paso a paso tu pipeline de limpieza reproducible.

2. **Escenario 2:** Al graficar tiempos de respuesta de un servidor, el promedio es 80 ms pero los usuarios se quejan de lentitud. ¿Qué percentiles (`p95`, `p99`) y qué gráfica revelarían el problema?

---

## Rúbrica de autoevaluación (sobre 100)

| Criterio | Puntos |
| :--- | :---: |
| Parte A — Precisión conceptual con explicación propia | 60 pts |
| Parte B — Análisis técnico y justificación en escenarios | 40 pts |
| **Mínimo esperado** | **80 / 100** |
