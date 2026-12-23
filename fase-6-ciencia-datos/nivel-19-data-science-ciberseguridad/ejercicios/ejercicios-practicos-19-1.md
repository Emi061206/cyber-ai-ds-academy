---
title: "Ejercicios Prácticos 19.1: DS Aplicada a Ciberseguridad"
description: "Actividades prácticas locales y reproducibles para aplicar los temas del Nivel 19."
phase: 6
level: 19
lesson: 1
difficulty: "advanced"
estimatedTime: "60 minutos"
type: "exercise"
status: "available"
objectives:
  - "Aplicar en un entorno local controlado los comandos, herramientas o código del Nivel 19."
  - "Generar evidencias verificables y versionarlas en Git."
prerequisites:
  - "Lección 19.1: Análisis de Logs, Detección de Anomalías y ML Defensivo"
  - "Ejercicios Teóricos 19.1: DS Aplicada a Ciberseguridad"
resources: []
---

# Ejercicios Prácticos 19.1: DS Aplicada a Ciberseguridad

> **Entorno autorizado:** Realiza todas las prácticas exclusivamente en tu equipo local, WSL2, máquinas virtuales propias, contenedores Docker o datos sintéticos.  
> **Dónde guardar evidencias:** `fase-6-ciencia-datos/nivel-19-data-science-ciberseguridad/recursos/`

---

## Ejercicio 1 — Generador de logs sintéticos de red

Crea un script Python que genere 2 000 registros sintéticos normales y 40 eventos anómalos etiquetados para evaluación.

---

## Ejercicio 2 — Detector con Isolation Forest

Entrena `IsolationForest` sobre las *features* agregadas por ventana de tiempo y mide Precision, Recall y F1 contra tus etiquetas sintéticas.

---

## Ejercicio 3 — Visualización de incidentes

Grafica la serie temporal de tráfico destacando en rojo las ventanas marcadas como anómalas.

---

## Evidencia de entrega

Registra en el **Buzón de Entregas del Nivel 19**:
- Tu archivo `respuestas-practicas-19-1.md` con capturas o salidas de consola.
- Los scripts, configuraciones o notebooks generados en `recursos/`.
