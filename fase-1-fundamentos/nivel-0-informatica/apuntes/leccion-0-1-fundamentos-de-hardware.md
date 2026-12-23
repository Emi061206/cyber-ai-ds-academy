---
title: "Lección 0.1: Fundamentos de Hardware"
description: "Resumen de componentes principales (CPU, RAM, SSD/HDD), memoria volátil vs. no volátil, casos prácticos y enfoque de ciberseguridad."
phase: 1
level: 0
lesson: 1
difficulty: "beginner"
estimatedTime: "60 minutos"
type: "lesson"
status: "available"
objectives:
  - "Diferenciar el rol de la CPU, la memoria RAM y el almacenamiento SSD/HDD."
  - "Distinguir entre memoria volátil y no volátil y su impacto práctico."
  - "Comprender la relevancia forense (DFIR) y de disponibilidad (DoS) del hardware."
prerequisites: []
resources: []
---

# Lección 0.1: Fundamentos de Hardware

## 1. Resumen de componentes principales

Todo sistema informático moderno se apoya en la interacción constante entre el procesamiento, la memoria temporal y el almacenamiento permanente:

* **CPU (Unidad Central de Procesamiento):** Es el "cerebro" del equipo. Ejecuta las instrucciones de los programas mediante dos subunidades clave: la **Unidad Aritmético-Lógica (ALU)**, que realiza cálculos matemáticos y operaciones lógicas, y la **Unidad de Control (CU)**, que coordina el flujo de datos e instrucciones entre todos los componentes. Además, cuenta con **registros** y **memoria caché (L1, L2, L3)** ultrarrápidos para evitar cuellos de botella.
* **RAM (Memoria de Acceso Aleatorio):** Es la memoria de trabajo ultrarrápida y **volátil** del sistema. Cuando abres un programa o archivo, sus datos se copian desde el disco hacia la RAM para que la CPU pueda acceder a ellos al instante. Su contenido se borra por completo al apagar o reiniciar el equipo.
* **Almacenamiento (SSD / HDD):** Conserva el sistema operativo, las aplicaciones y tus archivos de forma **permanente** (no volátil).
  * **HDD (Disco Duro Mecánico):** Usa platos magnéticos giratorios y un cabezal de lectura/escritura. Velocidades típicas: \~80–160 MB/s.
  * **SSD (Unidad de Estado Sólido):** Usa chips de memoria flash sin partes móviles. Velocidades típicas: \~500 MB/s (SATA) hasta 3 500–7 000+ MB/s (NVMe PCIe).

### Comparativa rápida

| Componente | Función principal | Volatilidad | Velocidad relativa |
| :--- | :--- | :--- | :--- |
| **CPU (Registros / Caché)** | Procesamiento inmediato de instrucciones | Volátil | Máxima (nanosegundos) |
| **RAM (DRAM)** | Espacio de trabajo para programas activos | Volátil | Muy alta |
| **SSD (NVMe / SATA)** | Almacenamiento permanente rápido | No volátil | Media-Alta (500–7 000 MB/s) |
| **HDD** | Almacenamiento permanente masivo | No volátil | Baja (80–160 MB/s) |

---

## 2. Tipos de memoria: Volátil vs. No Volátil

* **Memoria volátil (RAM / DRAM):** Requiere suministro eléctrico continuo para "refrescar" las cargas eléctricas de sus celdas y mantener el contenido. Al cortarse la electricidad, los datos se pierden de forma irreversible en cuestión de segundos.
* **Memoria no volátil (HDD, SSD, USB):** Conserva la información sin necesidad de energía eléctrica, razón por la cual los archivos guardados sobreviven a un apagón o reinicio.
* **Nueva tecnología (ReRAM — Memoria de Acceso Aleatorio Resistiva):** Utiliza materiales que cambian su resistencia eléctrica según el voltaje aplicado, permitiendo retener datos sin alimentación eléctrica. Aunque promete combinar velocidad y persistencia, todavía es más lenta en escritura que la DRAM convencional.

---

## 3. Análisis de casos prácticos (Preguntas y Respuestas)

1. **Caso 1 — 30 pestañas abiertas y equipo lento:**

   * **Pregunta:** ¿Qué componente se satura y por qué?
   * **Respuesta:** Se satura la **RAM**. Cada pestaña del navegador carga procesos, scripts e imágenes que exigen espacio en la RAM hasta llenar el "escritorio" de trabajo. Cuando se agota, el sistema operativo recurre al disco (memoria virtual o *swap*), que es mucho más lento, provocando que el equipo se trabe.

2. **Caso 2 — Corte de luz y pérdida de un ensayo no guardado:**

   * **Pregunta:** ¿Por qué ocurre esto según el tipo de memoria?
   * **Respuesta:** Porque el texto que estabas escribiendo residía únicamente en la **RAM** (memoria volátil), la cual necesita energía eléctrica constante para retener datos. Al irse la luz sin haber guardado, la información nunca se escribió en el **almacenamiento no volátil** (SSD/HDD) y se borró al instante.

---

## 4. Enfoque de Ciberseguridad (Por qué importa esto)

* **Análisis Forense (DFIR):** Como la RAM es volátil, si apagas un equipo comprometido pierdes evidencia crítica (procesos maliciosos activos, contraseñas en texto claro, llaves de cifrado y conexiones de red). Por eso, en respuesta a incidentes se realiza primero un volcado de memoria (*RAM dump*).
* **Rendimiento y disponibilidad:** Saturar intencionalmente la RAM o la CPU es la base de muchos ataques de denegación de servicio (DoS) a nivel de recursos.