---
title: "Lección 7.1: Tríada CIA, Amenazas, Riesgos, Criptografía y Control de Acceso"
description: "Confidencialidad, integridad y disponibilidad, modelado de riesgos, autenticación vs autorización, cifrado simétrico/asimétrico y hashing seguro."
phase: 4
level: 7
lesson: 1
difficulty: "intermediate"
estimatedTime: "75 minutos"
type: "lesson"
status: "available"
objectives:
  - "Clasificar amenazas, vulnerabilidades y controles según la tríada CIA."
  - "Diferenciar cifrado simétrico, cifrado asimétrico y hashing criptográfico con sal."
  - "Aplicar autenticación robusta (MFA) y autorización de mínimo privilegio."
prerequisites:
  - "Nivel 1: Redes"
  - "Nivel 2: Sistemas operativos"
  - "Nivel 5: Servidores"
resources: []
---

# Lección 7.1: Tríada CIA, Amenazas, Riesgos, Criptografía y Control de Acceso

## 1. Contexto y objetivos

La ciberseguridad profesional comienza entendiendo qué activos proteges, qué riesgos existen y cómo funcionan los primitivos criptográficos y de control de acceso que sostienen la defensa moderna.

### Mapa de temas del Nivel 7

- Confidencialidad, integridad y disponibilidad
- Amenazas y vulnerabilidades
- Riesgos
- Autenticación
- Autorización
- Cifrado
- Hashing
- Gestión de contraseñas
- Seguridad de redes
- Seguridad de sistemas

---

## 2. Fundamentos técnicos clave

- **Tríada CIA:** Confidencialidad (solo autorizados leen), Integridad (datos no alterados sin autorización), Disponibilidad (sistema accesible cuando se requiere).
- **Riesgo:** Combinación de probabilidad de una amenaza explotando una vulnerabilidad y el impacto resultante.
- **Cifrado vs Hashing:** El cifrado (AES-256, RSA/ECC) es reversible con clave; el hashing (SHA-256 para integridad; Argon2id/bcrypt para contraseñas) es unidireccional.
- **AuthN vs AuthZ:** Autenticación verifica quién eres; Autorización decide qué puedes hacer.

### Tabla de referencia rápida

| Primitivo | Propósito | Algoritmo recomendado |
| :--- | :--- | :--- |
| Cifrado simétrico | Confidencialidad rápida de datos | AES-256-GCM / ChaCha20 |
| Cifrado asimétrico | Intercambio de claves y firmas | Ed25519 / RSA-2048+ |
| Hash de integridad | Verificar archivos sin alterar | SHA-256 / SHA-3 |
| Hash de contraseñas | Almacenar credenciales seguras | Argon2id / bcrypt |

---

## 3. Ejemplos prácticos y comandos / código

```python
import hashlib
from pathlib import Path

def calcular_sha256(ruta: str) -> str:
    h = hashlib.sha256()
    with Path(ruta).open("rb") as f:
        for bloque in iter(lambda: f.read(65536), b""):
            h.update(bloque)
    return h.hexdigest()
```

---

## 4. Enfoque de ingeniería y ciberseguridad

Nunca almacenes contraseñas en texto plano ni con MD5/SHA-1 sin sal. Combina hashing lento con sal única por usuario (Argon2id) y autenticación multifactor (MFA).

---

## 5. Siguiente paso en el Nivel 7

1. Resuelve los **Ejercicios Teóricos 7.1** para validar comprensión conceptual.
2. Ejecuta los **Ejercicios Prácticos 7.1** y guarda tus evidencias en `fase-4-ciberseguridad/nivel-7-fundamentos/recursos/`.
3. Completa el **Laboratorio 7.1** y el **Proyecto del Nivel 7**.
4. Registra tus entregas y calificación (mínimo **80/100**) en el panel del Nivel 7.
