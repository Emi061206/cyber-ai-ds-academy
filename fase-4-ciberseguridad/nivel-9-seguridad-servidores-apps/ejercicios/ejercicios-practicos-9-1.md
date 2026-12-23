---
title: "Ejercicios Prácticos 9.1: Hardening de Servidores y Datos"
description: "Actividades prácticas locales y reproducibles para aplicar los temas del Nivel 9."
phase: 4
level: 9
lesson: 1
difficulty: "intermediate"
estimatedTime: "60 minutos"
type: "exercise"
status: "available"
objectives:
  - "Aplicar en un entorno local controlado los comandos, herramientas o código del Nivel 9."
  - "Generar evidencias verificables y versionarlas en Git."
prerequisites:
  - "Lección 9.1: Hardening de Servidores, Protección de APIs, Bases de Datos y Secretos"
  - "Ejercicios Teóricos 9.1: Hardening de Servidores y Datos"
resources: []
---

# Ejercicios Prácticos 9.1: Hardening de Servidores y Datos

> **Entorno autorizado:** Realiza todas las prácticas exclusivamente en tu equipo local, WSL2, máquinas virtuales propias, contenedores Docker o datos sintéticos.  
> **Dónde guardar evidencias:** `fase-4-ciberseguridad/nivel-9-seguridad-servidores-apps/recursos/`

---

## Ejercicio 1 — Checklist de hardening de SSH y firewall

Redacta un archivo `sshd_config` endurecido para un servidor Linux de laboratorio comentando cada directiva de seguridad.

---

## Ejercicio 2 — Escaneo estático SAST sobre código propio

Ejecuta `bandit -r .` (o revisión manual estructurada) sobre un script Python propio del Nivel 3/4 y corrige cualquier hallazgo.

---

## Ejercicio 3 — Diseño de roles PostgreSQL

Escribe un script SQL que separe roles de administrador, aplicación (solo CRUD necesario) y auditoría (solo lectura).

---

## Evidencia de entrega

Registra en el **Buzón de Entregas del Nivel 9**:
- Tu archivo `respuestas-practicas-9-1.md` con capturas o salidas de consola.
- Los scripts, configuraciones o notebooks generados en `recursos/`.
