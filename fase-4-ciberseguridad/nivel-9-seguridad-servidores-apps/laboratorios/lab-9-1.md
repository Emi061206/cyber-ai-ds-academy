---
title: "Laboratorio 9.1: Endurecimiento de Stack Docker (API + PostgreSQL) y Auditoría SAST"
description: "Aplicar controles de hardening a un entorno local de API + PostgreSQL: usuario no-root, red interna, variables fuera del repo, cabeceras y análisis estático."
phase: 4
level: 9
lesson: 1
difficulty: "intermediate"
estimatedTime: "75 minutos"
type: "lab"
status: "available"
objectives:
  - "Ejecutar un laboratorio guiado completo en entorno controlado y seguro."
  - "Documentar evidencias técnicas, métricas y conclusiones defensivas."
prerequisites:
  - "Ejercicios Prácticos 9.1: Hardening de Servidores y Datos"
resources: []
---

# Laboratorio 9.1: Endurecimiento de Stack Docker (API + PostgreSQL) y Auditoría SAST

> **Regla de seguridad y ética:** Ejecuta este laboratorio únicamente en activos propios, redes aisladas, máquinas virtuales locales o datasets de prueba.

## 1. Objetivo y herramientas

- **Herramientas:** Docker, PostgreSQL, Python (Bandit), Nginx.
- **Propósito:** Aplicar controles de hardening a un entorno local de API + PostgreSQL: usuario no-root, red interna, variables fuera del repo, cabeceras y análisis estático.

## 2. Procedimiento guiado

1. Parte de una API local de pruebas con PostgreSQL en Docker.
2. Cambia la base de datos para usar un rol de aplicación con mínimos privilegios.
3. Configura el contenedor de la API con `USER` no-root y sistema de archivos de solo lectura donde sea posible.
4. Ejecuta análisis estático (SAST) y documenta el antes y después.

## 3. Verificación y bitácora

Guarda tu bitácora en `fase-4-ciberseguridad/nivel-9-seguridad-servidores-apps/laboratorios/bitacora-lab-9-1.md` respondiendo:

1. ¿Qué permisos pudiste retirar al usuario de la base de datos sin romper la aplicación?
2. ¿Qué hallazgos detectó el análisis estático y cómo los resolviste?
3. ¿Cómo verificarías periódicamente que no se introdujeron secretos en el repositorio?

## 4. Entregables (25% del nivel)

- Evidencias generadas (logs, scripts, capturas o notebooks) en `recursos/`.
- Archivo `bitacora-lab-9-1.md` en `laboratorios/`.
