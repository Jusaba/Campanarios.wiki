# 📡 OTAServicio — Actualización remota del firmware

> 📍 **Sistema de actualización Over-The-Air (OTA) integrado con GitHub Releases.**
> Permite actualizar el firmware y sistema de archivos SPIFFS de forma remota sin acceso físico al dispositivo.

---

## 📦 Funcionalidades principales

Este módulo implementa un sistema completo de actualización remota que descarga e instala nuevas versiones del firmware directamente desde los releases de GitHub.

- 📥 Descarga de firmware desde GitHub Releases
- 📂 Actualización de SPIFFS (archivos web, configuración)
- 🔄 Auto-update configurable (comprobación periódica)
- 📊 Seguimiento de progreso con callbacks
- 🔒 Verificación de versiones (evita downgrades)
- ⚡ Actualización asíncrona (no bloquea WebSocket)
- 🛡️ Manejo robusto de errores y timeouts

---

## 🔧 Configuración

La configuración se encuentra en `Configuracion.h` dentro del namespace `Config::OTA`:

```cpp
namespace OTA {
    // Versión del firmware actual
    inline String FIRMWARE_VERSION = "1.3.3";

    // Configuración GitHub
    inline String GITHUB_OWNER = "Jusaba";
    inline String GITHUB_REPO = "Campanarios";

    // Tamaños máximos (esquema 'default')
    constexpr size_t MAX_FIRMWARE_SIZE = 1310720;  // 1.25 MB
    constexpr size_t MAX_SPIFFS_SIZE = 1441792;    // ~1.4 MB

    // Auto-update
    constexpr unsigned long AUTO_UPDATE_INTERVAL_HOURS = 24;
    constexpr unsigned long UPDATE_CHECK_TIMEOUT_MS = 10000;
    inline bool AUTO_UPDATE_ENABLED = false;  // Activar vía web
}
```

---

## 🧩 Estados de actualización

```cpp
enum OTAState {
    OTA_IDLE,                  // Sin actividad
    OTA_CHECKING,              // Comprobando versión
    OTA_DOWNLOADING_FIRMWARE,  // Descargando firmware
    OTA_DOWNLOADING_SPIFFS,    // Descargando SPIFFS
    OTA_INSTALLING,            // Instalando actualización
    OTA_SUCCESS,               // Actualización exitosa
    OTA_ERROR                  // Error durante el proceso
};
```

---

## 🔍 Estructura VersionInfo

Contiene información sobre la versión disponible en GitHub:

```cpp
struct VersionInfo {
    bool newVersionAvailable;   // ¿Hay versión nueva?
    String latestVersion;       // Versión más reciente
    String currentVersion;      // Versión actual
    String firmwareUrl;         // URL del firmware.bin
    String spiffsUrl;           // URL del spiffs.bin
    size_t firmwareSize;        // Tamaño del firmware
    size_t spiffsSize;          // Tamaño del SPIFFS
    String releaseNotes;        // Notas de la versión
};
```

---

## 🧠 Clase OTAServicio

### Métodos públicos

| Método | Descripción |
|--------|-------------|
| `begin()` | Inicializa el servicio OTA |
| `checkForUpdates()` | Comprueba si hay nueva versión en GitHub |
| `isNewVersionAvailable(version)` | Compara versiones |
| `updateFirmware(url, size)` | Descarga e instala firmware |
| `updateSPIFFS(url, size)` | Descarga e instala SPIFFS |
| `performFullUpdate(info)` | Actualización completa (firmware + SPIFFS) |
| `performFullUpdateAsync(info)` | Actualización asíncrona |
| `enableAutoUpdate(enable)` | Activa/desactiva auto-update |
| `checkAutoUpdate()` | Comprueba y ejecuta auto-update si procede |
| `getState()` | Devuelve estado actual |
| `getProgress()` | Devuelve progreso (0-100) |
| `getLastError()` | Devuelve último error |
| `getCurrentVersion()` | Devuelve versión actual del firmware |

### Callbacks

```cpp
typedef void (*ProgressCallback)(int progress, const char* message);
typedef void (*ErrorCallback)(const char* error);
typedef void (*SuccessCallback)(const char* version);

void setProgressCallback(ProgressCallback cb);
void setErrorCallback(ErrorCallback cb);
void setSuccessCallback(SuccessCallback cb);
```

