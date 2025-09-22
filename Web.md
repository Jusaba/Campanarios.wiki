# 🌐 Interfaz Web — Documentación General

La interfaz web permite controlar eventos físicos (campanas, calefacción) desde el navegador. Está compuesta por una estructura HTML modular, lógica JavaScript reactiva y comunicación en tiempo real con el sistema embebido.

Se localiza en data/ y contiene tres ficheros

    - index.html
    - Campanas.js
    - Campanas.html
  
---

## 🧩 Estructura principal — `index.html`

### 🔝 Encabezado (`topnav`)
Muestra el nombre de la parroquia.

### 🎛️ Panel de botones (`button-grid`)
Activa eventos como Misa, Difuntos y Fiesta. Cada botón llama a una función JavaScript (`SelMisa()`, `SelDifuntos()`, `SelFiesta()`).

### 🔥 Control de calefacción (`calefaccion-container`)
Permite encender la calefacción, visualizar el estado y abrir el selector de minutos.

### ⏱️ Modal de minutos (`modalMinutos`)
Selector visual para configurar la duración de la calefacción mediante tres dígitos (centenas, decenas, unidades).

---

## 🧠 Lógica de interfaz en index.html — `script`

### 🔔 Activación de eventos

- Envío de comandos por WebSocket: `Misa`, `Difuntos`, `Fiesta`
- Alternativa por `fetch()` para sistemas sin WebSocket

### 🔥 Control de calefacción

- Encendido/apagado con visualización dinámica (`000m` o `mmm:ss`)
- Temporizador regresivo con cuenta atrás en segundos
- Sincronización visual con el estado físico del sistema

### ⏱️ Selector de minutos

- Tres dígitos para configurar hasta 199 minutos
- Modal táctil con botones `+` y `-`
- Visualización en tiempo real y confirmación con `Aceptar`

### 🧾 Eventos globales

- Inicialización de la visualización al cargar la página
- Cierre automático del modal al hacer clic fuera

---

# 🔔 Comunicación embebida — `campana.js`

Este módulo gestiona la comunicación en tiempo real entre la interfaz web y el sistema embebido, usando WebSocket. Permite activar campanas, controlar la calefacción y responder al estado del sistema.

### 🌐 Conexión WebSocket

- Se establece automáticamente al cargar la página (`onload`)
- Usa el gateway local: `ws://<hostname>:8080/ws`
- Reintenta la conexión si se pierde

### 📡 Comunicación con el sistema

El sistema responde con mensajes que activan funciones específicas:

- `REDIRECT:` → Redirige a otra página
- `CAMPANA:` → Activa una campana por ID
- `CALEFACCION:ON:{minutos}` → Enciende calefacción y arranca temporizador
- `CALEFACCION:OFF` → Apaga calefacción y restaura visualización
- `CALEFACCION:ERROR` → Muestra alerta por fallo de sincronización
- `TIEMPO_CALEFACCION:{segundos}` → Actualiza tiempo restante si ya está encendida
- `PROTECCION:ON / OFF` → Habilita o deshabilita botones de campanadas
- `ESTADO_CAMPANARIO:{byte}` → Evalúa bits de estado y actualiza interfaz

### 🧩 Estados definidos

```javascript
CampanarioStates = {
  DIFUNTOS, MISA, FIESTA, STOP,
  GET_CAMPANARIO, GET_TIEMPO_CALEFACCION,
  BIT_DIFUNTOS, BIT_MISA, BIT_FIESTA,
  BIT_HORA, BIT_CUARTOS, BIT_CALEFACCION,
  BIT_SIN_INTERNET, BIT_PROTECCION_CAMPANADAS
}

```
---

## 🔔 Campanas.html — Vista de activación visual

Esta página muestra la activación visual de las campanas cuando se ejecuta un evento desde la interfaz principal.

### 🧩 Funcionalidad

- Muestra dos campanas SVG (`campana0` y `campana1`) con animación visual al activarse.
- Cada campana se escala y resalta brevemente para indicar que está sonando.
- Incluye un botón fijo inferior **"Parar Toque"** que permite detener manualmente la secuencia enviando el comando `PARAR`.

### 🎯 Propósito

- Confirmar visualmente que el sistema ha ejecutado el toque.
- Ofrecer una forma rápida de cancelar el evento desde una vista dedicada.
- Optimizado para pantallas táctiles y móviles.

### 📦 Dependencias

- Requiere `Campanas.js` para gestionar la activación visual y el envío del comando de parada.


---

## 📦 Carga de archivos web en SPIFFS (Arduino IDE)

Para servir la interfaz web desde el ESP32, los archivos deben cargarse en el sistema de archivos SPIFFS. Esto permite que el microcontrolador entregue `index.html`, `script.js`, `style.css`, etc. directamente al navegador.


### 🧰 Requisitos previos

- Tener instalado el **Arduino IDE**
- Instalar el complemento **ESP32 Sketch Data Upload**:
  - Descargar desde [GitHub](https://github.com/me-no-dev/arduino-esp32fs-plugin)
  - Copiar en la carpeta `tools/` del Arduino IDE
  - Reiniciar el IDE

### 📁 Estructura del proyecto

Organiza los archivos web en una carpeta llamada `data/` dentro del mismo directorio del sketch principal (`.ino`):


## 🚀 Cargar en SPIFFS

1. Conecta el ESP32 por USB
2. Selecciona el puerto y placa correcta en el IDE
3. Ve a **Herramientas > ESP32 Sketch Data Upload**
4. Espera a que se complete la carga

> Esto sube todo el contenido de `data/` al sistema de archivos SPIFFS del ESP32

### 🧪 Verificación

En tu código, asegúrate de montar SPIFFS y servir los archivos:

```cpp
#include <SPIFFS.h>
void setup() {
  SPIFFS.begin(true);
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send(SPIFFS, "/index.html", "text/html");
  });
  ...
}
```

## 👤 Autor

Julian Salas Bartolomé

Versión: 2.0 (14/09/2025)