---
title: "Lección 8.1: Metodología de Evaluación Autorizada, OWASP Top 10 y Remediación"
description: "Evaluación ética exclusiva en entornos de laboratorio (OWASP Juice Shop), clasificación OWASP Top 10, informes técnicos y corrección de fallos."
phase: 4
level: 8
lesson: 1
difficulty: "intermediate"
estimatedTime: "75 minutos"
type: "lesson"
status: "available"
objectives:
  - "Aplicar el marco ético y legal de pruebas autorizadas exclusivamente en activos propios y labs."
  - "Comprender las causas raíz y mitigaciones del OWASP Top 10 (Control de Acceso, Inyección, XSS, Misconfiguration)."
  - "Redactar informes técnicos profesionales orientados a la remediación."
prerequisites:
  - "Nivel 4: Ingeniería de software"
  - "Nivel 7: Fundamentos de ciberseguridad"
resources: []
---

# Lección 8.1: Metodología de Evaluación Autorizada, OWASP Top 10 y Remediación

## 1. Contexto y objetivos

El análisis de vulnerabilidades ético existe para encontrar y corregir debilidades en entornos autorizados antes de que puedan causar daño real. Cada hallazgo debe concluir en una remediación verificada.

### Mapa de temas del Nivel 8

- Metodologías de evaluación autorizada
- Reconocimiento de activos propios
- Identificación de vulnerabilidades
- Análisis de aplicaciones de laboratorio
- OWASP
- Seguridad web
- Pruebas controladas
- Elaboración de informes
- Corrección de vulnerabilidades

---

## 2. Fundamentos técnicos clave

- **Fases de una evaluación autorizada:** Alcance y autorización -> Inventario de activos propios -> Identificación de debilidades -> Validación controlada -> Informe técnico -> Remediación y re-verificación.
- **OWASP Top 10 (enfoque defensivo):**
  - *Broken Access Control (A01):* Validar siempre autorización en el servidor en cada petición.
  - *Injection (A03):* Usar consultas parametrizadas y validación estricta de entrada.
  - *Security Misconfiguration (A05):* Desactivar modo debug, cabeceras seguras y credenciales por defecto.
- **Informes técnicos:** Descripción, impacto, severidad (CVSS), evidencia reproducible en laboratorio y recomendación concreta de código.

### Tabla de referencia rápida

| Vulnerabilidad OWASP | Causa raíz típica | Remediación principal |
| :--- | :--- | :--- |
| Control de acceso roto | Confiar en IDs del cliente sin validar permisos | Verificar propiedad/rol en servidor |
| Inyección SQL | Concatenar entrada en SQL | Consultas parametrizadas / ORM |
| XSS | Renderizar HTML sin escapar | Escapado contextual + CSP |
| Mala configuración | Debug activo o cabeceras ausentes | Hardening y revisión automatizada |

---

## 3. Ejemplos prácticos y comandos / código

```powershell
# Levantar OWASP Juice Shop de forma estrictamente local (solo localhost)
docker run --rm -p 127.0.0.1:3000:3000 bkimminich/juice-shop
```

---

## 4. Enfoque de ingeniería y ciberseguridad

Toda práctica de este nivel se realiza ÚNICAMENTE contra OWASP Juice Shop local (`127.0.0.1:3000`) o máquinas virtuales propias en red aislada. Nunca apuntes herramientas a sistemas externos.

---

## 5. Siguiente paso en el Nivel 8

1. Resuelve los **Ejercicios Teóricos 8.1** para validar comprensión conceptual.
2. Ejecuta los **Ejercicios Prácticos 8.1** y guarda tus evidencias en `fase-4-ciberseguridad/nivel-8-hacking-etico/recursos/`.
3. Completa el **Laboratorio 8.1** y el **Proyecto del Nivel 8**.
4. Registra tus entregas y calificación (mínimo **80/100**) en el panel del Nivel 8.
