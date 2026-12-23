---
title: "Laboratorio 7.1: Verificación de Integridad Criptográfica y Política de Contraseñas"
description: "Construir una utilidad local en Python para generar manifiestos SHA-256 de archivos propios y detectar alteraciones no autorizadas."
phase: 4
level: 7
lesson: 1
difficulty: "intermediate"
estimatedTime: "75 minutos"
type: "lab"
status: "available"
objectives:
  - "Ejecutar un laboratorio guiado completo en entorno controlado y seguro."
  - "Documentar evidencias técnicas, métricas y conclusiones defensivas."
prerequisites:
  - "Ejercicios Prácticos 7.1: Fundamentos de Ciberseguridad"
resources: []
---

# Laboratorio 7.1: Verificación de Integridad Criptográfica y Política de Contraseñas

> **Regla de seguridad y ética:** Ejecuta este laboratorio únicamente en activos propios, redes aisladas, máquinas virtuales locales o datasets de prueba.

## 1. Objetivo y herramientas

- **Herramientas:** Python 3.11+, PowerShell (`Get-FileHash`).
- **Propósito:** Construir una utilidad local en Python para generar manifiestos SHA-256 de archivos propios y detectar alteraciones no autorizadas.

## 2. Procedimiento guiado

1. Crea una carpeta de pruebas con 5 archivos de texto.
2. Ejecuta tu script Python para generar `manifiesto_sha256.json`.
3. Modifica una sola letra en uno de los archivos.
4. Ejecuta el modo verificación del script para detectar exactamente qué archivo perdió integridad.

## 3. Verificación y bitácora

Guarda tu bitácora en `fase-4-ciberseguridad/nivel-7-fundamentos/laboratorios/bitacora-lab-7-1.md` respondiendo:

1. ¿Qué observaste en el hash SHA-256 al cambiar un solo carácter (efecto avalancha)?
2. ¿Por qué el manifiesto de hashes debe protegerse contra escritura no autorizada?
3. ¿Cómo se aplica este principio a la detección de cambios en archivos críticos de un servidor?

## 4. Entregables (25% del nivel)

- Evidencias generadas (logs, scripts, capturas o notebooks) en `recursos/`.
- Archivo `bitacora-lab-7-1.md` en `laboratorios/`.
