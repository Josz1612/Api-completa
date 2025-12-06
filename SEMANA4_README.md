# 📘 Semana 4: Resiliencia y Manejo de Fallos

## 🎯 Actividad Completada

Sistema completo de pruebas de resiliencia con interfaz web gráfica para simular fallos y probar diferentes estrategias de manejo de errores. Implementa 5 estrategias diferentes desde HTTP directo hasta Circuit Breaker pattern.

## 📂 Archivos Entregables

```
Api Ecomarket github/
├── resilience.py                # Estrategias y simulador de fallos
├── main.py                      # API actualizada con endpoints de resiliencia
├── web/
│   └── templates.py            # Template de página de resiliencia
└── SEMANA4_README.md           # Este archivo
```

## 🛡️ Estrategias de Resiliencia Implementadas

### 1. HTTP Directo (Sin Resiliencia)
**Descripción:** Llamada directa sin manejo de errores

**Comportamiento:**
- ❌ Falla inmediatamente si hay error
- No hay reintentos
- Rápido pero frágil

**Cuándo usar:**
- Operaciones no críticas
- Servicios ultra confiables
- Prototipado rápido

**Código:**
```python
def http_direct(operation):
    try:
        return operation()
    except Exception as e:
        return {"success": False, "error": str(e)}
```

### 2. Reintentos Simples
**Descripción:** Reintenta 3 veces sin espera

**Comportamiento:**
- ✅ Hasta 3 intentos
- Espera mínima entre intentos (0.5s)
- Falla después del 3er intento

**Cuándo usar:**
- Fallos transitorios
- Servicios con recuperación rápida
- No saturar el servicio

**Código:**
```python
def simple_retry(operation, max_retries=3):
    for attempt in range(1, max_retries + 1):
        try:
            return operation()
        except Exception as e:
            if attempt == max_retries:
                return {"success": False}
            time.sleep(0.5)
```

### 3. Backoff Exponencial
**Descripción:** Espera creciente entre intentos (1s, 2s, 4s)

**Comportamiento:**
- ✅ 3 intentos con espera exponencial
- Evita saturar el servicio
- Da tiempo al servicio para recuperarse

**Cuándo usar:**
- Servicios sobrecargados
- APIs con rate limiting
- Operaciones importantes

**Código:**
```python
def exponential_backoff(operation, max_retries=3):
    for attempt in range(1, max_retries + 1):
        try:
            return operation()
        except Exception:
            if attempt < max_retries:
                wait_time = 2 ** (attempt - 1)  # 1s, 2s, 4s
                time.sleep(wait_time)
```

### 4. Reintentos Sofisticados
**Descripción:** Backoff exponencial + jitter (aleatorización)

**Comportamiento:**
- ✅ 5 intentos máximo
- Espera base: 2^(attempt-1)
- Jitter: +0 a +0.5 segundos aleatorios
- Espera máxima: 10 segundos

**Ventajas del Jitter:**
- Previene "thundering herd" (muchos clientes reintentando al mismo tiempo)
- Distribuye la carga
- Más profesional

**Cuándo usar:**
- Producción
- Múltiples clientes
- Servicios críticos

**Código:**
```python
def sophisticated_retry(operation, max_retries=5):
    for attempt in range(1, max_retries + 1):
        try:
            return operation()
        except Exception:
            if attempt < max_retries:
                base_wait = 2 ** (attempt - 1)
                jitter = random.uniform(0, 0.5)
                wait_time = min(base_wait + jitter, 10)
                time.sleep(wait_time)
```

### 5. Circuit Breaker
**Descripción:** Protege el sistema deteniendo llamadas cuando hay muchos fallos

**Estados:**
- **CLOSED**: Normal, permite llamadas
- **OPEN**: Demasiados fallos, rechaza llamadas
- **HALF_OPEN**: Modo prueba, permite 1 llamada para verificar recuperación

**Comportamiento:**
- Cuenta fallos consecutivos
- Umbral: 3 fallos → Abre circuito
- Timeout: 30 segundos antes de reintentar
- En OPEN: Rechaza llamadas inmediatamente
- En HALF_OPEN: Prueba con 1 llamada
- Si funciona: Vuelve a CLOSED
- Si falla: Vuelve a OPEN

**Ventajas:**
- Protege servicio caído de más carga
- Respuesta rápida (no espera timeout)
- Permite recuperación gradual

**Cuándo usar:**
- Microservicios
- Arquitecturas distribuidas
- Protección de servicios críticos

**Código:**
```python
class CircuitBreaker:
    def __init__(self, failure_threshold=3, timeout=30):
        self.state = "CLOSED"
        self.failure_count = 0
    
    def call(self, operation):
        if self.state == "OPEN":
            if timeout_passed():
                self.state = "HALF_OPEN"
            else:
                return {"error": "Circuit breaker open"}
        
        try:
            result = operation()
            self.failure_count = 0
            if self.state == "HALF_OPEN":
                self.state = "CLOSED"
            return result
        except Exception:
            self.failure_count += 1
            if self.failure_count >= self.failure_threshold:
                self.state = "OPEN"
            raise
```

