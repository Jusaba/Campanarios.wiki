# 🔨 Módulo de Acciones (`Acciones.h` / `Acciones.cpp`)

Este módulo define las funciones que pueden ser ejecutadas por las alarmas programadas. Cada acción representa una operación concreta del campanario, como tocar campanas, ejecutar secuencias o realizar tareas de mantenimiento.

---

## 🧩 Funciones principales

| Función               | Descripción                                                                 |
|----------------------|------------------------------------------------------------------------------|
| `accionSecuencia()`  | Ejecuta una secuencia de campanadas identificada por su ID. Verifica si el campanario está ocupado antes de iniciar. |
| `accionTocaHora()`   | Toca el número de campanadas correspondiente a la hora actual. Respeta el horario nocturno. |
| `accionTocaMedia()`  | Toca una sola campanada para indicar la media hora. También respeta el horario nocturno. |
| `SincronizaNTP()`     | Sincroniza el reloj del sistema con servidores NTP. Se ejecuta siempre si hay conexión a internet. |

---

## 🔒 Verificaciones inteligentes

- **Estado del campanario**: Las funciones de campanadas no se ejecutan si el campanario está ocupado.
- **Horario nocturno**: `accionTocaHora()` y `accionTocaMedia()` respetan las horas de silencio configuradas.
- **Conectividad**: `SincronizaNTP()` solo se ejecuta si hay conexión a internet.

---

## 🔗 Integración con Alarmas

Estas funciones están diseñadas para ser usadas como callbacks en el sistema de alarmas. Por ejemplo:

```cpp
// Misa dominical
addExternal(DOW_DOMINGO, 11, 30, 0, accionSecuencia, Config::States::MISA);

// Toque de hora en punto
addExternal0(DOW_TODOS, ALARMA_WILDCARD, 0, 0, accionTocaHora);

// Sincronización diaria
addExternal0(DOW_TODOS, 12, 2, 0, SincronizaNTP);

---

## 📐 Arquitectura modular

Este módulo sigue una arquitectura desacoplada y extensible:

- Las acciones están definidas como funciones independientes, lo que permite invocarlas tanto desde alarmas como desde interfaces externas (por ejemplo, servidor web).
- Las funciones de mantenimiento (como sincronización NTP) no interfieren con las secuencias de campanadas.
- El sistema está preparado para incorporar nuevas acciones sin modificar el núcleo del sistema, facilitando la evolución del proyecto.
- La lógica de verificación (estado del campanario, horario nocturno, conectividad) está integrada en cada acción, lo que garantiza robustez y evita conflictos.
