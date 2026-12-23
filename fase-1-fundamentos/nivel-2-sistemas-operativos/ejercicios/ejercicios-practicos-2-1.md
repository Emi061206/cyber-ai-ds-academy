---
title: "Ejercicios Prácticos 2.1: Sistemas Operativos"
description: "Actividades prácticas locales y reproducibles para aplicar los temas del Nivel 2."
phase: 1
level: 2
lesson: 1
difficulty: "beginner"
estimatedTime: "60 minutos"
type: "exercise"
status: "available"
objectives:
  - "Aplicar en un entorno local controlado los comandos, herramientas o código del Nivel 2."
  - "Generar evidencias verificables y versionarlas en Git."
prerequisites:
  - "Lección 2.1: Administración de Windows 11, Linux (Ubuntu), Permisos y Procesos"
  - "Ejercicios Teóricos 2.1: Sistemas Operativos"
resources: []
---

# Ejercicios Prácticos 2.1: Sistemas Operativos

> **Entorno autorizado:** Realiza todas las prácticas exclusivamente en tu equipo local, WSL2, máquinas virtuales propias, contenedores Docker o datos sintéticos.  
> **Dónde guardar evidencias:** `fase-1-fundamentos/nivel-2-sistemas-operativos/recursos/`

---

## Ejercicio 1 — Navegación y tuberías en Ubuntu (WSL2) y PowerShell

Lista los 10 archivos más grandes de una carpeta de práctica usando `du -sh * | sort -h` en Linux y su equivalente en PowerShell.

---

## Ejercicio 2 — Laboratorio de permisos POSIX

Crea 3 archivos de prueba en una carpeta temporal y aplica `600`, `640` y `755`. Verifica con `ls -l` y explica quién puede leer/ejecutar cada uno.

---

## Ejercicio 3 — Auditoría de servicios locales

Lista servicios en ejecución (`Get-Service | Where-Object Status -eq Running` en Windows o `systemctl list-units --type=service --state=running` en Ubuntu) y documenta 5 servicios esenciales.

---

## Evidencia de entrega

Registra en el **Buzón de Entregas del Nivel 2**:
- Tu archivo `respuestas-practicas-2-1.md` con capturas o salidas de consola.
- Los scripts, configuraciones o notebooks generados en `recursos/`.
