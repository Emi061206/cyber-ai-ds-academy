---
title: "Guía Rápida: Cómo Subir tus Apuntes a GitHub"
description: "Flujo estándar con Git para organizar lecciones localmente y sincronizarlas con el repositorio cyber-ai-ds-academy."
phase: 1
level: 0
difficulty: "beginner"
estimatedTime: "15 minutos"
type: "guide"
status: "available"
prerequisites: []
resources: []
---

# Guía Rápida: Cómo Subir tus Apuntes a GitHub (`cyber-ai-ds-academy`)

Esta guía explica el flujo estándar con **Git** para organizar tus lecciones en tu computadora y subirlas a tu repositorio en GitHub.

---

## 1. Clonar tu repositorio (solo la primera vez)

Abre la terminal (PowerShell, CMD o Git Bash) en la carpeta donde guardas tus proyectos y ejecuta:

```bash
git clone https://github.com/Emi061206/cyber-ai-ds-academy.git
cd cyber-ai-ds-academy
```

---

## 2. Crear la estructura de carpetas y guardar tu archivo

Organiza tu lección dentro de la estructura existente del repositorio:

```powershell
New-Item -ItemType Directory -Force -Path "fase-1-fundamentos\nivel-0-informatica\apuntes"
```

Copia o mueve tu archivo `leccion-0-1-fundamentos-de-hardware.md` dentro de `fase-1-fundamentos/nivel-0-informatica/apuntes/`.

---

## 3. Subir los cambios a GitHub (flujo diario)

Cada vez que crees o actualices un archivo `.md`, ejecuta estos cuatro comandos desde la raíz del repositorio:

```powershell
# 1. Verifica qué archivos cambiaron o son nuevos
git status

# 2. Agrega el archivo al área de preparación (staging)
git add fase-1-fundamentos/nivel-0-informatica/apuntes/leccion-0-1-fundamentos-de-hardware.md

# (Opcional: usa `git add .` para agregar todos los cambios de golpe)

# 3. Crea un commit con un mensaje descriptivo
git commit -m "docs(nivel-0): agrega leccion 0.1 de hardware"

# 4. Sube los cambios a la rama principal en GitHub
git push origin main
```

---

## 4. Comandos útiles si editaste algo directo en GitHub

Si hiciste cambios desde la web de GitHub antes de subir tus archivos locales, sincroniza primero para evitar conflictos:

```powershell
git pull origin main
```