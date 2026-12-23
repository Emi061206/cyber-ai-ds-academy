---
title: "Lección 17.1: Análisis Exploratorio (EDA), Limpieza de Datos, Pandas y Visualización"
description: "Ciclo de ciencia de datos, estadística descriptiva, manejo de nulos y duplicados, ingeniería de variables con Pandas/NumPy y comunicación visual con Matplotlib."
phase: 6
level: 17
lesson: 1
difficulty: "intermediate"
estimatedTime: "75 minutos"
type: "lesson"
status: "available"
objectives:
  - "Auditar calidad de datos (nulos, duplicados, tipos incorrectos y valores atípicos) con Pandas."
  - "Transformar y resumir datasets con agrupaciones, tablas dinámicas y funciones vectorizadas."
  - "Crear visualizaciones claras y honestas que comuniquen hallazgos técnicos."
prerequisites:
  - "Nivel 12: Matemáticas para IA"
  - "Nivel 13: Machine Learning"
resources: []
---

# Lección 17.1: Análisis Exploratorio (EDA), Limpieza de Datos, Pandas y Visualización

## 1. Contexto y objetivos

Un modelo solo es tan bueno como los datos que lo alimentan. El Análisis Exploratorio de Datos (EDA) te permite descubrir errores, sesgos y patrones reales antes de modelar.

### Mapa de temas del Nivel 17

- Fundamentos de ciencia de datos
- Estadística descriptiva
- Análisis exploratorio
- Limpieza de datos
- Transformación
- Visualización
- Pandas
- NumPy
- Matplotlib
- Modelado predictivo
- Interpretación de resultados
- Comunicación de hallazgos

---

## 2. Fundamentos técnicos clave

- **Calidad de datos:** Inspeccionar `df.info()`, `df.isna().sum()`, `df.duplicated().sum()` y `df.describe()`.
- **Limpieza responsable:** Documentar siempre si imputas valores faltantes (media/mediana/categoría) o eliminas filas, y por qué.
- **Visualización efectiva:** Histogramas para distribuciones, boxplots para *outliers*, dispersión (*scatter*) para correlaciones y series temporales para tendencias, siempre con título, ejes y unidades claros.

### Tabla de referencia rápida

| Tarea en Pandas | Operación recomendada |
| :--- | :--- |
| Detectar nulos | `df.isna().sum()` |
| Agrupar y agregar | `df.groupby("col").agg(...)` |
| Filtrar condiciones | `df.loc[(df["a"] > 0) & (df["b"] == "x")]` |
| Exportar limpio | `df.to_parquet()` / `df.to_csv(index=False)` |

---

## 3. Ejemplos prácticos y comandos / código

```python
import pandas as pd

df = pd.DataFrame({"categoria": ["A", "A", "B"], "latencia_ms": [12.0, None, 45.0]})
df["latencia_ms"] = df["latencia_ms"].fillna(df["latencia_ms"].median())
print(df.groupby("categoria")["latencia_ms"].agg(["count", "mean", "max"]))
```

---

## 4. Enfoque de ingeniería y ciberseguridad

Nunca uses datasets con información personal identificable (PII) sin anonimizar. Trabaja con datos sintéticos o públicos limpios y valida esquemas para evitar datos envenenados.

---

## 5. Siguiente paso en el Nivel 17

1. Resuelve los **Ejercicios Teóricos 17.1** para validar comprensión conceptual.
2. Ejecuta los **Ejercicios Prácticos 17.1** y guarda tus evidencias en `fase-6-ciencia-datos/nivel-17-ciencia-datos/recursos/`.
3. Completa el **Laboratorio 17.1** y el **Proyecto del Nivel 17**.
4. Registra tus entregas y calificación (mínimo **80/100**) en el panel del Nivel 17.
