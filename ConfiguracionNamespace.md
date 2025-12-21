# ⚙️ Configuracion.h — Configuración centralizada del sistema

> 📍 **Archivo de configuración que centraliza todos los parámetros del sistema Campanario.**
> Utiliza namespaces de C++ para organizar constantes, pines, estados y configuraciones.

---

## 📦 Estructura general

El archivo utiliza el namespace `Config` como contenedor principal, con sub-namespaces para cada área funcional:

```cpp
namespace Config {
    namespace Pins { ... }      // Pines de hardware
    namespace I2C { ... }       // Configuración I2C
    namespace Time { ... }      // Temporización y horarios
    namespace Network { ... }   // Red y WiFi
    namespace Telegram { ... }  // Notificaciones Telegram
    namespace OTA { ... }       // Actualización remota
    namespace States { ... }    // Estados y bits de control
    namespace Secuencia { ... } // Tipos de secuencias
    namespace Heating { ... }   // Calefacción
    namespace Debug { ... }     // Flags de debug
    namespace Campanario { ... }// Configuración campanario
    namespace Alarmas { ... }   // Sistema de alarmas
}
```

---

## 🔌 Config::Pins — Hardware

Define los pines GPIO utilizados por el ESP32:

```cpp
namespace Pins {
    constexpr int CAMPANA1       = 26;  // Relé campana 1
    constexpr int CAMPANA2       = 25;  // Relé campana 2
    constexpr int CALEFACCION    = 33;  // Relé calefacción
    constexpr int RELE4          = 32;  // Relé reserva
    constexpr int CONFIGURACION  = 19;  // Pin modo AP
}
```

| Pin | GPIO | Función |
|-----|------|---------|
| CAMPANA1 | 26 | Control relé campana principal |
| CAMPANA2 | 25 | Control relé campana secundaria |
| CALEFACCION | 33 | Control relé calefacción |
| RELE4 | 32 | Reserva para futuras ampliaciones |
| CONFIGURACION | 19 | Si LOW, inicia modo AP |

---

## 🔗 Config::I2C — Comunicación I2C

Parámetros para comunicación con M5Dial:

```cpp
namespace I2C {
    constexpr uint8_t SLAVE_ADDR = 0x12;  // Dirección esclavo
    constexpr int SDA_PIN        = 21;    // Pin SDA
    constexpr int SCL_PIN        = 22;    // Pin SCL
}
```

---

## ⏰ Config::Time — Temporización

Configuración de horarios y protección de campanadas:

```cpp
namespace Time {
    // Horario nocturno (campanas silenciadas)
    constexpr int NOCHE_INICIO_HORA = 23;
    constexpr int NOCHE_FIN_HORA    = 8;

    // Protección de campanadas
    constexpr int MARGEN_PROTECCION_VENTANA = 3;   // ±3 minutos
    constexpr int MINUTO_HORA_CAMPANADA     = 0;   // En punto
    constexpr int MINUTO_MEDIA_CAMPANADA    = 30;  // Media hora

    // Ventanas calculadas automáticamente
    constexpr int INICIO_VENTANA_HORA = 57;  // (0 - 3 + 60) % 60
    constexpr int FIN_VENTANA_HORA    = 3;   // (0 + 3) % 60
    constexpr int INICIO_VENTANA_MEDIA = 27; // 30 - 3
    constexpr int FIN_VENTANA_MEDIA    = 33; // 30 + 3

    // Sincronización NTP
    constexpr int NTP_SYNC_HORA = 12;  // Hora de sync automática
}
```

### Diagrama de protección horaria

```text
Minuto:  55  56  57  58  59  00  01  02  03  04  05
              └──────────────────────┘
              Ventana protección HORA
                   (±3 min = 6 min)

Minuto:  25  26  27  28  29  30  31  32  33  34  35
              └──────────────────────┘
            Ventana protección MEDIA HORA
```

---

## 🌐 Config::Network — Red

Intervalos y timeouts de red:

