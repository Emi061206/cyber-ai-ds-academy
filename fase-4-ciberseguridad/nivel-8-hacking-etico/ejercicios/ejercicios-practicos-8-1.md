---
title: "Ejercicios Prácticos 8.1: Hacking Ético y OWASP"
description: "Actividades prácticas locales y reproducibles para aplicar los temas del Nivel 8."
phase: 4
level: 8
lesson: 1
difficulty: "intermediate"
estimatedTime: "60 minutos"
type: "exercise"
status: "available"
objectives:
  - "Aplicar en un entorno local controlado los comandos, herramientas o código del Nivel 8."
  - "Generar evidencias verificables y versionarlas en Git."
prerequisites:
  - "Lección 8.1: Metodología de Evaluación Autorizada, OWASP Top 10 y Remediación"
  - "Ejercicios Teóricos 8.1: Hacking Ético y OWASP"
resources: []
---

# Ejercicios Prácticos 8.1: Hacking Ético y OWASP

> **Entorno autorizado:** Realiza todas las prácticas exclusivamente en tu equipo local, WSL2, máquinas virtuales propias, contenedores Docker o datos sintéticos.  
> **Dónde guardar evidencias:** `fase-4-ciberseguridad/nivel-8-hacking-etico/recursos/`

---

## Ejercicio 1 — Despliegue aislado de OWASP Juice Shop

Ejecuta OWASP Juice Shop ligado exclusivamente a `127.0.0.1:3000` en Docker y verifica que no escuche en `0.0.0.0`.

---

## Ejercicio 2 — Inspección de tráfico local con Burp Suite Community

Configura Burp Suite Community con un navegador de pruebas apuntando únicamente a `http://127.0.0.1:3000` e inspecciona cabeceras HTTP y respuestas JSON.

---

## Ejercicio 3 — Corrección de código vulnerable de laboratorio

Toma una función Python de prueba con concatenación SQL y reescríbela usando consultas parametrizadas + prueba unitaria que demuestre la mitigación.

---

## Evidencia de entrega

Registra en el **Buzón de Entregas del Nivel 8**:
- Tu archivo `respuestas-practicas-8-1.md` con capturas o salidas de consola.
- Los scripts, configuraciones o notebooks generados en `recursos/`.
