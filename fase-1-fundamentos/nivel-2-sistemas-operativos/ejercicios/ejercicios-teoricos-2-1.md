---
title: "Ejercicios Teóricos 2.1: Sistemas Operativos"
description: "Preguntas conceptuales, selección múltiple con justificación y casos de análisis para el Nivel 2."
phase: 1
level: 2
lesson: 1
difficulty: "beginner"
estimatedTime: "45 minutos"
type: "exercise"
status: "available"
objectives:
  - "Consolidar los fundamentos teóricos obligatorios del Nivel 2."
  - "Aplicar criterio técnico en escenarios realistas."
prerequisites:
  - "Lección 2.1: Administración de Windows 11, Linux (Ubuntu), Permisos y Procesos"
resources: []
---

# Ejercicios Teóricos 2.1: Sistemas Operativos

> **Cómo entregar:** Guarda tus respuestas en `fase-1-fundamentos/nivel-2-sistemas-operativos/ejercicios/respuestas-teoricas-2-1.md` y regístralas en el **Buzón de Entregas** del Nivel 2.

---

## Parte A — Preguntas de desarrollo conceptual

Responde con tus propias palabras y rigor técnico:

1. ¿Qué significan los permisos octales `755`, `644` y `600` en Linux?
2. ¿Cuál es la función de `/etc/passwd`, `/etc/shadow` y `sudo`?
3. Explica la diferencia entre un proceso en primer plano, un daemon/servicio y un proceso zombi.
4. ¿Qué ventajas ofrece WSL2 en Windows 11 frente a una máquina virtual tradicional y cuándo conviene usar cada uno?
5. ¿Por qué el principio de mínimo privilegio reduce el impacto de un fallo de seguridad?

---

## Parte B — Análisis de escenarios

1. **Escenario 1:** Un script de respaldo en Ubuntu falla con `Permission denied`. ¿Cómo diagnosticas propietario, grupo y permisos antes de corregirlo de forma segura (sin usar `777`)?

2. **Escenario 2:** Detectas un proceso desconocido consumiendo 95% de CPU en tu entorno Linux de pruebas. ¿Qué secuencia de comandos usas para identificar su PID, usuario y comando exacto?

---

## Rúbrica de autoevaluación (sobre 100)

| Criterio | Puntos |
| :--- | :---: |
| Parte A — Precisión conceptual con explicación propia | 60 pts |
| Parte B — Análisis técnico y justificación en escenarios | 40 pts |
| **Mínimo esperado** | **80 / 100** |
