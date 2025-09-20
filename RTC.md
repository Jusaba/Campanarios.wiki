# 🕰️ RTC — Sincronización horaria con NTP

> 📍 **Módulo que gestiona la sincronización horaria del sistema mediante servidores NTP.**  
> Permite configurar uno o varios servidores, validar la fecha recibida y obtener la hora actual en formato legible.

---

## 📦 Funcionalidades principales

Este módulo se encarga de sincronizar el reloj interno del ESP32 con servidores NTP, validar la fecha recibida y ofrecer funciones auxiliares para obtener la hora como texto.

- 🌐 Sincronización con uno o varios servidores NTP
- ⏳ Validación de fecha recibida (año, mes, día)
- 🧠 Conversión de hora a cadena legible (`YYYY-MM-DD HH:MM:SS`)
- 🔄 Reintentos automáticos en caso de fallo
- 🧪 Verificación de sincronización exitosa (`isNtpSync()`)

---

## 🔧 Funciones definidas

| Función                              | Descripción técnica                                                        |
|--------------------------------------|----------------------------------------------------------------------------|
| `RTC::begin()`                       | Sincroniza con un servidor NTP específico                                  |
| `RTC::beginConMultiplesServidores()` | Sincroniza con hasta 3 servidores NTP, con reintentos y validación         |
| `RTC::ValidaFecha()`                 | Verifica que la fecha recibida sea válida (año > 2020, mes y día correctos)|
| `RTC::isNtpSync()`                   | Devuelve si la sincronización fue exitosa                                  |
| `RTC::getTimeStr()`                  | Devuelve la hora actual como cadena legible                                |
| `RTC::timeToString()`                | Convierte una estructura `tm` en cadena de texto                           |

---

## 🔄 Flujo de sincronización NTP

```text
           ┌────────────────────────────┐
           │     Inicio de RTC::begin   │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Configurar servidor NTP    │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Esperar respuesta NTP      │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Validar fecha recibida     │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Confirmar sincronización   │
           └────────────────────────────┘
```

## 📚 Dependencias principales

| Archivo           | Propósito técnico                                                   |
|-------------------|----------------------------------------------------------------------|
| `RTC.h`           | Declaraciones del módulo RTC y constantes de configuración          |
| `time.h`          | Funciones de tiempo (`getLocalTime`, `tm`, `time_t`)                |
| `Configuracion.h` | Constantes como `NTP_SERVER1`, `GMT_OFFSET_SEC`, `DAYLIGHT_OFFSET_SEC` |
| `Debug.h`         | Trazas de depuración (`DBG_RTC`, `DBG_RTC_PRINT`)                   |

## 🛡️ Validaciones implementadas

✅ Año entre 2020 y 2050

✅ Mes entre 0 y 11

✅ Día entre 1 y 31

✅ Timeout configurable para sincronización

✅ Reintentos automáticos con múltiples servidores

## 🧪 Ejemplo de uso

``` cpp

RTC::begin("pool.ntp.org", 3600, 0, 10000); // Sincroniza con un servidor NTP
if (RTC::isNtpSync()) {
  Serial.println(RTC::getTimeStr());       // Muestra la hora sincronizada
}
```

## ✅ Resumen

El módulo RTC garantiza que el sistema tenga una hora precisa y confiable, esencial para la ejecución de alarmas, registros y eventos temporales. Su diseño robusto permite validar la fecha recibida y adaptarse a múltiples servidores NTP.

## 👤 Autor

Julian Salas Bartolomé

Versión: 2.0 (14/09/2025)