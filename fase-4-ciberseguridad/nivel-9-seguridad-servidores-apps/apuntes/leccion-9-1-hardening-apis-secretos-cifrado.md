---
title: "Lección 9.1: Hardening de Servidores, Protección de APIs, Bases de Datos y Secretos"
description: "Endurecimiento de Linux Server, seguridad en PostgreSQL, gestión de secretos, cifrado en tránsito/reposo, auditoría y análisis estático SAST."
phase: 4
level: 9
lesson: 1
difficulty: "intermediate"
estimatedTime: "75 minutos"
type: "lesson"
status: "available"
objectives:
  - "Aplicar listas de verificación de hardening en servidores Linux y contenedores."
  - "Asegurar bases de datos PostgreSQL y APIs con control de acceso, rate limiting y gestión de secretos."
  - "Integrar análisis estático (SAST) para prevenir secretos y fallos antes del despliegue."
prerequisites:
  - "Nivel 6: Despliegue"
  - "Nivel 8: Hacking ético y OWASP"
resources: []
---

# Lección 9.1: Hardening de Servidores, Protección de APIs, Bases de Datos y Secretos

## 1. Contexto y objetivos

Reducir la superficie de ataque en servidores, bases de datos y APIs convierte la seguridad en una propiedad estructural del sistema en lugar de un parche tardío.

### Mapa de temas del Nivel 9

- Hardening
- Seguridad de bases de datos
- Protección de APIs
- Control de acceso
- Gestión de secretos
- Cifrado en tránsito y almacenamiento
- Respaldos
- Seguridad de aplicaciones
- Registro y auditoría
- Gestión de incidentes

---

## 2. Fundamentos técnicos clave

- **Hardening Linux:** Desactivar servicios innecesarios, firewall por defecto denegado (`ufw`), actualizaciones de seguridad, SSH solo por llave sin login de root.
- **Bases de datos seguras:** Roles con mínimo privilegio (la app nunca usa el superusuario `postgres`), TLS en conexión y respaldos cifrados.
- **Gestión de secretos:** Jamás subir llaves API o contraseñas a Git; usar variables de entorno, archivos excluidos o gestores de secretos y rotación periódica.
- **SAST:** Herramientas como Bandit o Semgrep detectan patrones inseguros directamente en el código fuente.

### Tabla de referencia rápida

| Capa | Control de hardening prioritario |
| :--- | :--- |
| Sistema Operativo | Firewall denegar por defecto + actualizaciones + mínimo privilegio |
| SSH | Solo llaves Ed25519 + `PermitRootLogin no` |
| PostgreSQL | Rol dedicado por aplicación + red privada interna |
| API / Código | Validación de esquemas + rate limiting + SAST |

---

## 3. Ejemplos prácticos y comandos / código

```sql
-- Principio de mínimo privilegio en PostgreSQL
CREATE ROLE app_lectura LOGIN PASSWORD 'CAMBIAR_EN_ENTORNO';
GRANT CONNECT ON DATABASE academia TO app_lectura;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO app_lectura;
```

---

## 4. Enfoque de ingeniería y ciberseguridad

Auditar configuraciones de manera repetible (listas CIS/hardening) y ejecutar análisis estático en cada commit elimina errores humanos recurrentes.

---

## 5. Siguiente paso en el Nivel 9

1. Resuelve los **Ejercicios Teóricos 9.1** para validar comprensión conceptual.
2. Ejecuta los **Ejercicios Prácticos 9.1** y guarda tus evidencias en `fase-4-ciberseguridad/nivel-9-seguridad-servidores-apps/recursos/`.
3. Completa el **Laboratorio 9.1** y el **Proyecto del Nivel 9**.
4. Registra tus entregas y calificación (mínimo **80/100**) en el panel del Nivel 9.
