---
title: "Laboratorio 3.1: Automatizador CLI en Python para Análisis de Logs Sintéticos"
description: "Construir una herramienta de línea de comandos en Python (usando `argparse`, `pathlib` y `json`) que procese un log de prueba y genere un reporte de resumen."
phase: 2
level: 3
lesson: 1
difficulty: "beginner"
estimatedTime: "75 minutos"
type: "lab"
status: "available"
objectives:
  - "Ejecutar un laboratorio guiado completo en entorno controlado y seguro."
  - "Documentar evidencias técnicas, métricas y conclusiones defensivas."
prerequisites:
  - "Ejercicios Prácticos 3.1: Programación en Python"
resources: []
---

# Laboratorio 3.1: Automatizador CLI en Python para Análisis de Logs Sintéticos

> **Regla de seguridad y ética:** Ejecuta este laboratorio únicamente en activos propios, redes aisladas, máquinas virtuales locales o datasets de prueba.

## 1. Objetivo y herramientas

- **Herramientas:** Python 3.11+, VS Code, Git, venv.
- **Propósito:** Construir una herramienta de línea de comandos en Python (usando `argparse`, `pathlib` y `json`) que procese un log de prueba y genere un reporte de resumen.

## 2. Procedimiento guiado

1. Crea un entorno virtual local (`python -m venv .venv`).
2. Genera un archivo `logs_prueba.txt` con 30 líneas sintéticas de accesos (`fecha, ip, ruta, codigo_http`).
3. Programa `analizador_logs.py` usando clases o funciones modulares para contar códigos 200, 404 y 403, e identificar IPs con más errores.
4. Exporta el resultado a `resumen_logs.json` y prueba el manejo de errores cuando el archivo de entrada no existe.

## 3. Verificación y bitácora

Guarda tu bitácora en `fase-2-programacion/nivel-3-programacion/laboratorios/bitacora-lab-3-1.md` respondiendo:

1. ¿Cómo separaste la lectura del archivo, el análisis y la generación del reporte?
2. ¿Qué casos límite (*edge cases*) probaste en tu script?
3. ¿Qué commits realizaste en Git durante el desarrollo?

## 4. Entregables (25% del nivel)

- Evidencias generadas (logs, scripts, capturas o notebooks) en `recursos/`.
- Archivo `bitacora-lab-3-1.md` en `laboratorios/`.
