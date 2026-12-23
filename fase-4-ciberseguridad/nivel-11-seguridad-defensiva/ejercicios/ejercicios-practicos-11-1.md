---
title: "Ejercicios Prácticos 11.1: Defensa, SIEM y Forense"
description: "Actividades prácticas locales y reproducibles para aplicar los temas del Nivel 11."
phase: 4
level: 11
lesson: 1
difficulty: "advanced"
estimatedTime: "60 minutos"
type: "exercise"
status: "available"
objectives:
  - "Aplicar en un entorno local controlado los comandos, herramientas o código del Nivel 11."
  - "Generar evidencias verificables y versionarlas en Git."
prerequisites:
  - "Lección 11.1: Monitoreo, Logs, SIEM, Respuesta a Incidentes y Análisis Forense"
  - "Ejercicios Teóricos 11.1: Defensa, SIEM y Forense"
resources: []
---

# Ejercicios Prácticos 11.1: Defensa, SIEM y Forense

> **Entorno autorizado:** Realiza todas las prácticas exclusivamente en tu equipo local, WSL2, máquinas virtuales propias, contenedores Docker o datos sintéticos.  
> **Dónde guardar evidencias:** `fase-4-ciberseguridad/nivel-11-seguridad-defensiva/recursos/`

---

## Ejercicio 1 — Correlador de eventos en Python

Crea un script que analice un archivo de logs sintéticos (auth + web) y detecte ráfagas de errores 401/403 o accesos fuera de horario.

---

## Ejercicio 2 — Línea de tiempo forense (*timeline*)

A partir de un conjunto sintético de 15 eventos con timestamps, reconstruye una línea de tiempo cronológica explicando qué ocurrió.

---

## Ejercicio 3 — Playbook de respuesta a incidentes

Redacta un playbook de 1 página para responder ante "Credencial comprometida en un servidor de laboratorio".

---

## Evidencia de entrega

Registra en el **Buzón de Entregas del Nivel 11**:
- Tu archivo `respuestas-practicas-11-1.md` con capturas o salidas de consola.
- Los scripts, configuraciones o notebooks generados en `recursos/`.
