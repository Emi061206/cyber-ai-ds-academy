---
title: "Ejercicios Teóricos 6.1: Dominios, Nginx, TLS y CI/CD"
description: "Preguntas conceptuales, selección múltiple con justificación y casos de análisis para el Nivel 6."
phase: 3
level: 6
lesson: 1
difficulty: "intermediate"
estimatedTime: "45 minutos"
type: "exercise"
status: "available"
objectives:
  - "Consolidar los fundamentos teóricos obligatorios del Nivel 6."
  - "Aplicar criterio técnico en escenarios realistas."
prerequisites:
  - "Lección 6.1: DNS, Proxies Inversos (Nginx/Apache), TLS/HTTPS y Pipelines CI/CD"
resources: []
---

# Ejercicios Teóricos 6.1: Dominios, Nginx, TLS y CI/CD

> **Cómo entregar:** Guarda tus respuestas en `fase-3-infraestructura/nivel-6-dominios-despliegue/ejercicios/respuestas-teoricas-6-1.md` y regístralas en el **Buzón de Entregas** del Nivel 6.

---

## Parte A — Preguntas de desarrollo conceptual

Responde con tus propias palabras y rigor técnico:

1. ¿Qué diferencia existe entre un registro DNS `A`, un `CNAME` y un `TXT`?
2. ¿Por qué se coloca Nginx o Apache delante de una aplicación Python/Node en lugar de exponer la app directamente?
3. Explica qué garantiza un certificado TLS/HTTPS y qué papel cumple una Autoridad Certificadora (CA).
4. ¿Qué diferencia hay entre Integración Continua (CI) y Despliegue Continuo (CD)?
5. ¿Qué riesgos existen al usar un VPS sin firewall ni actualizaciones automáticas de seguridad?

---

## Parte B — Análisis de escenarios

1. **Escenario 1:** Tras actualizar una app detrás de Nginx, el navegador devuelve `502 Bad Gateway`. ¿Qué 3 cosas revisas primero en servidor y logs?

2. **Escenario 2:** Un certificado TLS expira en producción. ¿Cómo afecta a los usuarios y qué estrategia evita que vuelva a ocurrir?

---

## Rúbrica de autoevaluación (sobre 100)

| Criterio | Puntos |
| :--- | :---: |
| Parte A — Precisión conceptual con explicación propia | 60 pts |
| Parte B — Análisis técnico y justificación en escenarios | 40 pts |
| **Mínimo esperado** | **80 / 100** |
