# 📘 Semana 3: Sistema de Mensajería y Eventos con RabbitMQ

## 🎯 Actividad Completada

Sistema completo de mensajería asíncrona usando **RabbitMQ** para procesar eventos de ventas. Implementa el patrón Publisher/Subscriber con múltiples consumidores procesando eventos de forma independiente y desacoplada.

## 📂 Archivos Entregables

```
Api Ecomarket github/
├── docker-compose.yml          # Configuración de RabbitMQ con Docker
├── events.py                   # Definición de eventos y configuración
├── producer.py                 # Productor de eventos de venta
├── email_consumer.py           # Consumidor: notificaciones por email
├── loyalty_consumer.py         # Consumidor: sistema de puntos
├── send_sale.py               # Script para simular ventas
├── requirements.txt            # Dependencias (agregado pika)
└── SEMANA3_README.md          # Este archivo
```

## 🐰 Arquitectura del Sistema

```
┌──────────────┐
│   Usuario    │
│ Hace compra  │
└──────┬───────┘
       │
       ▼
┌──────────────────────┐
│    API /catalog      │
│  Actualiza stock     │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│   Producer.py        │
│  Envía SaleEvent     │
└──────┬───────────────┘
       │
       ▼
┌─────────────────────────────────┐
│  RabbitMQ Exchange (fanout)     │
│      "sales_events"             │
└─────┬──────────────────┬────────┘
      │                  │
      ▼                  ▼
┌──────────────┐  ┌──────────────┐
│   Queue:     │  │   Queue:     │
│email_notify  │  │loyalty_points│
└──────┬───────┘  └──────┬───────┘
       │                 │
       ▼                 ▼
┌──────────────┐  ┌──────────────┐
│Email Consumer│  │Loyalty Consum│
│Envía emails  │  │Asigna puntos │
└──────────────┘  └──────────────┘
```

## 🔌 Componentes Implementados

### 1. docker-compose.yml
Configuración de RabbitMQ con Docker:
- **Puerto 5672**: AMQP para conexiones de clientes
- **Puerto 15672**: Management UI
- **Credenciales**: guest/guest
- **Volumen persistente**: rabbitmq_data
- **Healthcheck**: Verificación automática de estado

### 2. events.py
Definición de eventos y configuración:
- **SaleEvent**: Clase para eventos de venta
  - `sale_id`: ID único de la venta
  - `product_id`: ID del producto
  - `product_name`: Nombre del producto
  - `quantity`: Cantidad comprada
  - `total`: Total de la compra
  - `customer_email`: Email del cliente
  - `timestamp`: Fecha y hora del evento

- **Configuración RabbitMQ**:
  - Host: localhost
  - Puerto: 5672
  - Exchange: `sales_events` (fanout)
  - Queues: `email_notifications`, `loyalty_points`

### 3. producer.py
Productor de eventos:
- **SaleEventProducer**: Clase para publicar eventos
  - Conexión a RabbitMQ
  - Creación de exchange y queues
  - Binding de queues al exchange
  - Publicación de mensajes persistentes
  
- **send_sale_event()**: Función auxiliar para enviar eventos

### 4. email_consumer.py
Consumidor de emails:
- **EmailConsumer**: Procesa eventos y simula envío de emails
  - Escucha queue `email_notifications`
  - Simula envío de confirmación al cliente
  - Confirmación manual (ACK/NACK)
  - Reintentos automáticos en caso de error

### 5. loyalty_consumer.py
Consumidor de puntos:
- **LoyaltyConsumer**: Calcula y asigna puntos de lealtad
  - Escucha queue `loyalty_points`
  - Regla: 1 punto por cada $10 gastados
  - Almacena puntos por cliente (simulado)
  - Detecta hitos (100 y 500 puntos)
  - Confirmación manual (ACK/NACK)

### 6. send_sale.py
Script de prueba:
- **simulate_sales()**: Envía 5 ventas automáticas
- **send_single_sale()**: Permite crear venta personalizada
- Datos de prueba con productos y clientes aleatorios

## 🚀 Instrucciones de Ejecución

### Requisitos Previos
- Docker Desktop instalado y corriendo
- Python 3.7+
- Dependencias instaladas

### Paso 1: Instalar Dependencias
```bash
pip install -r requirements.txt
```

Esto instalará:
- fastapi
- uvicorn
- pika (cliente de RabbitMQ para Python)

### Paso 2: Iniciar RabbitMQ con Docker
```bash
docker-compose up -d
```

**Verificar que está corriendo:**
```bash
docker ps
```

Deberías ver:
```
CONTAINER ID   IMAGE                  STATUS
abc123...      rabbitmq:3-management  Up 10 seconds
```

**Acceder a RabbitMQ Management UI:**
- URL: http://localhost:15672
- Usuario: `guest`
- Password: `guest`

