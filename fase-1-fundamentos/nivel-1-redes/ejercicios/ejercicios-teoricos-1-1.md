---
title: "Ejercicios Teóricos 1.1: Redes y Comunicaciones"
description: "Preguntas conceptuales, selección múltiple con justificación y casos de análisis para el Nivel 1."
phase: 1
level: 1
lesson: 1
difficulty: "beginner"
estimatedTime: "45 minutos"
type: "exercise"
status: "available"
objectives:
  - "Consolidar los fundamentos teóricos obligatorios del Nivel 1."
  - "Aplicar criterio técnico en escenarios realistas."
prerequisites:
  - "Lección 1.1: Modelos OSI y TCP/IP, Direccionamiento y Protocolos"
resources: []
---

# Ejercicios Teóricos 1.1: Redes y Comunicaciones

> **Cómo entregar:** Guarda tus respuestas en `fase-1-fundamentos/nivel-1-redes/ejercicios/respuestas-teoricas-1-1.md` y regístralas en el **Buzón de Entregas** del Nivel 1.

---

## Parte A — Preguntas de desarrollo conceptual

Responde con tus propias palabras y rigor técnico:

1. ¿Qué responsabilidades tienen las capas de Red y Transporte en el modelo TCP/IP?
2. Explica paso a paso el *three-way handshake* de TCP (SYN, SYN-ACK, ACK).
3. ¿Cuántas direcciones de host utilizables existen en una subred `/24` y en una `/26`? Muestra el cálculo.
4. ¿Por qué DNS usa principalmente UDP/53 pero en ciertos casos recurre a TCP/53?
5. ¿Qué diferencia funcional existe entre un switch, un router y un firewall?

---

## Parte B — Análisis de escenarios

1. **Escenario 1:** Tu navegador no carga `https://ejemplo.local`, pero un `ping` a su dirección IP sí responde. ¿Qué servicio o capa está fallando y cómo lo compruebas?

2. **Escenario 2:** Un servicio interno solo debería ser accesible desde tu red local, pero aparece escuchando en `0.0.0.0:5432`. ¿Qué riesgo implica y cómo se mitiga con firewall/binding?

---

## Rúbrica de autoevaluación (sobre 100)

| Criterio | Puntos |
| :--- | :---: |
| Parte A — Precisión conceptual con explicación propia | 60 pts |
| Parte B — Análisis técnico y justificación en escenarios | 40 pts |
| **Mínimo esperado** | **80 / 100** |
