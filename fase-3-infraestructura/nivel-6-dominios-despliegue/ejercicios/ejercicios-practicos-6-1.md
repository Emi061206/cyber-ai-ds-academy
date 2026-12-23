---
title: "Ejercicios Prácticos 6.1: Dominios, Nginx, TLS y CI/CD"
description: "Actividades prácticas locales y reproducibles para aplicar los temas del Nivel 6."
phase: 3
level: 6
lesson: 1
difficulty: "intermediate"
estimatedTime: "60 minutos"
type: "exercise"
status: "available"
objectives:
  - "Aplicar en un entorno local controlado los comandos, herramientas o código del Nivel 6."
  - "Generar evidencias verificables y versionarlas en Git."
prerequisites:
  - "Lección 6.1: DNS, Proxies Inversos (Nginx/Apache), TLS/HTTPS y Pipelines CI/CD"
  - "Ejercicios Teóricos 6.1: Dominios, Nginx, TLS y CI/CD"
resources: []
---

# Ejercicios Prácticos 6.1: Dominios, Nginx, TLS y CI/CD

> **Entorno autorizado:** Realiza todas las prácticas exclusivamente en tu equipo local, WSL2, máquinas virtuales propias, contenedores Docker o datos sintéticos.  
> **Dónde guardar evidencias:** `fase-3-infraestructura/nivel-6-dominios-despliegue/recursos/`

---

## Ejercicio 1 — Consulta de registros DNS reales

Usa `Resolve-DnsName` o `dig` para consultar registros `A`, `AAAA`, `NS` y `TXT` de un dominio público de documentación (ej. `example.com`) y documenta cada respuesta.

---

## Ejercicio 2 — Configuración local de Nginx como proxy inverso

Levanta Nginx en Docker reenviando peticiones a un servicio backend local y verifica las cabeceras de seguridad con `curl -I http://localhost:8080`.

---

## Ejercicio 3 — Diseño de workflow CI

Redacta un archivo YAML de ejemplo de pipeline CI que ejecute instalación, chequeo de tipos y pruebas automatizadas (sin credenciales embebidas).

---

## Evidencia de entrega

Registra en el **Buzón de Entregas del Nivel 6**:
- Tu archivo `respuestas-practicas-6-1.md` con capturas o salidas de consola.
- Los scripts, configuraciones o notebooks generados en `recursos/`.
