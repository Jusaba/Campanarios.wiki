# 🎬 Acciones — Ejecución de eventos programados

> 📍 **Funciones que ejecutan acciones concretas como secuencias de campanadas, toques horarios y sincronización NTP.**  
> Integran lógica de protección, verificación horaria y comunicación con el frontend web.

---

## 📦 Funcionalidades principales

Este módulo define funciones que pueden ser invocadas por alarmas, comandos I2C o WebSocket. Cada acción verifica el estado del sistema antes de ejecutarse, evitando solapamientos y respetando horarios nocturnos.

- 🔔 Ejecución de secuencias programadas (`accionSecuencia`)
- 🕒 Toque de hora sin cuartos (`accionTocaHora`)
- 🕧 Toque de media hora (`accionTocaMedia`)
- 🌐 Sincronización horaria NTP (`SincronizaNTP`)
- 🛡️ Verificación de estado del campanario antes de ejecutar
- 🌙 Protección contra toques nocturnos
- 📡 Comunicación con frontend vía WebSocket
- 🌍 Actualización DNS si hay conexión a Internet

---

## 🔧 Funciones definidas

### 🔔 `accionSecuencia(uint16_t seqId)`

Ejecuta una secuencia de campanadas si el campanario está libre.

```cpp
void accionSecuencia(uint16_t seqId) {
  if (Campanario.GetEstadoSecuencia()) {
    DBG_ACCIONES_PRINTF("Secuencia %u bloqueada - campanario ocupado", seqId);
    return;
  }
  EjecutaSecuencia(seqId);
  DBG_ACCIONES_PRINTF("Secuencia %u ejecutada", seqId);
}
```

## 📚 Dependencias principales

| Archivo             | Propósito técnico                                               |
|---------------------|------------------------------------------------------------------|
| `Auxiliar.h`        | Función `EjecutaSecuencia` y acceso a `Campanario`              |
| `Campanario.h`      | Control de estado y ejecución de toques                         |
| `Servidor.h`        | Comunicación WebSocket con frontend (`ws.textAll`)              |
| `DNSServicio.h`     | Actualización DNS si hay conexión                               |
| `ConexionWifi.h`    | Verificación de conectividad (`hayInternet()`)                  |
| `Configuracion.h`   | Parámetros de horario nocturno (`NOCHE_INICIO_HORA`, etc.)      |


## 🧪 Ejemplo de uso desde alarmas

```cpp
cppAlarmas.addExternal(DOW_DOMINGO, 11, 00, 0, &accionTocaHora);
Alarmas.addExternal(DOW_DOMINGO, 11, 30, 0, &accionTocaMedia);
Alarmas.addExternal(DOW_DOMINGO, 12, 00, 0, &accionSecuencia, Config::States::I2CState::MISA);
```

## 🛡️ Protección y condiciones

Verifica si el campanario está ocupado antes de ejecutar (GetEstadoSecuencia)

Respeta horarios nocturnos definidos en Configuracion.h

Solo actualiza DNS si hay conexión (hayInternet())

## ✅ Resumen 

El módulo Acciones encapsula funciones que pueden ser invocadas por alarmas, comandos remotos o eventos internos. Su diseño modular permite ejecutar eventos con seguridad, respetando el estado del sistema y las condiciones horarias.