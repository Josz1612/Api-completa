# 📘 Semana 2: Interfaz Web con HTML/CSS/JavaScript

## 🎯 Actividad Completada

Interfaz web completa para consumir la API REST de EcoMarket, con 4 páginas funcionales que permiten visualizar productos, gestionar inventario y ver estadísticas en tiempo real.

## 📂 Archivos Entregables

```
Api Ecomarket github/
├── main.py                      # API + Rutas web
├── requirements.txt             # Dependencias
├── web/
│   ├── __init__.py             # Inicializador del módulo
│   ├── templates.py            # Templates HTML de las 4 páginas
│   └── styles.py               # Estilos CSS globales
└── SEMANA2_README.md           # Este archivo
```

## 🌐 Páginas Implementadas

### 1. Página Principal - `/`
**Características:**
- Información del proyecto EcoMarket
- Descripción de características principales
- Navegación a todas las secciones
- Diseño con gradientes coloridos

**Elementos:**
- Header con título y descripción
- Barra de navegación
- Grid de características (4 tarjetas)
- Sección "Comenzar" con instrucciones

### 2. Catálogo de Productos - `/catalog`
**Características:**
- Listado visual de todos los productos
- Buscador en tiempo real
- Filtro por categoría
- Sistema de compras funcional

**Funcionalidades:**
- 🔍 Búsqueda instantánea por nombre o categoría
- 📦 Filtro por categoría (dropdown dinámico)
- 🛍️ Botón de compra por producto
- ✅ Actualización automática de stock
- 📊 Grid responsive de productos

**Flujo de compra:**
1. Usuario hace clic en "Comprar"
2. Ingresa email
3. Especifica cantidad
4. Sistema valida stock disponible
5. Actualiza producto (stock disminuye)
6. Muestra confirmación con total

### 3. Panel de Administración - `/admin`
**Características:**
- Formulario para crear productos
- Tabla con todos los productos
- Edición inline (celdas editables)
- Eliminación con confirmación

**Funcionalidades:**
- ➕ Formulario de creación con validación
- ✏️ Edición directa en la tabla (contenteditable)
- 🗑️ Botón de eliminar con confirmación
- 🔄 Actualización automática tras cambios

**Campos del formulario:**
- Nombre (text)
- Categoría (text)
- Precio (number con decimales)
- Stock (number entero)

### 4. Dashboard - `/dashboard`
**Características:**
- Estadísticas generales en tiempo real
- Gráfico visual de distribución
- Alertas de inventario bajo

**Métricas mostradas:**
- 📊 Total de productos
- 📦 Unidades en stock
- 💰 Valor total del inventario
- ⚠️ Productos con stock bajo (<10)

**Visualizaciones:**
- Gráfico de dona (Chart.js) con distribución por categorías
- Sistema de alertas para stock bajo
- Cards con gradientes para cada métrica

## 🎨 Diseño y Estilos

### Tecnologías Utilizadas
- **HTML5**: Estructura semántica
- **CSS3**: Estilos modernos con gradientes
- **JavaScript (Vanilla)**: Interactividad y fetch API
- **Chart.js**: Gráficos interactivos (vía CDN)

