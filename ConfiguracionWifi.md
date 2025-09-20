# 📶 Configuración WiFi — Conexión y asignación de red

> 📍 **Módulo que gestiona la conexión WiFi del sistema usando parámetros definidos por el usuario.**  
> Permite configurar IP estática, conectar a la red, verificar señal y activar servicios como DNS y NTP.

---

## 📦 Funcionalidades principales

Este módulo conecta el ESP32 a una red WiFi utilizando los datos almacenados en `ConfigWiFi`. Valida la IP, configura la red, verifica la conexión y activa servicios dependientes como DNS y RTC.

- 📡 Conexión WiFi con SSID y contraseña
- 🧠 Validación de IP estática (formato y rango)
- ⚙️ Configuración de IP, gateway, subnet y DNS
- 🔄 Conexión con timeout configurable
- 📶 Lectura de RSSI e IP asignada
- 🌍 Activación de servicios DNS (`ActualizaDNS`)
- 🕰️ Sincronización horaria con NTP (`RTC::beginConMultiplesServidores`)
- 🐞 Trazas de depuración activables (`DBG_WIFI`)

---

## 🔧 Función principal

| Función              | Descripción técnica                                                  |
|----------------------|----------------------------------------------------------------------|
| `ConectarWifi()`     | Conecta a la red WiFi usando `ConfigWiFi`, valida IP y activa servicios |

---

## 🔄 Flujo de conexión WiFi

```text
           ┌────────────────────────────┐
           │     Inicio de función      │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Validar IP estática        │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────────────────┐
           │ Configurar red (IP/gateway/subnet/DNS) │
           └────────────────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Iniciar conexión WiFi      │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Esperar conexión o timeout │
           └────────────────────────────┘
                    ↓
           ┌──────────────────────────────────┐
           │ Si conectado → activar DNS y RTC │
           └──────────────────────────────────┘

```

## 📚 Dependencias principales

| Archivo             | Propósito técnico                                                       |
|---------------------|-------------------------------------------------------------------------|
| `ConexionWifi.h`    | Declaraciones del módulo y estructura `ConfigWiFi`                      |
| `DNSServicio.h`     | Actualización dinámica del dominio (`ActualizaDNS`)                     |
| `Servidor.h`        | Acceso a `hayInternet()` y servicios web                                |
| `RTC.h`             | Sincronización horaria con NTP (`beginConMultiplesServidores`)          |
| `ModoAp.h`          | Alternativa de configuración en modo AP                                 |
| `Configuracion.h`   | Declaracion de Constantes                                               |
| `Debug.h`           | Trazas de depuración (`DBG_WIFI_*`)                                     |

## 🛡️ Validaciones implementadas

✅ Verificación de formato IP (a.b.c.d)

✅ Rango de octetos (0–255)

✅ Configuración de IP estática si es válida

✅ Fallback automático a DHCP si IP inválida

✅ Timeout configurable para conexión

✅ Trazas de conexión y estado de red

## 🧪 Ejemplo de uso

```cpp

ConfigWiFi cfg;
strcpy(cfg.ssid, "MiRed");
strcpy(cfg.password, "clave123");
strcpy(cfg.ip, "192.168.1.50");
strcpy(cfg.dominio, "magaru.local");

bool ok = ConectarWifi(cfg, 10000); // 10 segundos de timeout
if (!ok) iniciarModoAP();           // Fallback si falla

 ```

## 👤 Autor

Julian Salas Bartolomé

Versión: 2.0 (14/09/2025)