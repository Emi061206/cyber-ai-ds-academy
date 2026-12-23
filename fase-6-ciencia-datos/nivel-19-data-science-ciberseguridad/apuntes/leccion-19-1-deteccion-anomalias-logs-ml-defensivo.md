---
title: "Lección 19.1: Análisis de Logs, Detección de Anomalías y ML Defensivo"
description: "Ingeniería de características sobre logs y tráfico sintético, Isolation Forest, detección de fraude/anomalías, sistemas de alerta y control de falsos positivos."
phase: 6
level: 19
lesson: 1
difficulty: "advanced"
estimatedTime: "90 minutos"
type: "lesson"
status: "available"
objectives:
  - "Transformar logs de red y autenticación en variables numéricas útiles para modelos defensivos."
  - "Entrenar detectores de anomalías (Isolation Forest / clasificadores) sobre datasets sintéticos."
  - "Calibrar umbrales de alerta optimizando el balance entre falsos positivos y falsos negativos."
prerequisites:
  - "Nivel 11: Seguridad defensiva"
  - "Nivel 17: Ciencia de datos"
  - "Nivel 18: Data Engineering & MLOps"
resources: []
---

# Lección 19.1: Análisis de Logs, Detección de Anomalías y ML Defensivo

## 1. Contexto y objetivos

Aquí convergen los dos grandes pilares de la academia: aplicar ciencia de datos y Machine Learning para detectar comportamientos inusuales, anomalías y fraudes a escala.

### Mapa de temas del Nivel 19

- Análisis de logs
- Detección de anomalías
- Clasificación de eventos
- Análisis de tráfico
- Identificación de comportamientos inusuales
- Machine Learning aplicado a seguridad
- Detección de fraude
- Sistemas de alerta
- Evaluación de falsos positivos y falsos negativos
- Visualización de incidentes

---

## 2. Fundamentos técnicos clave

- **Feature Engineering en seguridad:** Ventanas temporales (peticiones por minuto por IP), tasa de errores 4xx/5xx, entropía de rutas/subdominios, horario inusual y volumen de bytes.
- **Detección no supervisada:** Cuando no hay etiquetas de todos los ataques posibles, algoritmos como *Isolation Forest* o *Autoencoders* detectan desviaciones respecto al comportamiento normal.
- **Fatiga de alertas:** Demasiados falsos positivos vuelven inútil un SOC; demasiados falsos negativos dejan pasar incidentes críticos. Ajustar umbrales y explicar cada alerta es obligatorio.

### Tabla de referencia rápida

| Feature de seguridad | Señal defensiva que captura |
| :--- | :--- |
| Peticiones/min por IP | Ráfagas anómalas o automatización agresiva |
| Ratio de códigos 401/403/404 | Intentos repetidos de acceso no autorizado |
| Hora del evento (seno/coseno) | Accesos fuera de patrón habitual |
| Bytes transferidos | Posible exfiltración o descarga atípica |

---

## 3. Ejemplos prácticos y comandos / código

```python
import numpy as np
from sklearn.ensemble import IsolationForest

# Datos sintéticos: [peticiones_min, tasa_error_4xx]
normal = np.random.normal(loc=[20, 0.02], scale=[5, 0.01], size=(200, 2))
anomalo = np.array([[180, 0.75], [210, 0.82]])
X = np.vstack([normal, anomalo])

clf = IsolationForest(contamination=0.02, random_state=42)
pred = clf.fit_predict(X)  # -1 = anomalía, 1 = normal
print("Anomalías detectadas:", int((pred == -1).sum()))
```

---

## 4. Enfoque de ingeniería y ciberseguridad

Los modelos defensivos complementan —no reemplazan— reglas deterministas y criterio humano. Trabaja siempre con logs propios o sintéticos y valida falsos positivos antes de automatizar bloqueos.

---

## 5. Siguiente paso en el Nivel 19

1. Resuelve los **Ejercicios Teóricos 19.1** para validar comprensión conceptual.
2. Ejecuta los **Ejercicios Prácticos 19.1** y guarda tus evidencias en `fase-6-ciencia-datos/nivel-19-data-science-ciberseguridad/recursos/`.
3. Completa el **Laboratorio 19.1** y el **Proyecto del Nivel 19**.
4. Registra tus entregas y calificación (mínimo **80/100**) en el panel del Nivel 19.