### Características Visuales
✨ **Gradientes:**
- Fondo principal: Morado a violeta (#667eea → #764ba2)
- Botones: Gradiente animado
- Cards de estadísticas: Degradados suaves

📱 **Responsive Design:**
- Grid adaptable con auto-fill
- Mínimo 250px por columna en productos
- Adaptación automática a móvil/tablet/desktop

🎭 **Efectos:**
- Hover con elevación en cards
- Transiciones suaves (0.3s)
- Sombras dinámicas
- Escala en botones

### Paleta de Colores
```css
Primario: #667eea (Azul-violeta)
Secundario: #764ba2 (Violeta)
Acento 1: #f093fb (Rosa)
Acento 2: #4facfe (Azul cielo)
Éxito: #28a745 (Verde)
Advertencia: #ffc107 (Amarillo)
Error: #f5576c (Rojo)
Texto: #333 (Gris oscuro)
```

## 🚀 Instrucciones de Ejecución

### Requisitos Previos
- Python 3.7+
- Dependencias instaladas (fastapi, uvicorn)

### Paso 1: Instalar Dependencias
```bash
pip install -r requirements.txt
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
INFO:     Uvicorn running on http://127.0.0.1:8000
INFO:     Application startup complete.
```

### Paso 3: Navegar por las Páginas

**Abre tu navegador y visita:**

| URL | Página | Descripción |
|-----|--------|-------------|
| http://127.0.0.1:8000/ | Inicio | Página principal con info del proyecto |
| http://127.0.0.1:8000/catalog | Catálogo | Ver y comprar productos |
| http://127.0.0.1:8000/admin | Admin | Crear, editar y eliminar productos |
| http://127.0.0.1:8000/dashboard | Dashboard | Ver estadísticas y gráficos |
| http://127.0.0.1:8000/docs | API Docs | Documentación Swagger de la API |

## 📸 Capturas de Pantalla Sugeridas

Para la entrega, se recomienda incluir:

1. **Página Principal**
   - Vista completa mostrando header, navegación y cards de características

2. **Catálogo**
   - Grid de productos con buscador y filtro
   - Modal/alert de compra exitosa

3. **Panel Admin**
   - Formulario de creación
   - Tabla con productos (mostrar edición inline)
   - Confirmación de eliminación

4. **Dashboard**
   - Cards de estadísticas
   - Gráfico de Chart.js visible
   - Alertas de stock bajo

## ✅ Checklist de Funcionalidades

### Página Principal
- [x] Header con título y descripción
- [x] Barra de navegación funcional
- [x] 4 cards de características con iconos
- [x] Sección informativa
- [x] Diseño responsive

### Catálogo
- [x] Grid de productos responsive
- [x] Búsqueda en tiempo real
- [x] Filtro por categoría
- [x] Sistema de compras
- [x] Validación de stock
- [x] Actualización automática
- [x] Mensajes de confirmación

### Panel Admin
- [x] Formulario de creación de productos
- [x] Validación de campos
- [x] Tabla con todos los productos
- [x] Edición inline (contenteditable)
- [x] Botón de eliminar
- [x] Confirmación antes de eliminar
- [x] Recarga automática tras cambios

### Dashboard
- [x] 4 métricas principales en cards
- [x] Gráfico de dona con Chart.js
- [x] Distribución por categorías
- [x] Alertas de stock bajo (<10)
- [x] Actualización en tiempo real
- [x] Diseño visual atractivo

## 🔗 Integración con la API

### Consumo de Endpoints

**Listar productos:**
```javascript
const response = await fetch('/api/productos');
const productos = await response.json();
```

**Crear producto:**
```javascript
await fetch('/api/productos', {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify({
        nombre: 'Manzana',
        categoria: 'Frutas',
        precio: 15.0,
        stock: 100,
        disponible: true
    })
});
```

**Actualizar producto:**
```javascript
await fetch('/api/productos/1', {
    method: 'PUT',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify(productoActualizado)
});
```

**Eliminar producto:**
```javascript
await fetch('/api/productos/1', {
    method: 'DELETE'
});
```

## 📝 Estructura del Código

### web/styles.py
```python
GLOBAL_STYLES = """
<style>
    /* Estilos CSS globales */
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { background: linear-gradient(...); }
    .container { max-width: 1200px; ... }
    /* ... más estilos */
</style>
"""
```

### web/templates.py
```python
def home_template():
    return f"""<!DOCTYPE html>..."""

def catalog_template():
    return f"""<!DOCTYPE html>..."""

def admin_template():
    return f"""<!DOCTYPE html>..."""

def dashboard_template():
    return f"""<!DOCTYPE html>..."""
```

### main.py (rutas web)
```python
from web.templates import home_template, catalog_template, ...

@app.get("/", response_class=HTMLResponse)
def root():
    return home_template()

@app.get("/catalog", response_class=HTMLResponse)
def catalog():
    return catalog_template()
# ... más rutas
```

## 🎓 Conceptos Implementados

### 1. SPA Básica (Single Page Application)
- Actualización dinámica sin recargar página
- Fetch API para comunicación asíncrona
- Manipulación del DOM con JavaScript

### 2. Fetch API
```javascript
// GET request
fetch('/api/productos')
    .then(res => res.json())
    .then(data => console.log(data));

// POST request
fetch('/api/productos', {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify(data)
});
```

### 3. DOM Manipulation
```javascript
// Renderizar dinámicamente
container.innerHTML = productos.map(p => `
    <div class="card">${p.nombre}</div>
`).join('');

// Event listeners
document.getElementById('btn').addEventListener('click', fn);
```

### 4. Responsive Design
```css
.grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
    gap: 20px;
}
```

### 5. ContentEditable
```html
<td contenteditable="true" data-id="1" data-field="nombre">
    Manzana
</td>
```

## 🐛 Solución de Problemas

### Error: "Module 'web' not found"
Asegúrate de que existe `web/__init__.py`

### Páginas no cargan estilos
Verifica que `web/styles.py` tenga `GLOBAL_STYLES` definido

### Fetch API no funciona
- Verifica que el servidor esté corriendo
- Abre la consola del navegador (F12) para ver errores
- Asegúrate de que las rutas API estén correctas

### Chart.js no aparece
- Verifica conexión a internet (usa CDN)
- Revisa consola del navegador
- Asegúrate de que `canvas` tenga ID correcto

## 📚 Recursos Adicionales

- [Fetch API](https://developer.mozilla.org/es/docs/Web/API/Fetch_API)
- [Chart.js Documentation](https://www.chartjs.org/docs/)
- [CSS Grid Layout](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [ContentEditable](https://developer.mozilla.org/es/docs/Web/HTML/Global_attributes/contenteditable)

## 🎉 Resultados Esperados

Al completar esta semana, deberías tener:

1. ✅ 4 páginas web completamente funcionales
2. ✅ Interfaz moderna con gradientes y animaciones
3. ✅ Integración completa con la API REST
4. ✅ Sistema de compras funcional
5. ✅ Panel de administración con CRUD completo
6. ✅ Dashboard con estadísticas visuales
7. ✅ Diseño responsive para todos los dispositivos
8. ✅ Interactividad con JavaScript vanilla

---

**Fecha de implementación:** Semana 2  
**Tecnologías:** HTML5, CSS3, JavaScript, FastAPI, Chart.js  
**Estado:** ✅ Completado
