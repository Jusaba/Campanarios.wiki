# 🏷️ Releases — Historial de versiones

## 📦 v1.3.3 — Diciembre 2025

**Fecha:** Diciembre 2025
**Tipo:** Versión estable con notificaciones Telegram y actualización OTA

### ✅ Cambios incluidos

- 📡 **Sistema OTA**: Actualización remota del firmware desde GitHub Releases
  - Descarga automática de firmware y SPIFFS
  - Auto-update configurable (cada 24 horas)
  - Verificación de versiones (evita downgrades)
  - Actualización asíncrona (no bloquea WebSocket)

- 📱 **Notificaciones Telegram**: Sistema de alertas push
  - Notificación de arranque del sistema
  - Alertas de secuencias ejecutadas (Misa, Difuntos, Fiesta)
  - Avisos de calefacción On/Off
  - Notificación de reconexión a Internet
  - Alertas de sincronización NTP y actualización DNS
  - Flags configurables vía interfaz web

- 🐞 **Sistema de Debug centralizado**
  - Macros modulares por componente
  - Activación/desactivación por módulo
  - Clase DebugHelper con utilidades

- ⚙️ **Configuración unificada**
  - Namespace `Config` con sub-namespaces organizados
  - Migración de #defines a constexpr
  - Variables dinámicas configurables vía web

- 📄 **Carga de secuencias desde JSON**
  - Archivo Secuencias.json en SPIFFS
  - Secuencias personalizables sin recompilar

> Tag: `v1.3.3`

---

## 📦 estable-sept2025

**Fecha:** 22 de septiembre de 2025  
**Tipo:** Versión estable tras fusión de rama `cron` en `main`

### ✅ Cambios incluidos

- 🔀 Fusión completa de la rama `cron`
- ⏰ Añadidas alarmas de temporización
- 🧰 Refactorización de todos los modulos
- 🔔 Añadida secuencia de Fiesta
- 🌐 Gestión robusta de conexión a Internet

> Esta versión se considera estable para despliegue y documentación.  
> Tag: `estable-sept2025`

### 📅 Septiembre 2025 — Registro de secuencia activa

- Para ampliar el numero de estados del sistema se sustituyen 

```cpp    
    constexpr uint8_t BIT_DIFUNTOS = 0x01;
    constexpr uint8_t BIT_MISA     = 0x02;
    constexpr uint8_t BIT_FIESTA   = 0x04;
```

 Por 
```cpp    
    constexpr uint8_t BIT_SECUENCIA = 0x01; // bit 0
```

El objetivo es liberar bits para ampliar estados, hasta ahora el DialCampanario y WebSocket trataban por igual BIT_DIFUNTOS, BIT_MISA y BIT_FIESTA por lo que se eliminan esos bitd y se deja BIT_SECUENCIA. Por si en un futuro Dial o WebSocket necesitan saber la secuencia que esta activa en el campanario, se ha definido una funcion en Campanario, GetSecuenciaActiva() que devuelve la sentencia activa segun la tabla definida en configuración.

            constexpr uint8_t NINGUNA       = 0;
            constexpr uint8_t DIFUNTOS      = 1;
            constexpr uint8_t MISA          = 2;
            constexpr uint8_t FIESTA        = 3;
            constexpr uint8_t HORA          = 4;
            constexpr uint8_t CUARTOS       = 5;
            constexpr uint8_t PERSONALIZADA = 6;

Se ha añadido comandos en I2C maestro para solicitar la secuencia active y en el excalvo para responder
En servidor tambien se ha tenido en cuenta esta nueva funcionalidad

- Se introduce SECUENCIA_ACTIVA  como nuevo comando
- Se expone por I2C (`SECUENCIA_ACTIVA`) y WebSocket (`GET_SECUENCIA_ACTIVA`)
- Aunque está preparado, esta funcionalidad no se utiliza aún en DialCampanario ni en la interfaz web
- Preparado para futuras funcionalidades como visualización, protección o estadísticas
- 
- > Esta versión se considera estable para despliegue y documentación.  
> Tag: `Secuencia Activa`

## 📦 estable-oct2025
**Fecha:** Fecha: 6 de octubre de 2025 Tipo: 
**Tipo** Versión estable con nuevas funcionalidades web y soporte multilenguaje

### ✅ Cambios incluidos
- 🔔 Incorporación de alarmas personalizadas gestionables vía interfaz web
- 🧩 Modificaciones en Alarmas.h, Alarmas.cpp, Servidor.h y Servidor.cpp para soportar lógica de alarmas personalizadas
- 🌐 Actualización de los archivos HTML, CSS y JavaScript para permitir la creación, edición y eliminación de alarmas desde el navegador
- 🈯 Añadido sistema de cambio de idioma en la interfaz web
- 📡 Sincronización de alarmas personalizadas con el servidor mediante WebSocket
- 🧪 Validación de entradas y persistencia de configuración en el backend

> Esta versión amplía significativamente las capacidades de interacción desde la web, y sienta las bases para futuras extensiones de configuracion. 
> Tag: estable-oct2025
