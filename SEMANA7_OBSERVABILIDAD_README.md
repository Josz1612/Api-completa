# 📊 Semana 7: Observabilidad y Monitoreo

## 🎯 Actividad Completada

Sistema completo de observabilidad integrado en EcoMarket con:
- ✅ Logging estructurado en JSON
- ✅ Métricas tipo Prometheus
- ✅ Health checks automáticos
- ✅ Tracing distribuido con correlation IDs
- ✅ Interfaz web de monitoreo en tiempo real
- ✅ Stack completo (Prometheus + Grafana)

## 📂 Archivos Entregables

```
Api Ecomarket github/
├── observability/                  # Módulo de observabilidad
│   ├── __init__.py                # Exportaciones
│   ├── logging.py                 # Sistema de logging estructurado (320+ líneas)
│   ├── metrics.py                 # Métricas tipo Prometheus (580+ líneas)
│   ├── tracing.py                 # Tracing distribuido (70+ líneas)
│   ├── health.py                  # Health checks (350+ líneas)
│   ├── prometheus.yml             # Configuración Prometheus
│   └── alerts.yml                 # Reglas de alertas
├── logs/                          # Directorio de logs
│   └── ecomarket.log             # Log estructurado en JSON
├── main.py                        # Actualizado con middleware observabilidad
├── web/templates.py               # Template observability_template() (500+ líneas)
├── docker-compose-observability.yml  # Stack de monitoreo
└── SEMANA7_OBSERVABILIDAD_README.md  # Este archivo
```

## 🏗️ Arquitectura de Observabilidad

```
┌──────────────────────────────────────────────────────────────┐
│                    EcoMarket API                             │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │         Observability Middleware                       │ │
│  │  - Logging de cada request                             │ │
│  │  - Métricas de latencia y errores                      │ │
│  │  - Trace ID para correlación                           │ │
│  │  - Contadores y gauges                                 │ │
│  └─────────┬──────────────────┬─────────────────┬─────────┘ │
│            │                  │                 │            │
│    ┌───────▼──────┐  ┌────────▼────────┐ ┌────▼────────┐  │
│    │ Logging      │  │ Metrics         │ │ Health      │  │
│    │ Structured   │  │ Prometheus      │ │ Checks      │  │
│    │ JSON         │  │ Format          │ │ System      │  │
│    └───────┬──────┘  └────────┬────────┘ └────┬────────┘  │
│            │                  │                 │            │
└────────────┼──────────────────┼─────────────────┼───────────┘
             │                  │                 │
     ┌───────▼──────┐   ┌───────▼──────┐  ┌──────▼──────┐
     │   logs/      │   │  /metrics    │  │  /health    │
     │ecomarket.log │   │  endpoint    │  │  endpoint   │
     └───────┬──────┘   └───────┬──────┘  └──────┬──────┘
             │                  │                 │
     ┌───────▼──────┐   ┌───────▼──────┐  ┌──────▼──────┐
     │    Loki      │   │ Prometheus   │  │  Grafana    │
     │(Log Storage) │   │(Metrics DB)  │  │(Dashboards) │
     └──────────────┘   └───────┬──────┘  └──────┬──────┘
                                │                 │
                        ┌───────▼─────────────────▼──────┐
                        │      Grafana Dashboards        │
                        │  - Métricas en tiempo real     │
                        │  - Logs correlacionados        │
                        │  - Alertas configuradas        │
                        └────────────────────────────────┘
```

## 📊 Los 3 Pilares de la Observabilidad

### 1. Logging (Registros)

**¿Qué es?** Eventos discretos que ocurren en el sistema

**Implementación:**
```python
# Logging estructurado en JSON
{
  "timestamp": "2025-12-06T10:30:00Z",
  "level": "INFO",
  "logger": "ecomarket.api",
  "message": "GET /api/productos completed",
  "trace_id": "abc123def456",
  "method": "GET",
  "path": "/api/productos",
  "status_code": 200,
  "duration_ms": 45.23,
  "client_ip": "192.168.1.100"
}
```

**Características:**
- Formato JSON estructurado
- Trace ID para correlación
- Niveles: DEBUG, INFO, WARNING, ERROR, CRITICAL
- Rotación automática de archivos
- Colores en consola para desarrollo

**Ventajas:**
- ✅ Fácil de buscar y filtrar
- ✅ Parseable por máquinas
- ✅ Contexto completo de cada evento
- ✅ Correlación entre requests

### 2. Metrics (Métricas)

**¿Qué es?** Mediciones numéricas agregadas en el tiempo

**Tipos de Métricas:**

