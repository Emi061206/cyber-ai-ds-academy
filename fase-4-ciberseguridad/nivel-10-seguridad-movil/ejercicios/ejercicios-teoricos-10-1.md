---
title: "Ejercicios Teóricos 10.1: Ciberseguridad Móvil"
description: "Preguntas conceptuales, selección múltiple con justificación y casos de análisis para el Nivel 10."
phase: 4
level: 10
lesson: 1
difficulty: "advanced"
estimatedTime: "45 minutos"
type: "exercise"
status: "available"
objectives:
  - "Consolidar los fundamentos teóricos obligatorios del Nivel 10."
  - "Aplicar criterio técnico en escenarios realistas."
prerequisites:
  - "Lección 10.1: Arquitectura Android/iOS, Sandbox, Permisos y OWASP Mobile"
resources: []
---

# Ejercicios Teóricos 10.1: Ciberseguridad Móvil

> **Cómo entregar:** Guarda tus respuestas en `fase-4-ciberseguridad/nivel-10-seguridad-movil/ejercicios/respuestas-teoricas-10-1.md` y regístralas en el **Buzón de Entregas** del Nivel 10.

---

## Parte A — Preguntas de desarrollo conceptual

Responde con tus propias palabras y rigor técnico:

1. ¿Cómo funciona el modelo de *sandbox* en Android y qué impide que una app lea archivos privados de otra?
2. ¿Por qué es peligroso almacenar tokens de sesión en `SharedPreferences` sin cifrar o en logs (`Log.d`)?
3. ¿Qué protege el atributo `android:allowBackup="false"` y `usesCleartextTraffic="false"`?
4. Diferencia entre análisis estático y análisis dinámico de aplicaciones móviles.
5. ¿Qué papel cumple Android Keystore / iOS Keychain en la protección de claves?

---

## Parte B — Análisis de escenarios

1. **Escenario 1:** Al inspeccionar el `AndroidManifest.xml` de una app de notas simple, notas que solicita permisos de cámara, SMS y ubicación precisa, además de `android:debuggable="true"`. ¿Qué riesgos señalas en tu informe?

2. **Escenario 2:** Una app móvil incluye una clave privada de administrador dentro de `strings.xml`. ¿Por qué ofuscar el código no resuelve el problema de fondo?

---

## Rúbrica de autoevaluación (sobre 100)

| Criterio | Puntos |
| :--- | :---: |
| Parte A — Precisión conceptual con explicación propia | 60 pts |
| Parte B — Análisis técnico y justificación en escenarios | 40 pts |
| **Mínimo esperado** | **80 / 100** |
