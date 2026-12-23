---
title: "Guía Operativa — Instalación, Contenido y Respaldos"
description: "Instrucciones paso a paso para operar Forja Digital localmente, agregar lecciones, subir recursos, sincronizar con GitHub y respaldar tu progreso."
type: "doc"
status: "available"
---

# Guía Operativa de Forja Digital

## 1. Instalación inicial

```powershell
git clone https://github.com/Emi061206/cyber-ai-ds-academy.git
cd cyber-ai-ds-academy\web
npm install
```

## 2. Comandos diarios

| Comando (dentro de `web/`) | Uso |
| :--- | :--- |
| `npm run dev` | Inicia el servidor local en `http://localhost:4321` con recarga automática. |
| `npm run check` | Valida tipos TypeScript y plantillas Astro. |
| `npm run build` | Compila el sitio estático final en `web/dist/`. |
| `npm run preview` | Previsualiza localmente el sitio estático ya compilado. |

## 3. Agregar lecciones, laboratorios y evaluaciones

Ubica cada documento `.md` o `.mdx` según su fase, nivel y subcarpeta:

- `apuntes/` -> `type: "lesson"`
- `laboratorios/` -> `type: "lab"`
- `ejercicios/` -> `type: "exercise"`
- `evaluaciones/` -> `type: "evaluation"`
- `proyecto/` -> `type: "project"`

**Buenas prácticas:**
- Mantén nombres de archivo estables en minúsculas y guiones (ej. `leccion-0-2-binario-hexadecimal.md`) para conservar intactas las claves de progreso en `LocalStorage`.
- Incluye Frontmatter completo para mostrar objetivos, tiempo estimado, dificultad y recursos relacionados.

## 4. Subir recursos y notebooks

- Coloca archivos adjuntos en `recursos/` dentro del nivel correspondiente, o en carpetas globales como `archivos/` y `notebooks/`.
- Para abrir un notebook `.ipynb`:
  - **Localmente:** Descárgalo o ábrelo directamente con `jupyter lab` / VS Code desde la ruta mostrada en la Biblioteca de Recursos.
  - **Google Colab:** Usa el botón **Google Colab** (requiere que el archivo ya esté subido a la rama `main` de GitHub y accesible para tu cuenta).

## 5. Sincronización con GitHub

```powershell
# Desde la raíz del repositorio
git status
git add .
git commit -m "docs(fase-1): actualiza apuntes y recursos"
git push origin main
```

Si editaste archivos desde otro equipo o desde la web de GitHub:

```powershell
git pull origin main
```

## 6. Respaldo y restauración del progreso académico

1. Abre `/progreso` en Forja Digital.
2. Haz clic en **Exportar progreso (.json)** y guarda el archivo en una carpeta segura (por ejemplo, fuera del repositorio o en tu respaldo personal).
3. Para restaurar en otro navegador o equipo, selecciona **Seleccionar respaldo JSON**, revisa el resumen validado y confirma la sobrescritura.

## 7. Privacidad: Local vs. Despliegue externo

- **Local (recomendado):** Solo accesible desde tu equipo Windows 11 en `localhost`.
- **Despliegue externo (GitHub Pages):** No está habilitado por defecto. Si decides publicarlo en el futuro, recuerda que un repositorio público con GitHub Pages expone públicamente todo el contenido académico.
