# 🌐 DNSServicio — Actualización dinámica de dominio

> 📍 **Módulo que actualiza el dominio dinámico en servidores externos cuando cambia la IP local.**  
> Utiliza autenticación HTTP y cacheo inteligente para evitar actualizaciones innecesarias.

---

## 📦 Funcionalidades principales

Este módulo permite mantener actualizado el dominio dinámico del sistema en dos servidores externos. Solo actualiza si la IP local ha cambiado y si hay conexión a Internet.

- 🧠 Cacheo del dominio para evitar actualizaciones redundantes
- 🌍 Conexión a dos servidores DNS externos (`serverpic.cloud`, `serverpic.com`)
- 🔐 Autenticación HTTP básica (`setAuthorization`)
- 📡 Verificación de conexión a Internet (`hayInternet()`)
- 🔄 Actualización automática si cambia la IP local
- 🐞 Trazas de depuración activables (`DEBUGDNS`)

---

## 🔧 Funciones definidas

| Función                   | Descripción técnica                                                       |
|---------------------------|----------------------------------------------------------------------------|
| `ActualizaDNS()`          | Actualiza el dominio en ambos servidores si no coincide con el cache      |
| `ActualizaDNSSiNecesario()`| Verifica si la IP ha cambiado y actualiza el dominio si es necesario     |

---

## 🔄 Flujo de ejecución de `ActualizaDNSSiNecesario()`

```text
           ┌────────────────────────────┐
           │     Inicio de función      │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Verificar dominio cacheado │
           └────────────────────────────┘
                    ↓
           ┌───────────────────────────────┐
           │ Verificar conexión a Internet │
           └───────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Obtener IP local actual    │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Comparar con IP anterior   │
           └────────────────────────────┘
                    ↓
           ┌────────────────────────────┐
           │ Ejecutar `ActualizaDNS()`  │
           └────────────────────────────┘
```

## 📚 Dependencias principales

| Archivo           | Propósito técnico                                               |
|-------------------|-----------------------------------------------------------------|
| `DNSServicio.h`   | Declaraciones del módulo y funciones públicas                   |
| `WiFi.h`          | Obtención de IP local (`WiFi.localIP()`)                        |
| `HTTPClient.h`    | Envío de peticiones HTTP a servidores externos                  |
| `Servidor.h`      | Acceso a `hayInternet()` para verificar conectividad            |
| `Debug.h`         | Trazas de depuración (`DBG_DNS_*`)                   |

## 🛡️ Validaciones implementadas


✅ Cacheo del dominio para evitar peticiones duplicadas

✅ Verificación de conexión antes de actualizar

✅ Comparación de IP actual con la última registrada

✅ Trazas de respuesta HTTP si DEBUGDNS está activo

## 🧪 Ejemplo de uso

```cpp
ActualizaDNS("magaru.local");         // Fuerza actualización manual
ActualizaDNSSiNecesario();            // Actualiza solo si cambió la IP
```

## ✅ Resumen

El módulo DNSServicio garantiza que el sistema mantenga su dominio actualizado en servidores externos, incluso si la IP local cambia. Su diseño evita actualizaciones innecesarias y permite trazas detalladas para depuración.

## 👤 Autor

Julian Salas Bartolomé

Versión: 2.0 (14/09/2025)