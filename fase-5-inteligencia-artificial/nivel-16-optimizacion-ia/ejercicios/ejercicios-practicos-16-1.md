---
title: "Ejercicios Prácticos 16.1: Optimización e Implementación IA"
description: "Actividades prácticas locales y reproducibles para aplicar los temas del Nivel 16."
phase: 5
level: 16
lesson: 1
difficulty: "advanced"
estimatedTime: "60 minutos"
type: "exercise"
status: "available"
objectives:
  - "Aplicar en un entorno local controlado los comandos, herramientas o código del Nivel 16."
  - "Generar evidencias verificables y versionarlas en Git."
prerequisites:
  - "Lección 16.1: Regularización, Transfer Learning, Cuantización, MLflow y Despliegue"
  - "Ejercicios Teóricos 16.1: Optimización e Implementación IA"
resources: []
---

# Ejercicios Prácticos 16.1: Optimización e Implementación IA

> **Entorno autorizado:** Realiza todas las prácticas exclusivamente en tu equipo local, WSL2, máquinas virtuales propias, contenedores Docker o datos sintéticos.  
> **Dónde guardar evidencias:** `fase-5-inteligencia-artificial/nivel-16-optimizacion-ia/recursos/`

---

## Ejercicio 1 — Experimentos rastreados con MLflow

Ejecuta 4 corridas variando `learning_rate` y regularización, registrando parámetros y métricas en una instancia local de MLflow.

---

## Ejercicio 2 — Benchmark de latencia de inferencia

Mide el tiempo promedio (p50 y p95 en milisegundos) de 200 inferencias antes y después de aplicar cuantización dinámica en PyTorch u ONNX Runtime.

---

## Ejercicio 3 — Endpoint local de inferencia

Envuelve tu modelo en un endpoint `POST /predict` con FastAPI validando el esquema de entrada.

---

## Evidencia de entrega

Registra en el **Buzón de Entregas del Nivel 16**:
- Tu archivo `respuestas-practicas-16-1.md` con capturas o salidas de consola.
- Los scripts, configuraciones o notebooks generados en `recursos/`.
