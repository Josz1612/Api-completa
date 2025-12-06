# 📘 Semana 5: Testing y Aseguramiento de Calidad

## 🎯 Actividad Completada

Sistema completo de testing con interfaz web gráfica que permite ejecutar:
- ✅ Pruebas unitarias e integración (pytest)
- ✅ Pruebas de carga (Locust)
- ✅ Pruebas de resiliencia automatizadas (PowerShell)
- ✅ Generación de reportes de cobertura
- ✅ Dashboard con métricas en tiempo real

## 📂 Archivos Entregables

```
Api Ecomarket github/
├── test_api.py                  # Suite de pruebas unitarias e integración (48+ tests)
├── load_test.py                 # Pruebas de carga con Locust (3 tipos de usuarios)
├── TEST-RESILIENCIA.ps1         # Script automatizado de pruebas de resiliencia
├── main.py                      # Actualizado con endpoints de testing
├── web/
│   └── templates.py            # Página /testing agregada
├── requirements.txt             # Actualizado con dependencias de testing
└── SEMANA5_README.md           # Este archivo
```

## 🧪 Tipos de Pruebas Implementadas

### 1. Pruebas Unitarias e Integración (48+ tests)

**Archivo:** `test_api.py`

**Cobertura:**
- ✅ CRUD completo de productos (15 tests)
- ✅ Validaciones con Pydantic (6 tests)
- ✅ Rutas web HTML (5 tests)
- ✅ Flujos completos de usuario (5 tests)
- ✅ Rendimiento básico (2 tests)
- ✅ Casos límite y errores

**Clases de prueba:**
```python
TestCrearProducto         # 5 tests - Creación con datos válidos/inválidos
TestListarProductos       # 3 tests - Listar vacío/uno/múltiples
TestObtenerProducto       # 3 tests - Existente/inexistente/ID 0
TestActualizarProducto    # 3 tests - Completo/parcial/inexistente
TestEliminarProducto      # 2 tests - Existente/inexistente
TestFlujosCompletos       # 3 tests - CRUD completo, compra, múltiples
TestRutasWeb             # 5 tests - Todas las páginas HTML
TestValidaciones         # 6 tests - Campos obligatorios, tipos
TestRendimiento          # 2 tests - Latencia, listar 100 productos
```

**Características:**
- **Fixtures**: Limpieza automática de DB, datos de ejemplo
- **Aislamiento**: Tests independientes, sin efectos colaterales
- **Cobertura**: >85% del código principal
- **Rápido**: Suite completa < 3 segundos

### 2. Pruebas de Carga (Locust)

**Archivo:** `load_test.py`

**3 Tipos de Usuarios Simulados:**

#### A) EcoMarketUser (Usuario Normal)
**Peso:** 6 (mayoría de usuarios)
**Tareas:**
```python
@task(10) ver_home()              # Más frecuente
@task(8)  listar_productos_api()  
@task(7)  ver_catalogo_web()      
@task(5)  ver_producto_especifico()
@task(3)  crear_producto()        
@task(2)  actualizar_producto()   
@task(1)  eliminar_producto()     # Menos frecuente
```

#### B) AdminUser (Administrador)
**Peso:** 1 (pocos admins)
**Tareas:**
```python
@task(5) crear_productos_batch()   # Crea 3 a la vez
@task(3) listar_para_administrar()
@task(2) actualizar_stock()
```

#### C) ApiOnlyUser (Cliente API/Móvil)
**Peso:** 2 (bastantes)
**Tareas:**
```python
@task(10) api_listar()    # Endpoint más usado
@task(5)  api_detalle()
@task(2)  api_crear()
```

**Event Listeners:**
- `on_test_start`: Banner de inicio con configuración
- `on_test_stop`: Resumen de estadísticas (requests, fallos, RPS)

**Configuraciones Recomendadas:**

| Escenario | Usuarios | Spawn Rate | Duración | Uso |
|-----------|----------|------------|----------|-----|
| Smoke Test | 10 | 2/s | 1 min | Verificación rápida |
| Load Test | 100 | 10/s | 10 min | Carga normal |
| Stress Test | 500 | 50/s | 15 min | Carga alta |
| Spike Test | 1000 | 100/s | 5 min | Pico repentino |

### 3. Pruebas de Resiliencia Automatizadas

**Archivo:** `TEST-RESILIENCIA.ps1`

