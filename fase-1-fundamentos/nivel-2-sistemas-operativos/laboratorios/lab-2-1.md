---
title: "Laboratorio 2.1: Entorno Dual Windows 11 + Ubuntu (WSL2) y Endurecimiento Básico de Permisos"
description: "Preparar un espacio de trabajo Linux limpio en WSL2/VM, gestionar usuarios, permisos de archivos y monitoreo de procesos."
phase: 1
level: 2
lesson: 1
difficulty: "beginner"
estimatedTime: "75 minutos"
type: "lab"
status: "available"
objectives:
  - "Ejecutar un laboratorio guiado completo en entorno controlado y seguro."
  - "Documentar evidencias técnicas, métricas y conclusiones defensivas."
prerequisites:
  - "Ejercicios Prácticos 2.1: Sistemas Operativos"
resources: []
---

# Laboratorio 2.1: Entorno Dual Windows 11 + Ubuntu (WSL2) y Endurecimiento Básico de Permisos

> **Regla de seguridad y ética:** Ejecuta este laboratorio únicamente en activos propios, redes aisladas, máquinas virtuales locales o datasets de prueba.

## 1. Objetivo y herramientas

- **Herramientas:** Windows 11, WSL2 / Ubuntu, PowerShell, Bash.
- **Propósito:** Preparar un espacio de trabajo Linux limpio en WSL2/VM, gestionar usuarios, permisos de archivos y monitoreo de procesos.

## 2. Procedimiento guiado

1. Verifica tu instalación de Ubuntu en WSL2 (`wsl -l -v`) o máquina virtual.
2. Crea un directorio `~/lab-so` con subcarpetas `publico/`, `scripts/` y `privado/`.
3. Asigna permisos diferenciados (`755`, `750`, `700`) y crea un pequeño script Bash que muestre fecha, usuario, memoria libre (`free -h`) y espacio en disco (`df -h`).
4. Ejecuta el script y guarda su salida como evidencia.

## 3. Verificación y bitácora

Guarda tu bitácora en `fase-1-fundamentos/nivel-2-sistemas-operativos/laboratorios/bitacora-lab-2-1.md` respondiendo:

1. ¿Por qué no debes ejecutar scripts descargados sin revisar su contenido y permisos primero?
2. ¿Qué diferencia viste entre el uso de memoria reportado por `free -h` y el de Windows?
3. ¿Qué buenas prácticas aplicarías para separar archivos personales de pruebas de laboratorio?

## 4. Entregables (25% del nivel)

- Evidencias generadas (logs, scripts, capturas o notebooks) en `recursos/`.
- Archivo `bitacora-lab-2-1.md` en `laboratorios/`.
