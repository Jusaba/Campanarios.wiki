# 🌐 Interfaz Web — `index.html`

## 🧩 Estructura del `<body>`

La interfaz web permite activar eventos físicos (campanas, calefacción) desde el navegador. El bloque `<body>` se organiza en tres secciones principales:

---

### 🔝 `topnav`

```html
<div class="topnav">
    <h1>Parroquia</h1>
</div>
```

## 🎛️ button-grid

Botones principales para activar eventos de campanas.

Cada botón llama a una función JavaScript (SelMisa(), SelDifuntos(), SelFiesta()).

```html

<div class="button-grid">
    <button class="button Misa" onclick="SelMisa()">Misa</button>
    <button class="button Difuntos" onclick="SelDifuntos()">Difuntos</button>
    <button class="button Fiesta" onclick="SelFiesta()">Festa</button>
    ...
</div>

```

## 🔥 calefaccion-container

Botón de calefacción con icono SVG y temporizador visual (000m).

Botón adicional para abrir el selector de minutos.

```html
<div class="calefaccion-container">
    <button class="button Calefaccion" id="btnCalefaccion" onclick="toggleCalefaccion()">...</button>
    <button class="button-reloj" onclick="abrirModalMinutos()">...</button>
</div>

```

## ⏱️ modalMinutos

Modal emergente para seleccionar duración de calefacción.

Control por dígitos individuales (digito0, digito1, digito2).

Botones + y - para ajustar cada dígito.

Visualización del total (totalMinutos) y botones de acción (Aceptar, Cancelar).

```html

<div id="modalMinutos" class="modal">...</div>

```
# 🧠 Lógica Web — `script.js` (Parte 1)

## 🎯 Objetivo

Gestionar los eventos de campanas, el control de calefacción y el selector de minutos desde la interfaz web.

---

## 🔘 Eventos de campanas

Envían comandos por WebSocket al sistema embebido.

Activan eventos físicos según el botón pulsado.

```javascript

function SelMisa()     → websocket.send("Misa");
function SelDifuntos() → websocket.send("Difuntos");
function SelFiesta()   → websocket.send("Fiesta");

```

Alternativa basada en fetch() para enviar comandos vía HTTP.

Útil para sistemas sin WebSocket o como fallback.

```javascript

function sendCommand(command)

```

## 🔥 Selector de minutos — lógica del modal

### 🧮 Variables

```javascript
let minutosDigitos = [0, 0, 0];       // Valor actual (centenas, decenas, unidades)
let minutosDigitosTemp = [0, 0, 0];   // Valor temporal en el modal

```

Permiten seleccionar hasta 199 minutos.

### 📂 Flujo de interacción

abrirModalMinutos() → Abre el modal y carga los valores actuales

cerrarModalMinutos() → Cierra sin guardar

aceptarMinutos() → Guarda los minutos seleccionados


### 🔼🔽 Ajuste de dígitos

```javascript

incrementarDigito(posicion)
decrementarDigito(posicion)

```

Posición 0 (centenas): solo 0 o 1

Posiciones 1 y 2: valores 0–9

Actualizan visualización y total en tiempo real

### 🔢 Visualización

```javascript

actualizarVisualizacionDigitos() → Refresca los dígitos en el modal
actualizarTotalMinutos()         → Calcula y muestra el total
actualizarDisplayMinutos()       → Muestra minutos en el botón de calefacción

 ```

## Calefaccion - Logica Web 

Gestiona el estado de la calefacción, el temporizador regresivo y la visualización dinámica en la interfaz.

### ⏱️ Temporizador regresivo

Permite iniciar una cuenta atrás desde minutos o segundos, actualizando la visualización cada segundo.

Controlan el tiempo restante (tiempoRestante) y el intervalo activo (intervaloCuentaRegresiva)

Al finalizar, se detiene el contador y se restaura la visualización

```javascript

iniciarCuentaRegresiva(minutos)
iniciarCuentaRegresivaSegundos(segundos)
detenerCuentaRegresiva()

```

### 🔢 Visualización del tiempo

Muestra el tiempo restante en formato mmm:ss dentro del botón de calefacción

```javascript

actualizarVisualizacionCuentaRegresiva()

```

### 🔘 Control de calefacción

Alterna el estado de lCalefaccion (ON/OFF)

Cambia el color del icono (red / orange)

Muestra u oculta el botón del reloj (mostrarBotonReloj(true/false))

Envía comandos por WebSocket:

CALEFACCION_ON:{minutos}

CALEFACCION_OFF

Inicia o detiene el temporizador según el estado

```javascript

toggleCalefaccion()

```

### 🧮 Utilidades

```javascript
obtenerMinutosTotales()     → Devuelve minutos como número (0–999)
establecerMinutos(valor)    → Configura los dígitos desde un número
mostrarBotonReloj(mostrar)  → Controla visibilidad del botón de reloj
```

### 🧾 Eventos globales

```javascript
window.onclick              → Cierra el modal si se hace clic fuera
window.addEventListener('load') → Inicializa visualización y reloj
```

## 🧠 Observaciones

Toda la lógica está conectada a funciones JavaScript que gestionan el estado del sistema.

El diseño modular permite añadir nuevos botones o eventos fácilmente.

El uso de SVG mejora la visualización en dispositivos móviles.