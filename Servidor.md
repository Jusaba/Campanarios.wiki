# 🌐 Servidor — HTTP + WebSocket con gestión completa de alarmas

> 📍 **Módulo que gestiona el servidor HTTP y WebSocket del sistema.**  
> Permite la interacción remota con el campanario, ejecución de secuencias, control de calefacción, **gestión completa de alarmas personalizables** y **configuración multiidioma**.

---

## 📦 Funcionalidades principales

Este módulo inicia el servidor web en el puerto 80, configura rutas protegidas por autenticación y gestiona eventos WebSocket para controlar el sistema en tiempo real con **funcionalidades avanzadas de gestión web**.

- 🌍 Servidor HTTP asíncrono (`AsyncWebServer`)
- 🔌 WebSocket bidireccional (`/ws`)
- 🔐 Autenticación básica en rutas protegidas
- 📄 Servido de archivos desde SPIFFS (`index.html`, `Campanas.html`)
- 🔁 Procesamiento de comandos WebSocket
- 🔥 Control remoto de calefacción
- 🔔 Activación de secuencias de campanadas
- 📡 Verificación de conexión a Internet
- **🆕 GESTIÓN DE ALARMAS:** Sistema completo de alarmas personalizables vía web
- **🆕 MULTIIDIOMA:** Configuración catalán/español con persistencia JSON
- **🆕 PERSISTENCIA:** Almacenamiento automático en SPIFFS de configuración
- **🆕 API AVANZADA:** Comandos especializados para alarmas y configuración

---

## 🔧 Funciones definidas

| Función                        | Descripción técnica                                                  |
|--------------------------------|----------------------------------------------------------------------|
| `ServidorOn()`                 | Inicia el servidor HTTP y WebSocket, configura rutas y autenticación |
| `onEvent()`                    | Manejador de eventos WebSocket (conexión, datos, desconexión)        |
| `procesaMensajeWebSocket()`    | Procesa comandos recibidos por WebSocket y ejecuta acciones          |
| `hayInternet()`                | Verifica si hay conexión a Internet mediante petición HTTP           |
| **🆕 `procesarComandoAlarma()`**    | **Procesa comandos especializados de gestión de alarmas**        |
| **🆕 `convertirDiaAMascara()`**     | **Convierte día web (0-7) a máscara del sistema**                |
| **🆕 `cargarIdiomaDesdeConfig()`**  | **Carga idioma configurado desde /config.json**                  |
| **🆕 `guardarIdiomaEnConfig()`**    | **Guarda idioma seleccionado en SPIFFS**                         |
| **🆕 `obtenerConfiguracionJSON()`** | **Obtiene configuración completa como JSON**                     |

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
           │ 🆕 Carga de configuración   │
           │    (idioma, alarmas)       │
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
           │ 🆕 Inicialización sistema   │
           │    de alarmas              │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Inicio del servidor        │
           └────────────────────────────┘
