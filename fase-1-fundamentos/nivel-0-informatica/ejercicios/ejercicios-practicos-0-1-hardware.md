---
title: "Ejercicios Prácticos 0.1: Inspección de Hardware y Terminal en Windows 11"
description: "Prácticas guiadas e independientes en PowerShell para inspeccionar CPU, RAM, discos y procesos en tu propio equipo Windows 11."
phase: 1
level: 0
lesson: 1
difficulty: "beginner"
estimatedTime: "60 minutos"
type: "exercise"
status: "available"
objectives:
  - "Usar PowerShell en Windows 11 para consultar arquitectura de CPU, memoria RAM y almacenamiento."
  - "Interpretar datos reales de rendimiento y consumo de memoria."
  - "Guardar evidencias técnicas en archivos de texto/Markdown y versionarlas con Git."
prerequisites:
  - "Lección 0.1: Fundamentos de Hardware"
  - "Ejercicios Teóricos 0.1: Fundamentos de Hardware"
resources: []
---

# Ejercicios Prácticos 0.1: Inspección de Hardware y Terminal en Windows 11

> **Entorno seguro:** Todas las prácticas se ejecutan exclusivamente en tu propio equipo Windows 11 con comandos de solo lectura.  
> **Dónde guardar tus resultados:** Guarda los archivos generados dentro de `fase-1-fundamentos/nivel-0-informatica/recursos/` (o `ejercicios/`) y regístralos en la sección **Entregas de Evidencia** del Nivel 0.

---

## Ejercicio 1 — Radiografía de tu CPU desde PowerShell

Abre **PowerShell** en Windows 11 y ejecuta:

```powershell
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, MaxClockSpeed, L2CacheSize, L3CacheSize
```

**Tarea:**
1. Anota el modelo exacto de tu procesador, núcleos físicos, hilos lógicos y tamaños de caché L2/L3.
2. Responde: ¿Por qué `NumberOfLogicalProcessors` suele ser el doble que `NumberOfCores`?

---

## Ejercicio 2 — Auditoría de tu memoria RAM instalada

Ejecuta el siguiente comando para inspeccionar tus módulos físicos de RAM:

```powershell
Get-CimInstance Win32_PhysicalMemory | Select-Object Manufacturer, Capacity, Speed, ConfiguredClockSpeed, DeviceLocator
```

Para ver la capacidad en **GB** de forma legible:

```powershell
Get-CimInstance Win32_PhysicalMemory | ForEach-Object {
  [PSCustomObject]@{
    Ranura      = $_.DeviceLocator
    CapacidadGB = [math]::Round($_.Capacity / 1GB, 2)
    VelocidadMHz = $_.Speed
  }
} | Format-Table -AutoSize
```

**Tarea:**
1. Indica cuántos módulos de RAM tienes instalados, su capacidad individual y el total.
2. Verifica si tienes ranuras libres o si operas en doble canal (*dual channel*).

---

## Ejercicio 3 — Identificar tus discos (SSD NVMe / SATA / HDD)

Ejecuta:

```powershell
Get-PhysicalDisk | Select-Object FriendlyName, MediaType, BusType, @{Name="TamanoGB";Expression={[math]::Round($_.Size / 1GB, 2)}}, HealthStatus
```

**Tarea:**
1. Identifica si tu unidad principal es `SSD` o `HDD` y su bus (`NVMe`, `SATA`, `USB`).
2. Comprueba que `HealthStatus` sea `Healthy`.

---

## Ejercicio 4 — Los 10 procesos que más RAM consumen ahora mismo

Ejecuta:

```powershell
Get-Process | Sort-Object WorkingSet64 -Descending | Select-Object -First 10 Name, Id, @{Name="RAM_MB";Expression={[math]::Round($_.WorkingSet64 / 1MB, 1)}} | Format-Table -AutoSize
```

**Tarea:**
1. Guarda la salida en un archivo de evidencia llamado `evidencia-procesos-ram.txt` dentro de `fase-1-fundamentos/nivel-0-informatica/recursos/`:

```powershell
New-Item -ItemType Directory -Force -Path "fase-1-fundamentos\nivel-0-informatica\recursos" | Out-Null
Get-Process | Sort-Object WorkingSet64 -Descending | Select-Object -First 10 Name, Id, @{Name="RAM_MB";Expression={[math]::Round($_.WorkingSet64 / 1MB, 1)}} | Out-File -FilePath "fase-1-fundamentos\nivel-0-informatica\recursos\evidencia-procesos-ram.txt" -Encoding utf8
```

2. Identifica qué aplicación consume más memoria y explica por qué (ej. navegador con múltiples pestañas, editor de código, etc.).

---

## Ejercicio 5 — Conversión binaria y hexadecimal (preparación para la siguiente lección)

Convierte manualmente (y luego comprueba en PowerShell):

1. Decimal `42` a binario y hexadecimal.
2. Decimal `255` a binario y hexadecimal.
3. Binario `11000000` a decimal (pista: primer octeto típico de una IP privada `192.168.x.x`).

**Comprobación en PowerShell:**

```powershell
[Convert]::ToString(42, 2)   # Binario
[Convert]::ToString(42, 16)  # Hexadecimal
[Convert]::ToInt32('11000000', 2) # Binario a decimal
```

---

## Criterio de entrega

Sube o registra en **Nivel 0 -> Registro de Entregas**:
- Tu archivo `evidencia-procesos-ram.txt` (en `recursos/`).
- Un archivo `respuestas-practicas-0-1.md` con tus respuestas de los 5 ejercicios.
- Sincroniza tus archivos con Git (`git add`, `git commit`, `git push`).
