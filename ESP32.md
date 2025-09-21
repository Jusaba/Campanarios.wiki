# ⚙️ Hardware del sistema

El sistema se basa en una **placa comercial ESP32 con 4 relés**, que permite controlar directamente los periféricos físicos del campanario: las campanas y la calefacción. Esta placa combina conectividad inalámbrica con salidas de potencia, ideal para automatización embebida.

---

## 🧠 Características principales

- **Microcontrolador**: ESP32-WROOM-32D con doble núcleo Tensilica LX6 a 240 MHz
- **Memoria**: 32 Mbit de Flash SPI
- **Conectividad**: Wi-Fi 802.11 b/g/n + Bluetooth 4.2/5.x LE
- **Relés**: 4 canales, hasta 7A a 250VAC o 30VDC
- **Puertos**: USB-C para programación, terminales de tornillo para relés
- **Expansión**:  GPIO adicionales 
- **Compatibilidad**: Programable con Arduino IDE, y Arduino-Cli

> Esta placa permite controlar directamente las salidas físicas del sistema mediante relés, y recibir comandos tanto por Wi-Fi como por I2C.

---

## 📷 Imagen de la placa

![Placa ESP32 con 4 relés](images/ESP32_4RELES.jpg)



## 🧷 Asignación de pines en la placa ESP32

| Pin ESP32 | Función asignada        | Descripción técnica                    |
|-----------|--------------------------|----------------------------------------|
| `GPIO26`  | Relé 1 — Campana 1       | Activa la primera campana              |
| `GPIO25`  | Relé 2 — Campana 2       | Activa la segunda campana              |
| `GPIO33`  | Relé 3 — Calefacción     | Controla el relé de calefacción        |
| `GPIO32`  | Relé 4 — Libre           | Reservado para futuras extensiones     |
| `GPIO19`  | Configuración            | Entrada para modo configuración manual |
| `GPIO21`  | SDA (I2C)                | Línea de datos del bus I2C             |
| `GPIO22`  | SCL (I2C)                | Línea de reloj del bus I2C             |

En la imagen se pueden ver el diagrama de conexion de la placa con las campnas, la calefacción y con M5Dial


![Conexiones](images/Conexion.jpg)

---

## Programacion

### IDE Arcuino

Imagen con los parametros de configuracion en el IDE de Arduino

![Parametros de programacion](images/Prog_ES32_4RELE_Arduino.jpg)

### arduino-cli

Comandos para programar la placa con arduino-cli 

```bash

arduino-cli compile -b esp32:esp32:esp32:PartitionScheme=minimal,UploadSpeed=115200  -e -v

arduino-cli upload -p COM4  -b esp32:esp32:esp32 -i Campanarios.ino.bin

```
