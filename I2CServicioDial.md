# 🔌 I2CServicio M%Dial — Comunicación maestra por bus I2C

> 📍 **Módulo que gestiona el envío de comandos y solicitudes desde el M5DIAL como maestro I2C.**  
> Permite activar funciones remotas, consultar estado del sistema, hora, fecha y temporización mediante peticiones estructuradas.

---

## 📦 Funcionalidades principales

Este módulo configura el ESP32 como maestro I2C, permitiéndole comunicarse con un dispositivo esclavo (campanario) para enviar comandos o solicitar información.

- 📤 Envío de comandos simples o con parámetros
- 📥 Lectura de respuestas estructuradas desde el esclavo
- 🔔 Consulta del estado del campanario
- 🕒 Lectura de hora y fecha desde el esclavo
- 🔥 Lectura de temporización de calefacción
- 🐞 Trazas de depuración activables (`DBG_I2C_*`)
- 🧱 Respuestas encapsuladas en estructura `I2CResponse`

---

## 🔧 Funciones definidas

| Función                              | Descripción técnica                                                       |
|--------------------------------------|---------------------------------------------------------------------------|
| `I2C_Inicializar()`                  | Inicializa el bus I2C y verifica comunicación con el esclavo              |
| `I2C_EnviarComando(comando)`         | Envía un comando simple al esclavo                                        |
| `I2C_EnviarComandoConParametro(c, p)`| Envía un comando con parámetro adicional                                  |
| `I2C_SolicitarEstado()`              | Solicita 1 byte con el estado del campanario                              |
| `I2C_SolicitarEstadoHora()`          | Solicita 4 bytes con estado y hora actual                                 |
| `I2C_SolicitarEstadoFechaHora(b)`    | Solicita 7 bytes con estado, fecha y hora (con o sin temporización)       |

---

## 📦 Estructura de respuesta

Todas las funciones de lectura devuelven un objeto `I2CResponse`:

```cpp
struct I2CResponse {
    bool success;       // Indica si la lectura fue exitosa
    uint8_t data[8];    // Datos recibidos
    uint8_t length;     // Número de bytes válidos
};
```

## 📡 Solicitudes soportadas


| Comando enviado                                 | Bytes esperados | Contenido recibido                          |
|-------------------------------------------------|-----------------|---------------------------------------------|
| `Config::States::I2CState::CAMPANARIO`          | 1 byte          | Estado del campanario                       |
| `Config::States::I2CState::HORA`                | 4 bytes         | Estado + hora actual                        |
| `Config::States::I2CState::FECHA_HORA`          | 7 bytes         | Estado + fecha + hora                       |
| `Config::States::I2CState::FECHA_HORA_O_TEMPORIZACION` | 7 bytes         | Estado + fecha/hora o temporización         |


## 📚 Dependencias principales

## 📚 Dependencias principales

| Archivo            | Propósito técnico                                           |
|--------------------|-------------------------------------------------------------|
| `I2CServicio.h`     | Declaraciones del módulo y estructura `I2CResponse`         |
| `Wire.h`            | Comunicación I2C como maestro                               |
| `Configuracion.h`   | Dirección del esclavo y constantes de estado (`SLAVE_ADDR`) |
| `Debug.h`           | Trazas de depuración (`DBG_I2C`, `DBG_I2C_PRINTF`)          |

## 🛡️ Validaciones implementadas

✅ Verificación de conexión con el esclavo al iniciar

✅ Comprobación de disponibilidad de bytes antes de leer

✅ Lectura segura con control de longitud

✅ Trazas detalladas para diagnóstico de errores

## 🧪 Ejemplo de flujo maestro-esclavo

```cpp
// Desde el maestro ESP32
Wire.beginTransmission(Config::I2C::SLAVE_ADDR);
Wire.write(Config::States::I2CState::FECHA_HORA);
Wire.endTransmission();

Wire.requestFrom(Config::I2C::SLAVE_ADDR, 7);
for (int i = 0; i < 7 && Wire.available(); i++) {
    respuesta[i] = Wire.read();
}
```

✅ Resumen
El módulo I2CServicio.cpp permite que el ESP32 actúe como maestro I2C, enviando comandos y solicitando información estructurada al sistema esclavo. Su diseño modular y trazable facilita la integración con sistemas embebidos complejos.

👤 Autor
Julian Salas Bartolomé Versión: 2.0 (22/09/2025)