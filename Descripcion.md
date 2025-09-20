# 🛎️ Introducción al sistema de Campanario Inteligente

El **Campanario Inteligente** es un sistema embebido diseñado para controlar de forma automatizada las campanas y la calefacción de un campanario físico. Utiliza relés para activar los periféricos (campanas y calefacción), y puede recibir órdenes tanto desde un mando físico como desde una interfaz web.

---

## ⚙️ ¿Cómo funciona?

El sistema se basa en un microcontrolador ESP32 que actúa como **unidad central**, ejecutando las acciones físicas y gestionando el estado del sistema. Este ESP32 puede recibir comandos desde dos vías:

- 🧭 **Mando físico I2C**: un dispositivo maestro (como un M5Dial) que envía comandos y recibe estados por comunicación I2C.
- 🌐 **Interfaz web**: mediante WebSocket, se pueden enviar comandos desde un navegador o servidor remoto.

---

## 🔌 Periféricos controlados

- 🔔 **Campanas**: activadas mediante relés, permiten ejecutar secuencias programadas (difuntos, misa, fiesta, hora, cuartos…).
- 🔥 **Calefacción**: también controlada por relé, con temporización automática y estado consultable.

---

## 🧠 Lógica del sistema

El ESP32 interpreta los comandos recibidos, actualiza su estado interno y ejecuta las acciones correspondientes. Además, mantiene sincronización horaria mediante NTP y puede actualizar su dominio dinámico si cambia la IP.

---

## 📡 Diagrama general del sistema

```text
   ┌─────────────────────┐    I2C     ┌─────────────────────┐
   │   DialCampanario    │◄──────────►│   Campanarios.ino   │
   │   (M5Dial Master)   │            │   (ESP32 Slave)     │
   │                     │            │                     │
   │ • Control físico    │            │ • Control relés     │
   │ • Menús M5Dial      │            │ • WebSocket server  │
   │ • Envía comandos    │            │ • Recibe comandos   │
   │ • Recibe estados    │            │ • Ejecuta acciones  │
   └─────────────────────┘            └─────────────────────┘
                                              │
                                    WebSocket │
                                              ▼
                                    ┌─────────────────────┐
                                    │     Frontend Web    │
                                    │   /data/Campanas.js │
                                    │   /data/index.html  │
                                    └─────────────────────┘

## 🧩 Características destacadas
Modular y extensible: se pueden añadir nuevas secuencias o periféricos fácilmente.

Control dual: físico (I2C) y remoto (WebSocket).

Estado interno trazable mediante bits de control.

Integración con RTC, DNS dinámico y alarmas externas.

---

Este sistema combina automatización, control físico y conectividad web para ofrecer una solución robusta y escalable en entornos reales.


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
  // Arranca servidor web
  // Carga alarmas programadas
}

void loop() {
  // Verifica si hay secuencia activa
  // Ejecuta alarmas si RTC está sincronizado
  // Comprueba conexión a Internet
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

| Archivo             | Propósito técnico                                      |
|---------------------|--------------------------------------------------------|
| `Campana.h`         | Control de relés para las campanas                     |
| `Calefaccion.h`     | Gestión de la calefacción y temporización              |
| `RTC.h`             | Sincronización horaria mediante NTP                    |
| `I2CServicio.h`     | Comunicación I2C como esclavo                          |
| `Servidor.h`        | Servidor web asíncrono y gestión de WebSocket          |
| `Alarmas.h`         | Programación de eventos automáticos                    |
| `Acciones.h`        | Ejecución de secuencias y lógica de respuesta          |
| `Configuracion.h`   | Definición de pines, estados y parámetros del sistema  |
| `ModoAp.h`          | Activación del portal cautivo en modo configuración    |
| `ConexionWifi.h`    | Carga y conexión a red WiFi                            |
| `DNSServicio.h`     | Redirección DNS para el portal cautivo                 |
| `Auxiliar.h`        | Funciones de utilidad y soporte general                |
| `Debug.h`           | Macros y funciones para trazas de depuración           |

✅ Resumen
Este módulo es el corazón del sistema. Recibe comandos por I2C y WebSocket, ejecuta secuencias programadas y controla periféricos como campanas y calefacción. Su diseño modular permite extender funcionalidades fácilmente y adaptarse a distintos entornos de instalación.