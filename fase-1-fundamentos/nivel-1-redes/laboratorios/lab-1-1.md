---
title: "Laboratorio 1.1: Captura y Análisis de Tráfico Local con Wireshark"
description: "Inspeccionar una consulta DNS y un handshake TCP/HTTPS en tu propio equipo utilizando filtros de visualización en Wireshark."
phase: 1
level: 1
lesson: 1
difficulty: "beginner"
estimatedTime: "75 minutos"
type: "lab"
status: "available"
objectives:
  - "Ejecutar un laboratorio guiado completo en entorno controlado y seguro."
  - "Documentar evidencias técnicas, métricas y conclusiones defensivas."
prerequisites:
  - "Ejercicios Prácticos 1.1: Redes y Comunicaciones"
resources: []
---

# Laboratorio 1.1: Captura y Análisis de Tráfico Local con Wireshark

> **Regla de seguridad y ética:** Ejecuta este laboratorio únicamente en activos propios, redes aisladas, máquinas virtuales locales o datasets de prueba.

## 1. Objetivo y herramientas

- **Herramientas:** Wireshark, PowerShell (entorno local propio).
- **Propósito:** Inspeccionar una consulta DNS y un handshake TCP/HTTPS en tu propio equipo utilizando filtros de visualización en Wireshark.

## 2. Procedimiento guiado

1. Inicia Wireshark en tu interfaz de red local activa.
2. Aplica el filtro de visualización `dns || tls.handshake`.
3. Desde PowerShell ejecuta `Resolve-DnsName example.com` y `Invoke-WebRequest https://example.com -UseBasicParsing`.
4. Detén la captura e inspecciona un paquete DNS (Query/Response) y el saludo TCP de 3 vías.
5. Exporta únicamente los paquetes filtrados de tu prueba (sin datos sensibles) o documenta los campos clave en tu bitácora.

## 3. Verificación y bitácora

Guarda tu bitácora en `fase-1-fundamentos/nivel-1-redes/laboratorios/bitacora-lab-1-1.md` respondiendo:

1. ¿Qué diferencia observas entre los datos visibles en una consulta DNS tradicional y una sesión HTTPS cifrada con TLS?
2. ¿Qué banderas TCP identificaste en los tres primeros paquetes de la conexión?
3. ¿Cómo ayuda un filtro de Wireshark a aislar tráfico sospechoso en una red de laboratorio?

## 4. Entregables (25% del nivel)

- Evidencias generadas (logs, scripts, capturas o notebooks) en `recursos/`.
- Archivo `bitacora-lab-1-1.md` en `laboratorios/`.
