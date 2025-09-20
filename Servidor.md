# 🌐 Servidor — HTTP + WebSocket para control remoto

> 📍 **Módulo que gestiona el servidor HTTP y WebSocket del sistema.**  
> Permite la interacción remota con el campanario, ejecución de secuencias, control de calefacción y consulta de estados.

---

## 📦 Funcionalidades principales

Este módulo inicia el servidor web en el puerto 80, configura rutas protegidas por autenticación y gestiona eventos WebSocket para controlar el sistema en tiempo real.

- 🌍 Servidor HTTP asíncrono (`AsyncWebServer`)
- 🔌 WebSocket bidireccional (`/ws`)
- 🔐 Autenticación básica en rutas protegidas
- 📄 Servido de archivos desde SPIFFS (`index.html`, `Campanas.html`)
- 🔁 Procesamiento de comandos WebSocket
- 🔥 Control remoto de calefacción
- 🔔 Activación de secuencias de campanadas
- 📡 Verificación de conexión a Internet

---

## 🔧 Funciones definidas

| Función                        | Descripción técnica                                                  |
|--------------------------------|----------------------------------------------------------------------|
| `ServidorOn()`                 | Inicia el servidor HTTP y WebSocket, configura rutas y autenticación |
| `onEvent()`                    | Manejador de eventos WebSocket (conexión, datos, desconexión)        |
| `procesaMensajeWebSocket()`    | Procesa comandos recibidos por WebSocket y ejecuta acciones          |
| `hayInternet()`                | Verifica si hay conexión a Internet mediante petición HTTP           |

---

## 🔄 Flujo de ejecución de `ServidorOn()`

```text
           ┌────────────────────────────┐
           │        Inicio              │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Montaje de SPIFFS          │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Configuración WebSocket    │
           └────────────────────────────┘
                    ↓
           ┌─────────────────────────────────────────────┐
           │ Definición de rutas HTTP con autenticación  │
           └─────────────────────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Servido de archivos SPIFFS │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Inicio del servidor        │
           └────────────────────────────┘
```

## 📡 Comandos WebSocket disponibles

| Comando                  | Acción ejecutada                                     |
|--------------------------|------------------------------------------------------|
| `"Difuntos"`             | Ejecuta secuencia de difuntos                        |
| `"Misa"`                 | Ejecuta secuencia de misa                            |
| `"Fiesta"`               | Ejecuta secuencia de fiesta                          |
| `"PARAR"`                | Detiene la secuencia actual                          |
| `"CALEFACCION_ON:x"`     | Enciende calefacción por `x` minutos                 |
| `"CALEFACCION_OFF"`      | Apaga la calefacción                                 |
| `"GET_CALEFACCION"`      | Devuelve estado actual de la calefacción             |
| `"GET_TIEMPOCALEFACCION"`| Devuelve minutos restantes de calefacción            |
| `"GET_CAMPANARIO"`       | Devuelve estado actual del campanario                |

## 📚 Dependencias principales

| Archivo           | Propósito técnico                                                   |
|-------------------|---------------------------------------------------------------------|
| `Servidor.h`      | Declaraciones del servidor y WebSocket                              |
| `Campanario.h`    | Control de secuencias y calefacción                                 |
| `Configuracion.h` | Estados y parámetros del sistema                                    |
| `Debug.h`           | Sistema de logging modular (`DBG_DBG_SRV_*`)                      |
| `SPIFFS.h`        | Servido de archivos HTML desde sistema de archivos                  |
| `HTTPClient.h`    | Verificación de conexión a Internet (`hayInternet()`)               |

## 🛡️ Seguridad y validaciones

Autenticación básica en rutas HTTP (usuario, clave)

Validación de comandos WebSocket

Protección contra mensajes no reconocidos

Validación de rango de minutos para calefacción

##  ✅ Resumen
El módulo Servidor permite controlar el sistema de campanario desde una interfaz web protegida, recibir comandos en tiempo real por WebSocket y consultar estados del sistema. Su diseño modular y asíncrono garantiza una respuesta rápida y segura.

## 👤 Autor

Julian Salas Bartolomé

Versión: 2.0 (14/09/2025)