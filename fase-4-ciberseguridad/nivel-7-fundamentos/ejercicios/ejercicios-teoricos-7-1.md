---
title: "Ejercicios Teóricos 7.1: Fundamentos de Ciberseguridad"
description: "Preguntas conceptuales, selección múltiple con justificación y casos de análisis para el Nivel 7."
phase: 4
level: 7
lesson: 1
difficulty: "intermediate"
estimatedTime: "45 minutos"
type: "exercise"
status: "available"
objectives:
  - "Consolidar los fundamentos teóricos obligatorios del Nivel 7."
  - "Aplicar criterio técnico en escenarios realistas."
prerequisites:
  - "Lección 7.1: Tríada CIA, Amenazas, Riesgos, Criptografía y Control de Acceso"
resources: []
---

# Ejercicios Teóricos 7.1: Fundamentos de Ciberseguridad

> **Cómo entregar:** Guarda tus respuestas en `fase-4-ciberseguridad/nivel-7-fundamentos/ejercicios/respuestas-teoricas-7-1.md` y regístralas en el **Buzón de Entregas** del Nivel 7.

---

## Parte A — Preguntas de desarrollo conceptual

Responde con tus propias palabras y rigor técnico:

1. Define amenaza, vulnerabilidad y riesgo, y da un ejemplo técnico que relacione los tres.
2. ¿Por qué SHA-256 es excelente para verificar integridad de archivos, pero insuficiente para almacenar contraseñas de usuarios?
3. Explica la diferencia entre autenticación (AuthN) y autorización (AuthZ) con un ejemplo de API.
4. ¿Qué papel cumple la *sal* (*salt*) al almacenar hashes de contraseñas?
5. Menciona dos controles técnicos para proteger cada pilar de la tríada CIA.

---

## Parte B — Análisis de escenarios

1. **Escenario 1:** Una aplicación cifra contraseñas con AES y una clave fija en el servidor en lugar de usar Argon2id. ¿Por qué es un diseño débil si se compromete el servidor?

2. **Escenario 2:** Descargas una imagen ISO de Ubuntu para tu laboratorio. ¿Cómo verificas su integridad antes de usarla?

---

## Rúbrica de autoevaluación (sobre 100)

| Criterio | Puntos |
| :--- | :---: |
| Parte A — Precisión conceptual con explicación propia | 60 pts |
| Parte B — Análisis técnico y justificación en escenarios | 40 pts |
| **Mínimo esperado** | **80 / 100** |
