# 🔔 Añadir una nueva secuencia de campanadas

Esta guía documenta el proceso completo para incorporar una nueva secuencia al sistema DialCampanario y Campanarios, incluyendo su definición, activación, visualización y control desde la interfaz web y el dispositivo M5Dial.

---

# 🧩 Tablas de integración de nueva secuencia

## 📁 Campanarios

|    Archivo               | Acción requerida                                                                 |
|--------------------------|----------------------------------------------------------------------------------|
| 📘 `Configuracion.h`     | Definir ID en `Config::Secuencias` y comando I2C en `Config::States`            |
| 📘 `Campanario.h`        | Crear la nueva secuencia   y declarar la nueva funcion publica                  |
| 📗 `Campanario.cpp`      | Crear función la funcion para toque de la nueva secuencia                       |
| 📗 `servidor.cpp`        | Añadir en `procesaMensajeWebSocket` () la nueva secuencia                       |
| 📘 `Auxiliar.h`          | Añadir la nueva secuencia a `EjecutaSecuencia()`                                |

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

### Auxiliar.cpp

Añadir a EjecutarSecuencia() la nueva secuencia

```cpp

    switch (nSecuencia) {
        case ...
            break;
        case Config::States::NUEVASECUENCIA:
            Campanario.TocaNuevaSecuencia();
            ws.textAll("REDIRECT:/Campanas.html");
            DBG_AUX("EjecutaSecuencia -> Iniciando secuencia de NuevaSecuencia");
            break;
        case ...
            break;
    }

```

---

## 📁 data

|    Archivo               | Acción requerida                                                                 |
|--------------------------|----------------------------------------------------------------------------------|
| 🌐 `index.html`          | Añadir botón `<button onclick="SelNuevaSecuencia()">Nueva Secuencia</button>`   |
| 🌐 `campana.js`          | Añadir función `SelNuevaSecuencia()` y receptor `SECUENCIA:{id}` opcional       |



###  index.html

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

###  Campana.js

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
```

---

## 📁 DialCampanario

|    Archivo               | Acción requerida                                                                 |
|--------------------------|----------------------------------------------------------------------------------|
| 📘 `Display.h`           | Declarar `MensajeNuevaSecuencia()`                                              |
| 📗 `Display.cpp`         | Implementar `MensajeNuevaSecuencia()` y añadir sprite a `SPRITES[]`             |
| 📘 `Imagen.h`            | Definir array `NuevaSecuencia[]` con imagen                                     |
| 📘 `Configuracion.h`     | Añadir índice `NuevaSecuencia`, incrementar el numero maximo de sprites         |
| 📘 `Auxiliar.h`          | Añadir la nueva secuencia al menu y actualizar el numero de items               |

### Display.h

Declarar MensjaeNuevaSecuencia()

```cpp
    // ---------------------------------------------------------------------------
    // Funciones de mensajes de menu en pantalla
    // ---------------------------------------------------------------------------
    void MensajeIconoTexto(int spriteIndex, const char* texto, uint16_t colorTexto, int offsetY);            //Muestra un mensaje en pantalla con un icono y untexto
    .
    .
    void MensajeNuevaSecuencia();                                                                            // Muestra el mensaje de misa en la pantalla principal
    .
    .
```

### Display.cpp

Añadir nuevo sprite

```cpp

    SpriteData SPRITES[Config::Display::MAX_SPRITES] = {
        // imagen,           nombre,             texto,        color,                        offsetY
        .
        .
        {NuevaSecuencia,     "NuevaSecuencia",  "Nueva",       Config::Display::COLOR_INFO,     70},
        .
        .
    }

```
El orden de este array debe corresponderse con los indices definidos en `Configuracion.h`en epartado **SpriteIndex**

Implementar MensajeNuevaSecuencia()

```cpp
        void MensajeDifuntos (void)
        {
            .
        }
        void MensajeMisa (void)
        {
            .
        }
        void MensajeNuevaSecuencia (void)
        {
            MostrarSprite(Config::SpriteIndex::NUEVASECUENCIA);
            DBG_DISPLAY("Display: Mensaje de NuevaSecuencia mostrado");
        }