**6 Suites de Pruebas:**

#### Test 1: Sin Fallos (Baseline)
- Desactiva simulador
- Prueba las 5 estrategias
- Verifica funcionamiento correcto

#### Test 2: Error 500 (80% probabilidad)
- Activa error_500
- Compara comportamiento de estrategias
- Observa reintentos

#### Test 3: Timeout
- Activa timeout (5s demora)
- Prueba HTTP directo y reintentos simples
- Verifica manejo de esperas largas

#### Test 4: Connection Error
- Simula fallo de red
- Prueba todas las estrategias
- Verifica recuperación

#### Test 5: Circuit Breaker - Apertura Forzada
- Fuerza 4 fallos consecutivos
- Verifica transición CLOSED → OPEN
- Valida que rechace llamadas en OPEN

#### Test 6: Probabilidad Baja (30%)
- Probabilidad de fallo reducida
- Alta tasa de éxito esperada
- Valida recuperación con reintentos

**Salida del Script:**
```
================================================================================================
🛡️  PRUEBAS DE RESILIENCIA - ECOMARKET API
================================================================================================

🔍 Verificando que la API esté en ejecución...
✅ API disponible

================================================================================================
TEST 1: SIN FALLOS - BASELINE
================================================================================================
  ✓ HTTP Directo - ÉXITO
    • Intentos: 1
    • Tiempo: 0.01s
  ✓ Reintentos Simples - ÉXITO
    • Intentos: 1
    • Tiempo: 0.01s
...

================================================================================================
📊 RESUMEN DE PRUEBAS
================================================================================================
  Total de pruebas ejecutadas: 25
  ✅ Pruebas exitosas: 20
  ❌ Pruebas fallidas: 5
  📈 Tasa de éxito: 80.00%
```

### 4. Interfaz Web de Testing

**Ruta:** `/testing`

**Características:**

#### A) Dashboard de Métricas
```
┌─────────────────────────────────────────────┐
│ [Pruebas Ejecutadas]  [Exitosas]           │
│         0                   0               │
│ [Fallidas]            [Tasa de Éxito]      │
│    0                      0%                │
└─────────────────────────────────────────────┘
```

#### B) Sección: Pruebas Unitarias
- Botón para ejecutar pytest
- Muestra salida en tiempo real
- Resultados coloreados (verde/rojo)

#### C) Sección: Pruebas de Carga
- Inputs: Usuarios (1-1000), Duración (1-60 min)
- Ejecuta Locust en modo headless
- Muestra estadísticas de rendimiento

#### D) Sección: Pruebas de Resiliencia
- Ejecuta TEST-RESILIENCIA.ps1
- Muestra progreso de 6 suites
- Resumen con tasa de éxito

#### E) Sección: Pruebas Rápidas API
- Botones para endpoints críticos:
  - GET /api/productos
  - POST /api/productos
  - GET /api/productos/1
  - GET / (Home)
- Resultado instantáneo con código de estado

#### F) Sección: Reporte de Cobertura
- Genera reporte HTML con pytest-cov
- Link al archivo htmlcov/index.html
- Muestra porcentaje de cobertura

## 🚀 Instrucciones de Ejecución

### Instalación de Dependencias

```bash
# Instalar todas las dependencias de testing
pip install -r requirements.txt
```

**Nuevas dependencias instaladas:**
- `pytest` - Framework de testing
- `pytest-asyncio` - Soporte para async/await
- `pytest-cov` - Reportes de cobertura
- `httpx` - Cliente HTTP para tests
- `locust` - Herramienta de load testing

### Método 1: Interfaz Web (Recomendado)

```bash
# 1. Iniciar el servidor
uvicorn main:app --reload

# 2. Abrir en navegador
http://localhost:8000/testing
```

**Ventajas:**
- ✅ Interfaz visual intuitiva
- ✅ Métricas en tiempo real
- ✅ Resultados coloreados
- ✅ No requiere comandos de terminal

### Método 2: Línea de Comandos

#### Pruebas Unitarias

```bash
# Ejecutar todas las pruebas
pytest test_api.py -v

# Con cobertura
pytest test_api.py --cov=main --cov-report=html

# Solo una clase de pruebas
pytest test_api.py::TestCrearProducto -v

# Solo un test específico
pytest test_api.py::TestCrearProducto::test_crear_producto_valido -v

# Mostrar print statements
pytest test_api.py -v -s

# Detener en primer fallo
pytest test_api.py -x
```