```cpp
namespace Network {
    constexpr unsigned long INTERNET_CHECK_INTERVAL_MS = 60000;  // 1 minuto
    constexpr unsigned long WIFI_CONNECT_TIMEOUT_MS = 10000;     // 10 segundos
}
```

---

## 📱 Config::Telegram — Notificaciones

Configuración del bot de Telegram:

```cpp
namespace Telegram {
    const String BOT_TOKEN = "xxxx:yyyy";
    const String CHAT_ID = "-123456789";

    // Métodos de activación
    constexpr int METODO_ACTIVACION_MANUAL = 0;
    constexpr int METODO_ACTIVACION_WEB = 1;
    constexpr int METODO_ACTIVACION_ALARMA_PROGRAMADA = 2;
    constexpr int METODO_ACTIVACION_SISTEMA = 3;
    constexpr int METODO_ACTIVACION_OFF = 9;

    // Intervalos
    constexpr unsigned long CHECK_MESSAGES_INTERVAL_MS = 2000;
    constexpr unsigned long NOTIFICATION_COOLDOWN_MS = 30000;
    constexpr int MAX_MESSAGE_LENGTH = 4096;
    constexpr bool ENABLE_SILENT_NOTIFICATIONS = true;

    // Configuración dinámica (cargada desde SPIFFS)
    inline String CAMPANARIO_NOMBRE = "";
    inline String CAMPANARIO_ID = "";
    inline String CAMPANARIO_UBICACION = "";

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

## 📡 Config::OTA — Actualización remota

Configuración para OTA desde GitHub:

```cpp
namespace OTA {
    inline String FIRMWARE_VERSION = "1.3.3";
    inline String GITHUB_OWNER = "Jusaba";
    inline String GITHUB_REPO = "Campanarios";

    // URLs dinámicas
    inline String getGitHubApiUrl();
    inline String getGitHubReleaseBaseUrl();

    // Tamaños máximos
    constexpr size_t MAX_FIRMWARE_SIZE = 1310720;  // 1.25 MB
    constexpr size_t MAX_SPIFFS_SIZE = 1441792;    // ~1.4 MB

    // Auto-update
    constexpr unsigned long AUTO_UPDATE_INTERVAL_HOURS = 24;
    constexpr unsigned long UPDATE_CHECK_TIMEOUT_MS = 10000;
    inline bool AUTO_UPDATE_ENABLED = false;
}
```

---

## 🔢 Config::States — Estados I2C

Estados y bits de control del sistema:

```cpp
namespace States {
    enum I2CState : uint8_t {
        DIFUNTOS                    = 1,
        MISA                        = 2,
        FIESTA                      = 3,
        STOP                        = 4,
        CALEFACCION_ON              = 5,
        CALEFACCION_OFF             = 6,
        CAMPANARIO                  = 7,
        HORA                        = 8,
        SIN_INTERNET                = 9,
        PROTECCION_CAMPANADAS       = 10,
        FECHA_HORA                  = 11,
        SET_TEMPORIZADOR            = 12,
        FIN                         = 13,
        FECHA_HORA_O_TEMPORIZACION  = 14,
        TEMPORIZACION               = 15,
        SECUENCIA_ACTIVA            = 16
    };

    // Bits de estado (byte de flags)
    constexpr uint8_t BIT_SECUENCIA             = 0x01;  // bit 0
    constexpr uint8_t BIT_LIBRE_1               = 0x02;  // bit 1
    constexpr uint8_t BIT_LIBRE_2               = 0x04;  // bit 2
    constexpr uint8_t BIT_HORA                  = 0x08;  // bit 3
    constexpr uint8_t BIT_CUARTOS               = 0x10;  // bit 4
    constexpr uint8_t BIT_CALEFACCION           = 0x20;  // bit 5
    constexpr uint8_t BIT_SIN_INTERNET          = 0x40;  // bit 6
    constexpr uint8_t BIT_PROTECCION_CAMPANADAS = 0x80;  // bit 7
}
```

### Diagrama de bits de estado

```text
Bit:  7   6   5   4   3   2   1   0
     ┌───┬───┬───┬───┬───┬───┬───┬───┐
     │PRO│INT│CAL│CUA│HOR│LIB│LIB│SEC│
     └───┴───┴───┴───┴───┴───┴───┴───┘
      │   │   │   │   │   │   │   └── Secuencia activa
      │   │   │   │   │   └───┴────── Reservados
      │   │   │   │   └────────────── Tocando hora
      │   │   │   └────────────────── Tocando cuartos
      │   │   └────────────────────── Calefacción ON
      │   └────────────────────────── Sin Internet
      └────────────────────────────── Protección campanadas