```

### Imagen.h

Añadir la imagen correspondiente a la nueva secuncia

```cpp

    const uint8_t NuevaSecuncia[] PROGMEM = {
        // imagen convertida a hex
    }
```

Para obtener la imagen en formato c++, primero se debe coger un icono ( se puede diseñar con Copilot por ejemplo ), se redimensiona a 120x120 pixel ( se puede utilizar https://www.photopea.com/ ) y se guarda como jpg.

Con la herramienta `image_to_c-master\dist\Windows\Image2cGUI.exe` se selecciona la imagen jpg redimensionada y se convierte a c++, se obtine un fichero `h`con la imagen, se copia el contenido y se incluye en la definición añadida en Imagen.h 

### Cinfiguracion.h

Añadir un nuevo estado en  `Config::States::I2CState` y corregir los indices afectados

```cpp
       // ==================== ESTADOS I2C ====================
        namespace States {
            enum I2CState : uint8_t {
                DIFUNTOS                    = 1,
                MISA                        = 2,
                FIESTA                      = 3,
                NUEVASECUENCIA              = 4,
                STOP                        = 5,
                .
                .
            }
        }  
```

Añadir la nueva secuencia en `Secuncia`

```cpp

    // ==================== SECUENCIAS ====================
    namespace Secuencia {
        .
        .
        constexpr uint8_t NUEVASECUENCIA = 6;
    }


```
Incrementar en 1 el numero másximo de sprites en el bloque Config::Display
 
```cpp
   
    //Sustituit la linea
    constexpr int MAX_SPRITES = 9;                 // Máximo número de sprites

    //por
    constexpr int MAX_SPRITES = 10;                 // Máximo número de sprites
```

Añadir un nuevo indice para el nuevo sprite

```cpp

    // ============================================================================
    // INDICES - Posiciones en array de sprites
    // ============================================================================
    namespace SpriteIndex {
        constexpr int STOP = 0;                         // Posición sprite Stop
        .
        .
        constexpr int NUEVASECUENCIA  = 9;              // Posicion sprite NuevaSecuenia
    }    


```

### Auxilliar.h

Añadir la nueva secuencia a los menus

```cpp

    //Cambiar las lineas 

    // ============================================================================
    // MENÚS - Definición de los menús disponibles
    // ============================================================================
    const int* menuActual = nullptr; 
    const int menu0[] = {Config::States::I2CState::DIFUNTOS, Config::States::I2CState::MISA, Config::States::I2CState::FIESTA, Config::States::I2CState::CALEFACCION_ON};
    #define ItemsMenu0  4
    const int menu1[] = {Config::States::I2CState::DIFUNTOS, Config::States::I2CState::MISA, Config::States::I2CState::FIESTA, Config::States::I2CState::CALEFACCION_OFF};
    #define ItemsMenu1  4

    //Añadiendo la nueva opcion

   // ============================================================================
    // MENÚS - Definición de los menús disponibles
    // ============================================================================
    const int* menuActual = nullptr; 
    const int menu0[] = {Config::States::I2CState::DIFUNTOS, Config::States::I2CState::MISA, Config::States::I2CState::FIESTA, Config::States::I2CState::FNUEVASECUENCIA,Config::States::I2CState::CALEFACCION_ON};
    #define ItemsMenu0  4
    const int menu1[] = {Config::States::I2CState::DIFUNTOS, Config::States::I2CState::MISA, Config::States::I2CState::FIESTA, Config::States::I2CState::FNUEVASECUENCIA,Config::States::I2CState::CALEFACCION_OFF};
    #define ItemsMenu1  4

```

Añadir la nueva opcion a `OPCIONES[]`

```cpp

    const OpcionConfig OPCIONES[] =                             // Tabla con TODAS las opciones 
    {
        .
        .
         {Config::States::I2CState::NUEVASECUENCIA,,            MensajeNuevaSecuencia,        true},  

    };

    #define NUM_OPCIONES (sizeof(OPCIONES)/sizeof(OpcionConfig))

```


---

## 🧠 Convención de emojis

- 📘 = archivo de cabecera (`.h`)
- 📗 = archivo de implementación (`.cpp`)
- 🌐 = archivo web (`.html`, `.js`)
