# Forja Digital — Cybersecurity, AI & Data Science Academy

Plataforma web educativa personal, estática y modular para alojar, organizar, estudiar y dar seguimiento al programa integral **Cybersecurity, AI & Data Science Academy** (7 fases, 21 niveles).

> **Uso exclusivamente personal y local.** No incluye backend, base de datos externa ni autenticación, y no está configurada para publicación pública automática.

---

## Estructura del repositorio

El contenido académico vive en la **raíz del repositorio** como fuente única de verdad, mientras que la aplicación web vive aislada en `web/` y consume los archivos directamente sin duplicarlos:

```text
cyber-ai-ds-academy/
├── fase-1-fundamentos/          # Contenido académico original (sin duplicar)
│   └── nivel-0-informatica/
│       ├── apuntes/
│       └── laboratorios/
├── docs/                        # Documentación de arquitectura y guías operativas
│   ├── arquitectura.md
│   └── guia-operativa.md
├── web/                         # Aplicación Astro 5 + TypeScript (Forja Digital)
│   ├── src/
│   │   ├── content.config.ts    # Content Layer leyendo directo desde ../
│   │   ├── data/                # 7 fases, 21 niveles, herramientas y configuración
│   │   ├── integrations/        # Servidor/empaquetado de recursos (/repo-assets) y plugin Remark
│   │   ├── lib/                 # Normalización de contenidos e indexador de recursos
│   │   ├── scripts/             # Motor de progreso LocalStorage (regla 80/100 y backup JSON)
│   │   ├── styles/              # CSS modular en modo oscuro (Forja Digital)
│   │   ├── layouts/             # Shell principal responsivo
│   │   ├── components/          # Evaluador ponderado de nivel
│   │   └── pages/               # Dashboard, Fases, Niveles, Lecciones, Recursos, Herramientas, Progreso y Ayuda
│   ├── astro.config.mjs
│   └── package.json
├── .gitignore
├── LICENSE
└── README.md
```

---

## Requisitos e instalación local (Windows 11)

- **Node.js** 20+ (probado en Node `v26.13.1` y npm `11.20.0`).
- **Git** instalado.

```powershell
# 1. Entrar a la carpeta de la aplicación web
cd web

# 2. Instalar dependencias (solo la primera vez o cuando cambie package.json)
npm install
```

---

## Ejecución local

### Modo desarrollo (recomendado mientras agregas o editas apuntes)

```powershell
cd web
npm run dev
```

Abre `http://localhost:4321` en tu navegador. Los cambios en archivos `.md` / `.mdx` se reflejan automáticamente.

### Compilación estática y vista previa local (funciona sin conexión)

```powershell
cd web
npm run check   # Verificación de tipos TypeScript y Astro
npm run build   # Genera el sitio estático en web/dist/
npm run preview # Sirve web/dist/ localmente en http://localhost:4321
```

> **Nota sobre uso local:** Ejecuta siempre la plataforma mediante `npm run dev` o `npm run preview` (`http://localhost:4321`) en lugar de abrir `index.html` con `file://`, para que `LocalStorage` y los módulos ES funcionen sin restricciones del navegador.

---

## Cómo agregar nuevas lecciones

1. Crea un archivo `.md` o `.mdx` dentro de su carpeta correspondiente, por ejemplo:
   `fase-1-fundamentos/nivel-0-informatica/apuntes/leccion-0-2-sistemas-binarios.md`
2. Incluye el bloque **Frontmatter** al inicio (opcional gracias a la inferencia automática, pero recomendado):

```markdown
---
title: "Lección 0.2: Sistemas binarios y hexadecimal"
description: "Representación numérica binaria, hexadecimal y conversiones prácticas."
phase: 1
level: 0
lesson: 2
difficulty: "beginner"
estimatedTime: "60 minutos"
type: "lesson"
status: "available"
objectives:
  - "Convertir números entre decimal, binario y hexadecimal."
prerequisites:
  - "Lección 0.1: Fundamentos de Hardware"
resources: []
---

# Lección 0.2: Sistemas binarios y hexadecimal
```

3. Guarda el archivo y recarga (en `npm run dev`) o recompila (`npm run build`). La lección aparecerá automáticamente en su nivel, en la navegación anterior/siguiente y en la Biblioteca de Recursos.

---

## Cómo subir recursos (PDFs, imágenes, notebooks, código, datasets)

- Guarda los archivos en `fase-X-.../nivel-Y-.../recursos/`, `archivos/` o `notebooks/`.
- Formatos soportados: `.pdf`, `.png`, `.jpg`, `.jpeg`, `.webp`, `.svg`, `.ipynb`, `.py`, `.js`, `.ts`, `.sql`, `.html`, `.css`, `.csv`, `.json`, `.txt`.
- Dentro de tus lecciones Markdown puedes enlazar imágenes o PDFs usando rutas relativas estándar (ej. `![Diagrama](../recursos/diagrama.png)`). Forja Digital reescribe la ruta automáticamente a `/repo-assets/...` sin duplicar archivos en el repositorio.
- Los notebooks `.ipynb` incluyen descarga directa y enlace a Google Colab; el código fuente se consulta únicamente en modo lectura y nunca se ejecuta en el navegador.

---

## Sincronización con GitHub

```powershell
# Desde la raíz del repositorio (cyber-ai-ds-academy/)
git status
git add .
git commit -m "docs(nivel-0): agrega nueva leccion y recursos"
git push origin main
```

---

## Seguimiento académico y respaldo del progreso

- El progreso se guarda localmente en el navegador (`LocalStorage`, clave `forja-digital:progress:v1`).
- Un nivel **no se aprueba por abrir documentos**: exige registrar la evaluación ponderada (**20%** teórica, **20%** ejercicios, **25%** laboratorios, **25%** proyecto, **10%** documentación) y alcanzar **>= 80/100**.
- Si la nota es menor a 80, el sistema muestra qué competencias faltan y permite registrar intentos de recuperación conservando el historial previo.
- Para respaldar o migrar tu avance, ve a **Progreso y Evaluaciones (`/progreso`)** y usa **Exportar progreso (.json)** o **Importar respaldo JSON** (incluye validación de esquema y confirmación antes de sobrescribir).

---

## Documentación detallada

- [Documentación de arquitectura](docs/arquitectura.md)
- [Guía operativa completa](docs/guia-operativa.md)
