---
title: "Ejercicios Teóricos 11.1: Defensa, SIEM y Forense"
description: "Preguntas conceptuales, selección múltiple con justificación y casos de análisis para el Nivel 11."
phase: 4
level: 11
lesson: 1
difficulty: "advanced"
estimatedTime: "45 minutos"
type: "exercise"
status: "available"
objectives:
  - "Consolidar los fundamentos teóricos obligatorios del Nivel 11."
  - "Aplicar criterio técnico en escenarios realistas."
prerequisites:
  - "Lección 11.1: Monitoreo, Logs, SIEM, Respuesta a Incidentes y Análisis Forense"
resources: []
---

# Ejercicios Teóricos 11.1: Defensa, SIEM y Forense

> **Cómo entregar:** Guarda tus respuestas en `fase-4-ciberseguridad/nivel-11-seguridad-defensiva/ejercicios/respuestas-teoricas-11-1.md` y regístralas en el **Buzón de Entregas** del Nivel 11.

---

## Parte A — Preguntas de desarrollo conceptual

Responde con tus propias palabras y rigor técnico:

1. Describe las 4 fases del ciclo de respuesta a incidentes según NIST.
2. ¿Por qué es crítico sincronizar la hora (NTP en UTC) en todos los servidores que envían logs a un SIEM?
3. Explica el concepto de *orden de volatilidad* en análisis forense digital.
4. ¿Qué es la cadena de custodia y cómo se verifica integridad de una evidencia digital?
5. Diferencia entre falso positivo y falso negativo en un sistema de alertas defensivas.

---

## Parte B — Análisis de escenarios

1. **Escenario 1:** Tus logs muestran 400 intentos fallidos de login SSH seguidos de 1 login exitoso a las 03:14 UTC desde una IP inusual. ¿Qué pasos sigues en orden para contener y preservar evidencia?

2. **Escenario 2:** Un equipo de desarrollo pide borrar logs antiguos "para ahorrar espacio" justo después de un incidente. ¿Por qué no debe hacerse y cuál es la práctica correcta?

---

## Rúbrica de autoevaluación (sobre 100)

| Criterio | Puntos |
| :--- | :---: |
| Parte A — Precisión conceptual con explicación propia | 60 pts |
| Parte B — Análisis técnico y justificación en escenarios | 40 pts |
| **Mínimo esperado** | **80 / 100** |
