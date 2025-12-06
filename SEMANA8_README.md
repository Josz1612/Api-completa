# 📘 Semana 8: Autenticación y Autorización con JWT

## 🎯 Objetivos de la Semana

- ✅ Implementar autenticación mediante JSON Web Tokens (JWT)
- ✅ Crear sistema de usuarios con roles (admin, vendedor, cliente)
- ✅ Proteger endpoints con decoradores de autorización
- ✅ Implementar refresh tokens para renovación segura
- ✅ Agregar sistema de invalidación de tokens (blacklist)
- ✅ Desarrollar página de demostración interactiva

## 📁 Archivos Principales

| Archivo | Descripción | Líneas |
|---------|-------------|---------|
| `auth/models.py` | Modelos Pydantic para usuarios y tokens | ~50 |
| `auth/jwt_handler.py` | Funciones de creación y validación de JWT | ~180 |
| `auth/users_db.py` | Base de datos simulada de usuarios | ~140 |
| `auth/dependencies.py` | Dependencias de FastAPI para autorización | ~130 |
| `main.py` (actualizado) | Endpoints de auth + protección de rutas | +200 |

## 👥 Cuentas de Prueba

| Usuario | Contraseña | Rol | Permisos |
|---------|------------|-----|----------|
| `admin` | `admin123` | admin | GET, POST, PUT, DELETE (todos los endpoints) |
| `vendedor` | `vend123` | vendedor | GET, POST (crear y listar productos) |
| `cliente` | `cli123` | cliente | GET (solo lectura) |

## 🔐 Estructura de Tokens JWT

### Access Token
```json
{
  "sub": "admin",           // username
  "role": "admin",          // rol del usuario
  "exp": 1733456789,        // expira en 30 minutos
  "type": "access"          // tipo de token
}
```

### Refresh Token
```json
{
  "sub": "admin",
  "exp": 1734061589,        // expira en 7 días
  "type": "refresh"
}
```

**Algoritmo**: HS256 (HMAC-SHA256)  
**Secret Key**: Configurable en `JWT_SECRET_KEY`

## 🛣️ Endpoints de Autenticación

| Método | Ruta | Descripción | Body |
|--------|------|-------------|------|
| POST | `/api/auth/login` | Iniciar sesión y obtener tokens | `username`, `password` (form-data) |
| POST | `/api/auth/refresh` | Renovar access token | `{"refresh_token": "..."}` |
| POST | `/api/auth/logout` | Invalidar token actual | Requiere Bearer token |
| GET | `/api/auth/me` | Obtener perfil del usuario actual | Requiere Bearer token |
| GET | `/api/auth/validate` | Validar token sin extraer datos | Requiere Bearer token |

## 🛡️ Endpoints Protegidos (Productos)

| Método | Ruta | Roles Permitidos | Descripción |
|--------|------|------------------|-------------|
| GET | `/api/productos` | Todos (auth requerida) | Listar productos |
| GET | `/api/productos/{id}` | Todos (auth requerida) | Obtener producto por ID |
| POST | `/api/productos` | admin, vendedor | Crear nuevo producto |
| PUT | `/api/productos/{id}` | admin | Actualizar producto |
| DELETE | `/api/productos/{id}` | admin | Eliminar producto |

## 📦 Modelos de Datos

### Usuario
```python
from pydantic import BaseModel
from typing import Optional

class User(BaseModel):
    username: str
    email: Optional[str] = None
    full_name: Optional[str] = None
    disabled: bool = False
    role: str = "cliente"  # admin, vendedor, cliente
```

### Respuesta de Tokens
```python
class TokenResponse(BaseModel):
    access_token: str
    refresh_token: str
    token_type: str = "bearer"
```

### Credenciales de Login
```python
class LoginCredentials(BaseModel):
    username: str
    password: str
```

### Solicitud de Refresh
```python
class RefreshTokenRequest(BaseModel):
    refresh_token: str
```

### Payload del Token
```python
class TokenPayload(BaseModel):
    sub: str  # username
    role: str
    exp: int
    type: str  # "access" o "refresh"
```

## 🚀 Cómo Ejecutar

### 1. Instalar dependencias adicionales
```bash
pip install PyJWT python-jose[cryptography] passlib[bcrypt] python-multipart
```

### 2. Iniciar servidor
```bash
uvicorn main:app --reload
```

### 3. Probar autenticación

