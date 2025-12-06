# 📘 Semana 1: API REST Básica con FastAPI

## 🎯 Actividad Completada

API REST básica para la gestión de productos de EcoMarket, implementando operaciones CRUD completas con FastAPI y documentación automática.

## 📂 Archivos Entregables

```
Api Ecomarket github/
├── main.py                  # Servidor FastAPI con todos los endpoints
├── requirements.txt         # Dependencias del proyecto
└── SEMANA1_README.md       # Este archivo
```

## 🔌 Endpoints Implementados

### 1. GET /api/productos
**Descripción:** Lista todos los productos disponibles

**Respuesta exitosa (200):**
```json
[
  {
    "id": 1,
    "nombre": "Manzana Orgánica",
    "categoria": "Frutas",
    "precio": 15.0,
    "stock": 100,
    "disponible": true
  }
]
```

### 2. GET /api/productos/{id}
**Descripción:** Obtiene un producto específico por su ID

**Parámetros:**
- `id` (path): ID del producto

**Respuesta exitosa (200):**
```json
{
  "id": 1,
  "nombre": "Manzana Orgánica",
  "categoria": "Frutas",
  "precio": 15.0,
  "stock": 100,
  "disponible": true
}
```

**Respuesta error (404):**
```json
{
  "detail": "Producto no encontrado"
}
```

### 3. POST /api/productos
**Descripción:** Crea un nuevo producto

**Body (JSON):**
```json
{
  "nombre": "Manzana Orgánica",
  "categoria": "Frutas",
  "precio": 15.0,
  "stock": 100,
  "disponible": true
}
```

**Respuesta exitosa (201):**
```json
{
  "id": 1,
  "nombre": "Manzana Orgánica",
  "categoria": "Frutas",
  "precio": 15.0,
  "stock": 100,
  "disponible": true
}
```

### 4. PUT /api/productos/{id}
**Descripción:** Actualiza un producto existente

**Parámetros:**
- `id` (path): ID del producto a actualizar

**Body (JSON):**
```json
{
  "nombre": "Manzana Orgánica Premium",
  "categoria": "Frutas",
  "precio": 20.0,
  "stock": 50,
  "disponible": true
}
```

**Respuesta exitosa (200):**
```json
{
  "id": 1,
  "nombre": "Manzana Orgánica Premium",
  "categoria": "Frutas",
  "precio": 20.0,
  "stock": 50,
  "disponible": true
}
```

### 5. DELETE /api/productos/{id}
**Descripción:** Elimina un producto por su ID

**Parámetros:**
- `id` (path): ID del producto a eliminar

**Respuesta exitosa (200):**
```json
{
  "mensaje": "Producto eliminado exitosamente"
}
```

## 📊 Modelo de Datos

### Producto
```python
class Producto(BaseModel):
    id: Optional[int] = None      # Generado automáticamente
    nombre: str                    # Requerido
    categoria: str                 # Requerido
    precio: float                  # Requerido (decimal)
    stock: int                     # Requerido (entero)
    disponible: bool = True        # Opcional (default: true)
```

**Validaciones automáticas:**
- `nombre`: String no vacío
- `categoria`: String no vacío
- `precio`: Número decimal (float)
- `stock`: Número entero (int)
- `disponible`: Booleano (true/false)

## 🚀 Instrucciones de Ejecución

### Requisitos Previos
- Python 3.7 o superior
- pip (gestor de paquetes de Python)

### Paso 1: Instalar Dependencias
```bash
pip install -r requirements.txt
```

O manualmente:
```bash
pip install fastapi uvicorn
```

### Paso 2: Iniciar el Servidor
```bash
uvicorn main:app --reload
```

O usando Python:
```bash
python -m uvicorn main:app --reload
```

**Salida esperada:**
```
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [12345] using WatchFiles
INFO:     Started server process [12346]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
```

### Paso 3: Verificar que Funciona

**Opción A - Usando el navegador:**
1. Abre http://127.0.0.1:8000/docs
2. Verás la documentación interactiva Swagger UI
3. Prueba cada endpoint directamente desde ahí

**Opción B - Usando curl:**
```bash
# Listar productos (debe retornar array vacío al inicio)
curl http://127.0.0.1:8000/api/productos

# Crear un producto
curl -X POST http://127.0.0.1:8000/api/productos \
  -H "Content-Type: application/json" \
  -d "{\"nombre\":\"Manzana Orgánica\",\"categoria\":\"Frutas\",\"precio\":15.0,\"stock\":100}"

# Listar productos nuevamente (debe mostrar el producto creado)
curl http://127.0.0.1:8000/api/productos

# Obtener producto por ID
curl http://127.0.0.1:8000/api/productos/1

# Actualizar producto
curl -X PUT http://127.0.0.1:8000/api/productos/1 \
  -H "Content-Type: application/json" \
  -d "{\"nombre\":\"Manzana Premium\",\"categoria\":\"Frutas\",\"precio\":20.0,\"stock\":50,\"disponible\":true}"

# Eliminar producto
curl -X DELETE http://127.0.0.1:8000/api/productos/1
```

