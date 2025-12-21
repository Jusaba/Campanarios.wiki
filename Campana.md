# 🔔 Campana — Control físico de salida digital

> 📍 **Módulo que gestiona el pin de salida asociado a una campana física.**  
> Permite activar la campana durante un tiempo definido, asegurando su desactivación segura.

---

## 📦 Funcionalidades principales

Este módulo encapsula el control de una campana conectada a un pin digital. Se inicializa en modo salida, se activa por un tiempo predeterminado y se apaga automáticamente.

- ⚙️ Inicialización segura del pin como salida
- 🔔 Activación de la campana (`Toca()`)
- ⏱️ Tiempo de activación definido por `TiempoBadajoOn`
- 🛡️ Desactivación automática en el destructor
- 🐞 Trazas de depuración (`DBG_CAMPANA_PRINTF`)

---

## 🔧 Clase `CAMPANA`

| Método              | Descripción técnica                                                  |
|---------------------|----------------------------------------------------------------------|
| `CAMPANA(int nPin)` | Constructor: inicializa el pin como salida                          |
| `~CAMPANA()`        | Destructor: apaga el pin por seguridad                              |
| `Toca()`            | Activa el pin durante `TiempoBadajoOn` milisegundos                 |

---

## 🧩 Flujo de ejecución de `Toca()`

```text
           ┌────────────────────────────┐
           │     Activar pin HIGH       │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Esperar `TiempoBadajoOn`   │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │     Desactivar pin LOW     │
           └────────────────────────────┘
```

## 📚 Dependencias principales

| Archivo           | Propósito técnico                                                   |
|-------------------|----------------------------------------------------------------------|
| `Campana.h`       | Declaraciones de la clase `CAMPANA`                                 |
| `Arduino.h`       | Funciones básicas de control de pines (`pinMode`, `digitalWrite`)   |
| `Debug.h`         | Trazas de depuración (`DBG_CAMPANA_*`)                         |
| `Configuracion.h` | Constante `TiempoBadajoOn` para duración del toque                  |


## 🛡️ Seguridad implementada

✅ Apagado automático del pin en el destructor

✅ Tiempo de activación controlado por constante

✅ Trazas informativas para depuración

## 🧪 Ejemplo de uso

```cpp
    CAMPANA campana1(5);   // Pin 5 como salida
    campana1.Toca();       // Activa la campana durante 200 ms
```

✅ Resumen

El módulo Campana encapsula el control físico de una salida digital para activar una campana. Su diseño simple y seguro garantiza que el pin se apague correctamente y que el tiempo de activación sea consistente.

## 👤 Autor

Julian Salas Bartolomé

**Versión: 1.3.3 (Diciembre 2025)**