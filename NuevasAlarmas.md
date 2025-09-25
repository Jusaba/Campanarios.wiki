# ⏰ Alta de alarmas en `setup()` del archivo `.ino`

Este manual explica cómo registrar alarmas programables directamente en el módulo `setup()` del archivo principal `.ino`, utilizando el sistema `AlarmScheduler` definido en `Alarmas.h` y `Alarmas.cpp`.

---

## 🧩 1. Inicializar el sistema de alarmas

Antes de registrar alarmas, asegúrate de inicializar el objeto `AlarmScheduler`:

```cpp
AlarmScheduler alarmas;

void setup() {
    alarmas.begin(); // Inicializa el sistema de alarmas
    ...
}

## 🧭 2. Registrar alarmas en setup()

### 📌 Ejemplo 1: Método miembro

```cpp

alarmas.add(
    DOW_LUNES | DOW_MIERCOLES,               // Días activos
    8, 30,                                   // Hora y minuto
    0,                                       // Intervalo (0 si no se repite)
    &Campanario::TocaNuevaSecuencia,         // Método miembro
    0,                                       // Parámetro
    true                                     // Habilitada

);


```

### 📌 Ejemplo 2: Función externa con parámetro

```cpp

alarmas.addExternal(
    DOW_TODOS,
    12, 0,
    0,
    AccionCampanasExternas,
    42,
    true
);


```

### 📌 Ejemplo 3: Función externa sin parámetro

```cpp

alarmas.addExternal0(
    DOW_SABADO,
    18, 15,
    0,
    AccionSimple,
    true
);


```

## 🧠 Recomendaciones

Es obligado Llamar a alarmas.check() en el loop() para evaluar las alarmas activas:

```cpp

void loop() {
    alarmas.check();
    ...
}

```

Usar DOW_TODOS para alarmas diarias, o combinar días con | (bitwise OR)

Usar ALARMA_WILDCARD para crear alarmas que se disparen cada hora o cada minuto

Usar intervaloMin para alarmas repetitivas (ej: cada 15 minutos)

## 🛠️ Utilidades disponibles

| Función               | Descripción                                                             |
|-----------------------|-------------------------------------------------------------------------|
| `alarmas.disable(idx)`| Desactiva una alarma por índice                                         |
| `alarmas.enable(idx)` | Activa una alarma por índice                                            |
| `alarmas.clear()`     | Elimina todas las alarmas registradas                                   |
| `alarmas.count()`     | Devuelve el número de alarmas activas                                   |
| `alarmas.get(idx)`    | Devuelve puntero a la alarma en la posición `idx` (solo lectura)        |