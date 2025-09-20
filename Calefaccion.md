# 🔥 Calefacción — Control temporizado de salida digital

> 📍 **Módulo que gestiona el encendido y apagado automático de la calefacción del campanario.**  
> Permite activar la salida por un tiempo determinado, verificar su estado y temporizar su apagado.

---

## 📦 Funcionalidades principales

Este módulo encapsula el control de una salida digital dedicada a calefacción. Permite encenderla por un número de minutos, verificar el tiempo restante y apagarla automáticamente.

- ⚙️ Inicialización segura del pin como salida
- 🔥 Activación temporizada (`Enciende(nMinutos)`)
- ⏱️ Verificación automática del temporizador (`VerificarTemporizador`)
- 🛡️ Apagado seguro en destructor y por tiempo
- 🧠 Lectura de hora desde RTC (`getLocalTime`)
- 🐞 Trazas de depuración (`DBG_CALEFACCION`)

---

## 🔧 Clase `CALEFACCION`

| Método                      | Descripción técnica                                                       |
|-----------------------------|----------------------------------------------------------------------------|
| `CALEFACCION(int nPin)`     | Constructor: inicializa el pin como salida y estado OFF                   |
| `~CALEFACCION()`            | Destructor: apaga la calefacción por seguridad                            |
| `Enciende(int nMinutos)`    | Activa la calefacción por `nMinutos` si el RTC está disponible            |
| `Apaga()`                   | Apaga la calefacción y limpia el temporizador                             |
| `GetEstado()`               | Devuelve si la calefacción está encendida (`true`) o apagada (`false`)    |
| `VerificarTemporizador()`   | Calcula segundos restantes y apaga si el tiempo ha expirado               |

---

## 🔄 Flujo de temporización

```text
           ┌────────────────────────────┐
           │     Encender calefacción   │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Guardar hora de encendido  │
           └────────────────────────────┘
                    ↓
           ┌───────────────────────────────┐
           │ Verificar tiempo transcurrido │
           └───────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Si expirado → apagar       │
           └────────────────────────────┘
```

## 📚 Dependencias principales

| Archivo           | Propósito técnico                                                   |
|-------------------|----------------------------------------------------------------------|
| `Calefaccion.h`   | Declaraciones de la clase `CALEFACCION`                             |
| `Arduino.h`       | Control de pines (`pinMode`, `digitalWrite`)                        |
| `time.h`          | Estructura `tm` y funciones de tiempo (`getLocalTime`, `mktime`)    |
| `Debug.h`         | Trazas de depuración (`DBG_CALEFACCION`)                            |
| `Configuracion.h` | Parámetros del sistema (`MAX_MINUTES`, `BIT_CALEFACCION`, etc.)     |

## 🛡️ Validaciones implementadas

✅ Verificación de hora RTC antes de encender

✅ Apagado automático al finalizar temporizador

✅ Limpieza segura de estructura tm

✅ Trazas informativas en cada paso

## 🧪 Ejemplo de uso

```cpp

CALEFACCION calef(4);         // Pin 4 como salida
calef.Enciende(15);           // Enciende por 15 minutos

// En loop
double restantes = calef.VerificarTemporizador(); // Verifica si debe apagarse
```

## ✅ Resumen

El módulo Calefacción permite controlar una salida digital con temporización segura, ideal para sistemas que requieren activación por tiempo limitado. Su integración con RTC y trazas de depuración lo hacen confiable y fácil de mantener.

## 👤 Autor

Julian Salas Bartolomé

Versión: 2.0 (14/09/2025)