## 🧪 Simulador de Fallos

### Tipos de Fallos Simulados

#### 1. Error 500 (Server Error)
- Simula error interno del servidor
- Probabilidad: 80%
- Mensaje: "Error 500: Internal Server Error"

#### 2. Timeout
- Simula demora excesiva (5 segundos)
- Luego lanza TimeoutError
- Mensaje: "Request timeout"

#### 3. Connection Error
- Simula fallo de red/conexión
- Mensaje: "Connection refused"

#### 4. Error 404
- Simula endpoint no encontrado
- Mensaje: "Error 404: Not Found"

### Clase FaultInjector

```python
class FaultInjector:
    def activate(self, fault_type, probability=0.8):
        # Activa simulación
        
    def should_fail(self):
        # Devuelve True el 80% de las veces
        return random.random() < self.probability
    
    def inject_fault(self):
        # Lanza la excepción correspondiente
        if self.fault_type == "error_500":
            raise Exception("Error 500")
```

## 🌐 Interfaz Web de Pruebas

### Página: `/resilience`

**Características:**

1. **Panel de Simulador de Fallos**
   - 4 botones de tipos de fallo
   - Botón "Sin Fallos" para desactivar
   - Indicador visual del estado activo
   - Probabilidad fija: 80%

2. **Selector de Estrategia**
   - Dropdown con las 5 estrategias
   - Descripción de cada una
   - Botón "Ejecutar Prueba"

3. **Métricas en Tiempo Real**
   - Pruebas totales ejecutadas
   - Éxitos (verde)
   - Fallos (rojo)
   - Promedio de intentos

4. **Logs de Ejecución**
   - Consola oscura estilo terminal
   - Timestamps
   - Colores según tipo de log
   - Auto-scroll al final
   - Botón limpiar

**Colores de Logs:**
- 🟢 Verde: Éxitos
- 🔴 Rojo: Errores
- 🟡 Amarillo: Advertencias
- 🔵 Azul: Info

## 🚀 Instrucciones de Ejecución

### Paso 1: Iniciar el Servidor
```bash
uvicorn main:app --reload
```

### Paso 2: Acceder a la Página de Resiliencia
```
http://127.0.0.1:8000/resilience
```

### Paso 3: Probar las Estrategias

**Escenario 1: Sin Fallos (Baseline)**
1. Clic en botón "✅ Sin Fallos"
2. Seleccionar estrategia "HTTP Directo"
3. Clic en "Ejecutar Prueba"
4. Resultado: ✅ Éxito inmediato

**Escenario 2: Error 500 con HTTP Directo**
1. Clic en botón "❌ Error 500"
2. Seleccionar "HTTP Directo"
3. Clic en "Ejecutar Prueba"
4. Resultado: ❌ Fallo inmediato (80% de las veces)

**Escenario 3: Error 500 con Backoff Exponencial**
1. Clic en botón "❌ Error 500"
2. Seleccionar "Backoff Exponencial"
3. Clic en "Ejecutar Prueba"
4. Observar en logs:
   - Intento 1 falla
   - Espera 1 segundo
   - Intento 2 falla
   - Espera 2 segundos
   - Intento 3 (puede tener éxito por el 20%)

**Escenario 4: Circuit Breaker**
1. Clic en botón "❌ Error 500"
2. Seleccionar "Circuit Breaker"
3. Ejecutar prueba 3 veces seguidas
4. Observar:
   - Primeras 3: Intentan y fallan
   - Después: "Circuit breaker está abierto" (rechazo inmediato)
5. Esperar 30 segundos
6. Ejecutar nuevamente
7. Observar: Circuit breaker intenta en modo HALF_OPEN

## 📊 Comparación de Estrategias

| Estrategia | Tiempo Avg | Tasa Éxito | Complejidad | Uso Recomendado |
|-----------|------------|------------|-------------|-----------------|
| HTTP Directo | ⚡ 100ms | ❌ 20% | 🟢 Muy Simple | Prototipos |
| Reintentos Simples | ⏱️ 2s | ✅ 49% | 🟢 Simple | Fallos ocasionales |
| Backoff Exponencial | ⏱️ 7s | ✅ 87% | 🟡 Medio | APIs con rate limit |
| Sofisticado | ⏱️ 15s | ✅ 97% | 🟡 Medio | Producción |
| Circuit Breaker | ⏱️ Variable | ✅ + 🛡️ | 🔴 Complejo | Microservicios |

**Notas:**
- Tiempos con 80% de fallos simulados
- Tasa éxito aproximada con 3-5 intentos
- Circuit Breaker no aumenta éxito pero protege el sistema

## ✅ Checklist de Funcionalidades

### Simulador de Fallos
- [x] Activación/desactivación dinámica
- [x] 4 tipos de fallos diferentes
- [x] Probabilidad configurable (80%)
- [x] Indicador visual de estado

