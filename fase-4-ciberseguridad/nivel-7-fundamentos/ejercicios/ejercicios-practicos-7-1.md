---
title: "Ejercicios Prácticos 7.1: Fundamentos de Ciberseguridad"
description: "Actividades prácticas locales y reproducibles para aplicar los temas del Nivel 7."
phase: 4
level: 7
lesson: 1
difficulty: "intermediate"
estimatedTime: "60 minutos"
type: "exercise"
status: "available"
objectives:
  - "Aplicar en un entorno local controlado los comandos, herramientas o código del Nivel 7."
  - "Generar evidencias verificables y versionarlas en Git."
prerequisites:
  - "Lección 7.1: Tríada CIA, Amenazas, Riesgos, Criptografía y Control de Acceso"
  - "Ejercicios Teóricos 7.1: Fundamentos de Ciberseguridad"
resources: []
---

# Ejercicios Prácticos 7.1: Fundamentos de Ciberseguridad

> **Entorno autorizado:** Realiza todas las prácticas exclusivamente en tu equipo local, WSL2, máquinas virtuales propias, contenedores Docker o datos sintéticos.  
> **Dónde guardar evidencias:** `fase-4-ciberseguridad/nivel-7-fundamentos/recursos/`

---

## Ejercicio 1 — Verificador de integridad SHA-256

Usa `Get-FileHash` en PowerShell y un script Python para comparar hashes SHA-256 de un archivo de prueba antes y después de modificar un solo carácter.

---

## Ejercicio 2 — Matriz de riesgos de un entorno local

Elabora una tabla de 6 riesgos para una estación de estudio/laboratorio indicando probabilidad, impacto y control mitigador.

---

## Ejercicio 3 — Simulación de hashing con sal en Python

Escribe un script usando `hashlib.scrypt` + `os.urandom(16)` demostrando que la misma contraseña genera dos hashes distintos con sales diferentes.

---

## Evidencia de entrega

Registra en el **Buzón de Entregas del Nivel 7**:
- Tu archivo `respuestas-practicas-7-1.md` con capturas o salidas de consola.
- Los scripts, configuraciones o notebooks generados en `recursos/`.
