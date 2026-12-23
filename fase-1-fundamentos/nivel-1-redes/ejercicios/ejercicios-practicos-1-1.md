---
title: "Ejercicios Prácticos 1.1: Redes y Comunicaciones"
description: "Actividades prácticas locales y reproducibles para aplicar los temas del Nivel 1."
phase: 1
level: 1
lesson: 1
difficulty: "beginner"
estimatedTime: "60 minutos"
type: "exercise"
status: "available"
objectives:
  - "Aplicar en un entorno local controlado los comandos, herramientas o código del Nivel 1."
  - "Generar evidencias verificables y versionarlas en Git."
prerequisites:
  - "Lección 1.1: Modelos OSI y TCP/IP, Direccionamiento y Protocolos"
  - "Ejercicios Teóricos 1.1: Redes y Comunicaciones"
resources: []
---

# Ejercicios Prácticos 1.1: Redes y Comunicaciones

> **Entorno autorizado:** Realiza todas las prácticas exclusivamente en tu equipo local, WSL2, máquinas virtuales propias, contenedores Docker o datos sintéticos.  
> **Dónde guardar evidencias:** `fase-1-fundamentos/nivel-1-redes/recursos/`

---

## Ejercicio 1 — Inspección de interfaces y tabla de rutas en Windows 11

Ejecuta `ipconfig /all` y `Get-NetRoute` en PowerShell. Identifica tu IP privada, máscara de subred, puerta de enlace predeterminada y servidores DNS.

---

## Ejercicio 2 — Verificación de puertos locales en escucha

Ejecuta `Get-NetTCPConnection -State Listen | Select-Object LocalAddress, LocalPort, OwningProcess` y explica 3 puertos que observes en tu equipo.

---

## Ejercicio 3 — Cálculo manual de subredes

Divide la red `10.0.0.0/24` en 4 subredes iguales (`/26`). Documenta dirección de red, primer host, último host y broadcast de cada subred.

---

## Evidencia de entrega

Registra en el **Buzón de Entregas del Nivel 1**:
- Tu archivo `respuestas-practicas-1-1.md` con capturas o salidas de consola.
- Los scripts, configuraciones o notebooks generados en `recursos/`.