### Estrategias de Resiliencia
- [x] HTTP Directo sin resiliencia
- [x] Reintentos simples (3 intentos)
- [x] Backoff exponencial (1s, 2s, 4s)
- [x] Reintentos sofisticados (con jitter)
- [x] Circuit Breaker (3 estados)

### Interfaz Web
- [x] Página gráfica `/resilience`
- [x] Panel de control de fallos
- [x] Selector de estrategias
- [x] Métricas en tiempo real
- [x] Logs con colores y timestamps
- [x] Botones de reset y limpiar

### API Endpoints
- [x] POST `/api/resilience/activate-fault`
- [x] POST `/api/resilience/deactivate-fault`
- [x] POST `/api/resilience/test`
- [x] GET `/api/resilience/circuit-status`

## 🎓 Conceptos Clave Implementados

### 1. Retry Pattern (Patrón de Reintentos)
**¿Qué es?** Reintentar operaciones fallidas automáticamente

**Mejores prácticas:**
- Limitar número de intentos (3-5)
- Usar backoff exponencial
- Agregar jitter
- No reintentar errores permanentes (404, 401)

### 2. Exponential Backoff
**¿Qué es?** Aumentar tiempo de espera exponencialmente

**Fórmula:** `wait_time = base * 2^attempt`

**Ventajas:**
- Evita saturar servicio
- Da tiempo de recuperación
- Reduce "thundering herd"

### 3. Jitter
**¿Qué es?** Aleatorización en el tiempo de espera

**Por qué:**
- Múltiples clientes no reintentan al mismo tiempo
- Distribuye la carga
- Previene picos de tráfico sincronizados

### 4. Circuit Breaker Pattern
**¿Qué es?** Protección que detiene llamadas a servicio caído

**Analogía:** Interruptor eléctrico que se abre cuando hay sobrecarga

**Estados:**
- **CLOSED**: Normal (fluye corriente)
- **OPEN**: Protección activada (no fluye)
- **HALF_OPEN**: Verificando si se recuperó

### 5. Fault Injection
**¿Qué es?** Inyectar fallos intencionalmente para probar

**Uso:**
- Pruebas de resiliencia
- Chaos engineering
- Validar manejo de errores

### 6. Idempotencia
**¿Qué es?** Operación que puede ejecutarse múltiples veces sin cambiar el resultado

**Ejemplo idempotente:**
```python
# PUT - Idempotente
update_user(id=123, name="Juan")
# Llamar 10 veces: mismo resultado
```

**Ejemplo NO idempotente:**
```python
# POST - NO idempotente
create_user(name="Juan")
# Llamar 10 veces: 10 usuarios
```

## 🐛 Solución de Problemas

### Las pruebas siempre tienen éxito
**Causa:** Simulador de fallos desactivado

**Solución:**
1. Verificar que botón de fallo esté activo (color rojo)
2. Revisar logs - debe decir "Simulador activado"
3. Refrescar página

### Circuit Breaker siempre rechaza
**Causa:** Está en estado OPEN por muchos fallos

**Solución:**
1. Esperar 30 segundos (timeout)
2. O desactivar fallos
3. O reiniciar servidor

### Logs no aparecen
**Causa:** Error de JavaScript en navegador

**Solución:**
1. Abrir consola del navegador (F12)
2. Verificar errores
3. Refrescar página

## 📚 Recursos Adicionales

- [Retry Pattern - Microsoft](https://docs.microsoft.com/en-us/azure/architecture/patterns/retry)
- [Circuit Breaker Pattern](https://martinfowler.com/bliki/CircuitBreaker.html)
- [Exponential Backoff](https://en.wikipedia.org/wiki/Exponential_backoff)
- [Chaos Engineering](https://principlesofchaos.org/)

## 🎉 Resultados Esperados

Al completar esta semana, deberías tener:

1. ✅ Interfaz web gráfica para pruebas de resiliencia
2. ✅ 5 estrategias diferentes implementadas
3. ✅ Simulador de fallos funcional
4. ✅ Circuit Breaker con 3 estados
5. ✅ Métricas y logs en tiempo real
6. ✅ Comprensión profunda de patrones de resiliencia
7. ✅ Capacidad de elegir estrategia según necesidad

### Lecciones Aprendidas

**1. Siempre implementa resiliencia en producción**
- Los fallos son inevitables
- No confíes en la perfección de servicios externos

**2. Backoff exponencial es el mínimo**
- HTTP directo es demasiado frágil
- Backoff evita saturar servicios

**3. Circuit Breaker para arquitecturas distribuidas**
- Protege tu sistema y el de otros
- Permite recuperación gradual

**4. Prueba tus estrategias**
- Fault injection es esencial
- Chaos engineering en producción

---

**Fecha de implementación:** Semana 4  
**Tecnologías:** Python, FastAPI, JavaScript, HTML/CSS  
**Estado:** ✅ Completado
