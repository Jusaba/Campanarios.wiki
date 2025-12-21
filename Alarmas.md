# ⏰ Alarmas — Programación de eventos automáticos con gestión web

> 📍 **Sistema completo de alarmas programables para ejecutar acciones en horarios predeterminados.**  
> Soporta horarios fijos, comodines (`*`), intervalos y múltiples tipos de acciones, con prevención de duplicados, sincronización NTP y **gestión completa vía web**.

---

## 📦 Funcionalidades principales

Este módulo permite definir y gestionar alarmas que se activan en momentos específicos o bajo condiciones temporales flexibles. Las alarmas pueden ejecutar acciones internas o externas, y están diseñadas para evitar duplicaciones y solapamientos con **funcionalidades avanzadas de gestión web**.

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
- **🆕 GESTIÓN WEB:** Creación, edición, eliminación vía interfaz web
- **🆕 PERSISTENCIA:** Almacenamiento automático en JSON (SPIFFS)
- **🆕 IDS ÚNICOS:** Sistema de identificación web independiente
- **🆕 TIPOS DE ACCIÓN:** MISA, DIFUNTOS, FIESTA (extensible)

---

## 🔧 Tipos de alarmas soportadas

| Tipo               | Descripción                                                  |
|--------------------|--------------------------------------------------------------|
| **Horario fijo**   | Día + hora + minuto exactos                                  |
| **Wildcard**       | Cualquier hora (`*`) y/o minuto (`*`)                        |
| **Intervalo**      | Repetición cada X minutos desde punto de anclaje             |
| **Días múltiples** | Máscara de bits para días de la semana (`DOW_*`)             |
| **🆕 PERSONALIZABLES** | **Alarmas editables vía web con persistencia**           |
| **🆕 SISTEMA**         | **Alarmas predefinidas no editables por usuario**        |

---

## 🧩 Estructura `Alarm`

La estructura `Alarm` define cada alarma individual, incluyendo su horario, tipo de acción y mecanismos de control para evitar duplicaciones, **ahora con soporte completo para gestión web**.

```cpp
struct Alarm {
  // Configuración básica
  bool habilitada;
  uint8_t mascaraDias;
  uint8_t hora, minuto;
  uint16_t intervaloMin;
  
  // Prevención de duplicados
  int16_t ultimoDiaAno;
  uint8_t ultimoMinuto;
  time_t ultimaEjecucion;
  
  // Tipos de acción
  void (AlarmScheduler::*accion)(uint16_t);
  void (*accionExt)(uint16_t);
  void (*accionExt0)();
  uint16_t parametro;
  
  // 🆕 GESTIÓN WEB
  bool esPersonalizable;           // Indica si es editable vía web
  int idWeb;                      // ID único para gestión web
  char nombre[50];                // Nombre descriptivo
  char descripcion[100];          // Descripción detallada
  char tipoString[20];            // Tipo como string: "MISA", "DIFUNTOS", etc.
};
```

---

## 🧠 Clase AlarmScheduler

Esta clase gestiona el conjunto de alarmas activas, verifica su activación y ejecuta las acciones correspondientes, **ahora con funcionalidades completas de gestión web**.

### **Métodos públicos básicos**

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
void resetCache();          // Resetea cache temporal
```

### **🆕 Métodos de gestión web**

```cpp
// Gestión de alarmas personalizables
uint8_t addPersonalizable(const char* nombre, const char* descripcion,
                         uint8_t mascaraDias, uint8_t hora, uint8_t minuto,
                         const char* tipoString, uint16_t parametro,
                         void (*callback)(uint16_t), bool habilitada = true);

bool modificarPersonalizable(int idWeb, const char* nombre, const char* descripcion,
                           uint8_t mascaraDias, uint8_t hora, uint8_t minuto,
                           const char* tipoString, bool habilitada);

bool eliminarPersonalizable(int idWeb);

bool habilitarPersonalizable(int idWeb, bool habilitar);

// Exportación JSON para interfaz web
String obtenerPersonalizablesJSON();
String obtenerEstadisticasJSON();

// Persistencia automática
bool cargarPersonalizablesDesdeJSON();
bool guardarPersonalizablesEnJSON();
```

### **Métodos privados**

```cpp
static uint8_t mascaraDesdeDiaSemana(int diaSemana);
void initDefaults();

