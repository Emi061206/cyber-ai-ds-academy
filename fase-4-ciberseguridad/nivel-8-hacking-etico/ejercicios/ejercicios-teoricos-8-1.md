---
title: "Ejercicios Teóricos 8.1: Hacking Ético y OWASP"
description: "Preguntas conceptuales, selección múltiple con justificación y casos de análisis para el Nivel 8."
phase: 4
level: 8
lesson: 1
difficulty: "intermediate"
estimatedTime: "45 minutos"
type: "exercise"
status: "available"
objectives:
  - "Consolidar los fundamentos teóricos obligatorios del Nivel 8."
  - "Aplicar criterio técnico en escenarios realistas."
prerequisites:
  - "Lección 8.1: Metodología de Evaluación Autorizada, OWASP Top 10 y Remediación"
resources: []
---

# Ejercicios Teóricos 8.1: Hacking Ético y OWASP

> **Cómo entregar:** Guarda tus respuestas en `fase-4-ciberseguridad/nivel-8-hacking-etico/ejercicios/respuestas-teoricas-8-1.md` y regístralas en el **Buzón de Entregas** del Nivel 8.

---

## Parte A — Preguntas de desarrollo conceptual

Responde con tus propias palabras y rigor técnico:

1. ¿Qué requisitos legales y de alcance deben existir antes de evaluar cualquier sistema?
2. Explica por qué el *Broken Access Control* ocupa el primer lugar en OWASP Top 10 y cómo se previene en el backend.
3. ¿Cuál es la diferencia entre XSS reflejado y XSS almacenado, y cómo ayudan el escapado y la cabecera CSP?
4. ¿Qué secciones obligatorias debe contener un informe técnico de vulnerabilidades?
5. ¿Por qué la fase de re-verificación tras la corrección es igual de importante que el hallazgo inicial?

---

## Parte B — Análisis de escenarios

1. **Escenario 1:** Un endpoint `/api/facturas/1042` devuelve la factura del usuario B cuando el usuario A cambia el número en la URL. ¿Qué vulnerabilidad es y qué validación de backend la corrige?

2. **Escenario 2:** Un formulario de comentarios muestra texto en el navegador sin escapar caracteres `<` y `>`. ¿Cómo propones corregirlo tanto en plantilla como en cabeceras HTTP?

---

## Rúbrica de autoevaluación (sobre 100)

| Criterio | Puntos |
| :--- | :---: |
| Parte A — Precisión conceptual con explicación propia | 60 pts |
| Parte B — Análisis técnico y justificación en escenarios | 40 pts |
| **Mínimo esperado** | **80 / 100** |
