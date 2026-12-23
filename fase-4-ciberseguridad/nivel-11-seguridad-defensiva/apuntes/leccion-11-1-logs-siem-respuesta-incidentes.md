---
title: "Lección 11.1: Monitoreo, Logs, SIEM, Respuesta a Incidentes y Análisis Forense"
description: "Recolección y correlación de logs, arquitectura SIEM, detección de anomalías, preservación de evidencia digital y ciclo de respuesta a incidentes."
phase: 4
level: 11
lesson: 1
difficulty: "advanced"
estimatedTime: "75 minutos"
type: "lesson"
status: "available"
objectives:
  - "Interpretar logs estructurados de sistemas, servidores web y autenticación para detectar incidentes."
  - "Comprender cómo un SIEM ingiere, normaliza y correlaciona alertas."
  - "Aplicar el ciclo de respuesta a incidentes (NIST) y preservación de evidencia forense."
prerequisites:
  - "Nivel 9: Seguridad de servidores y datos"
resources: []
---

# Lección 11.1: Monitoreo, Logs, SIEM, Respuesta a Incidentes y Análisis Forense

## 1. Contexto y objetivos

Ningún sistema es 100% impenetrable: la resiliencia real depende de detectar rápido comportamientos anómalos, preservar evidencia íntegra y ejecutar una respuesta ordenada.

### Mapa de temas del Nivel 11

- Monitoreo
- Logs
- SIEM
- Detección de anomalías
- Análisis de incidentes
- Preservación de evidencia
- Respuesta a incidentes
- Recuperación
- Seguridad preventiva

---

## 2. Fundamentos técnicos clave

- **Ciclo de Respuesta a Incidentes (NIST):** Preparación -> Detección y Análisis -> Contención, Erradicación y Recuperación -> Actividad Post-Incidente (Lecciones aprendidas).
- **SIEM:** Centraliza logs de múltiples fuentes, normaliza campos (timestamp, IP, usuario, evento) y dispara alertas mediante reglas de correlación.
- **Preservación forense (Orden de volatilidad):** Capturar primero lo más volátil (RAM, conexiones activas, procesos) antes que disco, siempre calculando hashes SHA-256 para mantener cadena de custodia.

### Tabla de referencia rápida

| Fase NIST | Objetivo principal | Ejemplo práctico |
| :--- | :--- | :--- |
| Preparación | Estar listo antes del incidente | Playbooks, respaldos, SIEM activo |
| Detección y análisis | Confirmar y dimensionar evento | Correlación de fallos SSH / alertas |
| Contención y erradicación | Frenar daño y eliminar causa raíz | Aislar VM, rotar credenciales, parchar |
| Recuperación y lecciones | Volver a operar y fortalecer | Restaurar respaldo limpio + reporte |

---

## 3. Ejemplos prácticos y comandos / código

```python
# Regla simple de correlación defensiva sobre logs sintéticos
from collections import Counter

intentos_fallidos = ["10.0.0.15", "10.0.0.15", "10.0.0.15", "10.0.0.15", "10.0.0.15", "10.0.0.2"]
conteo = Counter(intentos_fallidos)
alertas = {ip: n for ip, n in conteo.items() if n >= 5}
print("Alertas por fuerza bruta simulada:", alertas)
```

---

## 4. Enfoque de ingeniería y ciberseguridad

La diferencia entre ruido y defensa efectiva está en escribir reglas de correlación precisas, reducir falsos positivos y conservar logs inmutables con relojes sincronizados (NTP/UTC).

---

## 5. Siguiente paso en el Nivel 11

1. Resuelve los **Ejercicios Teóricos 11.1** para validar comprensión conceptual.
2. Ejecuta los **Ejercicios Prácticos 11.1** y guarda tus evidencias en `fase-4-ciberseguridad/nivel-11-seguridad-defensiva/recursos/`.
3. Completa el **Laboratorio 11.1** y el **Proyecto del Nivel 11**.
4. Registra tus entregas y calificación (mínimo **80/100**) en el panel del Nivel 11.
