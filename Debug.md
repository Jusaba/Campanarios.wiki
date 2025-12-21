# 🐞 Debug — Sistema centralizado de logging

> 📍 **Sistema modular de debug para trazabilidad y depuración del proyecto Campanario.**
> Permite activar/desactivar logging por módulo mediante directivas de preprocesador.

---

## 📦 Funcionalidades principales

Este archivo centraliza toda la configuración de debug del proyecto, proporcionando macros específicas para cada módulo que pueden activarse o desactivarse individualmente.

- 🔧 Activación/desactivación por módulo
- 📝 Macros uniformes para logging
- 🏷️ Prefijos identificativos por módulo
- 🧰 Clase helper con utilidades avanzadas
- ⚡ Overhead cero cuando está desactivado
- 🔄 Formato consistente en todo el proyecto

---

## 🎚️ Flags de activación

Cada módulo tiene su propio flag que puede comentarse/descomentarse:

```cpp
// Debug general del sistema
#define DEBUG                       // Debug general

// Debug específico por módulos
//#define DEBUGI2C                  // Debug general I2C
//#define DEBUGI2CREQUEST           // Debug requests I2C
//#define DEBUGI2CSECUENCIA         // Debug secuencias I2C

#define DEBUGINO                    // Debug módulo INO principal

//#define DEBUGAUXILIAR             // Debug módulo Auxiliar
//#define DEBUGPROTECCION           // Debug protección campanadas
//#define DEBUGACCIONES             // Debug acciones de alarmas
#define DEBUGSERVIDOR               // Debug servidor web
//#define DEBUGDNS                  // Debug servicio DNS
#define DEBUGWIFI                   // Debug conexión WiFi
//#define DEBUGALARMAS              // Debug sistema alarmas
//#define DEBUGCAMPANARIO           // Debug campanario
//#define DEBUGRTC                  // Debug RTC
//#define DEBUGAP                   // Debug modo AP
//#define DEBUGCALEFACCION          // Debug calefacción
//#define DEBUGCAMPANA              // Debug campanas
//#define DEBUGTELEGRAM             // Debug Telegram
//#define DBG_ALARMS_ENABLED        // Debug alarmas personalizadas
#define DEBUGOTA                    // Debug OTA
```

---

## 📋 Macros disponibles por módulo

### Debug general

```cpp
#ifdef DEBUG
    DBG(msg)                    // Mensaje con salto de línea
    DBG_PRINT(msg)              // Mensaje sin salto de línea
    DBG_PRINTF(fmt, ...)        // Formato printf
#endif
```

### Debug I2C

| Flag | Prefijo | Macros |
|------|---------|--------|
| `DEBUGI2C` | `[I2C]` | `DBG_I2C()`, `DBG_I2C_PRINTF()` |
| `DEBUGI2CREQUEST` | `[I2C-REQ]` | `DBG_I2C_REQ()`, `DBG_I2C_REQ_PRINTF()` |
| `DEBUGI2CSECUENCIA` | `[I2C-SEQ]` | `DBG_I2C_SEQ()`, `DBG_I2C_SEQ_PRINTF()` |

### Debug por componente

| Flag | Prefijo | Macros |
|------|---------|--------|
| `DEBUGINO` | `[INO]` | `DBG_INO()`, `DBG_INO_PRINT()`, `DBG_INO_PRINTF()` |
| `DEBUGAUXILIAR` | `[AUX]` | `DBG_AUX()`, `DBG_AUX_PRINTF()` |
| `DEBUGPROTECCION` | `[PROT]` | `DBG_PROT()`, `DBG_PROT_PRINTF()` |
| `DEBUGACCIONES` | `[ACCIONES]` | `DBG_ACCIONES()`, `DBG_ACCIONES_PRINT()`, `DBG_ACCIONES_PRINTF()` |
| `DEBUGSERVIDOR` | `[SRV]` | `DBG_SRV()`, `DBG_SRV_PRINTF()` |
| `DEBUGDNS` | `[DNS]` | `DBG_DNS()`, `DBG_DNS_PRINT()`, `DBG_DNS_PRINTF()` |
| `DEBUGWIFI` | `[WIFI]` | `DBG_WIFI()`, `DBG_WIFI_PRINT()`, `DBG_WIFI_PRINTF()` |
| `DEBUGALARMAS` | `[ALM]` | `DBG_ALM()`, `DBG_ALM_PRINTF()` |
| `DEBUGCAMPANARIO` | `[CAMPANARIO]` | `DBG_CAM()`, `DBG_CAM_PRINT()`, `DBG_CAM_PRINTF()` |
| `DEBUGRTC` | `[RTC]` | `DBG_RTC()`, `DBG_RTC_PRINT()`, `DBG_RTC_PRINTF()` |
| `DEBUGAP` | `[AP]` | `DBG_AP()`, `DBG_AP_PRINT()`, `DBG_AP_PRINTF()` |
| `DEBUGCALEFACCION` | `[CALEFACCION]` | `DBG_CALEFACCION()`, `DBG_CALEFACCION_PRINT()`, `DBG_CALEFACCION_PRINTF()` |
| `DEBUGCAMPANA` | `[CAMPANA]` | `DBG_CAMPANA()`, `DBG_CAMPANA_PRINT()`, `DBG_CAMPANA_PRINTF()` |
| `DEBUGTELEGRAM` | `[TELEGRAM]` | `DBG_TELEGRAM()`, `DBG_TELEGRAM_PRINT()`, `DBG_TELEGRAM_PRINTF()` |
| `DBG_ALARMS_ENABLED` | `[ALARMS]` | `DBG_ALARMS()`, `DBG_ALARMS_PRINTF()` |
| `DEBUGOTA` | `[OTA]` | `DBG_OTA()`, `DBG_OTA_PRINT()`, `DBG_OTA_PRINTF()` |

