# 📋 WIKI: REFACTORIZACIÓN SISTEMA DE CONFIGURACIÓN

> **Estado**: 🟡 PENDIENTE  
> **Prioridad**: 🔵 BAJA (Mejora futura)  
> **Versión actual**: 3.0  
> **Versión objetivo**: 4.0  

---

## 🎯 OBJETIVO GENERAL

Refactorizar el sistema de configuración actual (específico para idioma) hacia un **sistema genérico** que permita gestionar cualquier parámetro de configuración de forma unificada y escalable.

---

## 📊 ESTADO ACTUAL DEL SISTEMA

### ✅ **FUNCIONAMIENTO ACTUAL (v3.0)**
- **Sistema específico para idioma**: `cargarIdiomaDesdeConfig()`, `guardarIdiomaEnConfig()`
- **Archivo**: `/config.json` en SPIFFS
- **Funcionalidad**: Persistencia de idioma entre reinicios
- **Idiomas soportados**: Catalán (ca), Español (es)

### 📁 **FUNCIONES ACTUALES EN `Servidor.cpp`**
```cpp
String cargarIdiomaDesdeConfig()      // Carga idioma específico
bool guardarIdiomaEnConfig(String)    // Guarda idioma específico  
String obtenerConfiguracionJSON()     // Obtiene config como JSON
```

---

## 🚀 SISTEMA OBJETIVO (v4.0)

### 🔧 **FUNCIONES GENÉRICAS PROPUESTAS**

#### **Funciones Core del Sistema**
```cpp
JsonDocument cargarConfiguracion()                    // Carga config completa
bool guardarConfiguracion(const JsonDocument&)        // Guarda config completa
template<typename T> T obtenerParametroConfig(String, T)         // Get genérico
template<typename T> bool establecerParametroConfig(String, T)   // Set genérico
String obtenerConfiguracionJSON()                     // JSON para web
```

#### **Funciones de Conveniencia**
```cpp
// Idioma (existentes, convertidas a wrappers)
String cargarIdiomaDesdeConfig()
bool guardarIdiomaEnConfig(const String&)

// Horario Nocturno (NUEVAS)
int obtenerHorarioNocturnoInicio()
bool establecerHorarioNocturnoInicio(int)
int obtenerHorarioNocturnoFin() 
bool establecerHorarioNocturnoFin(int)


// Configuración Avanzada (FUTURAS)
String obtenerServidorNTP()
bool establecerServidorNTP(const String&)
```

---

## 📋 PARÁMETROS DE CONFIGURACIÓN PROPUESTOS

### 🎯 **CONFIGURACIÓN POR DEFECTO**
```json
{
  "version": "1.0",
  "idioma": "ca",
  "horario_nocturno_inicio": 22,
  "horario_nocturno_fin": 7,
  "volumen_campanadas": 80,
  "zona_horaria": "Europe/Madrid",
  "formato_hora": "24h", 
  "activar_logs": true,
  "timeout_websocket": 30,
  "max_alarmas_personalizables": 10,
  "intervalo_sincronizacion_ntp": 3600,
  "servidor_ntp": "pool.ntp.org",
  "puerto_telnet": 23,
  "temperatura_maxima": 35.0,
  "factor_correccion_temperatura": 1.0
}
```

### 📊 **CATEGORÍAS DE PARÁMETROS**

#### **Interfaz de Usuario**
- `idioma`: String ("ca", "es")
- `zona_horaria`: String 
- `formato_hora`: String ("12h", "24h")

#### **Configuración de Campanario**
- `horario_nocturno_inicio`: int (0-23)
- `horario_nocturno_fin`: int (0-23)  
- `volumen_campanadas`: int (0-100)

#### **Sistema y Red**
- `activar_logs`: bool
- `timeout_websocket`: int (segundos)
- `servidor_ntp`: String
- `puerto_telnet`: int

#### **Alarmas**
- `max_alarmas_personalizables`: int
- `intervalo_sincronizacion_ntp`: int (segundos)

#### **Hardware**
- `temperatura_maxima`: float (°C)
- `factor_correccion_temperatura`: float

---

## 🔧 PLAN DE IMPLEMENTACIÓN

### **FASE 1: Preparación** ⏱️ 2-3 horas
1. **Backup del código actual**
   ```bash
   git commit -am "Backup antes refactorización config v4.0"
   ```

2. **Crear funciones genéricas** en `Servidor.cpp`
   - Implementar templates `obtenerParametroConfig<T>()`  
   - Implementar templates `establecerParametroConfig<T>()`
   - Implementar `cargarConfiguracion()` y `guardarConfiguracion()`

3. **Testing de funciones genéricas**
   - Probar con parámetros existentes (idioma)
   - Validar compatibilidad hacia atrás

### **FASE 2: Migración** ⏱️ 1-2 horas  
1. **Convertir funciones existentes a wrappers**
   ```cpp
   String cargarIdiomaDesdeConfig() {
       return obtenerParametroConfig<String>("idioma", "ca");
   }
   ```

2. **Añadir funciones de conveniencia**
   - Horario nocturno
   - Volumen campanadas
   - Configuración de red

3. **Testing de compatibilidad**
   - Verificar que el sistema actual sigue funcionando
   - Probar carga/guardado de idioma

### **FASE 3: Nuevas Funcionalidades** ⏱️ 2-4 horas
1. **Implementar configuración de horario nocturno**
   - Comandos WebSocket: `SET_HORARIO_NOCTURNO_INICIO`, `SET_HORARIO_NOCTURNO_FIN`
   - Interfaz web para configuración