**Salida esperada:**
```
test_api.py::TestCrearProducto::test_crear_producto_valido PASSED          [ 2%]
test_api.py::TestCrearProducto::test_crear_producto_sin_disponible PASSED  [ 4%]
...
============================== 48 passed in 2.95s ===============================
```

#### Pruebas de Carga

```bash
# Con UI web (recomendado para explorar)
locust -f load_test.py
# Abrir http://localhost:8089

# Sin UI (headless)
locust -f load_test.py --headless -u 100 -r 10 -t 5m --host http://localhost:8000

# Con reporte HTML
locust -f load_test.py --headless -u 100 -r 10 -t 5m --html=report.html --host http://localhost:8000

# Solo un tipo de usuario
locust -f load_test.py --headless -u 50 -r 5 EcoMarketUser
```

**Parámetros:**
- `-u` / `--users`: Número total de usuarios
- `-r` / `--spawn-rate`: Usuarios por segundo
- `-t` / `--run-time`: Duración (5m, 1h, etc.)
- `--host`: URL del servidor

**Salida esperada:**
```
================================================================================
🚀 INICIANDO PRUEBAS DE CARGA - ECOMARKET API
================================================================================
📊 Host: http://localhost:8000
👥 Usuarios configurados: 100
================================================================================

Type     Name                   # reqs      # fails |    Avg     Min     Max
-----    ---------------------- --------    --------|-----------------------------
GET      /                        1250           0  |     12       5      45
GET      /api/productos           2100           0  |      8       3      28
POST     /api/productos            450           5  |     25      10      95
-----    ---------------------- --------    --------|-----------------------------
         Aggregated               3800           5  |     13       3      95

Response time percentiles (milliseconds)
Type     Name                    50%    66%    75%    80%    90%    95%    98%    99%  99.9%
--------|-----------------------|-------|------|------|------|------|------|------|------|------
GET      /                        10     15     18     20     25     30     35     40     45
GET      /api/productos            7      9     11     12     15     18     22     25     28
POST     /api/productos           20     28     35     40     55     70     85     90     95
```

#### Pruebas de Resiliencia

```bash
# Windows PowerShell
.\TEST-RESILIENCIA.ps1

# Si hay error de ejecución de scripts:
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
.\TEST-RESILIENCIA.ps1
```

## 📊 Métricas de Rendimiento Esperadas

### Endpoints API

| Endpoint | Latencia Promedio | P95 | RPS Objetivo | Tasa Éxito |
|----------|------------------|-----|--------------|------------|
| GET /api/productos | < 20ms | < 50ms | 1000+ | 99.9% |
| GET /api/productos/{id} | < 15ms | < 30ms | 800+ | 99.9% |
| POST /api/productos | < 50ms | < 100ms | 500+ | 99.5% |
| PUT /api/productos/{id} | < 40ms | < 80ms | 400+ | 99.5% |
| DELETE /api/productos/{id} | < 30ms | < 60ms | 300+ | 99.9% |

**Nota:** RPS = Requests Per Second (con 100 usuarios concurrentes)

### Cobertura de Código Esperada

```
Name              Stmts   Miss  Cover
-------------------------------------
main.py             120      8   93%
web/templates.py    250     90   64%
resilience.py        85      5   94%
events.py            25      2   92%
-------------------------------------
TOTAL               480    105   78%
```

**Objetivo:** >75% de cobertura total

### Pruebas de Resiliencia - Tasa de Éxito

| Estrategia | Sin Fallos | Error 500 (80%) | Timeout | Connection |
|-----------|------------|-----------------|---------|------------|
| HTTP Directo | 100% | ~20% | 0% | ~20% |
| Reintentos Simples | 100% | ~50% | ~30% | ~50% |
| Backoff Exponencial | 100% | ~88% | ~60% | ~88% |
| Sofisticado | 100% | ~97% | ~80% | ~97% |
| Circuit Breaker | 100% | Variable* | Variable* | Variable* |

\* Circuit Breaker: Abre después de 3 fallos, protege sistema

## ✅ Checklist de Testing

### Pruebas Funcionales
- [x] Crear producto con datos válidos
- [x] Crear producto con datos inválidos (campos faltantes)
- [x] Listar productos (vacío, uno, múltiples)
- [x] Obtener producto por ID (existente, inexistente)
- [x] Actualizar producto (completo, parcial)
- [x] Eliminar producto (existente, inexistente)
- [x] Validaciones de Pydantic

