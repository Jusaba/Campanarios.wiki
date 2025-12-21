# 📱 TelegramServicio — Notificaciones push a Telegram

> 📍 **Sistema de notificaciones por Telegram para el campanario.**
> Permite enviar alertas y notificaciones sobre eventos del sistema a un canal o chat de Telegram.

---

## 📦 Funcionalidades principales

Este módulo implementa un cliente ligero de Telegram que envía notificaciones sobre eventos importantes del campanario sin necesidad de recibir comandos.

- 📤 Envío de notificaciones push a Telegram
- 🔔 Notificaciones configurables por tipo de evento
- 🏷️ Identificación del campanario en cada mensaje
- ⚡ Activación/desactivación dinámica por evento
- 🔒 Notificaciones silenciosas (sin sonido en el móvil)
- 🧠 Codificación URL automática de mensajes

---

## 🔧 Configuración

La configuración se encuentra en `Configuracion.h` dentro del namespace `Config::Telegram`:

```cpp
namespace Telegram {
    // Credenciales del bot
    const String BOT_TOKEN = "xxxx:yyyy";     // Token del bot
    const String CHAT_ID = "-123456789";      // ID del chat/canal

    // Identificación del campanario
    inline String CAMPANARIO_NOMBRE = "";     // Nombre (configurable vía web)
    inline String CAMPANARIO_ID = "";         // ID único
    inline String CAMPANARIO_UBICACION = "";  // Ubicación

    // Métodos de activación (para identificar origen)
    constexpr int METODO_ACTIVACION_MANUAL = 0;
    constexpr int METODO_ACTIVACION_WEB = 1;
    constexpr int METODO_ACTIVACION_ALARMA_PROGRAMADA = 2;
    constexpr int METODO_ACTIVACION_SISTEMA = 3;
    constexpr int METODO_ACTIVACION_OFF = 9;

    // Flags de notificaciones (configurables vía web)
    inline bool NOTIFICACION_START = false;
    inline bool NOTIFICACION_ERRORES = false;
    inline bool NOTIFICACION_ALARMAS = false;
    inline bool NOTIFICACION_CALEFACCION_ON = false;
    inline bool NOTIFICACION_CALEFACCION_OFF = false;
    inline bool NOTIFICACION_MISA = false;
    inline bool NOTIFICACION_DIFUNTOS = false;
    inline bool NOTIFICACION_FIESTA = false;
    inline bool NOTIFICACION_STOP = false;
    inline bool NOTIFICACION_INTERNET_RECONEXION = false;
    inline bool NOTIFICACION_HORA = false;
    inline bool NOTIFICACION_MEDIAHORA = false;
    inline bool NOTIFICACION_NTP_SYNC = false;
    inline bool NOTIFICACION_DNS_UPDATE = false;
    inline bool NOTIFICACION_ALARMA_PROGRAMADA = false;
}
```

---

## 🧠 Clase TelegramServicio

### Métodos públicos

| Método | Descripción |
|--------|-------------|
| `begin(token, chatId, campanarioId)` | Inicializa el servicio con credenciales |
| `sendNotification(message)` | Envía notificación genérica |
| `sendStartupNotification()` | Notifica arranque del sistema |
| `SendReconexionNotification()` | Notifica reconexión a Internet |
| `sendStopNotification(metodo)` | Notifica parada de secuencia |
| `sendCalefaccionOnNotification(metodo)` | Notifica encendido de calefacción |
| `sendCalefaccionOffNotification(metodo)` | Notifica apagado de calefacción |
| `sendHoraNotification(horaStr)` | Notifica toque de hora |
| `sendMediaHoraNotification(horaStr)` | Notifica toque de media hora |
| `sendSequenceNotification(name, metodo)` | Notifica ejecución de secuencia |
| `sendMsgNotification(message)` | Envía mensaje personalizado |
| `sendNtpSyncNotification()` | Notifica sincronización NTP |
| `sendDnsUpdateNotification(domain)` | Notifica actualización DNS |
| `sendAlarmaProgramadaNotification(desc)` | Notifica ejecución de alarma |
| `isEnabled()` | Devuelve si el servicio está activo |

---

## 🔄 Flujo de envío

```text
        ┌────────────────────────┐
        │  sendNotification()    │
        └────────────────────────┘
                   ↓
        ┌────────────────────────┐
        │  ¿Flag habilitado?     │───No──→ [Fin]
        └────────────────────────┘
                   ↓ Sí
        ┌────────────────────────┐
        │  Construir mensaje     │
        │  + ID campanario       │
        └────────────────────────┘
                   ↓
        ┌────────────────────────┐
        │  urlEncode(mensaje)    │
        └────────────────────────┘
                   ↓
        ┌────────────────────────┐
        │  HTTP GET a Telegram   │
        │  /bot{token}/sendMessage
        └────────────────────────┘
                   ↓
        ┌────────────────────────┐
        │  Verificar respuesta   │
        └────────────────────────┘
```

---

## 📋 Tipos de notificaciones

### Notificaciones de sistema