```

---

## 🔔 Config::Secuencia — Tipos de secuencias

Identificadores de secuencias de campanadas:

```cpp
namespace Secuencia {
    constexpr uint8_t NINGUNA       = 0;
    constexpr uint8_t DIFUNTOS      = 1;
    constexpr uint8_t MISA          = 2;
    constexpr uint8_t FIESTA        = 3;
    constexpr uint8_t HORA          = 4;
    constexpr uint8_t CUARTOS       = 5;
    constexpr uint8_t PERSONALIZADA = 6;
}
```

---

## 🔥 Config::Heating — Calefacción

Parámetros de calefacción:

```cpp
namespace Heating {
    constexpr int DEFAULT_TIMER_MINUTES = 45;   // Minutos por defecto
    constexpr int MAX_MINUTES           = 120;  // Máximo 2 horas
}
```

---

## 🐞 Config::Debug — Flags de debug

Flags en tiempo de compilación:

```cpp
namespace Debug {
    constexpr bool AUXILIAR_DEBUG    = true;
    constexpr bool PROTECTION_DEBUG  = true;
    constexpr bool SERVER_DEBUG      = true;
    constexpr bool GENERAL_DEBUG     = true;
}
```

---

## 🛎️ Config::Campanario — Límites

```cpp
namespace Campanario {
    constexpr int MAX_CAMPANAS = 2;
}
```

---

## ⏰ Config::Alarmas — Sistema de alarmas

```cpp
namespace Alarmas {
    constexpr int MAX_ALARMAS = 5;
}
```

---

## 🧪 Uso en el código

### Acceder a un pin

```cpp
pinMode(Config::Pins::CAMPANA1, OUTPUT);
digitalWrite(Config::Pins::CALEFACCION, HIGH);
```

### Verificar estado

```cpp
if (estado & Config::States::BIT_CALEFACCION) {
    // Calefacción está encendida
}
```

### Comparar secuencia

```cpp
if (secuenciaActual == Config::Secuencia::MISA) {
    // Ejecutando secuencia de misa
}
```

### Usar configuración OTA

```cpp
Serial.printf("Versión: %s", Config::OTA::FIRMWARE_VERSION.c_str());
```

---

## 📊 Ventajas del enfoque namespace

| Aspecto | #define | namespace |
|---------|---------|-----------|
| Ámbito | Global | Limitado |
| Colisiones | Posibles | Evitadas |
| IntelliSense | Limitado | Completo |
| Depuración | Difícil | Fácil |
| Tipado | Sin tipo | Tipado fuerte |

---

## ⚠️ Consideraciones

- ❗ Las variables `inline` requieren C++17 o superior
- ❗ Los valores `constexpr` se resuelven en compilación
- ❗ Las variables dinámicas (inline) se cargan desde SPIFFS
- ❗ Mantener sincronizado con `DialCampanario/Configuracion.h`

---

## ✅ Resumen

El archivo `Configuracion.h` centraliza toda la configuración del sistema en namespaces organizados, facilitando el mantenimiento, evitando colisiones de nombres y proporcionando tipado fuerte para todos los parámetros del sistema.

---

## 👤 Autor

Julian Salas Bartolomé

**Versión: 1.0 (Diciembre 2025)**