---

## 🧰 Clase DebugHelper

Proporciona utilidades avanzadas de debug:

```cpp
class DebugHelper {
public:
    // Muestra memoria libre
    static void printFreeHeap();

    // Muestra información del sistema
    static void printSystemInfo();

    // Debug de arrays
    template<typename T>
    static void printArray(const char* name, T* array, size_t size);
};
```

### printFreeHeap()

```cpp
DebugHelper::printFreeHeap();
// Salida: [DEBUG] Memoria libre: 123456 bytes
```

### printSystemInfo()

```cpp
DebugHelper::printSystemInfo();
// Salida:
// [DEBUG] === INFORMACIÓN DEL SISTEMA ===
// [DEBUG] CPU Freq: 240 MHz
// [DEBUG] Flash Size: 4194304 bytes
// [DEBUG] Free Heap: 123456 bytes
// [DEBUG] Chip ID: AABBCCDD
// [DEBUG] ================================
```

### printArray()

```cpp
uint8_t datos[] = {1, 2, 3, 4, 5};
DebugHelper::printArray("datos", datos, 5);
// Salida: [DEBUG] Array datos [5]: 1 2 3 4 5
```

---

## 🧪 Ejemplos de uso

### Uso básico

```cpp
#include "Debug.h"

void miFuncion() {
    DBG_INO("Iniciando función...");

    int valor = 42;
    DBG_INO_PRINTF("Valor calculado: %d", valor);

    DBG_INO("Función completada");
}
```

### Salida en Serial Monitor

```
[INO] Iniciando función...
[INO] Valor calculado: 42
[INO] Función completada
```

### Debug condicional por contexto

```cpp
void procesarI2C() {
    DBG_I2C("Iniciando comunicación I2C");

    // Enviar comando
    DBG_I2C_REQ_PRINTF("Enviando comando: 0x%02X", comando);

    // Recibir respuesta
    DBG_I2C_SEQ_PRINTF("Secuencia recibida: %d", secuencia);
}
```

---

## 🔄 Patrón de implementación

Cada macro sigue el mismo patrón:

```cpp
#ifdef DEBUGMODULO
    #define DBG_MOD(msg) Serial.println(String("[MOD] ") + msg)
    #define DBG_MOD_PRINTF(fmt, ...) Serial.printf("[MOD] " fmt "\n", ##__VA_ARGS__)
#else
    #define DBG_MOD(msg)
    #define DBG_MOD_PRINTF(fmt, ...)
#endif
```

Cuando el flag está desactivado:
- Las macros se expanden a nada
- No hay overhead en tiempo de ejecución
- El compilador elimina el código muerto

---

## ⚙️ Configuración recomendada

### Durante desarrollo

```cpp
#define DEBUG
#define DEBUGINO
#define DEBUGSERVIDOR
#define DEBUGWIFI
```

### Para depurar I2C

```cpp
#define DEBUGI2C
#define DEBUGI2CREQUEST
#define DEBUGI2CSECUENCIA
```

### Para depurar alarmas

```cpp
#define DEBUGALARMAS
#define DBG_ALARMS_ENABLED
#define DEBUGACCIONES
```

### Para producción

```cpp
// Comentar todos los #define DEBUG*
```

---

## 📊 Impacto en memoria

| Configuración | Flash aprox. | RAM aprox. |
|---------------|--------------|------------|
| Sin debug | Base | Base |
| Solo DEBUG | +2-5 KB | +100 bytes |
| Todos activos | +15-25 KB | +500 bytes |

---

## ⚠️ Consideraciones

- ❗ Cada módulo tiene sus propias macros (no mezclar)
- ❗ Las macros `_PRINTF` usan formato printf de C
- ❗ Los mensajes se envían por Serial a 9600 baudios
- ❗ Activar muchos módulos puede saturar el buffer serial
- ❗ En producción, desactivar debug para ahorrar memoria

---

## 🔧 Añadir nuevo módulo de debug

1. Añadir flag en la sección de configuración:
```cpp
//#define DEBUGNUEVOMODULO
```

2. Añadir macros correspondientes:
```cpp
#ifdef DEBUGNUEVOMODULO
    #define DBG_NUEVO(msg) Serial.println(String("[NUEVO] ") + msg)
    #define DBG_NUEVO_PRINTF(fmt, ...) Serial.printf("[NUEVO] " fmt "\n", ##__VA_ARGS__)
#else
    #define DBG_NUEVO(msg)
    #define DBG_NUEVO_PRINTF(fmt, ...)
#endif
```

---

## ✅ Resumen

El sistema de debug centralizado permite una depuración granular y eficiente del proyecto. Su diseño modular facilita activar solo los módulos necesarios, minimizando el impacto en memoria y rendimiento mientras proporciona trazabilidad completa cuando se requiere.

---

## 👤 Autor

Julian Salas Bartolomé

**Versión: 1.0 (Diciembre 2025)**