#### Opción A: Usar página de demostración
```
http://localhost:8000/jwt-demo
```
Interfaz interactiva con:
- Selección de usuarios de prueba
- Botones para todas las operaciones JWT
- Visualización de tokens decodificados
- Testing de endpoints protegidos

#### Opción B: Usar cURL

**Login (obtener tokens)**
```bash
curl -X POST http://localhost:8000/api/auth/login \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=admin&password=admin123"
```

Respuesta:
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer"
}
```

**Obtener perfil del usuario**
```bash
curl -X GET http://localhost:8000/api/auth/me \
  -H "Authorization: Bearer TU_ACCESS_TOKEN"
```

**Renovar access token**
```bash
curl -X POST http://localhost:8000/api/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "TU_REFRESH_TOKEN"}'
```

**Cerrar sesión (invalidar token)**
```bash
curl -X POST http://localhost:8000/api/auth/logout \
  -H "Authorization: Bearer TU_ACCESS_TOKEN"
```

**Validar token**
```bash
curl -X GET http://localhost:8000/api/auth/validate \
  -H "Authorization: Bearer TU_ACCESS_TOKEN"
```

### 4. Probar endpoints protegidos

**Listar productos (cualquier rol autenticado)**
```bash
curl -X GET http://localhost:8000/api/productos \
  -H "Authorization: Bearer TU_ACCESS_TOKEN"
```

**Crear producto (admin o vendedor)**
```bash
curl -X POST http://localhost:8000/api/productos \
  -H "Authorization: Bearer TU_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "nombre": "Laptop Eco",
    "categoria": "Tecnología",
    "precio": 1200.00,
    "stock": 10,
    "disponible": true
  }'
```

**Actualizar producto (solo admin)**
```bash
curl -X PUT http://localhost:8000/api/productos/1 \
  -H "Authorization: Bearer TU_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "nombre": "Laptop Eco Pro",
    "categoria": "Tecnología",
    "precio": 1500.00,
    "stock": 8,
    "disponible": true
  }'
```

**Eliminar producto (solo admin)**
```bash
curl -X DELETE http://localhost:8000/api/productos/1 \
  -H "Authorization: Bearer TU_ACCESS_TOKEN"
```

### 5. Verificar errores de autorización

Intenta crear un producto con un usuario `cliente`:
```bash
# Login como cliente
curl -X POST http://localhost:8000/api/auth/login \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=cliente&password=cli123"

# Intentar POST (debería fallar con 403 Forbidden)
curl -X POST http://localhost:8000/api/productos \
  -H "Authorization: Bearer TOKEN_DE_CLIENTE" \
  -H "Content-Type: application/json" \
  -d '{"nombre": "Test", "categoria": "Test", "precio": 100, "stock": 5}'
```

Respuesta esperada:
```json
{
  "detail": "Rol no autorizado para esta operación. Roles permitidos: admin, vendedor"
}
```

## 🎨 Características Implementadas

### ✅ Seguridad
- **JWT Stateless**: No requiere almacenamiento de sesiones en servidor
- **Tokens de corta duración**: Access tokens expiran en 30 minutos
- **Refresh tokens**: Permiten renovar sesiones sin reautenticación
- **Blacklist de tokens**: Tokens invalidados no pueden reutilizarse
- **Hashing de contraseñas**: Preparado para usar bcrypt (actualmente simulado)
- **HTTPS recomendado**: Los tokens deben transmitirse por canal seguro

### ✅ Control de Acceso Basado en Roles (RBAC)
```python
# Requiere un rol específico
@app.put("/api/productos/{id}", dependencies=[Depends(require_role("admin"))])

# Requiere cualquiera de varios roles
@app.post("/api/productos", dependencies=[Depends(require_any_role(["admin", "vendedor"]))])
```

### ✅ Inyección de Dependencias
```python
# Obtener usuario actual en cualquier endpoint
async def mi_endpoint(current_user: User = Depends(get_current_active_user)):
    return {"user": current_user.username}
