---
title: "Ejercicios Prácticos 14.1: Redes Neuronales desde Cero"
description: "Actividades prácticas locales y reproducibles para aplicar los temas del Nivel 14."
phase: 5
level: 14
lesson: 1
difficulty: "advanced"
estimatedTime: "60 minutos"
type: "exercise"
status: "available"
objectives:
  - "Aplicar en un entorno local controlado los comandos, herramientas o código del Nivel 14."
  - "Generar evidencias verificables y versionarlas en Git."
prerequisites:
  - "Lección 14.1: Perceptrón, Activaciones, Forward Propagation y Backpropagation"
  - "Ejercicios Teóricos 14.1: Redes Neuronales desde Cero"
resources: []
---

# Ejercicios Prácticos 14.1: Redes Neuronales desde Cero

> **Entorno autorizado:** Realiza todas las prácticas exclusivamente en tu equipo local, WSL2, máquinas virtuales propias, contenedores Docker o datos sintéticos.  
> **Dónde guardar evidencias:** `fase-5-inteligencia-artificial/nivel-14-redes-neuronales/recursos/`

---

## Ejercicio 1 — Resolver XOR con una MLP de 2 capas en NumPy

Implementa forward y backward pass en NumPy puro para aprender la tabla de verdad XOR con pérdida cercana a 0.

---

## Ejercicio 2 — Verificación de gradientes (*Gradient Checking*)

Compara tus gradientes analíticos contra diferencias finitas $\frac{L(W+\epsilon)-L(W-\epsilon)}{2\epsilon}$ y comprueba un error relativo $< 10^{-6}$.

---

## Ejercicio 3 — Comparativa de activaciones

Entrena la misma arquitectura con Sigmoide vs ReLU en capa oculta y grafica las curvas de pérdida.

---

## Evidencia de entrega

Registra en el **Buzón de Entregas del Nivel 14**:
- Tu archivo `respuestas-practicas-14-1.md` con capturas o salidas de consola.
- Los scripts, configuraciones o notebooks generados en `recursos/`.
