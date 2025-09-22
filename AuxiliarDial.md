# 🧩 Auxiliar.h — Gestión principal del sistema DialCampanario

> 📍 **Módulo que centraliza la lógica de alto nivel del sistema DialCampanario.**  
> Coordina menús, estados, comunicación I2C, interacción con el encoder y control del display.

---

## 📦 Componentes principales

- 🎛️ **Encoder + Botón A**  
  Permiten navegar por menús, seleccionar opciones y configurar la temporización.

- 🖥️ **Display M5Dial**  
  Muestra iconos, mensajes, hora, fecha y temporización. Incluye modo sleep automático.

- 🔁 **Menús dinámicos**  
  Se adaptan al estado del campanario (protección horaria, calefacción, eventos activos).

- 🔌 **Comunicación I2C**  
  Envía comandos y solicita estado, hora, fecha y temporización al ESP32 esclavo.

- 🔥 **Temporizador de calefacción**  
  Permite configurar minutos de calefacción desde el encoder y enviarlos por I2C.

---

## 🔄 Ciclo de funcionamiento

1. **Inicialización**  
   Se llama a `InicializarVariablesGlobales()` para preparar todos los estados.

2. **Lectura de estado I2C**  
   Se solicita el estado actual del campanario (`SolicitarEstadoCampanario`, `SolicitarEstadoHora`, `SolicitarEstadoFechaHora`).

3. **Selección de menú**  
   Según el estado recibido, se asigna el menú correspondiente (`SeleccionaMenu`, `AsignaMenu`).

4. **Interacción del usuario**  
   El usuario navega con el encoder y selecciona con el botón A (`ManejarEncoder`, `ManejarBotonA`).

5. **Procesamiento de acción**  
   Se ejecuta la acción correspondiente: comando I2C o función especial (`ProcesarAccionEstado`).

6. **Visualización en pantalla**  
   Se muestra el sprite y mensaje asociado (`MostrarOpcion`, `MostrarSprite`, `MensajeIconoTexto`, etc.).

7. **Modo sleep automático**  
   Si no hay actividad, el display entra en modo sleep (`ActualizarDisplaySleep`). Se despierta al pulsar el botón A.

## 📦 Funcionalidades principales

- 📋 Gestión dinámica de menús según el estado del campanario
- 🔁 Comunicación I2C con el ESP32 esclavo
- 🎛️ Lectura del encoder rotativo y pulsador
- 🖥️ Control del display y modo sleep
- 🔥 Temporizador de calefacción con configuración visual
- 🧠 Estructuras globales para mantener el estado del sistema

---

## 🧠 Estructuras de estado

| Estructura           | Propósito técnico                                         |
|----------------------|-----------------------------------------------------------|
| `CampanarioEstado`   | Estado actual del campanario (hora, fecha, conexión)      |
| `MenuState`          | Estado del menú activo y selección actual                 |
| `EncoderState`       | Posición y cambio del encoder rotativo                    |
| `DisplayState`       | Control de modo sleep y actividad del display             |
| `TemporizadorState`  | Minutos configurados y estado de configuración            |



## 📋 Menús disponibles

Los menús se definen como arrays de comandos I2C, agrupados según el estado del sistema:

| Menú      | Comandos incluidos                                      |
|-----------|---------------------------------------------------------|
| `menu0`   | DIFUNTOS, MISA, FIESTA, CALEFACCION_ON                  |
| `menu1`   | DIFUNTOS, MISA, FIESTA, CALEFACCION_OFF                 |
| `menu2`   | STOP, CALEFACCION_ON                                    |
| `menu3`   | STOP, CALEFACCION_OFF                                   |
| `menu4`   | CALEFACCION_ON                                          |
| `menu5`   | CALEFACCION_OFF                                         |

> Cada menú tiene su propio número de ítems (`ItemsMenuX`) y se asigna dinámicamente a `menuActual`.


## 🧩 Tabla de opciones (`OPCIONES[]`)

Define todas las acciones disponibles en el sistema, asociando cada estado con una función visual y su tipo de acción:

| Estado                         | Función asociada         | ¿Es comando I2C? |
|--------------------------------|---------------------------|------------------|
| `INICIO`                       | `MensajeInicio`           | ❌ No            |
| `DIFUNTOS`                     | `MensajeDifuntos`         | ✅ Sí            |
| `MISA`                         | `MensajeMisa`             | ✅ Sí            |
| `FIESTA`                       | `MensajeFiesta`           | ✅ Sí            |
| `STOP`                         | `MensajeStop`             | ✅ Sí            |
| `CALEFACCION_ON`              | `MensajeCalefaccionOn`    | ❌ No            |
| `CALEFACCION_OFF`             | `MensajeCalefaccionOff`   | ✅ Sí            |
| `SET_TEMPORIZADOR`            | `nullptr`                 | ❌ No            |

