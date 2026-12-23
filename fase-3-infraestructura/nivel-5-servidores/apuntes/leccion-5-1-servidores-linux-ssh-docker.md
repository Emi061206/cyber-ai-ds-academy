---
title: "Lección 5.1: Administración de Servidores, SSH, Virtualización y Docker"
description: "Operación de Linux Server y Windows Server, acceso SSH con llaves, contenedores Docker, redes de contenedores, monitoreo y respaldos."
phase: 3
level: 5
lesson: 1
difficulty: "intermediate"
estimatedTime: "75 minutos"
type: "lesson"
status: "available"
objectives:
  - "Administrar servidores Linux mediante SSH con autenticación por llaves criptográficas."
  - "Empaquetar servicios reproducibles con Dockerfile y Docker Compose."
  - "Implementar monitoreo básico de recursos y estrategia de respaldos."
prerequisites:
  - "Nivel 1: Redes"
  - "Nivel 2: Sistemas operativos"
  - "Nivel 4: Ingeniería de software"
resources: []
---

# Lección 5.1: Administración de Servidores, SSH, Virtualización y Docker

## 1. Contexto y objetivos

Un sistema real no vive solo en tu editor: corre en servidores estables, aislados y observables. Docker y Linux Server te permiten replicar entornos profesionales en tu propia laptop.

### Mapa de temas del Nivel 5

- Conceptos de servidores
- Linux Server
- Windows Server
- Usuarios y permisos
- SSH
- Administración de servicios
- Virtualización
- Docker
- Redes de servidores
- Monitoreo
- Respaldos
- Gestión de recursos
- Protección de infraestructura

---

## 2. Fundamentos técnicos clave

- **SSH seguro:** Autenticación con par de llaves Ed25519 (`ssh-keygen -t ed25519`), deshabilitando login directo de `root`.
- **Contenedores vs Máquinas Virtuales:** Las VMs virtualizan hardware y ejecutan un kernel completo; los contenedores comparten el kernel del host aislando procesos, red y sistema de archivos.
- **Respaldos (regla 3-2-1):** 3 copias, 2 medios distintos, 1 copia externa y pruebas periódicas de restauración.

### Tabla de referencia rápida

| Concepto Docker | Función | Comando clave |
| :--- | :--- | :--- |
| Imagen | Plantilla inmutable | `docker build -t app:1.0 .` |
| Contenedor | Instancia en ejecución | `docker ps` |
| Volumen | Persistencia de datos | `docker volume ls` |
| Red | Aislamiento entre servicios | `docker network ls` |

---

## 3. Ejemplos prácticos y comandos / código

```yaml
# Ejemplo mínimo de docker-compose.yml para laboratorio local
services:
  db:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_pass
    volumes:
      - pgdata:/var/lib/postgresql/data
volumes:
  pgdata:
```

---

## 4. Enfoque de ingeniería y ciberseguridad

Ejecuta contenedores con usuarios no-root (`USER appuser`), fija versiones exactas de imágenes, evita exponer puertos de base de datos a internet y realiza respaldos cifrados verificados.

---

## 5. Siguiente paso en el Nivel 5

1. Resuelve los **Ejercicios Teóricos 5.1** para validar comprensión conceptual.
2. Ejecuta los **Ejercicios Prácticos 5.1** y guarda tus evidencias en `fase-3-infraestructura/nivel-5-servidores/recursos/`.
3. Completa el **Laboratorio 5.1** y el **Proyecto del Nivel 5**.
4. Registra tus entregas y calificación (mínimo **80/100**) en el panel del Nivel 5.
