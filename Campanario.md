# 🔔 Campanario — Gestión de secuencias, horarios y calefacción

> 📍 **Módulo central que coordina las campanas físicas, sus secuencias, toques horarios y el control de calefacción.**  
> Permite ejecutar toques programados, controlar estados, y responder a eventos externos como WebSocket, alarmas o I2C.

---

## 📦 Funcionalidades principales

- 🔔 Ejecución de secuencias predefinidas (`Difuntos`, `Misa`, `Fiesta`)
- 🕒 Toques horarios: hora, cuartos y media hora
- 🔄 Generación y actualización de secuencias planas
- 🛑 Protección contra solapamientos
- 🔥 Control de calefacción con temporización
- 🌐 Estado de conexión a Internet
- 🧠 Estado interno del campanario (bits de control)

---

## 🔧 Métodos públicos

| Método                             | Descripción técnica                                               |
|------------------------------------|--------------------------------------------------------------------|
| `AddCampana()`                     | Añade una campana al sistema                                      |
| `TocaDifuntos()`                   | Ejecuta la secuencia de difuntos                                  |
| `TocaMisa()`                       | Ejecuta la secuencia de misa                                      |
| `TocaFiesta()`                     | Ejecuta la secuencia de fiesta                                    |
| `TocaHorayCuartos()`               | Toca 4 cuartos y luego la hora                                    |
| `TocaHoraSinCuartos()`             | Toca solo la hora                                                 |
| `TocaCuarto()`                     | Toca el cuarto correspondiente                                    |
| `TocaMediaHora()`                  | Toca la media hora                                                |
| `IniciarSecuenciaCampanadas()`     | Inicia la ejecución de una secuencia                              |
| `ActualizarSecuenciaCampanadas()`  | Avanza la secuencia según el tiempo                               |
| `ResetCampanaTocada()`             | Resetea el índice de campana tocada                               |
| `ParaSecuencia()`                  | Detiene la secuencia actual                                       |
| `GetEstadoSecuencia()`             | Devuelve si hay una secuencia activa                              |
| `AddCalefaccion()`                 | Añade calefacción al sistema                                      |
| `EnciendeCalefaccion()`            | Enciende calefacción por minutos                                  |
| `ApagaCalefaccion()`               | Apaga la calefacción                                              |
| `TestTemporizacionCalefaccion()`   | Devuelve segundos restantes de calefacción                        |
| `GetEstadoCalefaccion()`           | Devuelve si la calefacción está encendida                         |
| `GetEstadoCampanario()`            | Devuelve el estado general del campanario                         |
| `SetInternetConectado()`           | Marca conexión a Internet                                         |
| `ClearInternetConectado()`         | Limpia estado de conexión                                         |
| `SetProteccionCampanadas()`        | Activa protección de campanadas                                   |
| `ClearProteccionCampanadas()`      | Desactiva protección de campanadas                                |

---

## 🧩 Estructuras internas

| Estructura       | Propósito técnico                                               |
|------------------|------------------------------------------------------------------|
| `PasoSecuencia`  | Define un paso con índice, repeticiones e intervalo             |
| `ToquePlano`     | Representa un toque individual con índice e intervalo           |

---

## 🔔 Secuencias predefinidas

| Nombre     | Constante asociada     | Pasos definidos |
|------------|------------------------|-----------------|
| Difuntos   | `secuenciaDifuntos[]`  | `numPasosDifuntos` |
| Misa       | `secuenciaMisa[]`      | `numPasosMisa`     |
| Fiesta     | `secuenciaFiesta[]`    | `numPasosFiesta`   |

---

## 🔄 Flujo de ejecución de secuencia

```text
           ┌────────────────────────────┐
           │     Generar secuencia      │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │     Iniciar secuencia      │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Actualizar en loop         │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Activar campana            │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Esperar intervalo          │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Avanzar índice             │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Finalizar secuencia        │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Limpiar estado             │
           └────────────────────────────┘


```

## 📚 Dependencias principales

| Archivo           | Propósito técnico                                                   |
|-------------------|----------------------------------------------------------------------|
| `Campana.h`       | Control físico de campanas individuales                             |
| `Calefaccion.h`   | Control de calefacción con temporizador                             |
| `Debug.h`         | Trazas de depuración (`DBG_CAM`)                                    |
| `Configuracion.h` | Parámetros y flags del sistema (`MAX_CAMPANAS`, `States`, etc.)     |