> La tabla se recorre para mostrar opciones en pantalla y decidir si se envía un comando o se ejecuta una acción especial.


## ⚠️ Recomendaciones

- Llamar `InicializarVariablesGlobales()` antes de usar el módulo
- Mantener sincronizados los índices de menú y opciones
- Validar cambios en `Config::States` para evitar desajustes

---

# 🖥️  Gestión de display y navegación de menús

> 📍 **Funciones que controlan el modo sleep del display, la visualización de opciones y la lógica de selección de menús.**  
> Permiten mantener el sistema activo, ahorrar energía y mostrar la opción adecuada según el estado del campanario.



## 🌙 Gestión del modo sleep

| Función                   | Descripción técnica                                                  |
|---------------------------|----------------------------------------------------------------------|
| `DespertarDisplay()`      | Sale del modo sleep, restaura brillo y muestra la opción actual     |
| `ActualizarDisplaySleep()`| Evalúa si debe entrar en modo sleep o actualizar la pantalla según el estado |

### 🧠 Lógica de `ActualizarDisplaySleep()`

- Si el brillo está activo y no estamos en modo sleep:
  - Se incrementa el contador de ciclos
  - Si se supera el umbral (`CICLOS_PARA_SLEEP`), se baja el brillo y se activa el modo sleep
- Si el brillo está apagado:
  - Se muestra la hora o la calefacción temporizada según el estado
  - Se sube el brillo automáticamente
- Si ya estamos en modo sleep:
  - Se actualiza la pantalla sin modificar el brillo


## 📋 Navegación de menús

| Función              | Descripción técnica                                                  |
|----------------------|----------------------------------------------------------------------|
| `MostrarOpcion()`    | Busca y ejecuta la función asociada al estado seleccionado           |
| `AsignaMenu()`       | Asigna el menú activo según el índice y muestra la opción seleccionada|
| `SeleccionaMenu()`   | Determina qué menú usar según el estado del campanario               |

### 🔁 Lógica de `SeleccionaMenu()`

- Si hay protección horaria (`BIT_PROTECCION_CAMPANADAS`):
  - Menú 5 si calefacción ON, menú 4 si OFF
- Si no hay protección:
  - Si hay evento activo (`DIFUNTOS`, `MISA`, `FIESTA`):
    - Menú 3 si calefacción ON, menú 2 si OFF
  - Si no hay evento:
    - Menú 1 si calefacción ON, menú 0 si OFF

> Esta lógica permite adaptar dinámicamente el menú mostrado según el estado del sistema.


# 🎛️ Auxiliar.h — Control de entrada y procesamiento de estados

> 📍 **Funciones que gestionan la interacción del usuario con el M5Dial mediante botones y encoder.**  
> Permiten ejecutar acciones, enviar comandos I2C y configurar la temporización de calefacción.

## 🕹️ Control de entrada

> 📍 **Funciones que gestionan la interacción del usuario con el M5Dial mediante botones y encoder.**  
> Permiten ejecutar acciones, enviar comandos I2C y configurar la temporización de calefacción.

| Función             | Descripción técnica                                                  |
|---------------------|----------------------------------------------------------------------|
| `ManejarBotonA()`   | Procesa la pulsación del botón A, despierta el display o ejecuta acción |
| `ManejarEncoder()`  | Detecta cambios en el encoder y actualiza selección o temporización  |

### 🧠 Lógica de `ManejarBotonA()`

- Si el display está en modo sleep → lo despierta
- Si está configurando temporizador → mantiene el estado `SET_TEMPORIZADOR`
- Si no → procesa el estado seleccionado en el menú

### 🔁 Lógica de `ManejarEncoder()`

- Si está en modo temporizador:
  - Incrementa o decrementa los minutos configurados
  - Muestra el mensaje actualizado
- Si está en modo menú:
  - Cambia la opción seleccionada
  - Marca que hay que actualizar el display


## ⚙️ Procesamiento de estados

| Función                   | Descripción técnica                                                  |
|---------------------------|----------------------------------------------------------------------|
| `ProcesarAccionEstado()`  | Ejecuta la acción asociada al estado actual                         |

### 🔁 Lógica de `ProcesarAccionEstado()`

- Busca el estado en la tabla `OPCIONES[]`
- Si es comando → lo envía por I2C
- Si es acción especial:
  - `INICIO` → no hace nada
  - `CALEFACCION_ON` → inicia configuración de temporizador
  - `SET_TEMPORIZADOR` → envía temporización y actualiza estado