**Opción C - Usando Postman:**
1. Importa la colección desde http://127.0.0.1:8000/openapi.json
2. Ejecuta las peticiones

## 📸 Capturas de Pantalla Sugeridas

Para la entrega, se recomienda incluir:

1. **Swagger UI** - http://127.0.0.1:8000/docs
   - Captura mostrando todos los endpoints

2. **POST /api/productos**
   - Creación exitosa de un producto

3. **GET /api/productos**
   - Lista de productos creados

4. **GET /api/productos/{id}**
   - Obtención de un producto específico

5. **PUT /api/productos/{id}**
   - Actualización de un producto

6. **DELETE /api/productos/{id}**
   - Eliminación exitosa

## ✅ Checklist de Funcionalidades

- [x] Servidor FastAPI funcionando en puerto 8000
- [x] Endpoint GET /api/productos (listar todos)
- [x] Endpoint GET /api/productos/{id} (obtener uno)
- [x] Endpoint POST /api/productos (crear)
- [x] Endpoint PUT /api/productos/{id} (actualizar)
- [x] Endpoint DELETE /api/productos/{id} (eliminar)
- [x] Validación automática con Pydantic
- [x] Documentación Swagger UI en /docs
- [x] Códigos HTTP correctos (200, 201, 404)
- [x] Manejo de errores (producto no encontrado)
- [x] Almacenamiento en memoria con lista de Python

## 🎓 Conceptos Implementados

### 1. API REST
Arquitectura de servicios web que usa HTTP para comunicación:
- **GET**: Obtener recursos
- **POST**: Crear recursos
- **PUT**: Actualizar recursos
- **DELETE**: Eliminar recursos

### 2. FastAPI
Framework moderno de Python para crear APIs:
- Alto rendimiento
- Validación automática
- Documentación automática
- Basado en estándares (OpenAPI)

### 3. Pydantic
Validación de datos mediante modelos:
- Type hints para validación
- Serialización automática
- Mensajes de error claros

### 4. CRUD
Operaciones básicas sobre datos:
- **C**reate (POST)
- **R**ead (GET)
- **U**pdate (PUT)
- **D**elete (DELETE)

### 5. Códigos de Estado HTTP
- **200 OK**: Operación exitosa
- **201 Created**: Recurso creado exitosamente
- **404 Not Found**: Recurso no encontrado
- **422 Unprocessable Entity**: Error de validación

## 📝 Estructura del Código

### main.py

```python
# Imports necesarios
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from typing import Optional, List

# Instancia de FastAPI
app = FastAPI(
    title="EcoMarket API",
    description="API REST para gestión de productos",
    version="1.0.0"
)

# Modelo Pydantic
class Producto(BaseModel):
    # Definición del modelo

# Almacenamiento en memoria
productos_db: List[Producto] = []
contador_id = 1

# Endpoints CRUD
@app.get("/api/productos")
def listar_productos():
    # Retorna todos los productos

@app.get("/api/productos/{id}")
def obtener_producto(id: int):
    # Retorna un producto específico

@app.post("/api/productos", status_code=201)
def crear_producto(producto: Producto):
    # Crea un nuevo producto

@app.put("/api/productos/{id}")
def actualizar_producto(id: int, producto: Producto):
    # Actualiza un producto existente

@app.delete("/api/productos/{id}")
def eliminar_producto(id: int):
    # Elimina un producto
```

## 🐛 Solución de Problemas

### Error: "Module not found: fastapi"
```bash
pip install fastapi uvicorn
```

### Error: "Port already in use"
```bash
# Usar otro puerto
uvicorn main:app --reload --port 8001
```

### Error: "422 Unprocessable Entity"
- Verifica que el JSON esté bien formado
- Asegúrate de incluir todos los campos requeridos
- Revisa los tipos de datos (string, int, float)

## 📚 Recursos Adicionales

- [Documentación FastAPI](https://fastapi.tiangolo.com/)
- [Pydantic](https://docs.pydantic.dev/)
- [HTTP Status Codes](https://developer.mozilla.org/es/docs/Web/HTTP/Status)
- [REST API Best Practices](https://restfulapi.net/)

## 🎉 Resultados Esperados

Al completar esta semana, deberías tener:

1. ✅ API REST funcional con 5 endpoints CRUD
2. ✅ Validación automática de datos con Pydantic
3. ✅ Documentación interactiva en /docs
4. ✅ Almacenamiento en memoria funcional
5. ✅ Manejo básico de errores (404, 422)
6. ✅ Comprensión de conceptos REST y FastAPI

---

**Fecha de implementación:** Semana 1  
**Tecnologías:** Python, FastAPI, Pydantic, Uvicorn  
**Estado:** ✅ Completado
