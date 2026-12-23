---
title: "Lección 0.2: Introducción a los Sistemas Operativos"
description: "Qué es un sistema operativo, kernel vs espacio de usuario, procesos, gestión de memoria, sistemas de archivos, permisos y su papel en ciberseguridad y ciencia de datos."
phase: 1
level: 0
lesson: 2
difficulty: "beginner"
estimatedTime: "60 minutos"
type: "lesson"
status: "available"
objectives:
  - "Explicar el papel del Sistema Operativo como puente entre el hardware y las aplicaciones."
  - "Diferenciar modo kernel y modo usuario, así como procesos, hilos y memoria virtual."
  - "Comprender sistemas de archivos (NTFS, ext4) y el principio de mínimo privilegio."
prerequisites:
  - "Lección 0.1: Fundamentos de Hardware"
resources: []
---

# Lección 0.2: Introducción a los Sistemas Operativos

## 1. ¿Qué es un Sistema Operativo (SO)?

Si en la **Lección 0.1** conociste el hardware físico (CPU, RAM y almacenamiento), el **Sistema Operativo** es el software fundamental que administra esos recursos de forma ordenada y segura para que tus programas puedan ejecutarse sin interferir entre sí.

Sin un SO, cada programa tendría que controlar directamente el disco, la memoria y la red. El SO abstrae esa complejidad mediante cuatro funciones clave:

1. **Gestión de procesos y CPU:** Decide qué programa usa cada núcleo de la CPU y durante cuánto tiempo (*scheduling*).
2. **Gestión de memoria:** Asigna RAM aislada a cada proceso y usa memoria virtual (*swap* / archivo de paginación) cuando la RAM física se llena.
3. **Sistema de archivos:** Organiza los datos en directorios, archivos y metadatos (como permisos y fechas) sobre el SSD/HDD.
4. **Control de dispositivos y seguridad:** Administra controladores (*drivers*), usuarios, permisos y aislamiento entre procesos.

---

## 2. Arquitectura: Modo Kernel vs. Modo Usuario

Para proteger la estabilidad y seguridad del equipo, las CPUs modernas y los sistemas operativos dividen la ejecución en dos niveles de privilegio:

| Capa | Privilegio | Qué corre aquí | Riesgo si falla |
| :--- | :--- | :--- | :--- |
| **Modo Usuario (*User Space*)** | Limitado | Navegador, VS Code, Python, terminal | Solo se cierra la aplicación afectada |
| **Modo Kernel (*Kernel Space*)** | Total sobre el hardware | Núcleo del SO, gestión de memoria, drivers | Caída total del sistema (BSOD / Kernel Panic) |

Cuando un programa en modo usuario necesita leer un archivo o abrir una conexión de red, le pide permiso al kernel mediante una **llamada al sistema (*system call*)**.

---

## 3. Procesos, Sistemas de Archivos y Virtualización

- **Proceso vs. Hilo (*Thread*):** Un **proceso** es un programa en ejecución con su propio espacio de memoria aislado y su identificador (`PID`). Un **hilo** es una unidad de ejecución dentro de un proceso que comparte su memoria.
- **Sistemas de archivos comunes:**
  - **NTFS:** Estándar de Windows 11 (soporta permisos ACL, cifrado BitLocker y *journaling*).
  - **ext4:** Estándar de Linux/Ubuntu (soporta permisos POSIX `rwx`, enlaces simbólicos y alta estabilidad).
- **Virtualización:** Permite ejecutar uno o más sistemas operativos invitados (ej. Ubuntu o Kali en laboratorio) sobre tu Windows 11 usando un **hipervisor** (Hyper-V, VirtualBox, WSL2) sin mezclar archivos ni comprometer el equipo principal.

---

## 4. Práctica rápida en PowerShell (Windows 11)

Inspecciona el sistema operativo, tiempo de encendido y procesos activos en tu equipo:

```powershell
# Información general del SO
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, OSArchitecture, LastBootUpTime

# Ver usuario actual y privilegios
whoami
whoami /priv

# Ver los 5 procesos con mayor uso de CPU
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 Name, Id, CPU
```

---

## 5. Enfoque de Ciberseguridad y Ciencia de Datos

- **Ciberseguridad:** El SO es la primera línea de defensa. Usar cuentas sin privilegios de administrador para tareas diarias, mantener el kernel actualizado y auditar procesos sospechosos reduce drásticamente el impacto de un compromiso.
- **Ciencia de Datos e IA:** Gestionar entornos virtuales (Python `venv`, WSL2, Docker) y monitorear cuánta RAM y CPU consume cada proceso evita bloqueos al procesar datasets grandes o entrenar modelos.

---

## 6. Mini-reto de cierre (para entregar y revisar)

Responde en tus propias palabras y compárteme tus respuestas para calificártelas:

1. ¿Por qué existe separación entre **Modo Usuario** y **Modo Kernel**?
2. ¿Cuál es la diferencia práctica entre un **proceso** y un **programa** guardado en el SSD?
3. Si ejecutas un programa sospechoso en una **máquina virtual aislada** vs. directamente en tu Windows 11 principal, ¿qué diferencia hay a nivel de seguridad?
4. Ejecuta `Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, OSArchitecture` en tu PowerShell y anota tu resultado.
