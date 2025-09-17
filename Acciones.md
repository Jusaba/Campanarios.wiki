# 🔨 Módulo: Acciones (`Acciones.h` / `Acciones.cpp`)

Este módulo define las funciones que pueden ser ejecutadas por las alarmas programadas. Cada acción representa una operación concreta del campanario, como tocar campanas, ejecutar secuencias o realizar tareas de mantenimiento.

---

## 🧩 Funciones disponibles

| 🧠 Función            | 📄 Descripción                                                                 |
|----------------------|--------------------------------------------------------------------------------|
| `accionSecuencia()`  | Ejecuta una secuencia de campanadas según su ID. Verifica si el campanario está ocupado. |
| `accionTocaHora()`   | Toca el número de campanadas correspondiente a la hora actual. Respeta el horario nocturno. |
| `accionTocaMedia()`  | Toca una sola campanada para indicar la media hora. También respeta el horario nocturno. |
| `SincronizaNTP()`    | Sincroniza el reloj del sistema con servidores NTP si hay conexión a internet. |

---

## 🔒 Seguridad y condiciones

- ✅ Verifica si el campanario está ocupado antes de ejecutar una acción.
- 🌙 Respeta el horario nocturno para evitar toques fuera de horario.
- 🌐 Comprueba la conectividad antes de sincronizar con NTP.

---

## 🔗 Ejemplo de integración con Alarmas

```cpp
// Misa dominical
addExternal(DOW_DOMINGO, 11, 30, 0, accionSecuencia, Config::States::MISA);

// Toque de hora en punto
addExternal0(DOW_TODOS, ALARMA_WILDCARD, 0, 0, accionTocaHora);

// Sincronización diaria
addExternal0(DOW_TODOS, 12, 2, 0, SincronizaNTP);



📐 Arquitectura modular
Este módulo sigue una arquitectura desacoplada y extensible:

🔧 Las acciones son funciones independientes, invocables desde alarmas o interfaces externas.

🧼 Las tareas de mantenimiento no interfieren con las secuencias de campanadas.

🧱 Se pueden añadir nuevas acciones sin modificar el núcleo del sistema.

🛡️ La lógica de verificación está integrada en cada acción para garantizar robustez.