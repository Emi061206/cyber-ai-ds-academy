---
title: "Ejercicios Teóricos 9.1: Hardening de Servidores y Datos"
description: "Preguntas conceptuales, selección múltiple con justificación y casos de análisis para el Nivel 9."
phase: 4
level: 9
lesson: 1
difficulty: "intermediate"
estimatedTime: "45 minutos"
type: "exercise"
status: "available"
objectives:
  - "Consolidar los fundamentos teóricos obligatorios del Nivel 9."
  - "Aplicar criterio técnico en escenarios realistas."
prerequisites:
  - "Lección 9.1: Hardening de Servidores, Protección de APIs, Bases de Datos y Secretos"
resources: []
---

# Ejercicios Teóricos 9.1: Hardening de Servidores y Datos

> **Cómo entregar:** Guarda tus respuestas en `fase-4-ciberseguridad/nivel-9-seguridad-servidores-apps/ejercicios/respuestas-teoricas-9-1.md` y regístralas en el **Buzón de Entregas** del Nivel 9.

---

## Parte A — Preguntas de desarrollo conceptual

Responde con tus propias palabras y rigor técnico:

1. ¿Qué medidas concretas componen el hardening básico de un servidor Linux recién instalado?
2. ¿Por qué una aplicación web nunca debe conectarse a PostgreSQL con el rol superusuario?
3. Explica la diferencia entre cifrado en tránsito y cifrado en reposo, y qué protege cada uno.
4. ¿Qué es el *rate limiting* en una API y qué tipos de abuso mitiga?
5. ¿Cómo actuarías si accidentalmente subes una clave API privada a un commit de Git?

---

## Parte B — Análisis de escenarios

1. **Escenario 1:** Una auditoría revela que un servicio interno escribe contraseñas de usuarios en el archivo de logs de depuración. ¿Cuál es el impacto y cómo lo corriges?

2. **Escenario 2:** Tu contenedor Docker corre como `root` y monta todo el sistema de archivos del host. ¿Qué riesgos introduce y cómo lo endureces?

---

## Rúbrica de autoevaluación (sobre 100)

| Criterio | Puntos |
| :--- | :---: |
| Parte A — Precisión conceptual con explicación propia | 60 pts |
| Parte B — Análisis técnico y justificación en escenarios | 40 pts |
| **Mínimo esperado** | **80 / 100** |
