# 🔔 Añadir una nueva secuencia de campanadas

Esta guía documenta el proceso completo para incorporar una nueva secuencia al sistema DialCampanario y Campanarios, incluyendo su definición, activación, visualización y control desde la interfaz web y el dispositivo M5Dial.

---

# 🧩 Tablas de integración de nueva secuencia

## 📁 Campanarios

|    Archivo               | Acción requerida                                                                 |
|--------------------------|----------------------------------------------------------------------------------|
| 📘 `Configuracion.h`     | Definir ID en `Config::Secuencias` y comando I2C en `Config::States`            |
| 📘 `Campanario.h`        | Añadir campo privado `secuenciaActiva` y métodos `get/set`                       |
| 📗 `Campanario.cpp`      | Crear función `ejecutarNuevaSecuencia()` y actualizar receptor I2C              |
| 📗 `servidor.cpp`        | Añadir manejo WebSocket para `"NUEVA_SECUENCIA"` y emitir `SECUENCIA:{id}`      |
| 📘 `I2CServicio.h`       | Declarar `I2CSolicitarSecuenciaActiva()`                                        |
| 📗 `I2CServicio.cpp`     | Implementar `I2CSolicitarSecuenciaActiva()`                                     |
| 📘 `Auxiliar.h`          | Añadir entrada en `OPCIONES[]` y declarar `MensajeNuevaSecuencia()`             |

### Configuracion.h

Añadir comando de secuencia en Config::States::I2CState

```cpp

        // ==================== ESTADOS I2C ====================
        namespace States {
            enum I2CState : uint8_t {
                .
                .
                NUEVASECUENCIA = 25
            }
        }

```
Añadir id de nueva secuencia

```cpp

        // ==================== SECUENCIAS ====================
        namespace Secuencia {
                    .
                    .
                    constexpr uint8_t NUEVASECUENCIA = 10;   
        }     

```

### Campanario.h

Crear nueva secuencia

```cpp

    const PasoSecuencia secuenciaNUEVASECUENCIA[] = {
        {0, 1, 1200},  
        {1, 1, 1000},
        {0, 1, 900},
        {1, 1, 800}
    }

    static constexpr int numPasosNUEVASECUENCIA = sizeof(secuenciaNUEVASECUENCIA) / sizeof(PasoSecuencia);
```

Declarar la nueva funcion publica

```cpp

    void TocaNuevaSecuencia (void);                                                 //!< Toca la secuencia de campanadas para fNuevaSecuencia

```

### Campanario.cpp

Incluir el metodo para el toque de la nueva secuencia

```cpp

    void CAMPANARIO::TocaNuevaSecuencia(void) {
        DBG_CAM("Tocando campanas para NuevaSecuencia...");
        DBG_CAM_PRINT ("numPasosDifuntos: ");
        DBG_CAM(numPasosNUEVASECUENCIA);
        this->_GeneraraCampanadas(secuenciaNUEVASECUENCIA, numPasosNUEVASECUENCIAntos);       // Genera la secuencia plana de campanadas para NUEVASECUENCIA
        this->IniciarSecuenciaCampanadas();                                         // Inicia la secuencia de toque de campanadas
        this->_nEstadoCampanario |= Config::States::BIT_SECUENCIA;                  // Marca el estado del campanario como tocando NUEVASEUUENCIA
    }

```

### Servidor.cpp

En la funcion procesaMensajeWebSocket() añadir la nueva secuencia

```cpp

        if (mensaje == "Difuntos") {                                        // Si el mensaje es "Difuntos"
                .
                .
        } else if (mensaje == "NuevaSecuencia") {                           // Si el mensaje es "NuevaSecuencia"
            nToque = Config::States::NUEVASECUENCIA;                        // Establece la secuencia a Misa para tocar misa
            ws.textAll("REDIRECT:/Campanas.html");                          // Indica a los clientes que deben redirigir a la pantalla de presentacion de las campanas
            DBG_SRV("Procesando mensaje: NUEVASECUENCIA");
        } else if (mensaje == ........) {                                   // Si el mensaje es "Fiesta"
                .
                .
        }

```



## 📁 data

|    Archivo               | Acción requerida                                                                 |
|--------------------------|----------------------------------------------------------------------------------|
| 🌐 `index.html`          | Añadir botón `<button onclick="SelNuevaSecuencia()">Nueva Secuencia</button>`   |
| 🌐 `campana.js`          | Añadir función `SelNuevaSecuencia()` y receptor `SECUENCIA:{id}` opcional       |



### 🌐 index.html