```

## 📡 Comandos WebSocket disponibles

### 🔔 **Comandos básicos del campanario**
| Comando                  | Acción ejecutada                                     |
|--------------------------|------------------------------------------------------|
| `"Difuntos"`             | Ejecuta secuencia de difuntos                        |
| `"Misa"`                 | Ejecuta secuencia de misa                            |
| `"Fiesta"`               | Ejecuta secuencia de fiesta                          |
| `"PARAR"`                | Detiene la secuencia actual                          |

### 🔥 **Comandos de calefacción**
| Comando                  | Acción ejecutada                                     |
|--------------------------|------------------------------------------------------|
| `"CALEFACCION_ON:x"`     | Enciende calefacción por `x` minutos                 |
| `"CALEFACCION_OFF"`      | Apaga la calefacción                                 |
| `"GET_CALEFACCION"`      | Devuelve estado actual de la calefacción             |
| `"GET_TIEMPOCALEFACCION"`| Devuelve minutos restantes de calefacción            |

### 📊 **Comandos de estado**
| Comando                  | Acción ejecutada                                     |
|--------------------------|------------------------------------------------------|
| `"GET_CAMPANARIO"`       | Devuelve estado actual del campanario                |

### **🆕 Comandos de gestión de alarmas**
| Comando                  | Acción ejecutada                                     |
|--------------------------|------------------------------------------------------|
| `"ADD_ALARMA_WEB"`       | **Crea nueva alarma personalizable**                 |
| `"EDIT_ALARMA_WEB"`      | **Modifica alarma existente**                        |
| `"DELETE_ALARMA_WEB"`    | **Elimina alarma por ID web**                        |
| `"TOGGLE_ALARMA_WEB"`    | **Habilita/deshabilita alarma**                      |
| `"GET_ALARMAS_WEB"`      | **Obtiene lista completa de alarmas**                |
| `"GET_STATS_ALARMAS_WEB"`| **Obtiene estadísticas del sistema**                 |

### **🆕 Comandos de configuración**
| Comando                  | Acción ejecutada                                     |
|--------------------------|------------------------------------------------------|
| `"SET_IDIOMA"`           | **Cambia idioma del sistema (ca/es)**                |
| `"GET_IDIOMA"`           | **Obtiene idioma actual configurado**                |
| `"GET_CONFIG"`           | **Obtiene configuración completa JSON**              |

### **📡 Comandos OTA**
| Comando                  | Acción ejecutada                                     |
|--------------------------|------------------------------------------------------|
| `"CHECK_OTA"`            | Comprueba si hay actualizaciones disponibles         |
| `"UPDATE_OTA"`           | Inicia actualización completa del firmware           |
| `"GET_VERSION"`          | Devuelve versión actual del firmware                 |

---

## 🔧 **Estructura de datos para alarmas**

### **📥 Crear alarma (ADD_ALARMA_WEB)**
```json
{
  "nombre": "Misa Domingo",
  "descripcion": "Primera llamada dominical", 
  "dia": 1,          // 0=todos, 1=domingo, 2=lunes...7=sábado
  "hora": 11,        // 0-23
  "minuto": 5,       // 0-59
  "accion": "MISA",  // "MISA", "DIFUNTOS", "FIESTA"
  "habilitada": true
}
```

### **📤 Respuesta de alarmas (ALARMAS_WEB)**
```json
[
  {
    "id": 1,
    "nombre": "Misa Domingo",
    "descripcion": "Primera llamada",
    "dia": 1,
    "hora": 11,
    "minuto": 5,
    "accion": "MISA",
    "habilitada": true
  }
]
```

### **📊 Estadísticas del sistema**
```json
{
  "total": 5,
  "habilitadas": 4,
  "personalizables": 3,
  "sistema": 2,
  "maximas": 16
}
```

---

## **🆕 Tipos de acción de alarmas**

| Tipo        | Descripción                           | Parámetro automático        |
|-------------|---------------------------------------|----------------------------|
| `"MISA"`    | Secuencia de llamada a misa          | `Config::States::MISA`     |
| `"DIFUNTOS"`| Secuencia de toque de difuntos       | `Config::States::DIFUNTOS` |
| `"FIESTA"`  | Secuencias festivas personalizables  | Configurable               |

---

## **🆕 Sistema multiidioma**

### **Idiomas soportados**
- **`"ca"`** - Catalán (por defecto)
- **`"es"`** - Español

### **Configuración persistente**
- **Archivo:** `/config.json` en SPIFFS
- **Cambio dinámico:** Sin necesidad de reinicio
- **Fallback:** Automático a catalán si hay errores

---

## 📚 Dependencias principales

| Archivo           | Propósito técnico                                                   |
|-------------------|---------------------------------------------------------------------|
| `Servidor.h`      | Declaraciones del servidor y WebSocket                              |
| `Campanario.h`    | Control de secuencias y calefacción                                 |
| `Configuracion.h` | Estados y parámetros del sistema                                    |
| `Debug.h`         | Sistema de logging modular (`DBG_SRV_*`)                           |
| `SPIFFS.h`        | Servido de archivos HTML desde sistema de archivos                  |
| `HTTPClient.h`    | Verificación de conexión a Internet (`hayInternet()`)               |
| **🆕 `Alarmas.h`**    | **Sistema de alarmas personalizables**                         |
| **🆕 `ArduinoJson.h`** | **Serialización JSON para alarmas y configuración**           |

---

## 🛡️ Seguridad y validaciones

- ✅ Autenticación básica en rutas HTTP (usuario, clave)
- ✅ Validación de comandos WebSocket
- ✅ Protección contra mensajes no reconocidos  
- ✅ Validación de rango de minutos para calefacción
- **🆕 ✅ Validación de parámetros de alarmas (hora, minuto, día)**
- **🆕 ✅ Protección contra IDs de alarmas inexistentes**
- **🆕 ✅ Validación de códigos de idioma soportados**
- **🆕 ✅ Manejo de errores JSON malformados**

---

## **🆕 Flujo de gestión de alarmas**

```text
    📱 Cliente Web
         ↓
    📡 WebSocket Command
         ↓
    🔧 procesarComandoAlarma()
         ↓
    🔄 convertirDiaAMascara()
         ↓
    🔔 Alarmas.addPersonalizable()
         ↓
    💾 Persistencia automática JSON
         ↓
    📤 Confirmación a todos los clientes
```

---

## **🆕 Archivos de configuración**

| Archivo                          | Contenido                        | Formato  |
|----------------------------------|----------------------------------|----------|
| `/alarmas_personalizadas.json`  | Alarmas creadas por el usuario   | JSON     |
| `/config.json`                   | Idioma y configuración general   | JSON     |
| `/index.html`                    | Interfaz web principal           | HTML     |
| `/Campanas.html`                 | Interfaz de control de campanas  | HTML     |

---

##  ✅ Resumen

El módulo Servidor permite controlar el sistema de campanario desde una interfaz web protegida, recibir comandos en tiempo real por WebSocket y consultar estados del sistema. **Su diseño modular y asíncrono ahora incluye gestión completa de alarmas personalizables, configuración multiidioma y persistencia automática**, garantizando una respuesta rápida y segura con **funcionalidades avanzadas de administración web**.

### **🚀 Nuevas capacidades v3.1:**
- 🔔 **Creación/edición/eliminación de alarmas vía web**
- 🌐 **Sistema multiidioma con persistencia automática** 
- 💾 **Almacenamiento JSON en SPIFFS**
- 🔄 **Sincronización en tiempo real con todos los clientes**
- 📊 **Estadísticas completas del sistema de alarmas**
- ⚙️ **Configuración automática de callbacks por tipo de acción**

---

## 👤 Autor

Julian Salas Bartolomé

**Versión: 1.3.3 (Diciembre 2025)**

---

### 📝 Registro de versiones

- **v1.0** - Servidor básico HTTP
- **v2.0** - WebSocket y integración con CAMPANARIO
- **v3.0** - SPIFFS, verificación Internet y debug avanzado
- **v3.1** - Sistema completo de alarmas personalizables y configuración multiidioma