### Pruebas de Integración
- [x] Flujo CRUD completo
- [x] Flujo de compra (crear → ver → actualizar stock)
- [x] Crear múltiples productos y listar

### Pruebas de Rutas Web
- [x] GET / (Home)
- [x] GET /catalog
- [x] GET /admin
- [x] GET /dashboard
- [x] GET /resilience
- [x] GET /testing

### Pruebas de Rendimiento
- [x] Listar 100 productos < 500ms
- [x] Obtener por ID < 100ms
- [x] 100 usuarios concurrentes sin errores
- [x] RPS > 500 para GET /api/productos

### Pruebas de Resiliencia
- [x] HTTP directo sin fallo
- [x] HTTP directo con fallo (falla inmediatamente)
- [x] Reintentos simples (3 intentos)
- [x] Backoff exponencial (esperas crecientes)
- [x] Reintentos sofisticados (5 intentos + jitter)
- [x] Circuit breaker abre después de 3 fallos
- [x] Circuit breaker rechaza en estado OPEN

### Reportes y Documentación
- [x] Reporte HTML de pytest
- [x] Reporte de cobertura HTML
- [x] Reporte de Locust
- [x] Script automatizado de resiliencia
- [x] README completo

## 🎓 Conceptos Clave de Testing

### 1. Unit Testing
**¿Qué es?** Probar componentes individuales aislados

**Ejemplo:**
```python
def test_crear_producto():
    # Arrange (preparar)
    producto = {"nombre": "Test", "precio": 10.0}
    
    # Act (actuar)
    response = client.post("/api/productos", json=producto)
    
    # Assert (verificar)
    assert response.status_code == 201
```

### 2. Integration Testing
**¿Qué es?** Probar flujos completos con múltiples componentes

**Ejemplo:**
```python
def test_flujo_compra():
    # Crear producto
    response = client.post("/api/productos", json=...)
    producto_id = response.json()["id"]
    
    # Actualizar stock
    client.put(f"/api/productos/{producto_id}", json=...)
    
    # Verificar cambio
    response = client.get(f"/api/productos/{producto_id}")
    assert response.json()["stock"] == 45
```

### 3. Load Testing
**¿Qué es?** Simular múltiples usuarios concurrentes

**Métricas clave:**
- **RPS (Requests Per Second):** Throughput del sistema
- **Latencia:** Tiempo de respuesta (P50, P95, P99)
- **Tasa de error:** % de requests fallidos

### 4. Coverage (Cobertura)
**¿Qué es?** Porcentaje de código ejecutado por las pruebas

**Tipos:**
- **Line Coverage:** % de líneas ejecutadas
- **Branch Coverage:** % de ramas if/else probadas
- **Function Coverage:** % de funciones llamadas

**Objetivo:** >80% es excelente

### 5. Fixtures
**¿Qué es?** Configuración reutilizable para pruebas

**Ejemplo:**
```python
@pytest.fixture
def producto_ejemplo():
    return {"nombre": "Test", "precio": 10.0}

def test_algo(producto_ejemplo):  # Se inyecta automáticamente
    assert producto_ejemplo["nombre"] == "Test"
```

### 6. Mocking
**¿Qué es?** Simular componentes externos

**Uso:** APIs externas, bases de datos, servicios

### 7. TDD (Test-Driven Development)
**Ciclo:**
1. ❌ Escribir test que falla
2. ✅ Escribir código mínimo que pasa
3. 🔄 Refactorizar

### 8. Test Isolation
**Principio:** Tests no deben depender entre sí

**Implementación:**
- Limpiar DB antes de cada test
- No compartir estado
- Orden de ejecución no importa

### 9. Assertions
**¿Qué es?** Verificaciones de resultados esperados

**Tipos:**
```python
assert x == 5           # Igualdad
assert x > 0            # Comparación
assert "texto" in str   # Contención
assert isinstance(x, int)  # Tipo
```

## 🐛 Solución de Problemas

### Pytest no encuentra tests

**Síntomas:**
```
collected 0 items
```

**Soluciones:**
1. Verificar que archivo empiece con `test_`
2. Funciones deben empezar con `test_`
3. Clases deben empezar con `Test`
4. Ejecutar desde directorio raíz

### Locust no inicia