2. **Implementar configuración de volumen**
   - Comando WebSocket: `SET_VOLUMEN_CAMPANADAS`
   - Control deslizante en interfaz web

3. **Configuración avanzada** (opcional)
   - Servidor NTP personalizable
   - Timeout WebSocket configurable

---

## 💻 CÓDIGO DE REFERENCIA

### **Template Genérico**
```cpp
template<typename T>
T obtenerParametroConfig(const String& clave, const T& valorPorDefecto) {
    JsonDocument config = cargarConfiguracion();
    return config[clave.c_str()] | valorPorDefecto;
}

template<typename T> 
bool establecerParametroConfig(const String& clave, const T& valor) {
    JsonDocument config = cargarConfiguracion();
    config[clave.c_str()] = valor;
    return guardarConfiguracion(config);
}
```

### **Ejemplos de Uso**
```cpp
// Obtener configuración
String idioma = obtenerParametroConfig<String>("idioma", "ca");
int horarioInicio = obtenerParametroConfig<int>("horario_nocturno_inicio", 22);
bool logs = obtenerParametroConfig<bool>("activar_logs", true);

// Establecer configuración  
establecerParametroConfig<String>("idioma", "es");
establecerParametroConfig<int>("volumen_campanadas", 90);
establecerParametroConfig<bool>("activar_logs", false);
```

---

## 🧪 PLAN DE TESTING

### **Tests de Regresión**
- [ ] Carga de idioma funciona igual que antes
- [ ] Guardado de idioma persiste entre reinicios  
- [ ] Interfaz web de idioma sigue funcionando
- [ ] Comandos WebSocket `SET_IDIOMA` y `GET_IDIOMA` funcionan

### **Tests de Nuevas Funcionalidades**
- [ ] Configuración de horario nocturno se persiste
- [ ] Configuración de volumen se aplica correctamente
- [ ] Valores por defecto se crean automáticamente
- [ ] Migración de archivos config antiguos funciona

### **Tests de Estrés**
- [ ] Múltiples cambios de configuración consecutivos
- [ ] Comportamiento con SPIFFS lleno
- [ ] Recuperación de archivos config corruptos

---

## 📚 DOCUMENTACIÓN REQUERIDA

### **Actualizar Documentación Doxygen**
- [ ] Documentar todas las funciones template
- [ ] Actualizar ejemplos de uso
- [ ] Añadir sección de configuración en README

### **Guía de Usuario**
- [ ] Crear sección "Configuración del Sistema" 
- [ ] Documentar todos los parámetros configurables
- [ ] Instrucciones de backup/restore de configuración

---

## ⚠️ CONSIDERACIONES TÉCNICAS

### **Limitaciones Actuales**
- Templates deben estar en header si se usan externamente
- SPIFFS tiene límite de espacio (4MB típico)
- Funciones de E/S son síncronas (pueden bloquear)

### **Mejoras Sugeridas**
- Sistema de validación de parámetros
- Backup automático de configuración
- Notificación a clientes web cuando cambia config
- Sistema de perfiles de configuración

---

## 🎯 BENEFICIOS ESPERADOS

### **Para Desarrollo**
- ✅ **Escalabilidad**: Fácil añadir nuevos parámetros
- ✅ **Mantenibilidad**: Código unificado y consistente  
- ✅ **Reutilización**: Templates funcionan para cualquier tipo
- ✅ **Testing**: API uniforme facilita pruebas

### **Para Usuario Final**  
- ✅ **Configuración centralizada**: Todos los parámetros en un lugar
- ✅ **Persistencia garantizada**: No se pierden configuraciones
- ✅ **Interfaz uniforme**: Misma UX para todos los parámetros
- ✅ **Backup/Restore**: Fácil respaldo de configuración completa

---

## 📅 CRONOGRAMA SUGERIDO

| Fase | Tiempo Estimado | Dependencias |
|------|-----------------|-------------|
| **Preparación** | 2-3 horas | - |
| **Migración** | 1-2 horas | Fase 1 completa |
| **Testing** | 1-2 horas | Fase 2 completa |
| **Nuevas Features** | 2-4 horas | Testing OK |
| **Documentación** | 1-2 horas | Todo completo |
| **TOTAL** | **7-13 horas** | - |

---

## 🔗 ARCHIVOS RELACIONADOS

### **Archivos a Modificar**
- `Servidor.cpp` - Funciones principales
- `Servidor.h` - Declaraciones de templates
- `index.html` - Interfaz de configuración (futuro)
- Archivos JavaScript - Comandos WebSocket (futuro)

### **Archivos de Configuración**
- `/config.json` - Configuración principal en SPIFFS
- Este archivo wiki - Documentación de la tarea

---

## 📝 NOTAS DEL DESARROLLADOR

> **Estado actual**: El sistema de idioma funciona correctamente. Esta refactorización es una **mejora de arquitectura**, no una corrección de bugs.

> **Prioridad**: Esta tarea puede realizarse cuando se necesite añadir nuevos parámetros de configuración o cuando se tenga tiempo para mejoras de código.

> **Impacto**: Refactorización segura que mantiene compatibilidad hacia atrás mientras mejora la escalabilidad del sistema.

---

**📄 Documento creado**: Octubre 2025  
**👨‍💻 Desarrollador**: Julian Salas Bartolomé  
**🔄 Última actualización**: Pendiente de implementación  

---

*Este documento forma parte del sistema de documentación técnica del proyecto Campanarios ESP32.*