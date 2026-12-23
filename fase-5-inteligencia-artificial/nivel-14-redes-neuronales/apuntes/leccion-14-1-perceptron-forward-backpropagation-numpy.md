---
title: "Lección 14.1: Perceptrón, Activaciones, Forward Propagation y Backpropagation"
description: "Construcción matemática y en código (NumPy puro) de una red neuronal desde sus fundamentos: activaciones, pérdida, backpropagation y descenso del gradiente."
phase: 5
level: 14
lesson: 1
difficulty: "advanced"
estimatedTime: "90 minutos"
type: "lesson"
status: "available"
objectives:
  - "Derivar paso a paso forward propagation y backpropagation usando la regla de la cadena."
  - "Comparar funciones de activación (ReLU, Sigmoide, Tanh, Softmax) y funciones de pérdida."
  - "Implementar y entrenar una red neuronal multicapa (MLP) en NumPy sin frameworks."
prerequisites:
  - "Nivel 12: Matemáticas para IA"
  - "Nivel 13: Machine Learning"
resources: []
---

# Lección 14.1: Perceptrón, Activaciones, Forward Propagation y Backpropagation

## 1. Contexto y objetivos

Programar una red neuronal desde cero en NumPy desmitifica por completo el Deep Learning: entenderás exactamente cómo fluyen los tensores y cómo se actualizan los pesos.

### Mapa de temas del Nivel 14

- Neurona artificial
- Perceptrón
- Funciones de activación
- Arquitectura de redes
- Forward propagation
- Función de pérdida
- Backpropagation
- Descenso del gradiente
- Implementación matemática
- Construcción de una red neuronal básica

---

## 2. Fundamentos técnicos clave

- **Neurona artificial:** $z = W x + b$, seguida de una activación no lineal $a = \sigma(z)$.
- **Por qué no linealidad:** Sin funciones de activación no lineales (ReLU, Tanh, Sigmoide), apilar capas colapsa en una única transformación lineal y no puede resolver problemas como XOR.
- **Backpropagation:** Aplica la regla de la cadena desde la pérdida $L$ hacia atrás para calcular $\frac{\partial L}{\partial W}$ y $\frac{\partial L}{\partial b}$ de cada capa.

### Tabla de referencia rápida

| Activación | Rango | Uso típico |
| :--- | :--- | :--- |
| **ReLU** | $[0, \infty)$ | Capas ocultas (rápida, mitiga gradiente desvanecido) |
| **Sigmoide** | $(0, 1)$ | Salida de clasificación binaria |
| **Tanh** | $(-1, 1)$ | Capas ocultas centradas en cero |
| **Softmax** | $(0, 1)$, suma 1 | Salida de clasificación multiclase |

---

## 3. Ejemplos prácticos y comandos / código

```python
import numpy as np

def relu(z): return np.maximum(0, z)
def relu_deriv(z): return (z > 0).astype(float)
def sigmoid(z): return 1 / (1 + np.exp(-np.clip(z, -500, 500)))
```

---

## 4. Enfoque de ingeniería y ciberseguridad

Comprender gradientes y fronteras de decisión te prepara para entender robustez frente a ejemplos adversarios y límites de confianza de los modelos.

---

## 5. Siguiente paso en el Nivel 14

1. Resuelve los **Ejercicios Teóricos 14.1** para validar comprensión conceptual.
2. Ejecuta los **Ejercicios Prácticos 14.1** y guarda tus evidencias en `fase-5-inteligencia-artificial/nivel-14-redes-neuronales/recursos/`.
3. Completa el **Laboratorio 14.1** y el **Proyecto del Nivel 14**.
4. Registra tus entregas y calificación (mínimo **80/100**) en el panel del Nivel 14.
