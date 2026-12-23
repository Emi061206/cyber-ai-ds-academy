---
title: "Ejercicios Teóricos 0.1: Fundamentos de Hardware"
description: "Cuestionario conceptual, análisis de escenarios y verificación teórica sobre CPU, RAM, almacenamiento y ciberseguridad (DFIR/DoS)."
phase: 1
level: 0
lesson: 1
difficulty: "beginner"
estimatedTime: "40 minutos"
type: "exercise"
status: "available"
objectives:
  - "Explicar con precisión el papel de la ALU, la Unidad de Control, los registros y la caché."
  - "Diferenciar memoria volátil y no volátil con ejemplos técnicos."
  - "Relacionar el hardware con el análisis forense (DFIR) y ataques de denegación de servicio (DoS)."
prerequisites:
  - "Lección 0.1: Fundamentos de Hardware"
resources: []
---

# Ejercicios Teóricos 0.1: Fundamentos de Hardware

> **Peso en el Nivel 0:** Forma parte del bloque de **Evaluaciones teóricas (20%)** y **Ejercicios (20%)**.  
> **Cómo entregar:** Crea una copia o archivo de respuestas en `fase-1-fundamentos/nivel-0-informatica/ejercicios/respuestas-teoricas-0-1.md` y regístralo en el panel de **Entregas y Progreso** del Nivel 0.

---

## Parte A — Preguntas de comprensión directa

Responde con tus propias palabras (sin copiar textualmente la lección):

1. ¿Qué diferencia existe entre la **ALU (Unidad Aritmético-Lógica)** y la **CU (Unidad de Control)** dentro de una CPU?
2. ¿Por qué existe memoria caché (`L1`, `L2`, `L3`) si la computadora ya tiene memoria RAM?
3. Ordena de **mayor a menor velocidad** los siguientes componentes y especifica si cada uno es **volátil** o **no volátil**:
   - SSD NVMe
   - Registros de CPU
   - HDD mecánico
   - Memoria RAM (DRAM)
   - Caché L1
4. ¿Por qué un SSD NVMe es considerablemente más rápido que un HDD tradicional? Menciona al menos dos razones físicas o técnicas.
5. ¿Qué problema intenta resolver la tecnología **ReRAM** y cuál es su principal limitación actual frente a la DRAM?

---

## Parte B — Selección múltiple y justificación

Elige la opción correcta y **justifica en 1 o 2 líneas** por qué las demás son incorrectas:

6. **Un servidor muestra uso de RAM al 99% y actividad constante en disco. ¿Qué está ocurriendo?**
   - a) La CPU dejó de usar la ALU.
   - b) El sistema operativo está recurriendo a memoria virtual (*swap* / archivo de paginación) en disco.
   - c) El SSD se convirtió en memoria volátil.
   - d) La caché L1 se llenó de archivos PDF.

7. **En una respuesta a incidentes (DFIR), se sospecha que un equipo Windows 11 tiene un proceso malicioso ejecutándose en memoria. ¿Qué acción debes realizar PRIMERO?**
   - a) Apagar el equipo inmediatamente desconectando el cable de corriente.
   - b) Reiniciar en modo seguro.
   - c) Realizar un volcado de memoria RAM (*RAM dump*) antes de apagar o reiniciar.
   - d) Formatear el disco duro.

8. **¿Qué principio de la tríada CIA se ve afectado directamente por un ataque DoS que satura el 100% de la CPU y la RAM?**
   - a) Confidencialidad.
   - b) Integridad.
   - c) Disponibilidad.
   - d) No repudio.

---

## Parte C — Casos de análisis técnico

9. **Caso de arquitectura:** Estás recomendando un equipo para ejecutar máquinas virtuales de laboratorio (Ubuntu + Kali aislado) y entrenar modelos básicos de Machine Learning. Tienes presupuesto limitado y debes elegir entre:
   - **Opción 1:** 8 GB de RAM + HDD de 2 TB.
   - **Opción 2:** 16 GB de RAM + SSD NVMe de 512 GB.
   
   ¿Cuál eliges y por qué? Argumenta desde la jerarquía de memoria y los cuellos de botella.

10. **Caso forense:** Un usuario reporta que su equipo se congeló tras abrir un archivo sospechoso y decidió reiniciarlo "para que volviera a funcionar". Explica qué evidencia técnica se perdió al reiniciar y qué evidencia aún podría recuperarse del almacenamiento no volátil.

---

## Rúbrica de autoevaluación (sobre 100 puntos)

| Criterio | Puntos |
| :--- | :--- |
| Parte A (5 preguntas explicadas con rigor técnico propio) | 40 pts |
| Parte B (3 selecciones correctas con justificación sólida) | 30 pts |
| Parte C (2 casos analizados con criterio de ingeniería y seguridad) | 30 pts |
| **Mínimo esperado para dominar el tema** | **80 / 100** |
