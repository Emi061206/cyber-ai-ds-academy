---
title: "Laboratorio 8.1: Evaluación Controlada en OWASP Juice Shop Local e Informe de Remediación"
description: "Analizar 3 debilidades introductorias en una instancia local de OWASP Juice Shop y redactar un informe técnico formal con evidencia y propuesta de corrección."
phase: 4
level: 8
lesson: 1
difficulty: "intermediate"
estimatedTime: "75 minutos"
type: "lab"
status: "available"
objectives:
  - "Ejecutar un laboratorio guiado completo en entorno controlado y seguro."
  - "Documentar evidencias técnicas, métricas y conclusiones defensivas."
prerequisites:
  - "Ejercicios Prácticos 8.1: Hacking Ético y OWASP"
resources: []
---

# Laboratorio 8.1: Evaluación Controlada en OWASP Juice Shop Local e Informe de Remediación

> **Regla de seguridad y ética:** Ejecuta este laboratorio únicamente en activos propios, redes aisladas, máquinas virtuales locales o datasets de prueba.

## 1. Objetivo y herramientas

- **Herramientas:** Docker, OWASP Juice Shop (`127.0.0.1:3000`), Burp Suite Community o DevTools.
- **Propósito:** Analizar 3 debilidades introductorias en una instancia local de OWASP Juice Shop y redactar un informe técnico formal con evidencia y propuesta de corrección.

## 2. Procedimiento guiado

1. Inicia OWASP Juice Shop en `127.0.0.1:3000`.
2. Inspecciona con DevTools/Burp las cabeceras HTTP de respuesta e identifica configuraciones mejorables.
3. Documenta 3 hallazgos educativos del entorno de laboratorio indicando categoría OWASP, impacto y solución recomendada en código.
4. Detén y elimina el contenedor al finalizar.

## 3. Verificación y bitácora

Guarda tu bitácora en `fase-4-ciberseguridad/nivel-8-hacking-etico/laboratorios/bitacora-lab-8-1.md` respondiendo:

1. ¿Qué cabeceras de seguridad faltaban o estaban débiles en la aplicación de laboratorio?
2. ¿Cómo priorizaste la severidad de cada hallazgo en tu informe?
3. ¿Qué cambios concretos de código aplicarías si fueras el desarrollador de la aplicación?

## 4. Entregables (25% del nivel)

- Evidencias generadas (logs, scripts, capturas o notebooks) en `recursos/`.
- Archivo `bitacora-lab-8-1.md` en `laboratorios/`.
