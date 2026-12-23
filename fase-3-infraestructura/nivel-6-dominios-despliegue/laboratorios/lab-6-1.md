---
title: "Laboratorio 6.1: Proxy Inverso Local con Nginx, Certificado TLS Autofirmado y Cabeceras Seguras"
description: "Configurar un entorno local HTTPS completo usando OpenSSL (certificado autofirmado de laboratorio) + Nginx frente a una API local."
phase: 3
level: 6
lesson: 1
difficulty: "intermediate"
estimatedTime: "75 minutos"
type: "lab"
status: "available"
objectives:
  - "Ejecutar un laboratorio guiado completo en entorno controlado y seguro."
  - "Documentar evidencias técnicas, métricas y conclusiones defensivas."
prerequisites:
  - "Ejercicios Prácticos 6.1: Dominios, Nginx, TLS y CI/CD"
resources: []
---

# Laboratorio 6.1: Proxy Inverso Local con Nginx, Certificado TLS Autofirmado y Cabeceras Seguras

> **Regla de seguridad y ética:** Ejecuta este laboratorio únicamente en activos propios, redes aisladas, máquinas virtuales locales o datasets de prueba.

## 1. Objetivo y herramientas

- **Herramientas:** Docker, Nginx, OpenSSL, curl.
- **Propósito:** Configurar un entorno local HTTPS completo usando OpenSSL (certificado autofirmado de laboratorio) + Nginx frente a una API local.

## 2. Procedimiento guiado

1. Genera un certificado autofirmado exclusivamente para `localhost` con OpenSSL.
2. Configura Nginx en Docker para redirigir HTTP (8080) a HTTPS (8443) y añadir cabeceras de seguridad.
3. Verifica la respuesta y el certificado con `curl -k -I https://localhost:8443`.
4. Revisa los logs de acceso y error generados por Nginx.

## 3. Verificación y bitácora

Guarda tu bitácora en `fase-3-infraestructura/nivel-6-dominios-despliegue/laboratorios/bitacora-lab-6-1.md` respondiendo:

1. ¿Por qué el navegador advierte sobre un certificado autofirmado aunque la conexión esté cifrada?
2. ¿Qué cabeceras de seguridad verificaste en la respuesta HTTP?
3. ¿Cómo integrarías pruebas automáticas antes de desplegar un cambio en Nginx?

## 4. Entregables (25% del nivel)

- Evidencias generadas (logs, scripts, capturas o notebooks) en `recursos/`.
- Archivo `bitacora-lab-6-1.md` en `laboratorios/`.
