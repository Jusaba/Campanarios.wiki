# 🖼️ Imagen.h — Biblioteca de sprites embebidos

> 📍 **Archivo que contiene las imágenes JPG utilizadas por el sistema gráfico del M5Dial DialCampanario.**  
> Todas las imágenes están embebidas en memoria flash (`PROGMEM`) y se renderizan mediante `drawJpg()`.

---

## 📦 Imágenes incluidas

| Nombre             | Propósito funcional                         |
|--------------------|---------------------------------------------|
| `Stop`             | Icono de parada del campanario              |
| `Difuntos`         | Icono para misas de difuntos                |
| `Misa`             | Icono para misas regulares                  |
| `Fiesta`           | Icono para eventos festivos                 |
| `CalefaccionOn`    | Icono de calefacción encendida              |
| `CalefaccionOff`   | Icono de calefacción apagada               |
| `CalefaccionTemp`  | Icono de calefacción temporizada            |
| `Campanario`       | Icono principal del sistema                 |
| `NoInternet`       | Icono de sin conexión a Internet            |

---

## 🧪 Características técnicas

- 📐 Resolución fija: `120x120` píxeles
- 🎨 Profundidad: `24-bit color` (16M colores)
- 📁 Formato: JPEG optimizado (JFIF)
- 🧠 Almacenamiento: `PROGMEM` (memoria flash)
- 🖥️ Compatibilidad: Arduino IDE, M5Dial, `drawJpg()`

---

## 🧠 Uso en el sistema

- Las imágenes se referencian en `Display.cpp` mediante el array `SPRITES[]`
- Se renderizan con `M5Canvas::drawJpg()` en pantalla
- Coordinan con las constantes `SPRITE_WIDTH` y `SPRITE_HEIGHT` definidas en `Configuracion.h`

---

## ⚠️ Limitaciones

- Solo se admiten imágenes en formato JPG
- Tamaño fijo: `120x120` (no escalable)
- No se admite transparencia (usar fondo sólido)

---

## 🛠️ Ejemplo de uso

```cpp
canvas->drawJpg(Stop, ~0u, 0, 0, 
                Config::Display::SPRITE_WIDTH, 
                Config::Display::SPRITE_HEIGHT,
                0, 0, 1.0, 1.0, datum_t::middle_center);
```

## 📚 Dependencias

Display.h / Display.cpp → Renderizado gráfico

Configuracion.h → Constantes de tamaño

M5Canvas → Motor de dibujo en M5Dial

## 🧩 Extensiones futuras

🔄 Compresión adicional para reducir uso de flash

🖼️ Migración a WebP para mejor eficiencia

📐 Soporte para múltiples resoluciones (120x120, 64x64, 32x32)

## 👤 Autor

Julian Salas Bartolomé Versión: 2.0 (10/09/2025)