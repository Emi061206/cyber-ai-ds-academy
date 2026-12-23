---
title: "Ejercicios Teóricos 5.1: Servidores y Docker"
description: "Preguntas conceptuales, selección múltiple con justificación y casos de análisis para el Nivel 5."
phase: 3
level: 5
lesson: 1
difficulty: "intermediate"
estimatedTime: "45 minutos"
type: "exercise"
status: "available"
objectives:
  - "Consolidar los fundamentos teóricos obligatorios del Nivel 5."
  - "Aplicar criterio técnico en escenarios realistas."
prerequisites:
  - "Lección 5.1: Administración de Servidores, SSH, Virtualización y Docker"
resources: []
---

# Ejercicios Teóricos 5.1: Servidores y Docker

> **Cómo entregar:** Guarda tus respuestas en `fase-3-infraestructura/nivel-5-servidores/ejercicios/respuestas-teoricas-5-1.md` y regístralas en el **Buzón de Entregas** del Nivel 5.

---

## Parte A — Preguntas de desarrollo conceptual

Responde con tus propias palabras y rigor técnico:

1. ¿Qué ventajas técnicas ofrece la autenticación SSH por llave Ed25519 frente a contraseñas?
2. Explica la diferencia arquitectónica entre una máquina virtual (hipervisor) y un contenedor Docker.
3. ¿Por qué los datos de una base de datos en Docker deben vivir en un volumen y no dentro de la capa efímera del contenedor?
4. ¿Qué métricas básicas de monitoreo (`CPU`, `RAM`, `I/O`, `disco`, `logs`) debes vigilar en un servidor?
5. Explica la estrategia de respaldos 3-2-1 y por qué un respaldo sin prueba de restauración no es confiable.

---

## Parte B — Análisis de escenarios

1. **Escenario 1:** Un contenedor de aplicación se reinicia cada 2 minutos por `OOMKilled`. ¿Qué significa ese evento y cómo lo diagnosticas y mitigas?

2. **Escenario 2:** Dos contenedores necesitan comunicarse entre sí (`api` -> `postgres`), pero `postgres` no debe ser accesible desde el exterior. ¿Cómo diseñas las redes en Docker Compose?

---

## Rúbrica de autoevaluación (sobre 100)

| Criterio | Puntos |
| :--- | :---: |
| Parte A — Precisión conceptual con explicación propia | 60 pts |
| Parte B — Análisis técnico y justificación en escenarios | 40 pts |
| **Mínimo esperado** | **80 / 100** |
