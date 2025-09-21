# ⚙️ Hardware del sistema

El sistema se basa en una **placa comercial ESP32 con 4 relés**, que permite controlar directamente los periféricos físicos del campanario: las campanas y la calefacción. Esta placa combina conectividad inalámbrica con salidas de potencia, ideal para automatización embebida.

---

## 🧠 Características principales

- **Microcontrolador**: ESP32-WROOM-32D con doble núcleo Tensilica LX6 a 240 MHz
- **Memoria**: 32 Mbit de Flash SPI
- **Conectividad**: Wi-Fi 802.11 b/g/n + Bluetooth 4.2/5.x LE
- **Relés**: 4 canales, hasta 7A a 250VAC o 30VDC
- **Puertos**: USB-C para programación, terminales de tornillo para relés
- **Expansión**: 12 GPIO adicionales + encabezado I2C
- **Dimensiones**: 80 × 50 mm (similar a una tarjeta de crédito)
- **Compatibilidad**: Programable con Arduino IDE, compatible con Tasmota

> Esta placa permite controlar directamente las salidas físicas del sistema mediante relés, y recibir comandos tanto por Wi-Fi como por I2C.

---

## 📷 Imagen de referencia

![Placa ESP32 con 4 relés](https://www.amazon.es/Binghe-ESP32-WROOM-Alimentaci%C3%B3n-programaci%C3%B3n-DIY%EF%BC%88LC-Relay-ESP32-4R-A2%EF%BC%89/dp/B0CYSVQ8RT)

> 📎 Fuente: [Amazon España](https://www.amazon.es/Binghe-ESP32-WROOM-Alimentaci%C3%B3n-programaci%C3%B3n-DIY%EF%BC%88LC-Relay-ESP32-4R-A2%EF%BC%89/dp/B0CYSVQ8RT)

---

## 🔌 Conexiones típicas

- **Campanas** → conectadas a relés 1 y 2
- **Calefacción** → conectada a relé 3
- **Relé 4** → libre para futuras extensiones (iluminación, sensores…)

---

¿Quieres que prepare también un esquema de conexión visual o una tabla de asignación de pines? También puedo ayudarte a documentar el cableado físico y recomendaciones de instalación.