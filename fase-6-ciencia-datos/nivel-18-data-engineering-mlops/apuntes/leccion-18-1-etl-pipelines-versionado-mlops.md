---
title: "Lección 18.1: Pipelines ETL/ELT, Versionamiento de Datos/Modelos, Docker y MLOps"
description: "Diseño de pipelines ETL/ELT idempotentes, validación de esquemas, versionamiento de datasets y modelos, contenerización con Docker, CI/CD y monitoreo de deriva."
phase: 6
level: 18
lesson: 1
difficulty: "advanced"
estimatedTime: "90 minutos"
type: "lesson"
status: "available"
objectives:
  - "Diseñar pipelines ETL/ELT modulares, idempotentes y observables."
  - "Versionar código, datos y artefactos de modelos para reproducibilidad total."
  - "Monitorear *data drift* y degradación de modelos en operación."
prerequisites:
  - "Nivel 5: Servidores"
  - "Nivel 6: Despliegue"
  - "Nivel 16: Optimización IA"
  - "Nivel 17: Ciencia de datos"
resources: []
---

# Lección 18.1: Pipelines ETL/ELT, Versionamiento de Datos/Modelos, Docker y MLOps

## 1. Contexto y objetivos

MLOps y Data Engineering convierten prototipos de notebooks en sistemas de datos e IA confiables, repetibles, automatizados y monitoreados en el tiempo.

### Mapa de temas del Nivel 18

- ETL y ELT
- Pipelines
- Bases de datos
- Almacenamiento
- APIs
- Automatización
- Versionamiento de datos
- Versionamiento de modelos
- Docker
- CI/CD
- Monitoreo de modelos
- MLOps

---

## 2. Fundamentos técnicos clave

- **ETL vs ELT:** ETL transforma antes de cargar al almacén destino; ELT carga datos crudos y transforma dentro de la base de datos/warehouse.
- **Idempotencia:** Ejecutar el mismo pipeline dos veces sobre el mismo lote debe producir exactamente el mismo resultado sin duplicar registros.
- **Deriva (*Drift*):** *Data drift* (cambia la distribución de entrada $P(X)$) y *Concept drift* (cambia la relación $P(Y|X)$), causas principales de degradación silenciosa en producción.

### Tabla de referencia rápida

| Pilar MLOps | Herramienta / Práctica |
| :--- | :--- |
| Versionado de código | Git + GitHub |
| Versionado de experimentos y modelos | MLflow / DVC |
| Empaquetado reproducible | Docker |
| Automatización y pruebas | CI/CD + validación de datos |

---

## 3. Ejemplos prácticos y comandos / código

```python
# Ejemplo de validación de contrato de datos antes de cargar
def validar_lote(registros: list[dict]) -> None:
    for idx, r in enumerate(registros):
        if not {"timestamp", "origen", "valor"}.issubset(r.keys()):
            raise ValueError(f"Fila {idx} incumple el contrato de esquema")
```

---

## 4. Enfoque de ingeniería y ciberseguridad

Asegura credenciales de bases de datos fuera del código, valida contratos de datos para frenar datos corruptos y audita qué versión exacta de datos entrenó cada modelo.

---

## 5. Siguiente paso en el Nivel 18

1. Resuelve los **Ejercicios Teóricos 18.1** para validar comprensión conceptual.
2. Ejecuta los **Ejercicios Prácticos 18.1** y guarda tus evidencias en `fase-6-ciencia-datos/nivel-18-data-engineering-mlops/recursos/`.
3. Completa el **Laboratorio 18.1** y el **Proyecto del Nivel 18**.
4. Registra tus entregas y calificación (mínimo **80/100**) en el panel del Nivel 18.