// 🆕 Gestión interna web
uint8_t _buscarIndicePorIdWeb(int idWeb);
int _generarNuevoIdWeb();
void _crearAlarmasPersonalizablesPorDefecto();
String _diaToString(uint8_t mascaraDias);
```

---

## **🆕 Sistema de persistencia JSON**

### **Archivo de configuración**
- **Ubicación:** `/alarmas_personalizadas.json` en SPIFFS
- **Formato:** JSON versionado con metadatos
- **Carga:** Automática al inicializar sistema (`begin()`)
- **Guardado:** Automático tras cada modificación

### **Estructura del JSON**
```json
{
  "version": "1.0",
  "timestamp": 1641024000,
  "alarmas": [
    {
      "id": 1,
      "nombre": "Misa Domingo",
      "descripcion": "Primera llamada dominical",
      "dia": 1,
      "hora": 11,
      "minuto": 5,
      "accion": "MISA",
      "habilitada": true
    }
  ]
}
```

---

## **🆕 Tipos de acción web**

| Tipo        | Descripción                           | Parámetro automático        |
|-------------|---------------------------------------|----------------------------|
| `"MISA"`    | Secuencia de llamada a misa          | `Config::States::MISA`     |
| `"DIFUNTOS"`| Secuencia de toque de difuntos       | `Config::States::DIFUNTOS` |
| `"FIESTA"`  | Secuencias festivas personalizables  | Configurable               |
| `"SISTEMA"` | Acciones internas (no editables)     | Variable                   |

---

## 🔍 Lógica interna de ejecución (check())

La función check() se ejecuta en cada ciclo del loop() principal. Verifica si alguna alarma debe activarse en función del tiempo actual y del estado del sistema, **ahora con soporte para alarmas personalizables**.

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
           │  (sistema + personalizables)           │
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
           │ 🆕 Verificar callback válido    │
           │   (especialmente personalizables)│
           └─────────────────────────────────┘
                    ↓
           ┌─────────────────────────────────┐
           │ Ejecutar acción correspondiente │
           └─────────────────────────────────┘
                    ↓
           ┌───────────────────────────────┐
           │ Actualizar cache de ejecución │
           └───────────────────────────────┘
```

- Se usa `getLocalTime()` para obtener la hora actual
- Se verifica si la alarma coincide con el día (`tm_wday`), hora (`tm_hour`) y minuto (`tm_min`)
- Se evita ejecución duplicada usando `ultimoDiaAno`, `ultimoMinuto` y `ultimaEjecucion`
- **🆕 Se valida que el callback existe (importante para alarmas personalizables)**
- Se ejecuta la acción correspondiente según el tipo definido en la estructura `Alarm`

---

## **🆕 Flujo de gestión web**

```text
    📱 Cliente Web
         ↓
    📡 Comando WebSocket (ADD_ALARMA_WEB)
         ↓
    🔧 Servidor.cpp::procesarComandoAlarma()
         ↓
    🔄 convertirDiaAMascara()
         ↓
    🔔 Alarmas.addPersonalizable()
         ↓
    💾 guardarPersonalizablesEnJSON()
         ↓
    📤 Confirmación a todos los clientes
```

---

## 🧪 Ejemplo de uso

### **Alarmas de sistema (método tradicional)**
```cpp
// Alarmas predefinidas del sistema (no editables)
Alarmas.addExternal(DOW_DOMINGO, 11, 05, 0, &accionSecuencia, Config::States::MISA);
Alarmas.addExternal(DOW_DOMINGO, 11, 25, 0, &accionSecuencia, Config::States::MISA);
```

### **🆕 Alarmas personalizables (gestión web)**
```cpp
// Desde Servidor.cpp - creación vía comando web
uint8_t idx = Alarmas.addPersonalizable(
    "Misa Domingo",              // Nombre descriptivo
    "Primera llamada dominical", // Descripción
    DOW_DOMINGO,                 // Solo domingos
    11, 5,                       // 11:05 AM
    "MISA",                      // Tipo de acción
    Config::States::MISA,        // Parámetro para callback
    accionSecuencia,             // Callback externo
    true                         // Habilitada inicialmente
);

// Modificación posterior vía web
bool modificada = Alarmas.modificarPersonalizable(
    1,                           // ID web
    "Misa Domingo Actualizada",  // Nuevo nombre
    "Descripción actualizada",   // Nueva descripción
    DOW_DOMINGO,                 // Días
    11, 10,                      // Nueva hora: 11:10
    "MISA",                      // Tipo mantenido
    true                         // Habilitada
);

// Obtener alarmas para interfaz web
String json = Alarmas.obtenerPersonalizablesJSON();
// Resultado: [{"id":1,"nombre":"Misa Domingo",...}]
```

