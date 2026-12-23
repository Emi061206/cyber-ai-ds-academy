---
title: "Laboratorio 4.1: API REST Local Segura con PostgreSQL y Pruebas Automatizadas"
description: "Construir una API REST local (Python FastAPI o Node) conectada a PostgreSQL local/Docker con validación de datos y suite de pruebas."
phase: 2
level: 4
lesson: 1
difficulty: "intermediate"
estimatedTime: "75 minutos"
type: "lab"
status: "available"
objectives:
  - "Ejecutar un laboratorio guiado completo en entorno controlado y seguro."
  - "Documentar evidencias técnicas, métricas y conclusiones defensivas."
prerequisites:
  - "Ejercicios Prácticos 4.1: Ingeniería de Software"
resources: []
---

# Laboratorio 4.1: API REST Local Segura con PostgreSQL y Pruebas Automatizadas

> **Regla de seguridad y ética:** Ejecuta este laboratorio únicamente en activos propios, redes aisladas, máquinas virtuales locales o datasets de prueba.

## 1. Objetivo y herramientas

- **Herramientas:** Python (FastAPI + pytest) o Node.js, PostgreSQL, VS Code.
- **Propósito:** Construir una API REST local (Python FastAPI o Node) conectada a PostgreSQL local/Docker con validación de datos y suite de pruebas.

## 2. Procedimiento guiado

1. Levanta una base de datos PostgreSQL local (o en contenedor Docker) con credenciales de desarrollo en `.env` (nunca versionado).
2. Crea los endpoints `GET /health`, `GET /items`, `POST /items` con validación estricta de tipos.
3. Implementa consultas parametrizadas (sin concatenación de strings).
4. Ejecuta pruebas automatizadas verificando respuestas 200, 201 y 400.

## 3. Verificación y bitácora

Guarda tu bitácora en `fase-2-programacion/nivel-4-ingenieria-software/laboratorios/bitacora-lab-4-1.md` respondiendo:

1. ¿Cómo validaste las entradas antes de tocar la base de datos?
2. ¿Qué sucede si intentas insertar un valor inválido o duplicado?
3. ¿Cómo aseguras que el archivo `.env` nunca se suba a GitHub?

## 4. Entregables (25% del nivel)

- Evidencias generadas (logs, scripts, capturas o notebooks) en `recursos/`.
- Archivo `bitacora-lab-4-1.md` en `laboratorios/`.
