# 🔌 I2CServicio — Comunicación esclava por bus I2C

> 📍 **Módulo que gestiona la recepción y respuesta de comandos I2C como esclavo.**  
> Permite ejecutar secuencias, devolver estados, hora, fecha o temporización según la solicitud recibida.

---

## 📦 Funcionalidades principales

Este módulo configura el ESP32 como esclavo I2C, recibe comandos desde un maestro y responde con datos del sistema como hora, fecha, estado del campanario o temporización de calefacción.

- 🧠 Recepción de comandos y parámetros por I2C
- 🔁 Respuesta automática según tipo de solicitud
- 🔔 Acceso al estado del campanario
- 🕒 Lectura de hora y fecha desde RTC
- 🔥 Lectura de temporización de calefacción
- 🛡️ Validación de sincronización NTP antes de responder
- 🐞 Trazas de depuración activables (`DBG_I2C_*`)

---

## 🔧 Funciones definidas

| Función                         | Descripción técnica                                                      |
|---------------------------------|--------------------------------------------------------------------------|
| `initI2C()`                     | Inicializa el bus I2C como esclavo y define manejadores                  |
| `recibirSecuencia()`            | Recibe comandos y parámetros desde el maestro I2C                         |
| `enviarRequest()`               | Envía respuesta según el tipo de solicitud almacenada                     |
| `enviarEstadoI2C()`             | Devuelve el estado actual del campanario                                  |
| `enviarHoraI2C()`               | Devuelve hora actual si RTC está sincronizado                             |
| `enviarFechaHoraI2C()`          | Devuelve fecha y hora actual si RTC está sincronizado                     |
| `enviarEstadoTemporizacionI2C()`| Devuelve tiempo restante de calefacción en formato HH:MM:SS               |
| `enviarFechaoTemporizacionI2C()`| Decide si enviar fecha/hora o temporización según estado del sistema      |

---

## 🔄 Flujo de ejecución de `recibirSecuencia()`

```text
           ┌────────────────────────────┐
           │     Inicio de recepción    │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Leer comando I2C recibido  │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Leer parámetro si existe   │
           └────────────────────────────┘
                    ↓
           ┌─────────────────────────────────────────────┐
           │ Si es solicitud → guardar como `requestI2C` │
           └─────────────────────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Si es comando → ejecutar   │
           └────────────────────────────┘
```

## 📡 Solicitudes I2C soportadas

Para diferenciar si se recibe comando o request, en la funcion **RecibirSecuencia()** se disdrimaina según la siguiente lógica

```cpp
        // Si es una solicitud de información, guardar la petición
        if (secuenciaI2C == Config::States::CAMPANARIO || secuenciaI2C == Config::States::HORA || 
        secuenciaI2C == Config::States::FECHA_HORA || secuenciaI2C == Config::States::FECHA_HORA_O_TEMPORIZACION) {
            requestI2C = secuenciaI2C;
            secuenciaI2C = 0;                       // Resetea para evitar ejecución como comando
            DBG_I2C_REQ("I2CServicio -> Solicitud request: " + String(requestI2C));
        }else{
            DBG_I2C_SEQ("I2CServicio -> Secuencia recibida por I2C: " + String(secuenciaI2C));
            if (numBytes == 2) {
                DBG_I2C_SEQ("I2CServicio -> Parametro recibido por I2C: " + String(ParametroI2C));
            }
        }
```

Las solicitudes  soportadas actualmente son las siguientes:

| Código recibido                             | Acción ejecutada                                      |
|---------------------------------------------|--------------------------------------------------------|
| `Config::States::CAMPANARIO`                | Devuelve estado del campanario                        |
| `Config::States::HORA`                      | Devuelve hora actual                                  |
| `Config::States::FECHA_HORA`                | Devuelve fecha y hora actuales                        |
| `Config::States::FECHA_HORA_O_TEMPORIZACION`| Devuelve fecha/hora o temporización según estado      |



## 📚 Dependencias principales

| Archivo             | Propósito técnico                                               |
|---------------------|------------------------------------------------------------------|
| `I2CServicio.h`      | Declaraciones del módulo y variables globales                  |
| `Wire.h`             | Comunicación I2C como esclavo                                   |
| `Configuracion.h`    | Estados y direcciones I2C (`SLAVE_ADDR`, `States`)             |
| `Auxiliar.h`         | Acceso a `Campanario` y variables globales                     |
| `RTC.h`              | Verificación de sincronización y lectura de hora               |
| `Debug.h`            | Trazas de depuración (`DBG_I2C_SEQ`, `DBG_I2C_REQ`)            |


## 🛡️ Validaciones implementadas

✅ Verificación de sincronización NTP antes de enviar hora/fecha

✅ Reseteo de solicitudes tras respuesta (requestI2C = 0)

✅ Separación entre comandos y solicitudes

✅ Conversión segura de segundos a HH:MM:SS

## 🧪 Ejemplo de flujo maestro-esclavo

```cpp
// Desde el maestro I2C
Wire.beginTransmission(0x42);       // Dirección del esclavo
Wire.write(Config::States::FECHA_HORA);
Wire.endTransmission();

// El esclavo responde con: estado, día, mes, año, hora, minuto, segundos
```

## ✅ Resumen

El módulo I2CServicio permite que el sistema responda a solicitudes externas por I2C de forma segura y estructurada. Su integración con RTC y Campanario garantiza respuestas precisas y contextualizadas.

## 👤 Autor

Julian Salas Bartolomé

Versión: 2.0 (14/09/2025)