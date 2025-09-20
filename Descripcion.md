# Campanarios.ino

**Archivo principal del sistema de control de campanario electrónico basado en ESP32.**  
Gestiona la inicialización de periféricos, la comunicación por I2C y WebSocket, y la ejecución de secuencias de campanadas y calefacción.

---

## 📦 Funcionalidad general

- Inicializa hardware: campanas, calefacción, RTC, WiFi, I2C.
- Modo configuración por portal cautivo si el pin 19 está a LOW.
- Conexión a red WiFi y arranque de servidor web asíncrono.
- Comunicación bidireccional con el mando M5Dial por I2C.
- Recepción de comandos por WebSocket desde frontend web.
- Ejecución automática de toques según alarmas programadas.
- Control de calefacción con temporización y apagado automático.

---

## 🔗 Comunicación

### I2C
- Actúa como **esclavo I2C**.
- Recibe comandos desde `DialCampanario` (M5Dial maestro).
- Ejecuta secuencias con o sin parámetros (`secuenciaI2C`, `ParametroI2C`).

### WebSocket
- Recibe comandos desde interfaz web (`nToque`).
- Ejecuta secuencias de campanadas remotas.

---

## 🔧 Setup()

- Verifica si el pin de configuración está a LOW → inicia modo AP.
- Si no, carga configuración WiFi y conecta a red.
- Inicializa I2C esclavo.
- Crea objetos `CAMPANA`, `CALEFACCION` y los añade al `Campanario`.
- Arranca servidor web si hay conexión.
- Carga alarmas programadas (ej. misa dominical).

---

## 🔁 Loop()

- Verifica si hay secuencia activa.
- Si RTC está sincronizado → ejecuta alarmas.
- Comprueba conexión a Internet periódicamente.
- Ejecuta secuencias recibidas por I2C o WebSocket.
- Controla temporización de calefacción.
- Envía estado de campanadas a clientes conectados.

---

## 🧩 Dependencias

```cpp
#include "DNSServicio.h"
#include "Servidor.h"
#include "Campana.h"
#include "Campanario.h"
#include "RTC.h"
#include "ConexionWifi.h"
#include "Auxiliar.h"
#include "ModoAp.h"
#include "Configuracion.h"
#include "Alarmas.h"
#include "Acciones.h"
#include "I2CServicio.h"
#include "Debug.h"
