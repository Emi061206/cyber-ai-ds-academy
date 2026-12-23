---
title: "Laboratorio 0.1: Auditoría Técnica de Hardware y Memoria Local"
description: "Laboratorio práctico guiado para generar un inventario automatizado de hardware, analizar uso de memoria y documentar hallazgos con enfoque defensivo."
phase: 1
level: 0
lesson: 1
difficulty: "beginner"
estimatedTime: "75 minutos"
type: "lab"
status: "available"
objectives:
  - "Automatizar la recolección de inventario de hardware en Windows 11 mediante un script PowerShell seguro."
  - "Analizar el comportamiento de la RAM y el archivo de paginación bajo carga controlada."
  - "Documentar un reporte técnico reproducible y versionarlo en el repositorio."
prerequisites:
  - "Lección 0.1: Fundamentos de Hardware"
  - "Ejercicios Prácticos 0.1: Inspección de Hardware y Terminal en Windows 11"
resources: []
---

# Laboratorio 0.1: Auditoría Técnica de Hardware y Memoria Local

> **Regla ética:** Este laboratorio se ejecuta únicamente en tu propio equipo local con fines educativos y defensivos. No modifica archivos del sistema ni instala herramientas invasivas.

---

## 1. Escenario del laboratorio

Antes de virtualizar servidores, analizar tráfico de red o entrenar modelos de IA, un ingeniero debe conocer exactamente los recursos y límites físicos de su estación de trabajo. En este laboratorio crearás un pequeño script de inventario en PowerShell y elaborarás un reporte técnico de línea base (*baseline*).

---

## 2. Paso a paso guiado

### Paso 1: Crear el script de inventario

Crea el archivo `fase-1-fundamentos/nivel-0-informatica/recursos/inventario-hardware.ps1` con el siguiente contenido:

```powershell
# Inventario básico de hardware (solo lectura) — Nivel 0
$fecha = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
$cpu   = Get-CimInstance Win32_Processor | Select-Object -First 1
$os    = Get-CimInstance Win32_OperatingSystem
$ramGB = [math]::Round($os.TotalVisibleMemorySize / 1MB, 2)
$ramLibreGB = [math]::Round($os.FreePhysicalMemory / 1MB, 2)
$discos = Get-PhysicalDisk | Select-Object FriendlyName, MediaType, BusType, HealthStatus

$reporte = @()
$reporte += "=== REPORTE DE LINEA BASE DE HARDWARE ==="
$reporte += "Fecha: $fecha"
$reporte += "SO: $($os.Caption) ($($os.Version))"
$reporte += "CPU: $($cpu.Name) | Nucleos: $($cpu.NumberOfCores) | Hilos: $($cpu.NumberOfLogicalProcessors)"
$reporte += "RAM Total: $ramGB GB | RAM Libre: $ramLibreGB GB"
$reporte += ""
$reporte += "--- Discos Fisicos ---"
foreach ($d in $discos) {
  $reporte += "- $($d.FriendlyName) | Tipo: $($d.MediaType) | Bus: $($d.BusType) | Estado: $($d.HealthStatus)"
}

$destino = "fase-1-fundamentos\nivel-0-informatica\recursos\reporte-linea-base.txt"
$reporte | Out-File -FilePath $destino -Encoding utf8
Write-Host "Reporte generado correctamente en: $destino"
```

### Paso 2: Ejecutar el script desde la raíz del repositorio

```powershell
powershell -ExecutionPolicy Bypass -File "fase-1-fundamentos\nivel-0-informatica\recursos\inventario-hardware.ps1"
Get-Content "fase-1-fundamentos\nivel-0-informatica\recursos\reporte-linea-base.txt"
```

### Paso 3: Medir comportamiento de memoria con el Administrador de Tareas

1. Abre el **Administrador de tareas** (`Ctrl + Shift + Esc`) -> pestaña **Rendimiento** -> **Memoria**.
2. Registra los siguientes valores en tu bitácora:
   - Memoria en uso (GB)
   - Memoria disponible (GB)
   - Memoria confirmada (*Committed*)
   - Velocidad (MT/s o MHz) y ranuras usadas.
3. Abre 10 pestañas en tu navegador o un editor grande y vuelve a medir la diferencia en RAM usada.

---

## 3. Reflexión defensiva (Ciberseguridad)

Responde en un archivo `fase-1-fundamentos/nivel-0-informatica/laboratorios/bitacora-lab-0-1.md`:

1. ¿Qué indicadores en el consumo de CPU o RAM te harían sospechar de un proceso anómalo o un ataque de agotamiento de recursos?
2. ¿Por qué documentar una **línea base normal** de tu equipo es útil antes de estudiar seguridad defensiva y análisis forense?
3. Con base en tu reporte real, ¿cuánta RAM podrías asignar de forma segura a una máquina virtual Ubuntu sin degradar Windows 11?

---

## 4. Entregables del laboratorio (25% de la calificación del nivel)

- `inventario-hardware.ps1` en `recursos/`
- `reporte-linea-base.txt` en `recursos/`
- `bitacora-lab-0-1.md` en `laboratorios/`

Registra los 3 archivos en el panel de **Entregas del Nivel 0** dentro de Forja Digital.