> Si el estado no se encuentra, se muestra una advertencia y se marca actualización de pantalla.


## 🔥 Temporización de calefacción

| Función             | Descripción técnica                                                  |
|---------------------|----------------------------------------------------------------------|
| `SetTemporizacion()`| Inicia el modo de configuración de temporización                    |


### 🧠 Lógica de `SetTemporizacion()`

- Muestra el mensaje de temporización con los minutos actuales
- Cambia el estado actual y anterior a `SET_TEMPORIZADOR`
- Marca que no hay que actualizar el display
- Activa el modo de configuración (`estaConfigurandose = true`)


## 🧠 Observaciones

- El sistema distingue entre comandos I2C y acciones especiales
- La temporización se configura de forma visual e intuitiva
- El encoder permite navegación de menú y ajuste de minutos
- Todas las acciones están trazadas para facilitar depuración

 
# 🔌  Comunicación I2C con el campanario

> 📍 **Funciones que gestionan el envío de comandos y la recepción de estados desde el ESP32 esclavo.**  
> Permiten controlar el sistema remoto y sincronizar la interfaz del M5Dial con el estado actual del campanario.


## 📤 Envío de comandos

| Función                        | Descripción técnica                                                  |
|--------------------------------|----------------------------------------------------------------------|
| `EnviarEstado(nEstado)`        | Envía un comando I2C simple al campanario                           |
| `EnviarEstadoConParametro(e, p)`| Envía un comando I2C con parámetro adicional                        |
| `EnviarTemporizacion()`        | Envía el valor de temporización configurado                         |

> Todas las funciones usan `I2C_EnviarComando()` o `I2C_EnviarComandoConParametro()` y registran trazas de depuración.


## 📥 Solicitudes de estado

| Función                          | Datos recibidos                         | Acción posterior                         |
|----------------------------------|------------------------------------------|------------------------------------------|
| `SolicitarEstadoCampanario()`    | 1 byte → estado del campanario           | Actualiza menú si hay cambio             |
| `SolicitarEstadoHora()`          | 4 bytes → estado + hora                  | Actualiza hora e Internet, selecciona menú |
| `SolicitarEstadoFechaHora(b)`    | 7 bytes → estado + fecha + hora (+ temporización opcional) | Actualiza estructura completa y menú |

### 🧠 Lógica común

- Verifica si la respuesta fue exitosa (`response.success`)
- Actualiza `campanarioEstado` con los datos recibidos
- Si hay cambio de estado → actualiza menú y marca que hay que mostrar el cambio


## 🧠 Observaciones

- Las funciones están preparadas para manejar respuestas incompletas o fallidas
- La estructura `campanarioEstado` se actualiza automáticamente con cada solicitud
- El sistema distingue entre solicitudes simples (`estado`) y compuestas (`fecha/hora/temporización`)
- Las trazas (`DBG_I2C_PRINTF`) permiten depurar fácilmente el flujo de comunicación

# 🧮 Auxiliar.h — Inicialización del sistema DialCampanario

> 📍 **Función que prepara todas las estructuras y variables globales al arrancar el sistema.**  
> Garantiza que el menú, encoder, estado del campanario, display y temporizador comiencen en condiciones controladas.

---

## 🛠️ Función principal

### `InicializarVariablesGlobales()`

Inicializa todos los componentes del sistema:

- 🧭 **Menú**
  - `indiceMenuActivo = 0`
  - `posicionSeleccionada = 0`
  - `numeroDeOpciones = 0`
  - `opcionesDisponibles = nullptr`
  - `hayQueMostrarCambio = false`

- 🎛️ **Encoder**
  - `posicionAnterior = 0`
  - `posicionActual = 0`
  - `hayCambio = false`

- 🔔 **Estado del campanario**
  - `estadoActual = INICIO`
  - `estadoAnterior = INICIO`
  - `tieneInternet = false`
  - Hora: `00:00:00`
  - Fecha: `01/01/24`

- 🖥️ **Display**
  - `estaEnModoSleep = false`
  - `contadorCiclosSleep = 0`
  - `tiempoUltimaActividad = millis()`

- 🔥 **Temporizador**
  - `minutosConfiguracion = 45`
  - `estaConfigurandose = false`


## 🧠 Observaciones

- Esta función debe llamarse al inicio del programa para evitar estados inconsistentes
- Permite que el sistema arranque en modo seguro y predecible
- La fecha y hora iniciales son simbólicas y se actualizan tras la primera lectura I2C
- El temporizador comienza con un valor por defecto de 45 minutos

