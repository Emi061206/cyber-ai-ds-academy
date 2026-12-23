---
title: "Laboratorio 5.1: Infraestructura Local Multi-Contenedor con Red Aislada y Monitoreo"
description: "Desplegar una pila local con Docker Compose (aplicación + base de datos en red interna + volúmenes persistentes) y validar límites de recursos y respaldos."
phase: 3
level: 5
lesson: 1
difficulty: "intermediate"
estimatedTime: "75 minutos"
type: "lab"
status: "available"
objectives:
  - "Ejecutar un laboratorio guiado completo en entorno controlado y seguro."
  - "Documentar evidencias técnicas, métricas y conclusiones defensivas."
prerequisites:
  - "Ejercicios Prácticos 5.1: Servidores y Docker"
resources: []
---

# Laboratorio 5.1: Infraestructura Local Multi-Contenedor con Red Aislada y Monitoreo

> **Regla de seguridad y ética:** Ejecuta este laboratorio únicamente en activos propios, redes aisladas, máquinas virtuales locales o datasets de prueba.

## 1. Objetivo y herramientas

- **Herramientas:** Docker, WSL2/Ubuntu, Linux Server VM.
- **Propósito:** Desplegar una pila local con Docker Compose (aplicación + base de datos en red interna + volúmenes persistentes) y validar límites de recursos y respaldos.

## 2. Procedimiento guiado

1. Crea un archivo `docker-compose.yml` con dos redes: `frontend` y `backend` (`internal: true`).
2. Coloca la base de datos únicamente en `backend` y la API en ambas.
3. Define límites de memoria (`mem_limit`) y `healthcheck` para cada servicio.
4. Inspecciona métricas en vivo con `docker stats` y registros con `docker compose logs`.

## 3. Verificación y bitácora

Guarda tu bitácora en `fase-3-infraestructura/nivel-5-servidores/laboratorios/bitacora-lab-5-1.md` respondiendo:

1. ¿Cómo comprobaste que la base de datos no está expuesta fuera de la red interna?
2. ¿Qué mostró `docker stats` sobre el consumo real de memoria y CPU?
3. ¿Cómo automatizarías el respaldo diario de los volúmenes?

## 4. Entregables (25% del nivel)

- Evidencias generadas (logs, scripts, capturas o notebooks) en `recursos/`.
- Archivo `bitacora-lab-5-1.md` en `laboratorios/`.
