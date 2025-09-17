# ⏰ Módulo: Alarmas (`Alarmas.h` / `Alarmas.cpp`)

Este módulo gestiona la planificación y ejecución de alarmas programadas. Permite definir acciones que se disparan en momentos específicos del día o en intervalos regulares.

---

## 📘 Descripción general

El sistema de alarmas permite:

- Programar eventos por día de la semana, hora y minuto.
- Ejecutar funciones miembro o externas.
- Controlar el estado de ejecución para evitar duplicados.
- Cargar alarmas por defecto (misas, toques horarios, sincronizaciones).

---

## 📚 API pública

### `void begin(bool cargarPorDefecto = false)`

Inicializa el sistema de alarmas.  
- **Parámetros**:  
  - `cargarPorDefecto`: Si es `true`, se cargan las alarmas predefinidas.  
- **Uso típico**: Se llama en `setup()`.

---

### `bool add(uint8_t diaSemana, uint8_t hora, uint8_t minuto, uint8_t intervalo, void* objeto, void (*funcion)(void*), void* parametro)`

Añade una alarma que ejecuta una función miembro con parámetro.  
- **Parámetros**:  
  - `diaSemana`: Día de la semana (`DOW_LUNES`, `DOW_TODOS`, etc.).  
  - `hora`, `minuto`: Momento de ejecución.  
  - `intervalo`: Repetición en minutos.  
  - `objeto`: Puntero al objeto.  
  - `funcion`: Función a ejecutar.  
  - `parametro`: Parámetro para la función.  
- **Retorno**: `true` si se añadió correctamente.

---

### `bool addExternal(...)`  
### `bool addExternal0(...)`

Variantes para funciones externas con o sin parámetros.  
- Permiten ejecutar funciones globales desde las alarmas.

---

### `void check()`

Verifica si alguna alarma debe ejecutarse en el momento actual.  
- Se recomienda llamar cada segundo desde el `loop()`.

---

### `void disable(uint8_t index)`  
### `void enable(uint8_t index)`

Activa o desactiva una alarma específica por índice.

---

### `void clear()`

Elimina todas las alarmas registradas.

---

### `uint8_t count()`

Devuelve el número de alarmas activas.

---

### `const Alarma* get(uint8_t index)`

Acceso de solo lectura a una alarma específica.

---

### `bool esHorarioNocturno(uint8_t hora, uint8_t minuto)`

Determina si la hora está dentro del horario nocturno configurado.

---

### `void initDefaults()`

Carga las alarmas predeterminadas del sistema:
- Misas dominicales.
- Toques horarios y medias horas.
- Sincronización NTP.
- Actualización DNS.

---

### `uint8_t mascaraDesdeDiaSemana(uint8_t diaSemana)`

Convierte el día de la semana en una máscara de bits para comparación.

---

## 🧠 Consideraciones internas

- Se evita la ejecución duplicada mediante cache (`ultimoDiaAno`, `ultimoMinuto`, `ultimaEjecucion`).
- Se limita el número de alarmas simultáneas (`MAX_ALARMAS = 16`).
- Se integra con el módulo `Acciones` para ejecutar comportamientos concretos.

---

## 🧪 Ejemplo de uso

```cpp
AlarmScheduler alarmas;

void setup() {
    alarmas.begin(true); // Carga alarmas por defecto
}

void loop() {
    alarmas.check();     // Verifica alarmas cada segundo
    delay(1000);
}
