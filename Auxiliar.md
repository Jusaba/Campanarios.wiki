# 🧰 Auxiliar — Coordinador de eventos y estado

> Este módulo gestiona la lógica de alto nivel del sistema: ejecuta secuencias, controla la calefacción, verifica la conexión a Internet y activa la protección de campanadas según la hora.

---

## 🧩 Funciones principales

| Función                          | Propósito técnico                                                  |
|----------------------------------|----------------------------------------------------------------------|
| `TestCampanadas()`              | Actualiza la secuencia activa y notifica por WebSocket              |
| `EjecutaSecuencia()`            | Ejecuta una acción según código recibido (difuntos, misa, calefacción…) |
| `TestInternet()`                | Verifica si hay conexión a Internet y actualiza estado              |
| `EsPeriodoToqueCampanas()`      | Determina si estamos en ventana horaria para activar protección     |
| `ActualizaEstadoProteccionCampanadas()` | Cambia el estado de protección si corresponde               |

---

## 🔐 Protección automática de campanadas

El sistema activa o desactiva la protección de campanadas según la hora:

Hora en punto: minutos 57–03   Config::Time::INICIO_VENTANA_HORA  - Config::Time::FIN_VENTANA_HORA

Media hora: minutos 27–33      Config::Time::INICIO_VENTANA_MEDIA - Config::Time::FIN_VENTANA_MEDIA

Requiere RTC sincronizado por NTP

## 🌐 Gestión de conexión a Internet

Verifica si hay conexión real (hayInternet())

Si no hay, intenta reconectar (ConectarWifi)

Si se recupera, reinicia el servidor (ServidorOn)

Actualiza el estado del campanario (SetInternetConectado, ClearInternetConectado)

## 🔥 Temporización de calefacción

Valor por defecto: 45 minutos

Puede modificarse desde WebSocket con SET_TEMPORIZADOR

Se activa con CALEFACCION_ON y se apaga con CALEFACCION_OFF

## 🧠 Variables globales del sistema

| Variable                  | Descripción técnica                                 |
|---------------------------|-----------------------------------------------------|
| `Campanario`              | Instancia principal del sistema físico              |
| `nCampanaTocada`          | Última campana tocada                               |
| `lConexionInternet`       | Estado actual de conexión a Internet                |
| `lProteccionCampanadas`   | Protección activa según hora (basada en RTC y NTP)  |
| `nTemporizacionCalefaccion` | Minutos de calefacción programados               |
| `nSegundosTemporizacion`  | Temporización en segundos (uso auxiliar interno)    |

---

Este módulo complementa el programa principal **Campanarios.ino** y permite que el sistema reaccione a eventos externos, mantenga su estado sincronizado y proteja las campanadas en momentos críticos. Es el puente entre la lógica embebida y la interfaz web.