```

### ✅ Logging y Auditoría
Todos los eventos de autenticación se registran:
```
2024-12-06 12:00:00 - INFO - Usuario 'admin' autenticado exitosamente
2024-12-06 12:15:00 - INFO - Token renovado para usuario 'admin'
2024-12-06 12:30:00 - WARNING - Intento de acceso no autorizado: usuario 'cliente' intentó POST /api/productos
```

## 📚 Conceptos Clave

### ¿Qué es JWT?
JSON Web Token (JWT) es un estándar abierto ([RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519)) que define una forma compacta y autónoma de transmitir información entre partes como un objeto JSON. Esta información puede ser verificada y confiable porque está firmada digitalmente.

**Estructura**:
```
header.payload.signature
```

### ¿Por qué usar JWT?
- **Stateless**: El servidor no necesita almacenar sesiones
- **Escalable**: Ideal para arquitecturas distribuidas y microservicios
- **Cross-domain**: Funciona entre diferentes dominios
- **Móvil-friendly**: Perfecto para aplicaciones móviles y SPAs

### Access Token vs Refresh Token

| Característica | Access Token | Refresh Token |
|----------------|--------------|---------------|
| **Duración** | Corta (30 min) | Larga (7 días) |
| **Uso** | Cada petición a API | Solo para renovar access token |
| **Almacenamiento** | Memoria/localStorage | HttpOnly cookie (recomendado) |
| **Revocación** | Blacklist | Blacklist + DB |

### OAuth2 Password Flow
Este proyecto implementa el flujo de contraseña de OAuth 2.0:
1. Cliente envía `username` y `password`
2. Servidor valida credenciales
3. Servidor retorna `access_token` y `refresh_token`
4. Cliente incluye `Authorization: Bearer {token}` en requests
5. Cuando access token expira, usa refresh token para renovar

## 🔧 Arquitectura del Sistema

```
┌─────────────┐           ┌──────────────────┐           ┌──────────────┐
│   Cliente   │           │   FastAPI App    │           │  Users DB    │
│  (Browser)  │           │                  │           │  (Simulated) │
└──────┬──────┘           └────────┬─────────┘           └──────┬───────┘
       │                           │                             │
       │ 1. POST /auth/login       │                             │
       │ (username, password)      │                             │
       ├──────────────────────────>│ 2. Validate credentials     │
       │                           ├────────────────────────────>│
       │                           │ 3. User data                │
       │                           │<────────────────────────────┤
       │                           │                             │
       │ 4. JWT tokens             │ 4a. Create JWT              │
       │ (access + refresh)        │     (sign with secret)      │
       │<──────────────────────────┤                             │
       │                           │                             │
       │ 5. GET /api/productos     │                             │
       │ Authorization: Bearer ... │                             │
       ├──────────────────────────>│ 6. Decode & verify JWT      │
       │                           │    Check role permissions   │
       │                           │                             │
       │ 7. Productos JSON         │ 6a. Authorize request       │
       │<──────────────────────────┤                             │
       │                           │                             │
       │ 8. POST /auth/refresh     │                             │
       │ {refresh_token}           │                             │
       ├──────────────────────────>│ 9. Verify refresh token     │
       │                           │    Check blacklist          │
       │                           │                             │
       │ 10. New access token      │ 9a. Create new access token │
       │<──────────────────────────┤                             │
       │                           │                             │
```

## 🧪 Testing con Pytest

### Instalar pytest
```bash
pip install pytest pytest-asyncio httpx
```

### Ejemplo de tests
```python
# test_auth.py
import pytest
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

def test_login_exitoso():
    response = client.post(
        "/api/auth/login",
        data={"username": "admin", "password": "admin123"}
    )
    assert response.status_code == 200
    data = response.json()
    assert "access_token" in data
    assert "refresh_token" in data
    assert data["token_type"] == "bearer"

def test_login_credenciales_invalidas():
    response = client.post(
        "/api/auth/login",
        data={"username": "admin", "password": "wrongpass"}
    )
    assert response.status_code == 401
    assert "Incorrect username or password" in response.json()["detail"]

def test_acceso_sin_token():
    response = client.get("/api/productos")
    assert response.status_code == 401

def test_crear_producto_como_vendedor():
    # Login
    login_response = client.post(
        "/api/auth/login",
        data={"username": "vendedor", "password": "vend123"}
    )
    token = login_response.json()["access_token"]
    
    # Crear producto
    response = client.post(
        "/api/productos",
        headers={"Authorization": f"Bearer {token}"},
        json={
            "nombre": "Test Product",
            "categoria": "Test",
            "precio": 100.0,
            "stock": 10,
            "disponible": True
        }
    )
    assert response.status_code == 201

def test_eliminar_producto_como_cliente_falla():
    # Login como cliente
    login_response = client.post(
        "/api/auth/login",
        data={"username": "cliente", "password": "cli123"}
    )
    token = login_response.json()["access_token"]
    
    # Intentar eliminar (debería fallar)
    response = client.delete(
        "/api/productos/1",
        headers={"Authorization": f"Bearer {token}"}
    )
    assert response.status_code == 403