### Paso 3: Iniciar Consumidores

Abre **DOS terminales separadas** en la carpeta del proyecto:

**Terminal 1 - Email Consumer:**
```bash
python email_consumer.py
```

Deberías ver:
```
🚀 Iniciando Email Consumer...
✅ Email Consumer conectado a RabbitMQ
📬 Escuchando queue: email_notifications
🎧 Esperando mensajes...
```

**Terminal 2 - Loyalty Consumer:**
```bash
python loyalty_consumer.py
```

Deberías ver:
```
🚀 Iniciando Loyalty Consumer...
✅ Loyalty Consumer conectado a RabbitMQ
📬 Escuchando queue: loyalty_points
🎧 Esperando mensajes...
```

### Paso 4: Enviar Eventos de Prueba

**Opción A - Simulación Automática:**

En una **tercera terminal**:
```bash
python send_sale.py
```

Selecciona opción `1` para simular 5 ventas automáticas.

**Opción B - Venta Individual:**

Ejecuta `python send_sale.py` y selecciona opción `2` para crear una venta personalizada.

**Opción C - Prueba Rápida:**

```bash
python producer.py
```

Esto enviará un evento de prueba predefinido.

## 📊 Flujo de Procesamiento

### 1. Envío de Evento
```
Producer envía:
{
  "event_type": "sale_completed",
  "sale_id": "SALE-A3F2B1C4",
  "product_id": 1,
  "product_name": "Manzana Orgánica",
  "quantity": 5,
  "total": 75.00,
  "customer_email": "cliente@example.com",
  "timestamp": "2024-12-05T10:30:00"
}
```

### 2. Distribución (Exchange)
- Exchange `sales_events` (tipo fanout)
- Distribuye a TODAS las queues conectadas
- No usa routing key (broadcast)

### 3. Procesamiento Paralelo

**Email Consumer:**
```
📨 Mensaje recibido: Sale #SALE-A3F2B1C4
============================================================
📧 ENVIANDO EMAIL DE CONFIRMACIÓN
============================================================
Para: cliente@example.com
Asunto: Confirmación de Compra - Pedido #SALE-A3F2B1C4
...
✅ Email enviado exitosamente
✅ Mensaje procesado y confirmado (ACK)
```

**Loyalty Consumer (al mismo tiempo):**
```
📨 Mensaje recibido: Sale #SALE-A3F2B1C4
============================================================
🎁 PROCESANDO PUNTOS DE LEALTAD
============================================================
Cliente: cliente@example.com
...
✨ Puntos ganados: +7 puntos
⭐ Total acumulado: 7 puntos
✅ Puntos asignados exitosamente
✅ Mensaje procesado y confirmado (ACK)
```

## ✅ Checklist de Funcionalidades

### Docker & RabbitMQ
- [x] docker-compose.yml configurado
- [x] RabbitMQ se inicia correctamente
- [x] Management UI accesible en puerto 15672
- [x] Exchange `sales_events` creado (fanout)
- [x] Queues creadas y bindeadas al exchange

### Producer
- [x] Clase SaleEventProducer implementada
- [x] Conexión a RabbitMQ exitosa
- [x] Mensajes persistentes (durable)
- [x] Función auxiliar send_sale_event()
- [x] Manejo de errores de conexión

### Email Consumer
- [x] Conexión a queue `email_notifications`
- [x] Procesamiento de mensajes
- [x] Simulación de envío de email
- [x] Confirmación manual (ACK)
- [x] Reintentos en caso de error (NACK)

### Loyalty Consumer
- [x] Conexión a queue `loyalty_points`
- [x] Cálculo de puntos (1 por cada $10)
- [x] Almacenamiento de puntos por cliente
- [x] Detección de hitos (100/500 puntos)
- [x] Confirmación manual (ACK)

### Script de Prueba
- [x] Simulación de múltiples ventas
- [x] Venta individual personalizable
- [x] Datos aleatorios de prueba
- [x] Feedback visual en consola

## 🎓 Conceptos Implementados

### 1. Message Broker (RabbitMQ)
**¿Qué es?** Intermediario que gestiona el flujo de mensajes entre productores y consumidores.

**Ventajas:**
- Desacoplamiento total
- Garantiza entrega de mensajes
- Persistencia en disco
- Escalabilidad horizontal

### 2. Publisher/Subscriber Pattern
**Producer (Publisher):**
- Publica eventos sin conocer a los consumers
- No espera respuesta
- No se bloquea

**Consumer (Subscriber):**
- Se suscribe a queues específicas
- Procesa mensajes independientemente
- Puede haber múltiples consumers por queue

### 3. Exchange (Fanout)
**Características:**
- Tipo: Fanout (broadcast)
- Distribuye a TODAS las queues conectadas
- Ignora routing key
- Ideal para eventos que múltiples servicios deben procesar

