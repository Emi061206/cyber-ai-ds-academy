---
title: "Lección 1.1: Modelos OSI y TCP/IP, Direccionamiento y Protocolos"
description: "Arquitectura de redes, IPv4/IPv6, subredes, DNS, DHCP, HTTP/HTTPS, TCP vs UDP y diagnóstico de tráfico en laboratorio."
phase: 1
level: 1
lesson: 1
difficulty: "beginner"
estimatedTime: "60 minutos"
type: "lesson"
status: "available"
objectives:
  - "Mapear protocolos reales a las capas de los modelos OSI y TCP/IP."
  - "Calcular subredes IPv4 y diferenciar TCP frente a UDP."
  - "Diagnosticar resolución DNS, puertos y rutas en red local."
prerequisites:
  - "Nivel 0: Fundamentos de informática"
resources: []
---

# Lección 1.1: Modelos OSI y TCP/IP, Direccionamiento y Protocolos

## 1. Contexto y objetivos

Toda infraestructura moderna, API, servidor o sistema de ciberseguridad depende de cómo viajan los paquetes entre nodos. Dominar capas, subredes y protocolos te permite diagnosticar fallos reales e interpretar tráfico de red.

### Mapa de temas del Nivel 1

- Modelo OSI
- Modelo TCP/IP
- IPv4 e IPv6
- Subredes
- DNS
- DHCP
- HTTP y HTTPS
- TCP y UDP
- Puertos y protocolos
- Routers y switches
- Firewalls
- Wireshark y análisis de tráfico en laboratorios

---

## 2. Fundamentos técnicos clave

- **Modelo OSI (7 capas) vs TCP/IP (4 capas):** Física, Enlace, Red (IP), Transporte (TCP/UDP), Sesión, Presentación y Aplicación (HTTP, DNS, SSH).
- **IPv4 y Subredes (CIDR):** Una dirección como `192.168.1.0/24` reserva 24 bits para red y 8 para hosts (254 direcciones útiles).
- **TCP vs UDP:** TCP establece conexión (handshake de 3 vías: SYN, SYN-ACK, ACK) y garantiza orden/entrega; UDP es ligero y sin conexión (DNS, streaming, VoIP).
- **Servicios esenciales:** DHCP asigna IP dinámicamente; DNS traduce nombres a IP; HTTPS cifra HTTP sobre TLS.

### Tabla de referencia rápida

| Protocolo | Puerto típico | Transporte | Uso principal |
| :--- | :---: | :---: | :--- |
| **DNS** | 53 | UDP / TCP | Resolución de nombres de dominio |
| **HTTP / HTTPS** | 80 / 443 | TCP | Tráfico web sin cifrar / cifrado TLS |
| **SSH** | 22 | TCP | Administración remota cifrada |
| **DHCP** | 67 / 68 | UDP | Asignación automática de IP |

---

## 3. Ejemplos prácticos y comandos / código

```powershell
# Ver configuración IP local, puerta de enlace y DNS
ipconfig /all

# Probar resolución DNS y conectividad básica
Resolve-DnsName example.com
Test-NetConnection -ComputerName example.com -Port 443
```

---

## 4. Enfoque de ingeniería y ciberseguridad

Comprender puertos abiertos, reglas de firewall y encabezados TCP/IP es indispensable para detectar escaneos no autorizados, tráfico anómalo y malas configuraciones en tu propia red de laboratorio.

---

## 5. Siguiente paso en el Nivel 1

1. Resuelve los **Ejercicios Teóricos 1.1** para validar comprensión conceptual.
2. Ejecuta los **Ejercicios Prácticos 1.1** y guarda tus evidencias en `fase-1-fundamentos/nivel-1-redes/recursos/`.
3. Completa el **Laboratorio 1.1** y el **Proyecto del Nivel 1**.
4. Registra tus entregas y calificación (mínimo **80/100**) en el panel del Nivel 1.