#### Counter (Contador)
Solo puede incrementarse. Ejemplos:
- `api_requests_total` - Total de requests HTTP
- `api_errors_total` - Total de errores
- `sales_total` - Total de ventas

#### Gauge (Medidor)
Puede subir y bajar. Ejemplos:
- `api_active_requests` - Requests activos ahora
- `products_total` - Total de productos
- `stock_level{product_id="5"}` - Stock actual

#### Histogram (Histograma)
Distribución de valores. Ejemplos:
- `api_request_duration_seconds` - Latencia de requests
- Permite calcular percentiles (p50, p95, p99)

**Formato Prometheus:**
```prometheus
# HELP api_requests_total Total de requests HTTP
# TYPE api_requests_total counter
api_requests_total{method="GET",endpoint="/api/productos",status="200"} 1523

# HELP api_request_duration_seconds Duración de requests HTTP
# TYPE api_request_duration_seconds histogram
api_request_duration_seconds_bucket{method="GET",endpoint="/api/productos",le="0.1"} 1200
api_request_duration_seconds_bucket{method="GET",endpoint="/api/productos",le="0.5"} 1500
api_request_duration_seconds_sum{method="GET",endpoint="/api/productos"} 125.5
api_request_duration_seconds_count{method="GET",endpoint="/api/productos"} 1523
```

### 3. Tracing (Rastreo)

**¿Qué es?** Seguimiento de requests a través de diferentes servicios

**Implementación:**
- Cada request recibe un `trace_id` único
- Se propaga en headers HTTP: `X-Trace-ID`
- Se incluye en todos los logs
- Permite reconstruir el flujo completo

**Ejemplo:**
```
Request: GET /api/productos/5
├─ trace_id: abc123def456
├─ [INFO] Request received (0ms)
├─ [DEBUG] Validating product_id (2ms)
├─ [DEBUG] Fetching from database (15ms)
├─ [INFO] Product found (18ms)
└─ [INFO] Response sent 200 OK (20ms)
```

## 🚀 Cómo Ejecutar

### Opción 1: Solo API (Sin Docker)

```bash
# Instalar dependencias (si es necesario)
pip install fastapi uvicorn

# Ejecutar API
uvicorn main:app --reload

# Acceder a endpoints
http://localhost:8000/observability     # Interfaz web
http://localhost:8000/health            # Health check
http://localhost:8000/metrics           # Métricas Prometheus
http://localhost:8000/api/observability/logs  # Logs JSON
```

### Opción 2: Stack Completo (Con Docker)

```bash
# Levantar Prometheus + Grafana + Loki
docker-compose -f docker-compose-observability.yml up -d

# En otra terminal, ejecutar la API
uvicorn main:app --reload

# Acceder a herramientas
http://localhost:8000/observability     # Dashboard EcoMarket
http://localhost:9090                   # Prometheus
http://localhost:3000                   # Grafana (admin/admin)
http://localhost:3100                   # Loki
```

### Opción 3: Con PowerShell Script

```powershell
# Crear script start-observability.ps1
.\start-observability.ps1
```

Contenido del script:
```powershell
# Iniciar stack de observabilidad
Write-Host "🚀 Iniciando stack de observabilidad..." -ForegroundColor Green

# Docker Compose
docker-compose -f docker-compose-observability.yml up -d

# Esperar 5 segundos
Start-Sleep -Seconds 5

# Iniciar API
Write-Host "📊 Iniciando EcoMarket API..." -ForegroundColor Cyan
Start-Process powershell -ArgumentList "uvicorn main:app --reload"

# Abrir navegadores
Start-Sleep -Seconds 3
Write-Host "🌐 Abriendo interfaces..." -ForegroundColor Yellow
Start-Process "http://localhost:8000/observability"
Start-Process "http://localhost:3000"
Start-Process "http://localhost:9090"

Write-Host "✅ Sistema listo!" -ForegroundColor Green
Write-Host "📊 Dashboard: http://localhost:8000/observability"
Write-Host "📈 Grafana: http://localhost:3000 (admin/admin)"
Write-Host "🔥 Prometheus: http://localhost:9090"
```

## 📈 Métricas Implementadas

### Métricas HTTP

| Métrica | Tipo | Descripción | Labels |
|---------|------|-------------|--------|
| `api_requests_total` | Counter | Total de requests | method, endpoint, status |
| `api_errors_total` | Counter | Total de errores | method, endpoint, error_type |
| `api_request_duration_seconds` | Histogram | Duración de requests | method, endpoint |
| `api_active_requests` | Gauge | Requests activos | method |

### Métricas de Negocio

