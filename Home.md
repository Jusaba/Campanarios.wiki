# 📖 Wiki del Proyecto Campanario

Bienvenido a la documentación técnica del sistema de automatización de campanas. Este proyecto permite gestionar eventos programados como misas, toques horarios y sincronizaciones, todo desde una plataforma embebida.

---

# 🛎️ Introducción al sistema de Campanario Inteligente

> Este proyecto integra hardware, lógica embebida y servicios web para controlar un campanario automatizado con funciones horarias, eventos especiales y calefacción.  
> Está diseñado para ser modular, extensible y fácilmente integrable con otros sistemas como alarmas, WebSocket, I2C y servidores externos.

---

## 🧩 Componentes principales

| Componente       | Rol en el sistema                                                  |
|------------------|---------------------------------------------------------------------|
| `Campanario`     | Núcleo del sistema: coordina campanas, secuencias y calefacción     |
| `Campana`        | Control físico de cada campana mediante salidas digitales           |
| `Calefaccion`    | Activación temporizada de calefacción del campanario                |
| `RTC`            | Proporciona hora actual para toques y temporización                 |
| `Servidor`       | Recibe comandos por WebSocket y los traduce en acciones             |
| `I2CServicio`    | Permite consultar estado y hora desde otros dispositivos            |
| `DNSServicio`    | Actualiza el dominio dinámico si cambia la IP local                 |
| `Configuracion`  | Define constantes, flags y parámetros compartidos                  |

---

## 🔄 Flujo general del sistema

```text
[Usuario o evento externo]
        ▼
[Servidor WebSocket] / [Alarmas] / [I2C]
        ▼
[Campanario]
        ├── Toca campanas (secuencias, hora, cuartos)
        ├── Enciende o apaga calefacción
        └── Actualiza estado del sistema

```

## 🔔 Tipos de toques disponibles

Difuntos → Secuencia solemne

Misa → Secuencia litúrgica

Fiesta → Secuencia festiva

Hora → Campanadas según la hora

Cuartos → 1 a 3 campanadas según el cuarto

Media hora → 1 campanada intermedia

## 🔥 Calefacción inteligente

Activación por minutos desde WebSocket

Temporización automática con apagado seguro

Estado consultable por WebSocket e I2C

## 🌐 Comunicación externa

WebSocket: comandos como "Misa", "PARAR", "CALEFACCION_ON:15"

I2C: solicitudes de estado, hora, fecha o temporización

DNS: actualización automática del dominio si cambia la IP

## 🧠 Estado del sistema
El estado se representa como un número entero con bits activos según el modo actual:

```text

BIT_MISA | BIT_HORA | BIT_CALEFACCION | BIT_SIN_INTERNET | ...
Puede consultarse con GetEstadoCampanario() y se actualiza automáticamente según las acciones.

```

## 🧪 Ejemplo de uso básico

``` cpp
Campanario.TocaMisa();               // Ejecuta la secuencia de misa
Campanario.EnciendeCalefaccion(20);  // Enciende calefacción por 20 minutos

```

## 🚀 Extensibilidad

El sistema está preparado para:

Añadir nuevas secuencias de campanadas

Integrar sensores o alarmas externas

Escalar a más campanas o salidas

Sincronizar con servidores NTP y DNS



## 🧭 Índice

### 📘 Descripción general del sistema

- [🧭 Descripción general del sistema](Descripcion)
- 
### 🔧 Módulos

- [⏰ Alarmas (`Alarmas.h` / `Alarmas.cpp`)](Alarmas)
- [🔨 Acciones (`Acciones.h` / `Acciones.cpp`)](Acciones.md)

---

### 📦 Otros apartados (por añadir)

- [🔌 Hardware Recomendado](Hardware.md)
- [⚙️ Instalación y Configuración](Instalación.md)
- [🧠 Lógica del Campanario](Campanario.md)
- [🧪 Pruebas y Validación](Tests.md)
- [📤 Contribuir al Proyecto](Contribución.md)

## 👤 Autor

Julian Salas Bartolomé

Versión: 2.0 (14/09/2025)