## 🛡️ Validaciones implementadas

✅ Verificación de índice de campana antes de tocar

✅ Protección contra ejecución sin secuencia generada

✅ Apagado automático de calefacción por temporizador

✅ Flags de estado para hora, cuartos, difuntos, misa, fiesta, calefacción, internet

## 🧪 Ejemplo de uso

```cpp

Campanario.TocaMisa(); // Ejecuta la secuencia de misa
Campanario.EnciendeCalefaccion(20); // Enciende calefacción por 20 minutos

int estado = Campanario.GetEstadoCampanario();
if (estado & Config::States::BIT_SECUENCIA) {
  Serial.println("Campanario en modo secuencia");
}

```

## 🔗 Integración con otros módulos

El módulo `Campanario` se comunica directamente con varios componentes del sistema:

| Módulo           | Interacción clave                                                  |
|------------------|---------------------------------------------------------------------|
| `Servidor`       | Recibe comandos por WebSocket (`Difuntos`, `Misa`, `Fiesta`, `PARAR`, calefacción) y los ejecuta mediante `Campanario` |
| `RTC`            | Proporciona hora actual para temporización de calefacción y toques horarios |
| `I2CServicio`    | Solicita estado, hora, fecha o temporización mediante `GetEstadoCampanario()` y `TestTemporizacionCalefaccion()` |
| `Configuracion`  | Define constantes como `MAX_CAMPANAS`, `States`, `BIT_CALEFACCION`, etc. |
| `Calefaccion`    | Control físico de la calefacción, activado desde `Campanario`       |
| `Campana`        | Control físico de cada campana, activadas secuencialmente           |

> 🧠 El módulo actúa como núcleo coordinador, respondiendo a eventos externos y ejecutando acciones físicas o temporizadas según el estado del sistema.

## 🧠 Bits de estado del campanario

| Bit de estado                         | Valor hexadecimal | Significado técnico                                  |
|--------------------------------------|-------------------|------------------------------------------------------|
| `BIT_SECUENCIA`                      | `0x01`            | Secuencia  activa                                    |
| `BIT_LIBRE_1`                        | `0x02`            | Bit libre                                            |
| `BIT_LIBRE_2`                        | `0x04`            | Bit libre                                            |
| `BIT_CUARTOS`                        | `0x08`            | Toque de cuartos activo                              |
| `BIT_HORA`                           | `0x10`            | Toque de hora o media hora activo                    |
| `BIT_CALEFACCION`                    | `0x20`            | Calefacción encendida                                |
| `BIT_SIN_INTERNET`                   | `0x40`            | No hay conexión a Internet                           |
| `BIT_PROTECCION_CAMPANADAS`          | `0x80`            | Protección activa para evitar solapamientos          |

---

## 🔀 Combinaciones comunes

| Estado del sistema                          | Combinación de bits (`OR`)         |
|---------------------------------------------|------------------------------------|
| Campanario tocando misa                     | `BIT_SECUENCIA`                    |
| Campanario tocando hora con cuartos         | `BIT_HORA | BIT_CUARTOS`           |
| Calefacción encendida                       | `BIT_CALEFACCION`                  |
| Sin conexión a Internet                     | `BIT_SIN_INTERNET`                 |
| Protección activa + calefacción             | `BIT_PROTECCION_CAMPANADAS | BIT_CALEFACCION` |
| Secuencia difuntos + sin Internet           | `BIT_SECUENCIA | BIT_SIN_INTERNET`  |

> Puedes consultar el estado actual con `GetEstadoCampanario()` y aplicar máscaras con operadores bit a bit (`&`, `|`, `~`) para verificar o modificar estados.


---

### 🧠 Tabla visual de bits de estado y funciones relacionadas

## 🧠 Bits de estado y funciones relacionadas

