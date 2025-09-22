# 🖥️ Display.cpp — Gestión gráfica en M5Dial

> 📍 **Módulo que controla la visualización de sprites, brillo, hora, fecha y mensajes en pantalla.**  
> Utiliza `M5Dial.Display` y `M5Canvas` para renderizar contenido dinámico en el sistema DialCampanario.

---

## 📦 Variables globales

- `lBrillo` → Estado actual del brillo (1 = activo, 0 = bajo)
- `SPRITES[]` → Array de estructuras `SpriteData` con imágenes, nombres, textos y estilos visuales

---

## 🎨 Gestión del display

| Función           | Descripción técnica                                                  |
|-------------------|----------------------------------------------------------------------|
| `InicioDisplay()` | Inicializa el display M5Dial con configuración por defecto           |
| `ClearPantalla()` | Limpia la pantalla con el color de fondo definido                   |
| `BajaBrillo()`    | Reduce el brillo gradualmente hasta el mínimo                       |
| `SubeBrillo(n)`   | Aumenta el brillo hasta el valor especificado                       |
| `BrilloFull()`    | Establece el brillo al máximo definido (`BRILLO_MAXIMO`)            |

---

## 🧾 Mensajes de menú en pantalla

### Funcion base

```cpp
MensajeIconoTexto(spriteIndex, texto, colorTexto, offsetY)
```

### Mensajes especificos

| Función                    | Sprite asociado      | Texto mostrado     |
|----------------------------|----------------------|--------------------|
| `MensajeInicio()`          | `CAMPANARIO`         | "Campanario"       |
| `MensajeDifuntos()`        | `DIFUNTOS`           | "Difunts"          |
| `MensajeMisa()`            | `MISA`               | "Missa"            |
| `MensajeFiesta()`          | `FIESTA`             | "Festa"            |
| `MensajeStop()`            | `STOP`               | "Stop"             |
| `MensajeCalefaccionOn()`   | `CALEFACCION_ON`     | "Encendre"         |
| `MensajeCalefaccionOff()`  | `CALEFACCION_OFF`    | "Apagar"           |

## 🧾 Mensajes auxiliares

| Función                          | Descripción técnica                                               |
|----------------------------------|-------------------------------------------------------------------|
| `MensajeHora()`                  | Muestra la hora actual con fondo limpio                          |
| `EscribeHora()`                  | Actualiza la hora sin limpiar pantalla                           |
| `MensajeFechaHora()`            | Muestra fecha y hora con fondo limpio                            |
| `EscribeFechaHora()`            | Actualiza fecha y hora sin limpiar pantalla                      |
| `MensajeTemporizacion()`        | Muestra minutos restantes de calefacción temporizada             |
| `MostrarCalefaccionTemporizada()`| Muestra sprite de calefacción temporizada + hora restante        |

---

## 🕒 Visualización de hora y fecha

### MostrarHora(h, m, s, limpiar)

Si limpiar = true, muestra el sprite CAMPANARIO

Si hora = 255:255:255, muestra el sprite NO_INTERNET

Dibuja la hora centrada en pantalla

### MostrarFechaHora(h, m, s, d, m, a, limpiar)

Si limpiar = true, limpia pantalla

Si hora = 255:255:255, muestra NO_INTERNET

Dibuja fecha y hora centradas en pantalla

---

## 🖼️ Gestión de sprites

### MostrarSprite(indice)

Limpia pantalla y muestra el sprite correspondiente

Usa pushRotateZoom() para animación centrada

Muestra el texto asociado debajo del icono

Valida el índice y registra trazas de depuración si hay errores

---

## 🧠 Observaciones
El sistema usa middle_center para centrar texto dinámicamente

Las funciones están preparadas para mostrar errores visuales (ej. sin conexión)

El diseño modular permite reutilizar MostrarHora() y MostrarFechaHora() en múltiples contextos

Los sprites se inicializan desde el array SPRITES[] y se renderizan con M5Canvas