### 4. Queues (Colas)
**email_notifications:**
- Mensajes para envío de emails
- Procesados por EmailConsumer
- Persistente (durable=True)

**loyalty_points:**
- Mensajes para puntos de lealtad
- Procesados por LoyaltyConsumer
- Persistente (durable=True)

### 5. ACK/NACK (Acknowledgment)
**ACK (Acknowledge):**
```python
ch.basic_ack(delivery_tag=method.delivery_tag)
```
- Confirma que el mensaje fue procesado exitosamente
- RabbitMQ lo elimina de la queue

**NACK (Negative Acknowledge):**
```python
ch.basic_nack(delivery_tag=method.delivery_tag, requeue=True)
```
- Indica que hubo un error
- `requeue=True`: Devuelve el mensaje a la queue para reintento
- `requeue=False`: Envía a Dead Letter Queue (si está configurada)

### 6. Persistencia
**Mensajes persistentes:**
```python
properties=pika.BasicProperties(delivery_mode=2)
```
- Los mensajes sobreviven a reinicios de RabbitMQ
- Se escriben en disco

**Queues durables:**
```python
channel.queue_declare(queue='name', durable=True)
```
- Las queues sobreviven a reinicios

## 📸 Capturas de Pantalla Sugeridas

1. **RabbitMQ Management UI**
   - Overview mostrando conexiones activas
   - Exchanges mostrando `sales_events`
   - Queues mostrando las 2 queues con bindings

2. **Terminales de Consumidores**
   - Email Consumer procesando mensajes
   - Loyalty Consumer asignando puntos

3. **Script send_sale.py**
   - Simulación de ventas en ejecución
   - Confirmaciones de envío

4. **Docker Desktop**
   - Contenedor de RabbitMQ corriendo

## 🐛 Solución de Problemas

### Error: "Connection refused" al ejecutar producer/consumer
**Causa:** RabbitMQ no está corriendo

**Solución:**
```bash
docker-compose up -d
docker ps  # Verificar que esté UP
```

### Error: "Module 'pika' not found"
**Causa:** Dependencia no instalada

**Solución:**
```bash
pip install pika
```

### Los consumidores no reciben mensajes
**Posibles causas:**
1. RabbitMQ no está corriendo
2. Exchange/Queues no están creadas
3. Bindings no están configurados

**Solución:**
1. Verificar RabbitMQ: `docker ps`
2. Ir a Management UI: http://localhost:15672
3. Verificar que existan:
   - Exchange: `sales_events`
   - Queues: `email_notifications`, `loyalty_points`
   - Bindings entre exchange y queues

### Docker no inicia RabbitMQ
**Solución:**
```bash
docker-compose down
docker-compose up -d
docker logs ecomarket_rabbitmq  # Ver logs
```

### Puerto 5672 o 15672 ya en uso
**Solución:** Cambiar puertos en `docker-compose.yml`:
```yaml
ports:
  - "5673:5672"   # Puerto externo diferente
  - "15673:15672"
```

## 📚 Recursos Adicionales

- [RabbitMQ Tutorial](https://www.rabbitmq.com/tutorials/tutorial-one-python.html)
- [Pika Documentation](https://pika.readthedocs.io/)
- [Exchange Types](https://www.rabbitmq.com/tutorials/amqp-concepts.html)
- [Message Acknowledgement](https://www.rabbitmq.com/confirms.html)

## 🎉 Resultados Esperados

Al completar esta semana, deberías tener:

1. ✅ RabbitMQ corriendo en Docker
2. ✅ Sistema de eventos completamente funcional
3. ✅ Producer enviando eventos al exchange
4. ✅ Dos consumers procesando eventos en paralelo
5. ✅ Desacoplamiento total entre componentes
6. ✅ Mensajes persistentes y reintentos automáticos
7. ✅ Comprensión de patrones de mensajería
8. ✅ Sistema escalable y resiliente

### Beneficios Logrados

**🔄 Desacoplamiento:**
- API no depende de consumers
- Consumers pueden agregarse/quitarse sin afectar API
- Fallas aisladas (un consumer caído no afecta otros)

**📈 Escalabilidad:**
- Múltiples consumers pueden procesar misma queue
- Distribución automática de carga
- Procesamiento paralelo

**🛡️ Resiliencia:**
- Mensajes persistidos en disco
- Reintentos automáticos (NACK + requeue)
- No se pierden eventos

**⚡ Asincronía:**
- La compra no espera procesamiento de eventos
- Respuesta inmediata al usuario
- Procesamiento en background

---

**Fecha de implementación:** Semana 3  
**Tecnologías:** RabbitMQ, Docker, Pika, Python  
**Estado:** ✅ Completado
