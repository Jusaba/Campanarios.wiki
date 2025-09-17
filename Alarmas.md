# ⏰ Módulo: Alarmas (`Alarmas.h` / `Alarmas.cpp`)

Este módulo gestiona alarmas programadas que disparan acciones en función de la hora, el día de la semana y otros criterios. Es el núcleo del sistema de automatización del campanario.

---

## 🧩 Funciones disponibles

| 🧠 Método              | 📄 Descripción                                                                 |
|------------------------|--------------------------------------------------------------------------------|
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

- 🕒 **Fijas**: Hora y minuto específicos.
- 🎯 **Wildcard**: Se ejecutan en cualquier hora o minuto.
- 🔁 **Intervalos**: Repetición cada X minutos desde un punto de anclaje.

---

## 🔒 Seguridad y condiciones

- ✅ Prevención de duplicados mediante cache temporal (`ultimoDiaAno`, `ultimoMinuto`, `ultimaEjecucion`).
- 🛑 Verificación del estado del campanario para evitar conflictos (`Campanario.GetEstadoSecuencia()`).
- 📊 Límite de 16 alarmas simultáneas (`MAX_ALARMAS`).

---

## 🔗 Ejemplo de uso

```cpp
AlarmScheduler alarmas;

void setup() {
    alarmas.begin(true); // Carga alarmas por defecto
}

void loop() {
    alarmas.check();     // Verifica alarmas cada segundo
    delay(1000);
}

📐 Arquitectura modular
Este módulo está diseñado para ser el motor de planificación del sistema:

🔧 Las alarmas pueden ejecutar funciones internas o externas, con o sin parámetros.

🧱 Se integra con el módulo de acciones para ejecutar comportamientos concretos.

🧼 La lógica de verificación evita duplicados y conflictos de ejecución.

🛠️ Permite añadir alarmas dinámicamente o cargar una configuración por defecto.