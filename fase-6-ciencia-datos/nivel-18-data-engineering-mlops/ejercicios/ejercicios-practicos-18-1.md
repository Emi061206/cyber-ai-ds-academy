---
title: "Ejercicios Prácticos 18.1: Ingeniería de Datos y MLOps"
description: "Actividades prácticas locales y reproducibles para aplicar los temas del Nivel 18."
phase: 6
level: 18
lesson: 1
difficulty: "advanced"
estimatedTime: "60 minutos"
type: "exercise"
status: "available"
objectives:
  - "Aplicar en un entorno local controlado los comandos, herramientas o código del Nivel 18."
  - "Generar evidencias verificables y versionarlas en Git."
prerequisites:
  - "Lección 18.1: Pipelines ETL/ELT, Versionamiento de Datos/Modelos, Docker y MLOps"
  - "Ejercicios Teóricos 18.1: Ingeniería de Datos y MLOps"
resources: []
---

# Ejercicios Prácticos 18.1: Ingeniería de Datos y MLOps

> **Entorno autorizado:** Realiza todas las prácticas exclusivamente en tu equipo local, WSL2, máquinas virtuales propias, contenedores Docker o datos sintéticos.  
> **Dónde guardar evidencias:** `fase-6-ciencia-datos/nivel-18-data-engineering-mlops/recursos/`

---

## Ejercicio 1 — Pipeline ETL idempotente en Python + PostgreSQL/SQLite

Construye un script ETL que lea un CSV, valide esquema, limpie valores y cargue en base de datos usando `UPSERT` para evitar duplicados al re-ejecutar.

---

## Ejercicio 2 — Detector simple de *data drift*

Compara la media y distribución de un lote base vs un lote desplazado usando una prueba estadística (ej. Kolmogorov-Smirnov con SciPy) y emite una alerta.

---

## Ejercicio 3 — Contenerización del pipeline

Empaqueta tu pipeline ETL + inferencia en un `Dockerfile` reproducible.

---

## Evidencia de entrega

Registra en el **Buzón de Entregas del Nivel 18**:
- Tu archivo `respuestas-practicas-18-1.md` con capturas o salidas de consola.
- Los scripts, configuraciones o notebooks generados en `recursos/`.
