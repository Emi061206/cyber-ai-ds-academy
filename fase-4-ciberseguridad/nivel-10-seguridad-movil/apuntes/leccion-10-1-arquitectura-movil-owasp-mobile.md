---
title: "Lección 10.1: Arquitectura Android/iOS, Sandbox, Permisos y OWASP Mobile"
description: "Modelo de seguridad en Android e iOS, aislamiento de aplicaciones (sandbox), almacenamiento seguro, comunicaciones TLS y análisis en emuladores controlados."
phase: 4
level: 10
lesson: 1
difficulty: "advanced"
estimatedTime: "75 minutos"
type: "lesson"
status: "available"
objectives:
  - "Comprender el aislamiento por proceso/UID (sandbox) y el sistema de permisos en Android e iOS."
  - "Identificar fallos comunes de OWASP Mobile (almacenamiento inseguro, permisos excesivos, tráfico sin cifrar)."
  - "Realizar análisis estático básico de APKs de laboratorio en un emulador controlado."
prerequisites:
  - "Nivel 8: Hacking ético y OWASP"
  - "Nivel 9: Seguridad de servidores y datos"
resources: []
---

# Lección 10.1: Arquitectura Android/iOS, Sandbox, Permisos y OWASP Mobile

## 1. Contexto y objetivos

Los dispositivos móviles concentran identidad, banca y comunicaciones. Analizar su arquitectura de aislamiento y las buenas prácticas OWASP MASVS/Mobile permite diseñar y auditar apps seguras.

### Mapa de temas del Nivel 10

- Arquitectura Android e iOS
- Permisos
- Sandbox
- Seguridad de almacenamiento
- Seguridad de aplicaciones móviles
- Protección de comunicaciones
- Análisis estático y dinámico en entornos controlados
- OWASP Mobile
- Protección de datos móviles

---

## 2. Fundamentos técnicos clave

- **Sandbox móvil:** En Android cada app recibe un UID único de Linux y su directorio privado (`/data/data/<paquete>`); en iOS el kernel impone contenedores aislados y firma obligatoria.
- **Almacenamiento seguro:** Nunca guardar tokens o contraseñas en `SharedPreferences` sin cifrar o almacenamiento externo; usar Android Keystore / iOS Keychain.
- **Comunicaciones:** Obligar HTTPS/TLS moderno (`usesCleartextTraffic="false"`) y configuración de seguridad de red.
- **Análisis estático vs dinámico:** Estático inspecciona manifiesto, permisos y recursos sin ejecutar; dinámico observa comportamiento en un emulador aislado.

### Tabla de referencia rápida

| Riesgo OWASP Mobile | Ejemplo común | Mitigación recomendada |
| :--- | :--- | :--- |
| Almacenamiento inseguro | Tokens en texto plano en SQLite/XML | Android Keystore / EncryptedSharedPreferences |
| Comunicación insegura | Tráfico HTTP sin TLS | `usesCleartextTraffic="false"` + TLS 1.3 |
| Permisos excesivos | Pedir ubicación/contactos innecesarios | Principio de mínimo privilegio |
| Secretos embebidos | API keys privadas en el APK | Mover secretos al backend |

---

## 3. Ejemplos prácticos y comandos / código

```xml
<!-- Ejemplo de configuración segura en AndroidManifest.xml -->
<application
    android:allowBackup="false"
    android:usesCleartextTraffic="false"
    android:networkSecurityConfig="@xml/network_security_config">
</application>
```

---

## 4. Enfoque de ingeniería y ciberseguridad

Todo análisis móvil se realiza exclusivamente sobre aplicaciones propias o apps educativas deliberadamente vulnerables instaladas en un emulador Android (AVD) aislado.

---

## 5. Siguiente paso en el Nivel 10

1. Resuelve los **Ejercicios Teóricos 10.1** para validar comprensión conceptual.
2. Ejecuta los **Ejercicios Prácticos 10.1** y guarda tus evidencias en `fase-4-ciberseguridad/nivel-10-seguridad-movil/recursos/`.
3. Completa el **Laboratorio 10.1** y el **Proyecto del Nivel 10**.
4. Registra tus entregas y calificación (mínimo **80/100**) en el panel del Nivel 10.
