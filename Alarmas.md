# ⏰ Alarmas — Programación de eventos automáticos

> 📍 **Sistema completo de alarmas programables para ejecutar acciones en horarios predeterminados.**  
> Soporta horarios fijos, comodines (`*`), intervalos y múltiples tipos de acciones, con prevención de duplicados y sincronización NTP.

---

## 📦 Funcionalidades principales

Este módulo permite definir y gestionar alarmas que se activan en momentos específicos o bajo condiciones temporales flexibles. Las alarmas pueden ejecutar acciones internas o externas, y están diseñadas para evitar duplicaciones y solapamientos.

- 🗓️ Máscara de días de la semana (Domingo a Sábado)
- 🕒 Horarios fijos y comodines (`*`)
- 🔁 Alarmas de intervalo cada X minutos
- 🧠 Tres tipos de acciones:
  - Métodos miembro
  - Funciones externas con parámetro
  - Funciones externas sin parámetro
- 🛡️ Prevención de ejecuciones duplicadas
- 🔄 Integración con RTC y sincronización NTP
- 🐞 Debug detallado activable (`DebugAlarma`)

---

## 🔧 Tipos de alarmas soportadas

| Tipo             | Descripción                                                  |
|------------------|--------------------------------------------------------------|
| Horario fijo     | Día + hora + minuto exactos                                  |
| Wildcard         | Cualquier hora (`*`) y/o minuto (`*`)                        |
| Intervalo        | Repetición cada X minutos desde punto de anclaje             |
| Días múltiples   | Máscara de bits para días de la semana (`DOW_*`)             |

---

## 🧩 Estructura `Alarm`

La estructura `Alarm` define cada alarma individual, incluyendo su horario, tipo de acción y mecanismos de control para evitar duplicaciones.

```cpp
struct Alarm {
  bool habilitada;
  uint8_t mascaraDias;
  uint8_t hora, minuto;
  uint16_t intervaloMin;
  int16_t ultimoDiaAno;
  uint8_t ultimoMinuto;
  time_t ultimaEjecucion;
  void (AlarmScheduler::*accion)(uint16_t);
  void (*accionExt)(uint16_t);
  void (*accionExt0)();
  uint16_t parametro;
};
```

## 🧠 Clase AlarmScheduler

Esta clase gestiona el conjunto de alarmas activas, verifica su activación y ejecuta las acciones correspondientes.

## Métodos públicos

```cpp
bool begin(bool cargarPorDefecto = true);
void check();
uint8_t add(...);           // Añade alarma con método miembro
uint8_t addExternal(...);   // Añade alarma con función externa con parámetro
uint8_t addExternal0(...);  // Añade alarma con función externa sin parámetro
void disable(uint8_t idx);
void enable(uint8_t idx);
void clear();
uint8_t count() const;
const Alarm* get(uint8_t idx) const;
bool esHorarioNocturno() const;

```

## Métodos privados

```cpp
static uint8_t mascaraDesdeDiaSemana(int diaSemana);
void initDefaults();

```

## 🔍 Lógica interna de ejecución (check())

La función check() se ejecuta en cada ciclo del loop() principal. Verifica si alguna alarma debe activarse en función del tiempo actual y del estado del sistema.

## 🔄 Flujo de ejecución de alarmas

```text
           ┌────────────────────┐
           │   Inicio de loop   │
           └────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Obtener hora actual del RTC│
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────────────────┐
           │ Recorrer todas las alarmas habilitadas │
           └────────────────────────────────────────┘
                    ↓
           ┌──────────────────────────────────────────────┐
           │ Verificar coincidencia de día, hora y minuto │
           └──────────────────────────────────────────────┘
                    ↓
           ┌────────────────────────────────────────────┐
           │ Aplicar lógica de prevención de duplicados │
           └────────────────────────────────────────────┘
                    ↓
           ┌─────────────────────────────────┐
           │ Ejecutar acción correspondiente │
           └─────────────────────────────────┘
                    ↓
           ┌───────────────────────────────┐
           │ Actualizar cache de ejecución │
           └───────────────────────────────┘
```

Se usa getLocalTime() para obtener la hora actual.

Se verifica si la alarma coincide con el día (tm_wday), hora (tm_hour) y minuto (tm_min).

Se evita ejecución duplicada usando ultimoDiaAno, ultimoMinuto y ultimaEjecucion.

Se ejecuta la acción correspondiente según el tipo definido en la estructura Alarm.

## 🧪 Ejemplo de uso
Estas líneas añaden dos alarmas para misa dominical, ejecutando una secuencia específica:

```cpp
Alarmas.addExternal(DOW_DOMINGO, 11, 05, 0, &accionSecuencia, Config::States::I2CState::MISA);
Alarmas.addExternal(DOW_DOMINGO, 11, 25, 0, &accionSecuencia, Config::States::I2CState::MISA);
```

## 📚 Dependencias principales

| Archivo           | Propósito técnico                                               |
|-------------------|------------------------------------------------------------------|
| `time.h`          | Funciones de tiempo del sistema (`getLocalTime`, `time_t`)       |
| `Configuracion.h` | Estados, constantes temporales y configuración                   |
| `Acciones.h`      | Funciones de acción predefinidas del sistema                     |
| `Debug.h`         | Sistema de logging modular (`DBG_ALM_*`)                         |
| `Auxiliar.h`      | Objeto `Campanario` y variables globales (implícito)             |


## ⚠️ Limitaciones

Máximo 16 alarmas simultáneas (MAX_ALARMAS)

Resolución mínima: 1 minuto (no soporta segundos)

Cache no persistente (se pierde en reinicios)

Requiere RTC sincronizado para funcionar correctamente

## 📝 Pendientes (@todo)

Implementar persistencia de alarmas en EEPROM

Añadir soporte para alarmas con segundos específicos

Añadir prioridades para resolver conflictos

Soporte para alarmas condicionales (ej. solo si hay WiFi)

## 👤 Autor

Julian Salas Bartolomé

Versión: 2.0 (14/09/2025)