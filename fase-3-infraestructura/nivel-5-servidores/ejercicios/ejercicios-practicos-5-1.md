---
title: "Ejercicios Prácticos 5.1: Servidores y Docker"
description: "Actividades prácticas locales y reproducibles para aplicar los temas del Nivel 5."
phase: 3
level: 5
lesson: 1
difficulty: "intermediate"
estimatedTime: "60 minutos"
type: "exercise"
status: "available"
objectives:
  - "Aplicar en un entorno local controlado los comandos, herramientas o código del Nivel 5."
  - "Generar evidencias verificables y versionarlas en Git."
prerequisites:
  - "Lección 5.1: Administración de Servidores, SSH, Virtualización y Docker"
  - "Ejercicios Teóricos 5.1: Servidores y Docker"
resources: []
---

# Ejercicios Prácticos 5.1: Servidores y Docker

> **Entorno autorizado:** Realiza todas las prácticas exclusivamente en tu equipo local, WSL2, máquinas virtuales propias, contenedores Docker o datos sintéticos.  
> **Dónde guardar evidencias:** `fase-3-infraestructura/nivel-5-servidores/recursos/`

---

## Ejercicio 1 — Generación de llaves SSH locales

Genera un par de llaves Ed25519 de práctica en tu entorno WSL2/Linux (`ssh-keygen -t ed25519`) y explica qué archivo es público y cuál jamás debe compartirse.

---

## Ejercicio 2 — Contenerización con usuario no-root

Escribe un `Dockerfile` multi-etapa para un pequeño servicio Python o Node que corra como usuario sin privilegios.

---

## Ejercicio 3 — Simulación de respaldo y restauración

Realiza un respaldo (`pg_dump`) de una base de prueba en Docker, bórrala y restaura el respaldo verificando integridad.

---

## Evidencia de entrega

Registra en el **Buzón de Entregas del Nivel 5**:
- Tu archivo `respuestas-practicas-5-1.md` con capturas o salidas de consola.
- Los scripts, configuraciones o notebooks generados en `recursos/`.
