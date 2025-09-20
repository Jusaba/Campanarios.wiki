# 📡 ModoAP — Portal cautivo para configuración WiFi

> 📍 **Activación del modo punto de acceso (AP) con portal cautivo para configurar parámetros de red.**  
> Permite al usuario introducir SSID, IP, dominio, credenciales y guardar la configuración en EEPROM.

---

## 📦 Funcionalidades principales

Este módulo activa el modo AP del ESP32 y lanza un portal cautivo accesible desde cualquier navegador. El usuario puede configurar la red WiFi, IP deseada, dominio y credenciales, que se almacenan en EEPROM para uso posterior.

- 📶 Activación de modo AP (`WiFi.softAP`)
- 🌐 Portal cautivo DNS (`DNSServer`)
- 🧾 Formulario HTML embebido para configuración
- 💾 Lectura y escritura de configuración en EEPROM
- 🔐 Validación de IP y campos obligatorios
- 🔄 Redirección automática de peticiones HTTP
- 🧠 Integración con `Campanario`, `Servidor` y `Configuracion`

---

## 🔧 Funciones definidas

| Función               | Descripción técnica                                               |
|-----------------------|-------------------------------------------------------------------|
| `iniciarModoAP()`     | Inicia el modo AP, configura el portal cautivo y define rutas web |
| `guardarConfigWiFi()` | Guarda la configuración WiFi en EEPROM                            |
| `cargarConfigWiFi()`  | Carga la configuración WiFi desde EEPROM                          |
| `handleDNS()`         | Procesa peticiones DNS para mantener el portal cautivo activo     |

---

## 🧩 Flujo de ejecución de `iniciarModoAP()`


```text
           ┌────────────────────────────┐
           │         Inicio             │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ WiFi.mode(WIFI_AP)         │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ WiFi.softAP(ssid, password)│
           └────────────────────────────┘
                    ↓
           ┌─────────────────────────────────────┐
           │ Inicio de DNSServer (portal cautivo)│
           └─────────────────────────────────────┘
                    ↓
           ┌──────────────────────────────────────────────────┐
           │ Definición de rutas: "/", "/guardar", onNotFound │
           └──────────────────────────────────────────────────┘
                    ↓
           ┌────────────────────────────────┐
           │ Renderizado de formulario HTML │
           └────────────────────────────────┘
                    ↓
           ┌──────────────────────────────────────┐
           │ Validación y almacenamiento de datos │
           └──────────────────────────────────────┘
                    ↓
           ┌───────────────────────────────┐
           │ Respuesta al cliente y cierre │
           └───────────────────────────────┘


```

## 🧪 Formulario de configuración

El formulario HTML embebido permite configurar:

SSID y contraseña WiFi

IP deseada (4 octetos)

Dominio local

Usuario y clave de acceso

El contenido se envía por POST a /guardar, donde se valida y almacena en configWiFi.

## 📚 Dependencias principales

| Archivo             | Propósito técnico                                               |
|---------------------|-----------------------------------------------------------------|
| `ModoAP.h`          | Declaraciones del módulo y estructura `ConfigWiFi`              |
| `DNSServicio.h`     | Redirección DNS para portal cautivo                             |
| `Servidor.h`        | Servidor web asíncrono (`server.on(...)`)                       |
| `ConexionWifi.h`    | Verificación de conectividad (`hayInternet()`)                  |
| `Configuracion.h`   | Parámetros de red y constantes del sistema                      |
| `Debug.h`           | Sistema de logging modular (`DBG_AP_*`)                         |
| `EEPROM.h`          | Lectura y escritura de configuración persistente                |


## 🛡️ Validaciones implementadas

✅ Verificación de octetos IP (0–255)

✅ Presencia de todos los campos requeridos

✅ Truncado automático de strings si exceden tamaño

✅ Mensajes de error claros en caso de fallo

## ✅ Resumen
El módulo ModoAP permite configurar el sistema sin conexión previa, ideal para instalaciones iniciales o recuperación de red. Su diseño modular y visual facilita la interacción del usuario final y garantiza persistencia de datos mediante EEPROM.

## 👤 Autor

Julian Salas Bartolomé

Versión: 2.0 (14/09/2025)