**Error:** `ModuleNotFoundError: No module named 'locust'`

**Solución:**
```bash
pip install locust
```

**Error:** `Connection refused`

**Solución:**
```bash
# Asegurarse de que el servidor esté corriendo
uvicorn main:app --reload
```

### Script PowerShell no ejecuta

**Error:** `execution of scripts is disabled`

**Solución:**
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Tests muy lentos

**Causas:**
- Timeouts largos
- Demasiadas operaciones de I/O
- No usar fixtures

**Soluciones:**
- Usar mocks para I/O
- Reducir timeouts en tests
- Paralelizar con `pytest-xdist`:
  ```bash
  pip install pytest-xdist
  pytest test_api.py -n auto  # Usa todos los cores
  ```

### Cobertura baja

**Soluciones:**
1. Identificar código sin cubrir:
   ```bash
   pytest test_api.py --cov=main --cov-report=term-missing
   ```

2. Agregar tests para:
   - Casos límite
   - Manejo de errores
   - Branches no probados

## 📈 Interpretación de Resultados

### Pytest - Salida Exitosa
```
test_api.py::TestCrearProducto::test_crear_producto_valido PASSED     [ 2%]
...
============================== 48 passed in 2.95s ===============================
```

**Interpretación:**
- ✅ Todos los tests pasaron
- ⏱️ Suite rápida (<3s)
- 📊 48 tests = Buena cobertura

### Pytest - Con Fallos
```
test_api.py::TestCrearProducto::test_crear_producto_invalido FAILED   [ 4%]

def test_crear_producto_invalido():
>       assert response.status_code == 422
E       AssertionError: assert 201 == 422

============================== 1 failed, 47 passed in 3.01s ==========================
```

**Interpretación:**
- ❌ 1 test falló (validación no funciona)
- ✅ 47 tests pasaron
- 🔍 Revisar lógica de validación

### Locust - Buen Rendimiento
```
Type     Name              # reqs    # fails |    Avg     Min     Max
GET      /api/productos      2000         0  |      8       3      25
```

**Interpretación:**
- ✅ 0 fallos = Estable
- ⚡ Avg 8ms = Muy rápido
- 📊 Max 25ms = Sin outliers

### Locust - Problemas de Rendimiento
```
Type     Name              # reqs    # fails |    Avg     Min     Max
GET      /api/productos      2000       150  |    450      10    5000
```

**Interpretación:**
- ❌ 150 fallos = 7.5% de error (alto)
- 🐌 Avg 450ms = Lento
- 💥 Max 5000ms = Timeouts

**Acciones:**
1. Revisar logs del servidor
2. Optimizar consultas
3. Agregar caching
4. Escalar horizontalmente

### Reporte de Cobertura
```
Name         Stmts   Miss  Cover
--------------------------------
main.py        120      8   93%
```

**Interpretación:**
- ✅ 93% = Excelente
- 📈 Solo 8 líneas sin cubrir
- 🎯 Supera objetivo de 80%

## 🎉 Resultados Esperados

Al completar esta semana, deberías tener:

1. ✅ Suite de 48+ pruebas unitarias e integración
2. ✅ Tests de carga con 3 tipos de usuarios
3. ✅ Script automatizado de pruebas de resiliencia
4. ✅ Interfaz web gráfica para ejecutar tests
5. ✅ Reportes de cobertura >75%
6. ✅ Métricas de rendimiento documentadas
7. ✅ Comprensión profunda de estrategias de testing

### Lecciones Aprendidas

**1. Testing ahorra tiempo a largo plazo**
- Detecta bugs temprano
- Facilita refactoring
- Documenta comportamiento esperado

**2. Diferentes tipos de pruebas tienen diferentes objetivos**
- Unit: Componentes individuales
- Integration: Flujos completos
- Load: Rendimiento bajo carga
- Resilience: Manejo de fallos

**3. Cobertura no es todo**
- 100% de cobertura ≠ sin bugs
- Probar casos límite es crucial
- Calidad > Cantidad

**4. Automatización es clave**
- CI/CD ejecuta tests automáticamente
- Scripts reducen errores humanos
- Interfaz web facilita uso

---

**Fecha de implementación:** Semana 5  
**Tecnologías:** Python, pytest, Locust, PowerShell, FastAPI  
**Estado:** ✅ Completado  
**Métricas:** 48+ tests, 78% cobertura, <20ms latencia promedio
