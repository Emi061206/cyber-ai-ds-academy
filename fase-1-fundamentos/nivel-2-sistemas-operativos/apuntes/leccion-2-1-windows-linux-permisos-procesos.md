---
title: "Lección 2.1: Administración de Windows 11, Linux (Ubuntu), Permisos y Procesos"
description: "Dominio de terminal Linux y PowerShell, usuarios, permisos chmod/chown, procesos, servicios systemd y seguridad base del SO."
phase: 1
level: 2
lesson: 1
difficulty: "beginner"
estimatedTime: "60 minutos"
type: "lesson"
status: "available"
objectives:
  - "Operar con fluidez archivos, tuberías y redirecciones en Bash (Ubuntu/WSL2) y PowerShell."
  - "Configurar permisos POSIX (rwx, octal) y principio de mínimo privilegio."
  - "Inspeccionar procesos, servicios del sistema y registros básicos."
prerequisites:
  - "Nivel 0: Fundamentos de informática"
  - "Nivel 1: Redes y comunicaciones"
resources: []
---

# Lección 2.1: Administración de Windows 11, Linux (Ubuntu), Permisos y Procesos

## 1. Contexto y objetivos

Linux domina servidores, contenedores y laboratorios de seguridad/IA, mientras Windows 11 es tu estación principal. Administrar ambos desde la línea de comandos es una habilidad diaria irremplazable.

### Mapa de temas del Nivel 2

- Windows 11
- Linux
- Ubuntu
- Terminal y PowerShell
- Usuarios y permisos
- Procesos y servicios
- Gestión de archivos
- Administración básica
- Sistemas de archivos
- Seguridad del sistema

---

## 2. Fundamentos técnicos clave

- **Jerarquía de archivos Linux:** `/etc` (configuración), `/var/log` (registros), `/home` (usuarios), `/bin` y `/usr/bin` (binarios).
- **Permisos POSIX:** Usuario (u), Grupo (g), Otros (o) con lectura `r=4`, escritura `w=2`, ejecución `x=1`. Ejemplo: `chmod 640 archivo.txt`.
- **Procesos y servicios:** Cada proceso tiene PID y PPID; en Linux se gestionan con `ps`, `top`, `ss` y `systemctl`; en Windows con `Get-Process` y `Get-Service`.

### Tabla de referencia rápida

| Acción | Linux (Bash / Ubuntu) | Windows 11 (PowerShell) |
| :--- | :--- | :--- |
| Listar archivos detallados | `ls -la` | `Get-ChildItem -Force` |
| Ver procesos activos | `ps aux` | `Get-Process` |
| Ver usuario actual | `whoami && id` | `whoami /groups` |
| Buscar texto en archivos | `grep -rn "texto" .` | `Select-String -Pattern "texto"` |

---

## 3. Ejemplos prácticos y comandos / código

```bash
# Crear archivo seguro solo legible por el propietario
touch notas-privadas.txt
chmod 600 notas-privadas.txt
ls -l notas-privadas.txt
```

---

## 4. Enfoque de ingeniería y ciberseguridad

Permisos excesivos (`777`), cuentas administrativas usadas para tareas diarias y servicios innecesarios son la principal fuente de escalada local de privilegios.

---

## 5. Siguiente paso en el Nivel 2

1. Resuelve los **Ejercicios Teóricos 2.1** para validar comprensión conceptual.
2. Ejecuta los **Ejercicios Prácticos 2.1** y guarda tus evidencias en `fase-1-fundamentos/nivel-2-sistemas-operativos/recursos/`.
3. Completa el **Laboratorio 2.1** y el **Proyecto del Nivel 2**.
4. Registra tus entregas y calificación (mínimo **80/100**) en el panel del Nivel 2.