---

## 🔄 Flujo de actualización

```text
        ┌────────────────────────┐
        │    checkForUpdates()   │
        └────────────────────────┘
                   ↓
        ┌────────────────────────┐
        │  Consultar GitHub API  │
        │  /repos/.../releases   │
        └────────────────────────┘
                   ↓
        ┌────────────────────────┐
        │  Comparar versiones    │
        │  (semver comparison)   │
        └────────────────────────┘
                   ↓
        ┌────────────────────────┐
        │  ¿Nueva versión?       │───No──→ [Fin]
        └────────────────────────┘
                   ↓ Sí
        ┌────────────────────────┐
        │  Descargar firmware    │
        └────────────────────────┘
                   ↓
        ┌────────────────────────┐
        │  Escribir en flash     │
        └────────────────────────┘
                   ↓
        ┌────────────────────────┐
        │  Descargar SPIFFS      │
        └────────────────────────┘
                   ↓
        ┌────────────────────────┐
        │  Escribir partición    │
        └────────────────────────┘
                   ↓
        ┌────────────────────────┐
        │       Reiniciar        │
        └────────────────────────┘
```

---

## 🧪 Uso en el sistema

### Inicialización (setup)

```cpp
// Inicializar servicio OTA
OTA.begin();
OTA.enableAutoUpdate(Config::OTA::AUTO_UPDATE_ENABLED);
DBG_INO("Servicio OTA inicializado.");
```

### Comprobación periódica (loop)

```cpp
// Comprobar actualizaciones OTA automáticas
OTA.checkAutoUpdate();
```

### Actualización manual (desde WebSocket)

```cpp
VersionInfo info = OTA.checkForUpdates();
if (info.newVersionAvailable) {
    OTA.performFullUpdateAsync(info);
}
```

---

## 🌐 Integración con GitHub

### Estructura del Release

Para que OTA funcione correctamente, cada release en GitHub debe contener:

1. **Tag de versión**: Formato semántico (ej: `v1.3.3`)
2. **firmware.bin**: Binario del firmware compilado
3. **spiffs.bin**: Imagen del sistema de archivos SPIFFS

### API utilizada

```
GET https://api.github.com/repos/{owner}/{repo}/releases/latest
```

Respuesta parseada para obtener:
- Versión del tag
- URLs de descarga de assets
- Tamaños de archivos
- Notas del release

---

## 📚 Dependencias

| Librería | Propósito |
|----------|-----------|
| `WiFiClientSecure.h` | Conexión HTTPS a GitHub |
| `HTTPClient.h` | Peticiones HTTP |
| `ArduinoJson.h` | Parseo de respuesta API |
| `Update.h` | Escritura en flash |
| `SPIFFS.h` | Sistema de archivos |
| `esp_task_wdt.h` | Watchdog durante descarga |

---

## ⚠️ Limitaciones

- ❗ Requiere conexión WiFi estable
- ❗ La descarga puede tardar varios minutos
- ❗ El dispositivo se reinicia automáticamente tras la actualización
- ❗ No soporta rollback automático (manual desde GitHub)
- ❗ Tamaño máximo de firmware: 1.25 MB
- ❗ Tamaño máximo de SPIFFS: 1.4 MB

---

## 🐞 Debug

Activar debug de OTA en `Debug.h`:

```cpp
#define DEBUGOTA  // Activa macros DBG_OTA_*
```

Macros disponibles:
- `DBG_OTA(msg)` - Mensaje simple
- `DBG_OTA_PRINT(msg)` - Sin salto de línea
- `DBG_OTA_PRINTF(fmt, ...)` - Formato printf

---

## ✅ Resumen

El sistema OTA permite mantener el firmware actualizado de forma remota, reduciendo la necesidad de acceso físico al dispositivo. Su integración con GitHub Releases facilita la gestión de versiones y la distribución de actualizaciones a múltiples dispositivos.

---

## 👤 Autor

Julian Salas Bartolomé

**Versión: 1.0 (Diciembre 2025)**
