---
title: "Proyecto Nivel 0: Dossier Técnico de tu Estación de Trabajo"
description: "Proyecto integrador del Nivel 0: documentar arquitectura, memoria, almacenamiento, conversiones numéricas y línea base operativa de tu equipo."
phase: 1
level: 0
difficulty: "beginner"
estimatedTime: "120 minutos"
type: "project"
status: "available"
objectives:
  - "Integrar teoría de hardware, terminal, sistemas de archivos y criterios de virtualización en un entregable técnico formal."
  - "Producir documentación técnica clara y versionada con Git."
prerequisites:
  - "Laboratorio 0.1: Auditoría Técnica de Hardware y Memoria Local"
resources: []
---

# Proyecto Nivel 0: Dossier Técnico de tu Estación de Trabajo

> **Peso en el Nivel 0:** 25% de la calificación final.

## Objetivo del proyecto

Construir un documento técnico profesional en `fase-1-fundamentos/nivel-0-informatica/proyecto/dossier-estacion-trabajo.md` que describa tu equipo real como entorno base para toda la academia.

## Secciones obligatorias del entregable

1. **Resumen de arquitectura:** Modelo de CPU, núcleos/hilos, caché, RAM total/velocidad y almacenamiento (NVMe/SATA/HDD).
2. **Diagrama o tabla de jerarquía de memoria:** Explicación propia conectando registros, caché, RAM y disco con el rendimiento observado.
3. **Capacidad para virtualización:** Verificación de soporte de virtualización (`systeminfo` o Administrador de Tareas) y presupuesto de RAM/disco disponible para máquinas virtuales y WSL2.
4. **Anexo de terminal:** Al menos 5 comandos PowerShell documentados con su propósito y ejemplo real de salida.
5. **Sección de ciberseguridad:** Riesgos de disponibilidad y consideraciones forenses (volatilidad de la RAM) aplicables a tu equipo.
6. **Conclusiones:** Fortalezas, posibles cuellos de botella y plan de mantenimiento de tu entorno de estudio.