| Métrica | Tipo | Descripción | Labels |
|---------|------|-------------|--------|
| `products_total` | Gauge | Total de productos | - |
| `stock_level` | Gauge | Nivel de stock | product_id |
| `sales_total` | Counter | Total de ventas | product_id |
| `revenue_total` | Counter | Ingresos totales | - |

### Ejemplos de Queries Prometheus

```promql
# Requests por segundo (últimos 5 min)
rate(api_requests_total[5m])

# Latencia percentil 95
histogram_quantile(0.95, rate(api_request_duration_seconds_bucket[5m]))

# Tasa de errores (%)
(rate(api_errors_total[5m]) / rate(api_requests_total[5m])) * 100

# Top 5 endpoints más lentos
topk(5, avg(api_request_duration_seconds) by (endpoint))

# Productos con bajo stock
stock_level < 10

# Ingresos por hora
increase(revenue_total[1h])
```

## 🏥 Health Checks

### Componentes Monitoreados

1. **API** - Estado general de la aplicación
   - Uptime
   - Status: healthy/degraded/unhealthy

2. **Memory** - Uso de memoria RAM
   - Healthy: < 80%
   - Degraded: 80-90%
   - Unhealthy: > 90%

3. **Disk** - Espacio en disco
   - Healthy: < 80%
   - Degraded: 80-90%
   - Unhealthy: > 90%

### Endpoint de Health

```bash
GET /health
```

**Respuesta:**
```json
{
  "status": "healthy",
  "timestamp": "2025-12-06T10:30:00Z",
  "uptime_seconds": 3600.5,
  "components": {
    "api": {
      "name": "api",
      "status": "healthy",
      "message": "API is running",
      "details": {
        "uptime_seconds": 3600.5
      },
      "checked_at": "2025-12-06T10:30:00Z"
    },
    "memory": {
      "name": "memory",
      "status": "healthy",
      "message": "Memoria normal",
      "details": {
        "percent": 45.2,
        "available_mb": 8192,
        "total_mb": 16384
      },
      "checked_at": "2025-12-06T10:30:00Z"
    },
    "disk": {
      "name": "disk",
      "status": "healthy",
      "message": "Disco con espacio suficiente",
      "details": {
        "percent": 55.8,
        "free_gb": 100.5,
        "total_gb": 256
      },
      "checked_at": "2025-12-06T10:30:00Z"
    }
  }
}
```

## 🎨 Interfaz Web de Monitoreo

### Características

**Dashboard Principal:**
- 📊 Cards con estadísticas en tiempo real
- ❤️ Estado del sistema (Healthy/Degraded/Unhealthy)
- ⏱️ Uptime formateado (horas y minutos)
- 📨 Total de requests procesados
- 📦 Total de productos en inventario

**Tabs de Contenido:**

1. **🏥 Health Checks**
   - Estado de cada componente
   - Mensajes descriptivos
   - Badges de estado con colores
   - Última verificación

2. **📊 Métricas**
   - Tabla de métricas HTTP
   - Tabla de métricas de negocio
   - Valores actuales
   - Formato JSON legible

3. **📝 Logs**
   - Últimos 50 logs
   - Formato estructurado
   - Colores por nivel (INFO/WARNING/ERROR)
   - Trace IDs visibles
   - Timestamps

4. **🔥 Prometheus**
   - Formato raw de Prometheus
   - Todas las métricas exportadas
   - Listo para scraping

**Auto-Refresh:**
- Toggle switch para activar/desactivar
- Refresco cada 5 segundos
- Botón de actualización manual

### Acceso

```
http://localhost:8000/observability
```

## 🔧 Configuración de Grafana

### Datasources

**1. Prometheus**
```yaml
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
```

**2. Loki (Logs)**
```yaml
apiVersion: 1
datasources:
  - name: Loki
    type: loki
    access: proxy
    url: http://loki:3100
```

### Dashboards Recomendados

**Dashboard HTTP Metrics:**
- Panel: Requests per second (rate)
- Panel: Error rate (%)
- Panel: Latency (p50, p95, p99)
- Panel: Top endpoints by request count
- Panel: Top endpoints by latency

**Dashboard Business Metrics:**
- Panel: Total products gauge
- Panel: Low stock alerts
- Panel: Sales per hour
- Panel: Revenue growth

**Dashboard System Health:**
- Panel: Memory usage (%)
- Panel: Disk usage (%)
- Panel: API uptime (%)
- Panel: Active requests

### Queries Grafana Útiles

