# ⏰ Módulo de Alarmas (`Alarmas.h` / `Alarmas.cpp`)

Este módulo gestiona alarmas programadas que disparan acciones en función de la hora, el día de la semana y otros criterios. Es el núcleo del sistema de automatización del campanario.

---

## 📦 Funcionalidad principal

| Método                  | Descripción                                                                 |
|------------------------|------------------------------------------------------------------------------|
| `begin()`              | Inicializa el sistema de alarmas, con opción de cargar configuración por defecto. |
| `add()`                | Añade una alarma que ejecuta un método miembro de una clase.                 |
| `addExternal()`        | Añade una alarma que ejecuta una función externa con parámetro.             |
| `addExternal0()`       | Añade una alarma que ejecuta una función externa sin parámetros.            |
| `check()`              | Verifica y ejecuta las alarmas activas según la hora actual.                |
| `disable()` / `enable()` | Desactiva o reactiva alarmas específicas.                                 |
| `clear()`              | Elimina todas las alarmas del sistema.                                      |
| `count()`              | Devuelve el número actual de alarmas registradas.                           |
| `get()`                | Acceso de solo lectura a una alarma específica.                             |
| `esHorarioNocturno()`  | Determina si la hora actual está dentro del horario nocturno.               |
| `initDefaults()`       | Carga alarmas predeterminadas como misas, toques horarios y sincronizaciones. |
| `mascaraDesdeDiaSemana()` | Convierte día de semana a máscara de bits para comparación.            |

---

## 🔄 Tipos de alarmas soportadas

- **Fijas**: Hora y minuto específicos.
- **Wildcard**: Se ejecutan en cualquier hora o minuto.
- **Intervalos**: Repetición cada X minutos desde un punto de anclaje.

---

## 🧠 Lógica de ejecución

- Se evita la ejecución duplicada mediante cache temporal (`ultimoDiaAno`, `ultimoMinuto`, `ultimaEjecucion`).
- Se verifica el estado del campanario antes de ejecutar (`Campanario.GetEstadoSecuencia()`).
- Se limita el número de alarmas simultáneas a 16 (`MAX_ALARMAS`).

---

## 🔧 Ejemplo de uso

```cpp
AlarmScheduler alarmas;

void setup() {
    alarmas.begin(true); // Carga alarmas por defecto
}

void loop() {
    alarmas.check();     // Verifica alarmas cada segundo
    delay(1000);
}