Añadir estilo para el nuevo boton

```html

    .button.Fiesta {
         background-color: #e74c3c;
     }
    .button.NuevaSecuencia {
         background-color: #23d43eff;
     }
```

Añadir el boton

```html
    <div class="content">
        <div class="button-grid">
            .
            .
            .
            <button class="button NuevaSecuencia" onclick="SelNuevaSecuencia()">NUEVASECUENCIA</button>
            .
            .
        </div>
    </div>

````

Crear la funcion para actuar con el click del boton

```javascript

            function SelFiesta() {
                websocket.send("Fiesta");
            }
            function SelNuevaSecuencia() {
                websocket.send("NuevaSecuencia");                    //Texto que recibira Servidor.cpp de Campanarios
            }

```

### 🌐 Campana.js

Declarar el estado

```javascript

// ============================================================================
// CONSTANTES DE ESTADO - Sincronizadas con Config::States en ESP32
// ============================================================================
const CampanarioStates = {
    // Estados I2C (para comandos)
    .
    .
    FIESTA: "Fiesta",
    NUEVASECUENCIA: "NuevaSecuencia",
    .
    .
}
```

Declarar el boton en la funcion que lo habilita o deshabilita

```javascript

    function habilitarBotonesCampanadas(habilitar) {
        // Buscar botones por su clase CSS
        .
        .
        const botonFiesta = document.querySelector(".button.Fiesta");
        const botonNuevaSecuencia = document.querySelector(".button.NuevaSecuencia");            //Clase asignada cuando se crea el boton en index.html

```

Añadir los estados del nuevo boton, 

```javascript

       if (botonNuevaSecuencia) {
            if (habilitar) {
                // Habilitar botÃ³n
                botonNuevaSecuencia.disabled = false;
                botonNuevaSecuencia.classList.remove("disabled-mobile");
                botonNuevaSecuencia.style.opacity = "1";
                botonNuevaSecuencia.style.cursor = "pointer";
                botonNuevaSecuencia.style.pointerEvents = "auto";
                botonNuevaSecuencia.style.backgroundColor = "#23d43eff"; // Color original puesto en la definicion de estilo
                botonNuevaSecuencia.style.webkitTouchCallout = "default";
                botonNuevaSecuencia.style.webkitUserSelect = "auto";
                botonNuevaSecuencia.title = "";
                botonNuevaSecuencia.onclick = function() { SelNuevSecuencia(); }; // Restaurar funciÃ³n
            } else {
                // Deshabilitar botÃ³n
                botonNuevaSecuencia.disabled = true;
                botonNuevaSecuencia.classList.add("disabled-mobile");
                botonNuevaSecuencia.style.opacity = "0.5";
                botonNuevaSecuencia.style.cursor = "not-allowed";
                botonNuevaSecuencia.style.pointerEvents = "none"; // Previene cualquier interacciÃ³n
                botonNuevaSecuencia.style.backgroundColor = "#888"; // Color gris
                botonNuevaSecuencia.style.webkitTouchCallout = "none";
                botonbotonNuevaSecuenciaFiesta.style.webkitUserSelect = "none";
                botonNuevaSecuencia.title = "Campanadas protegidas - No disponible durante perÃ­odo de toque";
                botonbotonNuevaSecuenciaFiesta.onclick = function(e) {
                    e.preventDefault();
                    e.stopPropagation();
                    return false;
                }; // Bloquear funciÃ³n
            }
        }

## 📁 DialCampanario

|    Archivo               | Acción requerida                                                                 |
|--------------------------|----------------------------------------------------------------------------------|
| 📗 `Display.cpp`         | Implementar `MensajeNuevaSecuencia()` y añadir sprite a `SPRITES[]`             |
| 📘 `Imagen.h`            | Definir array `NuevaSecuencia[]` con imagen                                     |
| 📘 `Config::SpriteIndex` | Añadir índice `NUEVA_SECUENCIA`                                                 |

## 📁 data

|    Archivo               | Acción requerida                                                                 |
|--------------------------|----------------------------------------------------------------------------------|
| 🌐 `index.html`          | Añadir botón `<button onclick="SelNuevaSecuencia()">Nueva Secuencia</button>`   |
| 🌐 `campana.js`          | Añadir función `SelNuevaSecuencia()` y receptor `SECUENCIA:{id}` opcional       |

---

## 🧠 Convención de emojis

- 📘 = archivo de cabecera (`.h`)
- 📗 = archivo de implementación (`.cpp`)
- 🌐 = archivo web (`.html`, `.js`)