---

## 📚 Dependencias principales

| Archivo           | Propósito técnico                                                |
|-------------------|------------------------------------------------------------------|
| `time.h`          | Funciones de tiempo del sistema (`getLocalTime`, `time_t`)       |
| `Configuracion.h` | Estados, constantes temporales y configuración                   |
| `Acciones.h`      | Funciones de acción predefinidas del sistema                     |
| `Debug.h`         | Sistema de logging modular (`DBG_ALM_*`)                         |
| **🆕 `ArduinoJson.h`** | **Serialización/deserialización JSON para persistencia**    |
| **🆕 `SPIFFS.h`**      | **Sistema de archivos para almacenamiento persistente**     |

---

## **🆕 Archivos de configuración**

| Archivo                          | Contenido                        | Gestión          |
|----------------------------------|----------------------------------|------------------|
| `/alarmas_personalizadas.json`  | Alarmas creadas por el usuario   | Automática       |
| Código fuente                    | Alarmas predefinidas del sistema | Manual           |

---

## ⚠️ Limitaciones

- ❗ **Máximo 16 alarmas simultáneas** total (sistema + personalizables)
- ❗ **Resolución mínima: 1 minuto** (no soporta segundos)
- ❗ **Cache no persistente** (se pierde en reinicios)
- ❗ **Requiere RTC sincronizado** para funcionar correctamente
- **🆕 ❗ SPIFFS requerido** para persistencia de alarmas personalizables
- **🆕 ❗ Callbacks no serializables** (se configuran al crear, no se guardan en JSON)
- **🆕 ❗ IDs web no reutilizan** números eliminados (solo crecen)
- **🆕 ❗ Thread safety limitado** (usar desde hilo principal únicamente)

---

## **🆕 Comandos WebSocket relacionados**

| Comando                  | Función                                      |
|--------------------------|----------------------------------------------|
| `ADD_ALARMA_WEB`         | Crear nueva alarma personalizable           |
| `EDIT_ALARMA_WEB`        | Modificar alarma existente por ID web       |
| `DELETE_ALARMA_WEB`      | Eliminar alarma por ID web                  |
| `TOGGLE_ALARMA_WEB`      | Habilitar/deshabilitar alarma              |
| `GET_ALARMAS_WEB`        | Obtener lista completa de alarmas          |
| `GET_STATS_ALARMAS_WEB`  | Obtener estadísticas del sistema           |

---

## 📝 Pendientes (@todo)

- **Sistema básico:**
  - Implementar soporte para alarmas con segundos específicos
  - Añadir prioridades para resolver conflictos
  - Soporte para alarmas condicionales (ej. solo si hay WiFi)

- **🆕 Sistema web:**
  - Validación de parámetros en tiempo real desde interfaz web
  - Sistema de backup/restore completo de configuración
  - Historial de ejecuciones de alarmas para análisis
  - Notificaciones push para cambios de estado de alarmas
  - Interfaz web responsive para dispositivos móviles

---

##  ✅ Resumen

El sistema de alarmas permite programar acciones automáticas en horarios específicos con **funcionalidades avanzadas de gestión web**. Su diseño modular soporta múltiples tipos de acciones, prevención de duplicados y **ahora incluye creación, edición y eliminación completa vía interfaz web con persistencia automática en JSON**.

### **🚀 Nuevas capacidades v2.1:**
- 🔔 **Gestión completa vía web** (crear, editar, eliminar, habilitar/deshabilitar)
- 💾 **Persistencia automática en JSON** con versioning y metadatos
- 🆔 **IDs web únicos** independientes del índice del array
- 📊 **Estadísticas del sistema** exportables para interfaz web
- ⚙️ **Configuración automática de callbacks** por tipo de acción
- 🔄 **Sincronización en tiempo real** con todos los clientes conectados

---

## 👤 Autor

Julian Salas Bartolomé

**Versión: 1.3.3 (Diciembre 2025)**

---

### 📝 Registro de versiones

- **v1.0** - Sistema básico de alarmas con horarios fijos
- **v2.0** - Intervalos, wildcards, tres tipos de acciones y prevención duplicados
- **v2.1** - **Sistema de alarmas personalizables vía web con persistencia JSON**