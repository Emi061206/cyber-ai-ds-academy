---
title: "Documentación de Arquitectura — Forja Digital"
description: "Diseño modular, integración de contenidos externos con Astro 5, resolución de recursos sin duplicación y privacidad local."
type: "doc"
status: "available"
---

# Documentación de Arquitectura — Forja Digital

## 1. Principios de diseño

1. **Estática y modular:** Compilada con Astro 5 en `output: 'static'`, sin backend ni base de datos externa.
2. **Fuente única de verdad:** El contenido académico permanece en la raíz del repositorio (`fase-*/`, `docs/`, `archivos/`, `notebooks/`, `proyectos/`, `plantillas/`). La aplicación en `web/` nunca duplica documentos Markdown en `web/src/`.
3. **Funcionamiento sin conexión:** Las tipografías (`Inter Variable` y `JetBrains Mono Variable`) están empaquetadas localmente mediante `@fontsource-variable/*`, y no existen llamadas a APIs externas en tiempo de ejecución.
4. **Privacidad por defecto:** Diseñada para ejecución local (`localhost`). No almacena secretos, tokens ni credenciales en el frontend ni en `LocalStorage`.

## 2. Conexión entre contenido externo y Astro 5

En `web/src/content.config.ts` se utiliza el **Content Layer API** de Astro 5 con el cargador `glob`:

- **Base:** `../` (raíz del repositorio).
- **Patrones incluidos:** `fase-*/**/*.{md,mdx}`, `docs/**/*.{md,mdx}`, `plantillas/**/*.{md,mdx}`, `proyectos/**/*.{md,mdx}`.
- **Carpetas excluidas implícitamente:** `web/`, `.git/`, `node_modules/`.
- **Normalización resiliente (`web/src/lib/content.ts`):** Si un documento no incluye Frontmatter, el sistema infiere `phase`, `level`, `type` y `title` a partir de su ruta y del primer encabezado `# H1`.

## 3. Resolución de recursos sin duplicación

Dos piezas ligeras gestionan todos los archivos no-Markdown (`.pdf`, imágenes, `.ipynb`, código y datasets):

1. **Integración `repoAssetsIntegration` (`web/src/integrations/repo-assets.ts`):**
   - En `astro dev`, expone un middleware de Vite en `/repo-assets/<ruta>` con protección contra *path traversal* y lista blanca de extensiones.
   - En `astro build`, copia únicamente los recursos permitidos hacia `web/dist/repo-assets/` (artefacto de compilación ignorado por Git).
2. **Plugin Remark `remarkRepoAssets` (`web/src/integrations/remark-repo-assets.ts`):**
   - Reescribe enlaces e imágenes relativas dentro de los Markdown hacia `/repo-assets/...`, manteniendo compatibilidad simultánea con la vista de GitHub y con Forja Digital.

## 4. Estructura académica y seguimiento

- **Catálogo curricular (`web/src/data/curriculum.ts`):** Define las **7 fases** y **21 niveles** completos del programa, sus objetivos, temarios, prerrequisitos y los 8 proyectos integradores del Nivel 20.
- **Motor de progreso (`web/src/scripts/progress.ts`):**
  - Esquema versionado (`schemaVersion: 1`) en `LocalStorage`.
  - Regla estricta `>= 80/100` con ponderación `20 / 20 / 25 / 25 / 10`.
  - Conservación de intentos previos y detección automática de competencias pendientes cuando la nota es inferior a 80.
  - Exportación e importación JSON con validación de estructura y confirmación previa antes de sobrescribir.
