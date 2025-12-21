# 🧠 Campanarios.ino — Núcleo del sistema

> 📍 **Archivo principal del sistema de control del campanario electrónico basado en ESP32.**  
> Gestiona periféricos, comunicación y ejecución de secuencias automáticas mediante I2C y WebSocket.

---

## 📦 Funcionalidad general

- 🔌 Inicializa hardware: campanas, calefacción, RTC, WiFi, I2C.
- 🛠️ Activa modo configuración por portal cautivo si el pin 19 está a LOW.
- 🌐 Conecta a red WiFi y arranca servidor web asíncrono.
- 🔁 Comunicación bidireccional con el mando M5Dial por I2C.
- 📡 Recepción de comandos por WebSocket desde frontend web.
- ⏰ Ejecución automática de toques según alarmas programadas.
- 🔥 Control de calefacción con temporización y apagado automático.
- 📱 Notificaciones push a Telegram (arranque, secuencias, calefacción).
- 📡 Actualización OTA desde GitHub Releases.
- 📄 Carga de secuencias desde archivo JSON (SPIFFS).

---

## 🔗 Comunicación

### 🧭 I2C (modo esclavo)
- Recibe comandos desde `DialCampanario` (M5Dial maestro).
- Ejecuta secuencias con o sin parámetros (`secuenciaI2C`, `ParametroI2C`).

### 🌐 WebSocket
- Recibe comandos desde la interfaz web (`nToque`).
- Ejecuta secuencias de campanadas remotas.
- Envía estados de campanas y calefacción a clientes conectados.

---

## 🔧 Setup()

```cpp
void setup() {
  // Verifica pin de configuración
  // Inicia modo AP si está a LOW
  // Carga configuración WiFi
  // Inicializa I2C esclavo
  // Crea objetos CAMPANA y CALEFACCION
  // Carga secuencias desde JSON (SPIFFS)
  // Arranca servidor web
  // Inicializa servicio OTA
  // Carga alarmas programadas
  // Inicializa servicio Telegram
  // Envía notificación de arranque
}

void loop() {
  // Verifica si hay secuencia activa
  // Ejecuta alarmas si RTC está sincronizado
  // Actualiza estado de protección de campanadas
  // Comprueba conexión a Internet
  // Comprueba actualizaciones OTA automáticas
  // Ejecuta secuencias por I2C o WebSocket
  // Controla temporización de calefacción
  // Envía estado de campanadas
}

[Inicio]
   ↓
[Pin 19 LOW?] → [Modo AP]
   ↓
[WiFi + I2C + Objetos]
   ↓
[Servidor Web]
   ↓
[Loop: I2C + WebSocket + Alarmas + Calefacción]

## 📚 Dependencias principales

| Archivo              | Propósito técnico                                      |
|----------------------|--------------------------------------------------------|
| `Campana.h`          | Control de relés para las campanas                     |
| `Calefaccion.h`      | Gestión de la calefacción y temporización              |
| `RTC.h`              | Sincronización horaria mediante NTP                    |
| `I2CServicio.h`      | Comunicación I2C como esclavo                          |
| `Servidor.h`         | Servidor web asíncrono y gestión de WebSocket          |
| `Alarmas.h`          | Programación de eventos automáticos                    |
| `Acciones.h`         | Ejecución de secuencias y lógica de respuesta          |
| `Configuracion.h`    | Definición de pines, estados y parámetros del sistema  |
| `ModoAp.h`           | Activación del portal cautivo en modo configuración    |
| `ConexionWifi.h`     | Carga y conexión a red WiFi                            |
| `DNSServicio.h`      | Redirección DNS para el portal cautivo                 |
| `Auxiliar.h`         | Funciones de utilidad y soporte general                |
| `Debug.h`            | Macros y funciones para trazas de depuración           |
| `OTAServicio.h`      | Actualización remota del firmware desde GitHub         |
| `TelegramServicio.h` | Notificaciones push a Telegram                         |

✅ Resumen
Este módulo es el corazón del sistema. Recibe comandos por I2C y WebSocket, ejecuta secuencias programadas y controla periféricos como campanas y calefacción. Su diseño modular permite extender funcionalidades fácilmente y adaptarse a distintos entornos de instalación.