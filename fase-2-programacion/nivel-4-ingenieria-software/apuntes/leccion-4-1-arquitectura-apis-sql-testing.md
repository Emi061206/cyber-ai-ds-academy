---
title: "Lección 4.1: Arquitectura Modular, Web, APIs, PostgreSQL y Pruebas de Software"
description: "Principios de ingeniería de software, desarrollo web, diseño de APIs REST, modelado relacional con SQL/PostgreSQL, pruebas automatizadas y desarrollo seguro."
phase: 2
level: 4
lesson: 1
difficulty: "intermediate"
estimatedTime: "75 minutos"
type: "lesson"
status: "available"
objectives:
  - "Diseñar software modular separando presentación, lógica de negocio y acceso a datos."
  - "Modelar tablas relacionales y escribir consultas SQL seguras (parametrizadas) en PostgreSQL."
  - "Implementar pruebas unitarias e integración continua local."
prerequisites:
  - "Nivel 3: Programación"
resources: []
---

# Lección 4.1: Arquitectura Modular, Web, APIs, PostgreSQL y Pruebas de Software

## 1. Contexto y objetivos

Pasar de scripts sueltos a software profesional requiere arquitectura limpia, contratos de API claros, persistencia relacional confiable y pruebas automatizadas.

### Mapa de temas del Nivel 4

- Arquitectura de software
- Desarrollo modular
- APIs
- Desarrollo web
- HTML, CSS y JavaScript
- Bases de datos
- SQL
- PostgreSQL
- ORM
- Pruebas de software
- Documentación
- Control de versiones
- Seguridad durante el desarrollo

---

## 2. Fundamentos técnicos clave

- **APIs REST:** Recursos claros (`/api/v1/items`), verbos HTTP semánticos (`GET`, `POST`, `PUT`, `DELETE`) y códigos de estado precisos (`200`, `201`, `400`, `404`, `500`).
- **SQL y PostgreSQL:** Claves primarias, claves foráneas, índices, transacciones ACID y consultas parametrizadas.
- **Pruebas:** Pirámide de pruebas (unitarias, integración, extremo a extremo) con `pytest` o pruebas automatizadas.

### Tabla de referencia rápida

| Capa | Responsabilidad | Ejemplo |
| :--- | :--- | :--- |
| Presentación / UI | Interacción con usuario | HTML/CSS/JS o Astro |
| API / Controladores | Validación de entrada y respuestas HTTP | FastAPI / Express |
| Dominio / Servicios | Reglas de negocio puras | Módulos Python/TS |
| Datos / Repositorio | Consultas SQL parametrizadas / ORM | PostgreSQL |

---

## 3. Ejemplos prácticos y comandos / código

```sql
CREATE TABLE proyectos (
  id SERIAL PRIMARY KEY,
  nombre VARCHAR(120) NOT NULL,
  nivel INT NOT NULL CHECK (nivel BETWEEN 0 AND 20),
  creado_en TIMESTAMPTZ DEFAULT NOW()
);
```

---

## 4. Enfoque de ingeniería y ciberseguridad

Nunca concatenes cadenas de usuario en consultas SQL (inyección SQL). Usa siempre consultas parametrizadas o un ORM, valida esquemas de entrada y no expongas trazas internas en respuestas HTTP.

---

## 5. Siguiente paso en el Nivel 4

1. Resuelve los **Ejercicios Teóricos 4.1** para validar comprensión conceptual.
2. Ejecuta los **Ejercicios Prácticos 4.1** y guarda tus evidencias en `fase-2-programacion/nivel-4-ingenieria-software/recursos/`.
3. Completa el **Laboratorio 4.1** y el **Proyecto del Nivel 4**.
4. Registra tus entregas y calificación (mínimo **80/100**) en el panel del Nivel 4.
