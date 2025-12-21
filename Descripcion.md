# 🛎️ Introducción al sistema de Campanario Inteligente

El **Campanario Inteligente** es un sistema embebido diseñado para controlar de forma automatizada las campanas y la calefacción de un campanario físico. Utiliza relés para activar los periféricos (campanas y calefacción), y puede recibir órdenes tanto desde un mando físico como desde una interfaz web.

El proyecto integra harware, logica embebida y servicios web para controlar un campanario de forma automatizada con funciones horarias y eventos especiales. Está diseñado para ser modular, extensible y fácilmente integrable con otros sistemas como alarmas, WebSocket, I2C y servidores externos.

---


## 📡 Diagrama general del sistema

```text


   ┌─────────────────────┐    I2C     ┌─────────────────────┐
   │   DialCampanario    │◄──────────►│   Campanarios.ino   │
   │   (M5Dial Master)   │            │   (ESP32 Slave)     │
   │                     │            │                     │             ┌─────────────────────┐
   │ • Control físico    │            │ • Control relés     │  WebSocket  │     Frontend Web    │
   │ • Menús M5Dial      │            │ • WebSocket server  │ ◄─────────► │   /data/Campanas.js │
   │ • Envía comandos    │            │ • Recibe comandos   │             │   /data/index.html  │
   │ • Recibe estados    │            │ • Ejecuta acciones  │             └─────────────────────┘
   └─────────────────────┘            │ • Alarmas           │
                                      └─────────────────────┘
                                          │             │
                                          │             │
                                          ▼             ▼
                                    ┌────────────┐ ┌─────────────┐
                                    │  CAMPANAS  │ │ CALEFACCION │
                                    └────────────┘ └─────────────┘
```

El módulo principal se basa en un microcontrolador ESP32 que actúa como **unidad central**, ejecutando las acciones físicas y gestionando el estado del sistema. Este ESP32 puede recibir comandos desde dos vías:

- 🧭 **Mando físico I2C**: un dispositivo maestro (como un M5Dial) que envía comandos y recibe estados por comunicación I2C.
- 🌐 **Interfaz web**: mediante WebSocket, se pueden enviar comandos desde un navegador o servidor remoto.

El ESP32 interpreta los comandos recibidos, actualiza su estado interno y ejecuta las acciones correspondientes, informa a los periféricos del estado del módulo, mantiene sincronización horaria mediante NTP y puede actualizar su dominio dinámico si cambia la IP.


---

## 🔌 Periféricos controlados

- 🔔 **Campanas**: activadas mediante relés, permiten ejecutar secuencias programadas (difuntos, misa, fiesta, hora, cuartos…).
- 🔥 **Calefacción**: también controlada por relé, con temporización automática y estado consultable.

---

## 🔔 Tipos de toques disponibles

Difuntos → Secuencia solemne

Misa → Secuencia litúrgica

Fiesta → Secuencia festiva

Hora → Campanadas según la hora

Media hora → 1 campanada intermedia

---

## 🔥 Calefacción inteligente

Activación por minutos desde WebSocket

Temporización automática con apagado seguro

Estado consultable por WebSocket e I2C

---

## 🧩 Características destacadas

Modular y extensible: se pueden añadir nuevas secuencias o periféricos fácilmente.

Control dual: físico (I2C) y remoto (WebSocket).

Estado interno trazable mediante bits de control.

Integración con RTC, DNS dinámico y alarmas externas.

Este sistema combina automatización, control físico y conectividad web para ofrecer una solución robusta y escalable en entornos reales.

---

## 🧭 Funcionamiento general del sistema

Al iniciar, el sistema carga en setup las variables globales, configura el bus I2C como esclavo y activa el módulo de alarmas.

En cada ciclo del bucle principal (`loop`), si no se está ejecutando una secuencia de campanadas:

1. Verifica si el RTC está sincronizado por NTP.
2. Si lo está, consulta el módulo de alarmas por si debe ejecutar alguna acción temporizada.
3. Comprueba si estamos en un intervalo de protección de campanadas (hora en punto o media hora) y actualiza el estado si ha cambiado.
4. Si ha pasado el tiempo de chequeo de internet, verifica si hay conexión e intenta restablecerla si se ha perdido.
5. Comprueba si hay una secuencia pendiente por I2C y la ejecuta.
6. Comprueba si hay una secuencia pendiente por WebSocket y la ejecuta.
7. Si se está tocando una campana, informa a los clientes conectados y actualiza el estado.
8. Si la calefacción está encendida, comprueba el tiempo restante y la apaga automáticamente si ha expirado.

> Este ciclo mantiene el sistema sincronizado, reactivo y protegido, combinando automatización horaria, control físico y conectividad remota.

---

## 🧩 Componentes principales

| Componente         | Rol en el sistema                                                  |
|--------------------|---------------------------------------------------------------------|
| `Campanario`       | Núcleo del sistema: coordina campanas, secuencias y calefacción     |
| `Campana`          | Control físico de cada campana mediante salidas digitales           |
| `Calefaccion`      | Activación temporizada de calefacción del campanario                |
| `RTC`              | Proporciona hora actual para toques y temporización                 |
| `Servidor`         | Recibe comandos por WebSocket y los traduce en acciones             |
| `I2CServicio`      | Permite enviar ordenes y consultar estado desde otros dispositivos  |
| `DNSServicio`      | Actualiza el dominio dinámico si cambia la IP local                 |
| `Configuracion`    | Define constantes, flags y parámetros compartidos                  |
| `Debug`            | Condiciona y automatiza los logs de los distintos módulos           |
| `OTAServicio`      | Actualización remota del firmware desde GitHub Releases             |
| `TelegramServicio` | Notificaciones push a Telegram sobre eventos del sistema            |


## 👤 Autor

Julian Salas Bartolomé

Versión: 2.0 (14/09/2025)