| Bit de estado                         | Valor hex | Función que lo activa                         | Función que lo desactiva                      |
|--------------------------------------|-----------|-----------------------------------------------|------------------------------------------------|
| `BIT_SECUENCIA`                      | `0x01`    | `TocaDifuntos()`                              | `ParaSecuencia()`                              |
| `BIT_SECUENCIA`                      | `0x02`    | `TocaMisa()`                                  | `ParaSecuencia()`                              |
| `BIT_SECUENCIA`                      | `0x04`    | `TocaFiesta()`                                | `ParaSecuencia()`                              |
| `BIT_CUARTOS`                        | `0x08`    | `TocaCuarto()`                                | `ParaSecuencia()`                              |
| `BIT_HORA`                           | `0x10`    | `TocaHorayCuartos()`, `TocaHoraSinCuartos()` | `ParaSecuencia()`                              |
| `BIT_CALEFACCION`                    | `0x20`    | `EnciendeCalefaccion()`                       | `ApagaCalefaccion()`                           |
| `BIT_SIN_INTERNET`                   | `0x40`    | `ClearInternetConectado()`                    | `SetInternetConectado()`                       |
| `BIT_PROTECCION_CAMPANADAS`          | `0x80`    | `SetProteccionCampanadas()`                   | `ClearProteccionCampanadas()`                  |

> Puedes consultar el estado actual con `GetEstadoCampanario()` y aplicar máscaras con operadores bit a bit (`&`, `|`, `~`) para verificar o modificar estados.


## 🌐 Eventos externos y acciones en Campanario

| Origen         | Evento recibido                      | Acción ejecutada en `Campanario`                  | Función llamada                      |
|----------------|---------------------------------------|---------------------------------------------------|--------------------------------------|
| WebSocket      | `"Difuntos"`                          | Ejecuta secuencia de difuntos                     | `TocaDifuntos()`                     |
| WebSocket      | `"Misa"`                              | Ejecuta secuencia de misa                         | `TocaMisa()`                         |
| WebSocket      | `"Fiesta"`                            | Ejecuta secuencia de fiesta                       | `TocaFiesta()`                       |
| WebSocket      | `"PARAR"`                             | Detiene cualquier secuencia activa                | `ParaSecuencia()`                    |
| WebSocket      | `"CALEFACCION_ON:x"`                  | Enciende calefacción por `x` minutos              | `EnciendeCalefaccion(x)`            |
| WebSocket      | `"CALEFACCION_OFF"`                   | Apaga la calefacción                              | `ApagaCalefaccion()`                |
| WebSocket      | `"GET_CALEFACCION"`                   | Devuelve estado de calefacción                    | `GetEstadoCalefaccion()`            |
| WebSocket      | `"GET_TIEMPOCALEFACCION"`             | Devuelve segundos restantes de calefacción        | `TestTemporizacionCalefaccion()`    |
| WebSocket      | `"GET_CAMPANARIO"`                    | Devuelve estado general del sistema               | `GetEstadoCampanario()`             |
| I2CServicio    | `Config::States::CAMPANARIO`          | Devuelve estado del campanario                    | `GetEstadoCampanario()`             |
| I2CServicio    | `Config::States::HORA`                | Devuelve hora actual                              | `RTC::getLocalTime()`               |
| I2CServicio    | `Config::States::FECHA_HORA`          | Devuelve fecha y hora actuales                    | `RTC::getLocalTime()`               |
| I2CServicio    | `Config::States::FECHA_HORA_O_TEMPORIZACION` | Devuelve fecha/hora o temporización según estado | `TestTemporizacionCalefaccion()`    |
| Alarmas        | `"Hora"`                              | Toca la hora sin cuartos                          | `TocaHoraSinCuartos()`              |
| Alarmas        | `"HoraConCuartos"`                    | Toca cuartos y luego la hora                      | `TocaHorayCuartos()`                |
| Alarmas        | `"MediaHora"`                         | Toca la media hora                                | `TocaMediaHora()`                   |
| Sistema        | Conexión a Internet detectada         | Limpia flag de desconexión                        | `SetInternetConectado()`            |
| Sistema        | Fallo de conexión                     | Activa flag de desconexión                        | `ClearInternetConectado()`          |
| Sistema        | Activación de protección              | Bloquea nuevas secuencias                         | `SetProteccionCampanadas()`         |
| Sistema        | Desactivación de protección           | Permite nuevas secuencias                         | `ClearProteccionCampanadas()`       |

