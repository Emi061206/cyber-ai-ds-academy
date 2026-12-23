---
title: "Lección 6.1: DNS, Proxies Inversos (Nginx/Apache), TLS/HTTPS y Pipelines CI/CD"
description: "Funcionamiento de dominios y registros DNS, proxies inversos con Nginx y Apache, certificados TLS/HTTPS y automatización de despliegues con CI/CD."
phase: 3
level: 6
lesson: 1
difficulty: "intermediate"
estimatedTime: "75 minutos"
type: "lesson"
status: "available"
objectives:
  - "Configurar registros DNS (A, AAAA, CNAME, TXT) y comprender su propagación."
  - "Implementar un proxy inverso seguro en Nginx con cabeceras de seguridad y TLS."
  - "Diseñar un pipeline CI/CD que valide compilación y pruebas automáticamente."
prerequisites:
  - "Nivel 5: Servidores y administración"
resources: []
---

# Lección 6.1: DNS, Proxies Inversos (Nginx/Apache), TLS/HTTPS y Pipelines CI/CD

## 1. Contexto y objetivos

Publicar y operar servicios de forma profesional exige entender desde la resolución DNS hasta la terminación TLS en Nginx/Apache y la automatización reproducible mediante CI/CD.

### Mapa de temas del Nivel 6

- Dominios
- DNS
- Direcciones IP
- Hosting
- VPS
- Nginx
- Apache
- Certificados TLS
- HTTPS
- Despliegue de aplicaciones
- Publicación de páginas web
- APIs
- CI/CD
- Administración de servicios desplegados

---

## 2. Fundamentos técnicos clave

- **Registros DNS clave:** `A` (IPv4), `AAAA` (IPv6), `CNAME` (alias), `MX` (correo), `TXT` (verificación, SPF/DMARC).
- **Proxy inverso (Nginx/Apache):** Recibe tráfico externo en 80/443, gestiona TLS, compresión, límites de tasa y reenvía internamente a la app.
- **TLS / HTTPS:** Garantiza confidencialidad, integridad y autenticidad del servidor mediante certificados digitales X.509.
- **CI/CD:** Integración continua (lint, pruebas, build automático en cada commit) y despliegue continuo controlado.

### Tabla de referencia rápida

| Cabecera HTTP de seguridad | Propósito |
| :--- | :--- |
| `Strict-Transport-Security` | Obliga a usar HTTPS (HSTS) |
| `X-Content-Type-Options: nosniff` | Evita interpretación incorrecta de MIME |
| `Content-Security-Policy` | Restringe orígenes de scripts y recursos |
| `X-Frame-Options: DENY` | Previene ataques de clickjacking |

---

## 3. Ejemplos prácticos y comandos / código

```nginx
server {
    listen 80;
    server_name app.local;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;

    location / {
        proxy_pass http://api:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

---

## 4. Enfoque de ingeniería y ciberseguridad

Terminar TLS con versiones modernas (TLS 1.2/1.3), renovar certificados automáticamente, ocultar versiones del servidor (`server_tokens off;`) y auditar logs de acceso protege la superficie pública.

---

## 5. Siguiente paso en el Nivel 6

1. Resuelve los **Ejercicios Teóricos 6.1** para validar comprensión conceptual.
2. Ejecuta los **Ejercicios Prácticos 6.1** y guarda tus evidencias en `fase-3-infraestructura/nivel-6-dominios-despliegue/recursos/`.
3. Completa el **Laboratorio 6.1** y el **Proyecto del Nivel 6**.
4. Registra tus entregas y calificación (mínimo **80/100**) en el panel del Nivel 6.