```promql
# Requests por segundo
rate(api_requests_total[5m])

# Latencia promedio
avg(rate(api_request_duration_seconds_sum[5m]) / rate(api_request_duration_seconds_count[5m]))

# Error rate
(sum(rate(api_errors_total[5m])) / sum(rate(api_requests_total[5m]))) * 100

# Stock bajo
min(stock_level) by (product_id)
```

## 🚨 Alertas Configuradas

### 1. High Error Rate

**Condición:** Tasa de errores > 5% por más de 2 minutos

```yaml
alert: HighErrorRate
expr: rate(api_errors_total[5m]) > 0.05
for: 2m
severity: critical
```

**Acción:**
- Revisar logs con filtro ERROR
- Buscar trace_ids de requests fallidos
- Verificar causas comunes (DB, validación, etc.)

### 2. Slow Response Time

**Condición:** P95 latencia > 1 segundo por más de 5 minutos

```yaml
alert: SlowResponseTime
expr: histogram_quantile(0.95, rate(api_request_duration_seconds_bucket[5m])) > 1
for: 5m
severity: warning
```

**Acción:**
- Identificar endpoints lentos
- Revisar queries de base de datos
- Verificar uso de CPU/memoria

### 3. API Down

**Condición:** API no responde por más de 1 minuto

```yaml
alert: APIDown
expr: up{job="ecomarket-api"} == 0
for: 1m
severity: critical
```

**Acción:**
- Verificar que el proceso esté corriendo
- Revisar logs de errores críticos
- Reiniciar servicio si es necesario

### 4. Low Stock Levels

**Condición:** Producto con menos de 5 unidades

```yaml
alert: LowStockLevels
expr: stock_level < 5
for: 1m
severity: warning
```

**Acción:**
- Notificar al equipo de compras
- Preparar reabastecimiento
- Considerar ocultar producto si stock = 0

## 📚 Mejores Prácticas

### Logging

**✅ DO:**
- Usar niveles apropiados (DEBUG, INFO, WARNING, ERROR, CRITICAL)
- Incluir contexto relevante (user_id, product_id, etc.)
- Estructurar logs en JSON
- Incluir trace_ids para correlación
- Loggear eventos de negocio importantes

**❌ DON'T:**
- No loggear información sensible (passwords, tokens)
- No loggear en loops intensivos
- No usar print() en producción
- No omitir trace_ids en logs de error

**Ejemplo correcto:**
```python
logger.info(
    "Product created successfully",
    extra={
        "product_id": producto.id,
        "category": producto.categoria,
        "user_id": current_user.id
    }
)
```

### Métricas

**✅ DO:**
- Usar labels para dimensionalidad
- Nombrar métricas consistentemente
- Documentar cada métrica
- Usar tipos correctos (counter/gauge/histogram)
- Medir lo que importa al negocio

**❌ DON'T:**
- No crear labels de alta cardinalidad (user_id, trace_id)
- No usar muchas métricas innecesarias
- No mezclar tipos de métricas
- No olvidar documentación (HELP)

**Ejemplo correcto:**
```python
# Counter con labels relevantes
api_requests_total.inc(
    method="POST",
    endpoint="/api/productos",
    status="201"
)

# Histogram para latencias
api_request_duration.observe(
    duration_seconds,
    method="POST",
    endpoint="/api/productos"
)
```

### Health Checks

**✅ DO:**
- Verificar dependencias críticas
- Cachear resultados (TTL 30s)
- Retornar rápido (< 100ms)
- Incluir detalles útiles
- Usar estados apropiados (healthy/degraded/unhealthy)

**❌ DON'T:**
- No hacer operaciones costosas
- No depender de servicios externos lentos
- No retornar siempre "healthy"
- No incluir información sensible

**Ejemplo correcto:**
```python
def check_database():
    try:
        # Verificación simple y rápida
        result = db.execute("SELECT 1")
        
        return ComponentHealth(
            name="database",
            status=HealthStatus.HEALTHY,
            message="Database responding",
            details={"response_time_ms": 5}
        )
    except Exception as e:
        return ComponentHealth(
            name="database",
            status=HealthStatus.UNHEALTHY,
            message=f"Database error: {str(e)}"
        )
```

### Alertas

**✅ DO:**
- Alertar sobre síntomas, no causas
- Incluir contexto en alertas
- Evitar alert fatigue
- Definir severidades claramente
- Documentar pasos de remediación

**❌ DON'T:**
- No alertar sobre todo
- No usar umbrales arbitrarios
- No ignorar alertas constantes
- No olvidar agregar runbooks

## 🎓 Conceptos Clave

### RED Method

Método para medir servicios:
- **R**ate: Requests per second
- **E**rrors: Error rate
- **D**uration: Latency (p50, p95, p99)