```

Ejecutar tests:
```bash
pytest test_auth.py -v
```

## 🚀 Mejoras para Producción

### 🔐 Seguridad
- [ ] **Base de datos real**: PostgreSQL con tabla de usuarios
- [ ] **Hashing real**: Implementar bcrypt para contraseñas
```python
from passlib.context import CryptContext
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
hashed = pwd_context.hash("mypassword")
```
- [ ] **Variables de entorno**: Usar `.env` para `JWT_SECRET_KEY`
```python
import os
from dotenv import load_dotenv
load_dotenv()
JWT_SECRET_KEY = os.getenv("JWT_SECRET_KEY")
```
- [ ] **HTTPS obligatorio**: Configurar certificados SSL/TLS
- [ ] **Rate limiting**: Limitar intentos de login (e.g., SlowAPI)
- [ ] **Refresh token rotation**: Rotar refresh tokens al renovar
- [ ] **2FA/MFA**: Autenticación de dos factores

### 🗄️ Persistencia
- [ ] **Blacklist en Redis**: Más eficiente que memoria
```python
import redis
r = redis.Redis(host='localhost', port=6379, db=0)
r.setex(f"blacklist:{token}", 1800, "true")  # 30 min TTL
```
- [ ] **Refresh tokens en DB**: Tabla para tracking y revocación
- [ ] **Logging a archivo**: Rotación con `logging.handlers.RotatingFileHandler`

### 📈 Observabilidad
- [ ] **Métricas de autenticación**: Prometheus + Grafana
- [ ] **Alertas de seguridad**: Notificar intentos de fuerza bruta
- [ ] **Auditoría completa**: Registrar todos los cambios con usuario y timestamp

### 🎯 Funcionalidades Adicionales
- [ ] **Registro de usuarios**: Endpoint `POST /api/auth/register`
- [ ] **Recuperación de contraseña**: Email con token temporal
- [ ] **Gestión de permisos**: Tabla de permisos granulares
- [ ] **Sesiones múltiples**: Soporte para login desde múltiples dispositivos
- [ ] **API Keys**: Autenticación alternativa para integraciones

## 🐛 Debugging y Troubleshooting

### Token expirado
**Error**: `{"detail": "Token has expired"}`  
**Solución**: Renovar con refresh token vía `/api/auth/refresh`

### Token inválido
**Error**: `{"detail": "Could not validate credentials"}`  
**Causas posibles**:
- Token manipulado
- Secret key incorrecta
- Token en blacklist
**Solución**: Verificar logs del servidor, hacer login nuevamente

### Rol insuficiente
**Error**: `{"detail": "Rol no autorizado..."}`  
**Solución**: Verificar que el usuario tenga el rol correcto:
```bash
curl -X GET http://localhost:8000/api/auth/me \
  -H "Authorization: Bearer TOKEN"
```

### Sin token
**Error**: `{"detail": "Not authenticated"}`  
**Solución**: Incluir header `Authorization: Bearer {token}` en la petición

## 📖 Referencias

- [JWT.io](https://jwt.io/) - Debugger de JWT online
- [RFC 7519 - JWT Standard](https://datatracker.ietf.org/doc/html/rfc7519)
- [OAuth 2.0](https://oauth.net/2/)
- [FastAPI Security](https://fastapi.tiangolo.com/tutorial/security/)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

## 🎓 Notas de Aprendizaje

### Lo que aprendimos
1. **Tokens > Sesiones**: JWT permite arquitecturas stateless escalables
2. **Roles y permisos**: RBAC simplifica gestión de accesos
3. **Dependency Injection**: FastAPI facilita middleware de autorización
4. **Token rotation**: Balance entre seguridad y UX
5. **Blacklisting**: Importante para logout y revocación

### Diferencias con semanas anteriores
- **Semana 1-2**: API pública sin restricciones
- **Semana 3-7**: Autenticación básica (CORS, observabilidad)
- **Semana 8**: Control total de acceso con JWT + RBAC

### Próximos pasos
- **Semana 9**: Integración con base de datos real (PostgreSQL)
- **Semana 10**: Deploy en producción con Docker + CI/CD
- **Semana 11**: Testing completo y documentación avanzada

---

**Proyecto**: EcoMarket API - Semana 8  
**Autor**: [Tu Nombre]  
**Fecha**: Diciembre 2024  
**Versión**: 1.0.0
