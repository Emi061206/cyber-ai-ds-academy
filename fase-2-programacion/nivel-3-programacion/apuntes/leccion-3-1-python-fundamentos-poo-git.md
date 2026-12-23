---
title: "Lección 3.1: Algoritmos, Python desde Cero, POO y Automatización"
description: "Pensamiento algorítmico, estructuras de datos, funciones, programación orientada a objetos, manejo de errores y automatización con Python y Git."
phase: 2
level: 3
lesson: 1
difficulty: "beginner"
estimatedTime: "75 minutos"
type: "lesson"
status: "available"
objectives:
  - "Traducir problemas reales en algoritmos estructurados y funciones limpias en Python."
  - "Elegir estructuras de datos adecuadas (listas, diccionarios, conjuntos, tuplas)."
  - "Aplicar Programación Orientada a Objetos, manejo de excepciones y versionado con Git."
prerequisites:
  - "Nivel 2: Sistemas operativos"
resources: []
---

# Lección 3.1: Algoritmos, Python desde Cero, POO y Automatización

## 1. Contexto y objetivos

Python es el idioma común de toda la academia: lo usarás para automatizar administración de sistemas, escribir scripts defensivos, limpiar datasets y entrenar redes neuronales.

### Mapa de temas del Nivel 3

- Algoritmos
- Lógica de programación
- Python desde cero
- Variables y tipos de datos
- Condicionales
- Ciclos
- Funciones
- Estructuras de datos
- Programación orientada a objetos
- Manejo de errores
- Automatización
- Git y GitHub

---

## 2. Fundamentos técnicos clave

- **Estructuras de datos:** `list` (ordenada y mutable), `tuple` (inmutable), `dict` (clave-valor O(1) promedio), `set` (elementos únicos).
- **Funciones y modularidad:** Divide la lógica en funciones pequeñas con *type hints* y docstrings.
- **POO:** Clases, atributos, métodos, encapsulación y composición.
- **Manejo de errores:** Bloques `try / except / finally` capturando excepciones específicas (nunca `except:` vacío).

### Tabla de referencia rápida

| Estructura | Sintaxis | Uso ideal |
| :--- | :--- | :--- |
| Lista | `[1, 2, 3]` | Secuencias ordenadas modificables |
| Diccionario | `{"ip": "10.0.0.1"}` | Búsqueda rápida por clave |
| Conjunto | `{"http", "ssh"}` | Eliminar duplicados y pertenencia |
| Tupla | `(80, "tcp")` | Registros inmutables |

---

## 3. Ejemplos prácticos y comandos / código

```python
from dataclasses import dataclass

@dataclass
class RegistroAcceso:
    ip: str
    codigo_http: int

    def es_error(self) -> bool:
        return self.codigo_http >= 400

eventos = [RegistroAcceso("10.0.0.5", 200), RegistroAcceso("10.0.0.9", 403)]
errores = [e for e in eventos if e.es_error()]
print(f"Eventos con error: {len(errores)}")
```

---

## 4. Enfoque de ingeniería y ciberseguridad

Validar entradas, manejar excepciones correctamente y usar entornos virtuales (`venv`) evita fallos silenciosos, dependencias contaminadas y comportamientos inseguros en scripts de automatización.

---

## 5. Siguiente paso en el Nivel 3

1. Resuelve los **Ejercicios Teóricos 3.1** para validar comprensión conceptual.
2. Ejecuta los **Ejercicios Prácticos 3.1** y guarda tus evidencias en `fase-2-programacion/nivel-3-programacion/recursos/`.
3. Completa el **Laboratorio 3.1** y el **Proyecto del Nivel 3**.
4. Registra tus entregas y calificación (mínimo **80/100**) en el panel del Nivel 3.