### USE Method

Método para medir recursos:
- **U**tilization: % de tiempo ocupado
- **S**aturation: Trabajo en cola
- **E**rrors: Errores de recurso

### SLI / SLO / SLA

- **SLI** (Service Level Indicator): Métrica medible
  - Ejemplo: P95 latency, error rate, uptime

- **SLO** (Service Level Objective): Objetivo interno
  - Ejemplo: P95 < 200ms, uptime > 99.9%

- **SLA** (Service Level Agreement): Compromiso con cliente
  - Ejemplo: Uptime > 99.5% o reembolso

### Cardinality

**Definición:** Número de combinaciones únicas de labels

**Alto cardinality (MALO):**
```python
# ❌ user_id puede tener millones de valores
metric.inc(user_id=current_user.id)  # NO!
```

**Bajo cardinality (BUENO):**
```python
# ✅ method tiene pocos valores (GET, POST, PUT, DELETE)
metric.inc(method=request.method)  # SI!
```

## 🔍 Debugging con Observabilidad

### Escenario: API Lenta

**Paso 1:** Verificar dashboard
- Revisar panel de latencia
- Identificar spike en P95

**Paso 2:** Identificar endpoint
```promql
topk(5, avg(api_request_duration_seconds) by (endpoint))
```

**Paso 3:** Buscar logs del endpoint lento
```bash
# En interfaz web: Tab "Logs", filtrar por endpoint
# O en archivo:
cat logs/ecomarket.log | jq 'select(.path == "/api/productos" and .duration_ms > 1000)'
```

**Paso 4:** Seguir trace_id
```bash
# Ver todos los eventos del mismo request
cat logs/ecomarket.log | jq 'select(.trace_id == "abc123def456")'
```

**Paso 5:** Analizar causa
- Query de DB lento?
- Procesamiento pesado?
- Dependencia externa?

### Escenario: Errores 500

**Paso 1:** Ver tasa de errores
```promql
rate(api_errors_total[5m])
```

**Paso 2:** Filtrar logs de ERROR
```bash
cat logs/ecomarket.log | jq 'select(.level == "ERROR")'
```

**Paso 3:** Identificar patrón común
- Mismo endpoint?
- Mismo error?
- Mismo usuario?

**Paso 4:** Reproducir y corregir
- Usar trace_id para contexto completo
- Probar con datos similares
- Deployar fix y monitorear

## 📊 Retention Policies

### Logs
- **Desarrollo:** 7 días
- **Producción:** 30 días
- **Críticos:** 90 días

### Métricas
- **Alta resolución (15s):** 7 días
- **Media resolución (1m):** 30 días
- **Baja resolución (5m):** 90 días
- **Agregadas (1h):** 1 año

## 🚀 Próximos Pasos

### Mejoras Propuestas

1. **APM (Application Performance Monitoring)**
   - Integrar Jaeger o Zipkin
   - Tracing distribuido completo
   - Flame graphs de performance

2. **Log Aggregation Avanzado**
   - Elasticsearch + Kibana (ELK Stack)
   - Búsquedas complejas
   - Dashboards de logs

3. **Alerting Avanzado**
   - Integrar con Slack/Email
   - Escalation policies
   - On-call rotation

4. **Synthetic Monitoring**
   - Uptime checks externos
   - Tests E2E periódicos
   - Monitoreo desde múltiples regiones

5. **Cost Monitoring**
   - Métricas de costos
   - Alertas de budget
   - Optimización de recursos

## 🎉 Resultados Esperados

Al completar esta semana, tendrás:

1. ✅ Sistema completamente observable
2. ✅ Logs estructurados y buscables
3. ✅ Métricas en tiempo real
4. ✅ Health checks automáticos
5. ✅ Dashboard de monitoreo
6. ✅ Alertas configuradas
7. ✅ Tracing de requests
8. ✅ Stack de herramientas (Prometheus + Grafana)

### Impacto de Negocio

**Sin Observabilidad:**
- Tiempo de detección de problemas: 30+ minutos
- Tiempo de resolución: Horas
- Conocimiento del sistema: Limitado

**Con Observabilidad:**
- Tiempo de detección: < 1 minuto (alertas)
- Tiempo de resolución: Minutos (logs + traces)
- Conocimiento del sistema: Completo

---

**Fecha de implementación:** Semana 7  
**Tecnologías:** Python, FastAPI, Prometheus, Grafana, Loki  
**Estado:** ✅ Completado  
**Líneas de código:** 1,900+ líneas de sistema de observabilidad completo
