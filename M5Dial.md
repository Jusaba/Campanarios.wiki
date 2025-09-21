# 🎛️ M5Dial — Mando físico del campanario

El **M5Dial** es el dispositivo que utilizamos como **mando manual** para controlar el sistema de campanario. Actúa como **maestro I2C**, enviando comandos al ESP32 esclavo (`Campanarios.ino`) y recibiendo su estado en tiempo real.

Este mando permite:

- 🔘 Control físico mediante encoder rotativo
- 🖱️ Interacción táctil con pantalla circular
- 📋 Navegación por menús personalizados
- 📡 Comunicación I2C con el ESP32 del campanario

---

## 🔗 Enlace oficial del fabricante

👉 [Ficha técnica del M5Dial en M5Stack](https://docs.m5stack.com/en/core/M5Dial)

---

## 🧠 Características destacadas

| Componente         | Detalles técnicos                                                  |
|--------------------|---------------------------------------------------------------------|
| **Pantalla**       | TFT circular de 1.28", táctil, 240×240 px                           |
| **Microcontrolador** | M5StampS3 (ESP32-S3, dual-core LX7 @240 MHz)                     |
| **Encoder**        | Rotativo con 64 pulsos/revolución                                  |
| **RFID**           | WS1850S, 13.56 MHz, ISO/IEC 14443 A/B                              |
| **Interfaces**     | PORT.A y PORT.B para expansión I2C y GPIO                          |
| **Alimentación**   | 6–36V DC, batería LiPo integrada                                    |
| **Conectividad**   | Wi-Fi, Bluetooth 5, I2C (maestro)                                   |

---

## 📷 Imagen del M5Dial con bloques de conexión

Aquí se muestra el M5Dial con sus puertos de expansión, pantalla táctil y encoder rotativo, ideal para controlar el sistema de forma intuitiva:

![M5Dial con bloques de conexión](images/M5Dial.jpg)


---

## 🔌 Conexión con el sistema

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
```

## Programacion

### IDE Arcuino

Imagen con los parametros de configuracion en el IDE de Arduino

![Parametros de programacion](images/Prog_M5Dial_Arduino.jpg)

### arduino-cli

Comandos para programar la placa con arduino-cli 

```bash

arduino-cli compile -b esp32:esp32:m5stack_stamp_s3  --build-property  " build.extra_flags= -D ESP32 -D ARDUINO_USB_MODE=1 -D ARDUINO_USB_CDC_ON_BOOT=1" --build-path build -e -vls

arduino-cli upload -p COM3  -b esp32:esp32:m5stack_stamp_s3 -i DialCampanario.ino.bin

```