## 🔁 Funciones del Campanario y eventos que las activan

| Función en `Campanario`              | Evento externo que la activa                    | Origen del evento         |
|--------------------------------------|--------------------------------------------------|----------------------------|
| `TocaDifuntos()`                     | `"Difuntos"`                                     | WebSocket (`Servidor`)     |
| `TocaMisa()`                         | `"Misa"`                                         | WebSocket (`Servidor`)     |
| `TocaFiesta()`                       | `"Fiesta"`                                       | WebSocket (`Servidor`)     |
| `ParaSecuencia()`                   | `"PARAR"`                                        | WebSocket (`Servidor`)     |
| `EnciendeCalefaccion(x)`            | `"CALEFACCION_ON:x"`                             | WebSocket (`Servidor`)     |
| `ApagaCalefaccion()`                | `"CALEFACCION_OFF"`                              | WebSocket (`Servidor`)     |
| `GetEstadoCalefaccion()`            | `"GET_CALEFACCION"`                              | WebSocket / I2C            |
| `TestTemporizacionCalefaccion()`    | `"GET_TIEMPOCALEFACCION"` / `FECHA_HORA_O_TEMPORIZACION` | WebSocket / I2C     |
| `GetEstadoCampanario()`             | `"GET_CAMPANARIO"` / `CAMPANARIO`                | WebSocket / I2C            |
| `TocaHorayCuartos()`                | `"HoraConCuartos"`                               | Alarmas                    |
| `TocaHoraSinCuartos()`              | `"Hora"`                                         | Alarmas                    |
| `TocaMediaHora()`                   | `"MediaHora"`                                    | Alarmas                    |
| `SetInternetConectado()`            | Conexión detectada                               | Sistema                    |
| `ClearInternetConectado()`          | Fallo de conexión                                | Sistema                    |
| `SetProteccionCampanadas()`         | Activación de protección                         | Sistema / lógica interna   |
| `ClearProteccionCampanadas()`       | Desactivación de protección                      | Sistema / lógica interna   |

## 🛠️ Cómo añadir nuevas secuencias de campanadas

## 🛠️ Añadir nuevas secuencias de campanadas

Para añadir una nueva secuencia (por ejemplo, `"Procesión"`), sigue estos pasos:

### 1. Definir la secuencia en `Campanario.h`

```cpp
const PasoSecuencia secuenciaProcesion[] PROGMEM = {
    {0, 2, 1000},
    {1, 1, 1500},
    {0, 3, 800},
    {1, 2, 1200}
};
const int numPasosProcesion = sizeof(secuenciaProcesion) / sizeof(PasoSecuencia);
```

### 2. Añadir función pública en Campanario.h

```cpp

void TocaProcesion(void); //!< Ejecuta la secuencia de procesión

```

### 3. Implementar la función en Campanario.cpp

```cpp
void CAMPANARIO::TocaProcesion(void) {
    DBG_CAM("Tocando campanas para procesión...");
    DBG_CAM_PRINT("numPasosProcesion: ");
    DBG_CAM(numPasosProcesion);
    this->_GeneraraCampanadas(secuenciaProcesion, numPasosProcesion);
    this->IniciarSecuenciaCampanadas();
    this->_nEstadoCampanario |= Config::States::BIT_PROCESION; // Si defines un nuevo bit
}

```
### 4. (Opcional) Añadir nuevo bit en Configuracion.h


```cpp

#define BIT_PROCESION 0x100 //!< Nuevo bit para estado de procesión


```
### 5. Integrar en WebSocket o alarmas

```cpp

if (comando == "Procesion") {
    Campanario.TocaProcesion();
}

```


## ✅ Resumen

🔄 El módulo Campanario actúa como núcleo coordinador: recibe comandos desde WebSocket, responde a solicitudes I2C, consulta la hora desde RTC y controla la calefacción. 🧩 Todos los módulos dependen de Configuracion.h para constantes, flags y parámetros compartidos.

El módulo Campanario es el núcleo funcional del sistema, coordinando campanas, horarios y calefacción. Su diseño modular y orientado a eventos permite integrarlo fácilmente con alarmas, WebSocket, I2C y otros módulos.

## 👤 Autor

Julian Salas Bartolomé

Versión: 2.0 (14/09/2025)