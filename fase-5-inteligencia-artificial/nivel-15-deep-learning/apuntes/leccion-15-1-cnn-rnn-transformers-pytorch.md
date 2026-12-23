---
title: "Lección 15.1: Redes Profundas: CNN, RNN/LSTM/GRU, Transformers y PyTorch/Keras"
description: "Arquitecturas profundas para visión y lenguaje, mecanismo de atención, bucles de entrenamiento reproducibles en PyTorch y TensorFlow/Keras."
phase: 5
level: 15
lesson: 1
difficulty: "advanced"
estimatedTime: "90 minutos"
type: "lesson"
status: "available"
objectives:
  - "Seleccionar la arquitectura profunda adecuada (CNN para imágenes, RNN/LSTM/GRU o Transformers para secuencias y texto)."
  - "Implementar un ciclo completo de entrenamiento y validación en PyTorch o Keras."
  - "Comprender el mecanismo de auto-atención (*self-attention*) en Transformers."
prerequisites:
  - "Nivel 14: Redes neuronales desde cero"
resources: []
---

# Lección 15.1: Redes Profundas: CNN, RNN/LSTM/GRU, Transformers y PyTorch/Keras

## 1. Contexto y objetivos

El Deep Learning aprende representaciones jerárquicas automáticamente a partir de imágenes, texto, audio y secuencias complejas de eventos.

### Mapa de temas del Nivel 15

- Redes neuronales profundas
- CNN
- RNN
- LSTM
- GRU
- Transformers
- Procesamiento de imágenes
- Procesamiento de texto
- PyTorch
- TensorFlow
- Keras

---

## 2. Fundamentos técnicos clave

- **CNN (Convolucionales):** Filtros espaciales compartidos, *pooling* e invariancia traslacional para visión por computadora.
- **RNN / LSTM / GRU:** Procesan secuencias manteniendo estado oculto; LSTM y GRU introducen compuertas para recordar dependencias largas.
- **Transformers:** Sustituyen la recurrencia por *Self-Attention* (Query, Key, Value), permitiendo paralelismo masivo y modelado de contexto global.

### Tabla de referencia rápida

| Arquitectura | Dominio principal | Fortaleza clave |
| :--- | :--- | :--- |
| **CNN** | Imágenes / señales 2D | Extracción jerárquica de características espaciales |
| **LSTM / GRU** | Series temporales / secuencias | Memoria selectiva de dependencias secuenciales |
| **Transformer** | Texto, código, multimodal | Atención global y entrenamiento paralelizable |

---

## 3. Ejemplos prácticos y comandos / código

```python
import torch
import torch.nn as nn

class SimpleCNN(nn.Module):
    def __init__(self, num_classes: int = 10):
        super().__init__()
        self.net = nn.Sequential(
            nn.Conv2d(1, 16, kernel_size=3, padding=1),
            nn.ReLU(),
            nn.MaxPool2d(2),
            nn.Flatten(),
            nn.Linear(16 * 14 * 14, num_classes),
        )
    def forward(self, x):
        return self.net(x)
```

---

## 4. Enfoque de ingeniería y ciberseguridad

Al cargar pesos preentrenados de internet, evita formatos inseguros (`pickle`) y prefiere `safetensors` o fuentes verificadas para prevenir ejecución arbitraria de código.

---

## 5. Siguiente paso en el Nivel 15

1. Resuelve los **Ejercicios Teóricos 15.1** para validar comprensión conceptual.
2. Ejecuta los **Ejercicios Prácticos 15.1** y guarda tus evidencias en `fase-5-inteligencia-artificial/nivel-15-deep-learning/recursos/`.
3. Completa el **Laboratorio 15.1** y el **Proyecto del Nivel 15**.
4. Registra tus entregas y calificación (mínimo **80/100**) en el panel del Nivel 15.