| Evento | Flag de configuración | Ejemplo de mensaje |
|--------|----------------------|-------------------|
| Arranque | `NOTIFICACION_START` | "🔔 Campanario iniciado" |
| Reconexión | `NOTIFICACION_INTERNET_RECONEXION` | "🌐 Conexión restablecida" |
| Sync NTP | `NOTIFICACION_NTP_SYNC` | "🕐 Hora sincronizada" |
| DNS Update | `NOTIFICACION_DNS_UPDATE` | "🌍 DNS actualizado: domain.com" |

### Notificaciones de secuencias

| Evento | Flag de configuración | Ejemplo de mensaje |
|--------|----------------------|-------------------|
| Misa | `NOTIFICACION_MISA` | "⛪ Secuencia Misa ejecutada (Manual)" |
| Difuntos | `NOTIFICACION_DIFUNTOS` | "🕯️ Secuencia Difuntos ejecutada (Web)" |
| Fiesta | `NOTIFICACION_FIESTA` | "🎉 Secuencia Fiesta ejecutada (Alarma)" |
| Stop | `NOTIFICACION_STOP` | "🛑 Secuencia detenida" |

### Notificaciones de calefacción

| Evento | Flag de configuración | Ejemplo de mensaje |
|--------|----------------------|-------------------|
| Encendido | `NOTIFICACION_CALEFACCION_ON` | "🔥 Calefacción encendida (45 min)" |
| Apagado | `NOTIFICACION_CALEFACCION_OFF` | "❄️ Calefacción apagada" |

### Notificaciones horarias

| Evento | Flag de configuración | Ejemplo de mensaje |
|--------|----------------------|-------------------|
| Hora | `NOTIFICACION_HORA` | "🕐 Toque de hora: 12:00" |
| Media hora | `NOTIFICACION_MEDIAHORA` | "🕧 Toque de media: 12:30" |

---

## 🧪 Uso en el sistema

### Inicialización (setup)

```cpp
// Inicializar servicio Telegram (solo notificaciones)
telegramBot.begin(
    Config::Telegram::BOT_TOKEN,
    Config::Telegram::CHAT_ID,
    Config::Telegram::CAMPANARIO_NOMBRE
);

// Enviar notificación de arranque si está habilitada
if (Config::Telegram::NOTIFICACION_START) {
    telegramBot.sendStartupNotification();
}
```

### Uso desde Acciones.h

```cpp
void EjecutaSecuencia(uint8_t secuencia, int metodo) {
    switch(secuencia) {
        case Config::States::MISA:
            if (Config::Telegram::NOTIFICACION_MISA) {
                telegramBot.sendSequenceNotification("Misa", metodo);
            }
            break;
        // ...
    }
}
```

---

## 🔌 API de Telegram utilizada

### Endpoint

```
GET https://api.telegram.org/bot{TOKEN}/sendMessage?chat_id={CHAT_ID}&text={MESSAGE}
```

### Parámetros opcionales

- `disable_notification=true` - Notificación silenciosa
- `parse_mode=HTML` - Formato HTML en mensaje

---

## 🔐 Seguridad

- El token del bot debe mantenerse privado
- El chat_id puede ser un grupo (-123456789) o usuario (123456789)
- Las notificaciones silenciosas evitan spam sonoro
- El servicio se habilita/deshabilita dinámicamente

---

## 📚 Dependencias

| Librería | Propósito |
|----------|-----------|
| `HTTPClient.h` | Peticiones HTTP a API Telegram |
| `WiFi.h` | Conexión de red |
| `Configuracion.h` | Tokens y flags de configuración |
| `Debug.h` | Logging con `DBG_TELEGRAM_*` |

---

## 🐞 Debug

Activar debug de Telegram en `Debug.h`:

```cpp
#define DEBUGTELEGRAM  // Activa macros DBG_TELEGRAM_*
```

Macros disponibles:
- `DBG_TELEGRAM(msg)` - Mensaje simple
- `DBG_TELEGRAM_PRINT(msg)` - Sin salto de línea
- `DBG_TELEGRAM_PRINTF(fmt, ...)` - Formato printf

---

## ⚠️ Limitaciones

- ❗ Solo envío de mensajes (no recibe comandos)
- ❗ Requiere conexión WiFi activa
- ❗ Rate limiting de Telegram (30 msg/seg)
- ❗ Mensajes máximo 4096 caracteres
- ❗ Sin soporte para imágenes o archivos

---

## 🔧 Crear un bot de Telegram

1. Hablar con [@BotFather](https://t.me/BotFather)
2. Enviar `/newbot` y seguir instrucciones
3. Copiar el token generado
4. Obtener chat_id:
   - Para usuario: hablar con [@userinfobot](https://t.me/userinfobot)
   - Para grupo: añadir bot al grupo y usar API `/getUpdates`

---

## ✅ Resumen

El servicio de Telegram proporciona notificaciones push en tiempo real sobre eventos del campanario. Su diseño modular con flags configurables permite personalizar qué eventos generan notificaciones, evitando spam innecesario.

---

## 👤 Autor

Julian Salas Bartolomé

**Versión: 2.0 (Diciembre 2025)**
