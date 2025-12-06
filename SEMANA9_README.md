# 📘 Semana 9: HTTPS/TLS y Gestión Segura de Secrets

## 🎯 Objetivos de la Semana

- ✅ Implementar comunicación segura mediante HTTPS con certificados SSL/TLS
- ✅ Gestionar secrets de forma segura usando pydantic-settings y variables de entorno
- ✅ Configurar múltiples entornos (development, staging, production)
- ✅ Generar certificados SSL autofirmados para desarrollo local
- ✅ Crear endpoint de monitoreo del estado de seguridad
- ✅ Validar configuración de secrets al inicio de la aplicación

## 📁 Archivos Principales

| Archivo | Descripción | Líneas |
|---------|-------------|---------|
| `config.py` | Gestión centralizada de configuración con Pydantic | ~190 |
| `generar_certificados.py` | Script para generar certificados SSL/TLS | ~220 |
| `.env` | Variables de entorno (secrets reales, NO versionar) | ~40 |
| `.env.example` | Template de variables de entorno | ~50 |
| `certs/cert.pem` | Certificado público X.509 (generado) | - |
| `certs/key.pem` | Clave privada RSA 4096 (generado) | - |
| `main.py` (actualizado) | Soporte HTTPS + endpoint `/api/security-status` | +100 |

## 🔐 Estructura de Certificados SSL/TLS

### Certificado Generado

```
Algoritmo: RSA 4096 bits
Hash: SHA-256
Validez: 365 días desde generación
Emisor: EcoMarket Development
Sujeto: localhost
SANs:
  - localhost
  - 127.0.0.1
  - ecomarket.local
  - *.ecomarket.local
```

### Archivos del Certificado

```
certs/
├── cert.pem    # Certificado público X.509
└── key.pem     # Clave privada RSA (NO COMPARTIR)
```

## ⚙️ Configuración con Pydantic Settings

### Modelo de Configuración

```python
from pydantic_settings import BaseSettings
from functools import lru_cache

class Settings(BaseSettings):
    # JWT Configuration
    jwt_secret: str
    jwt_refresh_secret: str
    jwt_algorithm: str = "HS256"
    jwt_expire_minutes: int = 30
    jwt_refresh_expire_days: int = 7
    
    # Application
    app_name: str = "EcoMarket API"
    environment: Literal["development", "staging", "production"] = "development"
    debug: bool = True
    
    # Server
    host: str = "0.0.0.0"
    port: int = 8443
    
    # SSL/TLS
    ssl_keyfile: str = "./certs/key.pem"
    ssl_certfile: str = "./certs/cert.pem"
    
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=False
    )
    
    def _validate_secrets(self):
        """Validaciones de seguridad"""
        if len(self.jwt_secret) < 32:
            raise ValueError("JWT_SECRET debe tener al menos 32 caracteres")
        
        if self.jwt_secret == self.jwt_refresh_secret:
            raise ValueError("Los secrets deben ser diferentes")

@lru_cache()
def get_settings() -> Settings:
    """Singleton para obtener configuración"""
    return Settings()
```

### Uso en la Aplicación

```python
from config import get_settings

settings = get_settings()

# Acceder a configuración
print(settings.jwt_secret)  # Lee desde .env
print(settings.environment)  # "development"
print(settings.is_production)  # False
```

## 📋 Variables de Entorno

### Archivo .env (Ejemplo)

```bash
# JWT Secrets - Generados con: openssl rand -hex 32
JWT_SECRET=c94abda04692ad628a8a4eb5d92d55cafadd5ff88370e8058c19a2fdb65f59e3
JWT_REFRESH_SECRET=bddde1c4c1dee6550c73286ea1ebb22f581d4bdb0e24f62c2faddf79f92e3383
JWT_ALGORITHM=HS256
JWT_EXPIRE_MINUTES=30
JWT_REFRESH_EXPIRE_DAYS=7

# Application
APP_NAME=EcoMarket API
ENVIRONMENT=development
DEBUG=true

# Server
HOST=0.0.0.0
PORT=8443
HTTP_PORT=8000

# SSL/TLS
SSL_KEYFILE=./certs/key.pem
SSL_CERTFILE=./certs/cert.pem

# CORS (separados por comas)
CORS_ORIGINS=http://localhost:3000,https://localhost:8443
```

### Generar Secrets

```bash
# Opción 1: OpenSSL
openssl rand -hex 32

# Opción 2: Script Python
python config.py

# Opción 3: PowerShell
[Convert]::ToBase64String((1..32 | ForEach-Object { Get-Random -Minimum 0 -Maximum 256 }))
```

## 🚀 Cómo Ejecutar

### 1. Instalar Dependencias

```bash
pip install pydantic-settings cryptography
```

### 2. Configurar Variables de Entorno

```bash
# Copiar plantilla
cp .env.example .env

# Generar secrets
python config.py

# Editar .env con los secrets generados
notepad .env  # Windows
nano .env     # Linux/Mac
```

### 3. Generar Certificados SSL

```bash
# Ejecutar script de generación
python generar_certificados.py

# Verificar certificados creados
ls certs/
# Debe mostrar: cert.pem, key.pem
```

### 4. Iniciar Servidor con HTTPS

```bash
# El servidor detecta automáticamente los certificados
python main.py
```

Salida esperada:
```
======================================================================
🔒 Iniciando EcoMarket API con HTTPS (TLS/SSL)
======================================================================
📍 URL: https://localhost:8443
📄 Documentación: https://localhost:8443/docs
🔐 Certificado: ./certs/cert.pem
🔑 Clave privada: ./certs/key.pem
🌍 Entorno: development
🐛 Debug: True
⚠️  Advertencia: Certificado autofirmado (solo desarrollo)
   Los navegadores mostrarán advertencia - es normal
   Click en 'Avanzado' → 'Continuar de todas formas'
======================================================================
INFO:     Uvicorn running on https://0.0.0.0:8443 (Press CTRL+C to quit)
```

### 5. Acceder a la API

```bash
# Con curl (ignorar advertencia de certificado en desarrollo)
curl -k https://localhost:8443/

# Navegador
# https://localhost:8443
# https://localhost:8443/docs
```

**Nota**: En el navegador, haz clic en "Avanzado" → "Continuar de todas formas" para aceptar el certificado autofirmado.

## 🔍 Endpoint de Estado de Seguridad

### GET /api/security-status

Endpoint que retorna información completa sobre el estado de seguridad de la aplicación.

**Request:**
```bash
curl -k https://localhost:8443/api/security-status
```

**Response:**
```json
{
  "https_enabled": true,
  "jwt_configured": true,
  "environment": "development",
  "debug_mode": true,
  "cors_configured": true,
  "certificate": {
    "exists": true,
    "algorithm": "RSA",
    "key_size": 4096,
    "issuer": "CN=localhost,O=EcoMarket,L=Ciudad de Mexico,ST=CDMX,C=MX",
    "subject": "CN=localhost,O=EcoMarket,L=Ciudad de Mexico,ST=CDMX,C=MX",
    "valid_from": "2025-12-06T08:37:33+00:00",
    "valid_until": "2026-12-06T08:37:33+00:00",
    "days_until_expiry": 365,
    "is_expired": false,
    "needs_renewal": false
  },
  "jwt": {
    "algorithm": "HS256",
    "access_token_expiry_minutes": 30,
    "refresh_token_expiry_days": 7,
    "secrets_configured": true
  },
  "recommendations": [
    "💡 Usa certificados de CA confiable en producción (Let's Encrypt)"
  ]
}
```

## 🎨 Características Implementadas

### ✅ HTTPS/TLS
- **Certificados SSL autofirmados**: RSA 4096 bits, SHA-256
- **Generación automática**: Script integrado con validación
- **Subject Alternative Names (SANs)**: Múltiples dominios soportados
- **Inicio automático con SSL**: Uvicorn configurado con certificados

### ✅ Gestión de Secrets
- **Pydantic Settings**: Validación de tipos y valores
- **Variables de entorno**: Separación de secrets del código
- **Validaciones automáticas**: Longitud mínima, secrets únicos
- **Singleton pattern**: Una sola instancia de configuración
- **Plantilla `.env.example`**: Documentación de variables requeridas

### ✅ Configuración por Entornos
- **Múltiples entornos**: development, staging, production
- **Validaciones específicas**: Debug desactivado en producción
- **Properties auxiliares**: `is_production`, `is_development`, `is_staging`

### ✅ Monitoreo de Seguridad
- **Endpoint `/api/security-status`**: Estado completo de seguridad
- **Información de certificados**: Validez, expiración, algoritmo
- **Recomendaciones automáticas**: Basadas en configuración actual
- **Logging de chequeos**: Auditoría de accesos al estado

## 📚 Conceptos Clave

### ¿Qué es HTTPS?
**HTTPS** (Hypertext Transfer Protocol Secure) es HTTP sobre TLS/SSL, proporcionando:
- **Encriptación**: Los datos se transmiten cifrados
- **Integridad**: Detecta manipulación de datos
- **Autenticación**: Verifica la identidad del servidor

### ¿Qué es un Certificado SSL/TLS?
Un certificado digital que:
- Contiene la **clave pública** del servidor
- Está **firmado digitalmente** por una CA (Certificate Authority)
- Prueba la **identidad del servidor**
- Permite establecer **conexiones encriptadas**

### Certificados Autofirmados vs CA
| Característica | Autofirmado | CA Confiable |
|----------------|-------------|--------------|
| **Costo** | Gratis | Gratis (Let's Encrypt) / Pago |
| **Configuración** | Inmediata | Requiere validación de dominio |
| **Advertencias** | Sí (navegadores) | No |
| **Uso** | Desarrollo/testing | Producción |
| **Confianza** | Manual | Automática |

### Pydantic Settings
Framework para gestión de configuración que:
- Lee de **múltiples fuentes**: .env, variables de sistema, kwargs
- **Valida tipos**: Automáticamente convierte y valida
- **Documentación integrada**: Docstrings y type hints
- **Prioridad clara**: Sistema > .env > defaults

### Variables de Entorno
Valores configurables fuera del código:
- **Secrets**: Contraseñas, tokens, API keys
- **Configuración**: URLs, puertos, flags
- **Beneficios**: 
  - No se versionan en Git
  - Diferentes por entorno
  - Fácil rotación de secrets

## 🔧 Generación de Certificados en Detalle

### Script generar_certificados.py

El script realiza:

1. **Genera clave privada RSA**
   ```python
   private_key = rsa.generate_private_key(
       public_exponent=65537,
       key_size=4096
   )
   ```

2. **Crea certificado X.509**
   ```python
   cert = x509.CertificateBuilder().subject_name(
       subject
   ).issuer_name(
       issuer
   ).public_key(
       private_key.public_key()
   ).serial_number(
       x509.random_serial_number()
   ).not_valid_before(
       datetime.utcnow()
   ).not_valid_after(
       datetime.utcnow() + timedelta(days=365)
   ).sign(private_key, hashes.SHA256())
   ```

3. **Agrega extensiones**
   - **Subject Alternative Names**: localhost, 127.0.0.1, ecomarket.local
   - **Key Usage**: digital_signature, key_encipherment
   - **Extended Key Usage**: SERVER_AUTH, CLIENT_AUTH

4. **Guarda archivos PEM**
   - `certs/key.pem`: Clave privada (sin encriptar para desarrollo)
   - `certs/cert.pem`: Certificado público

### Verificación de Certificados

```bash
# Ver información del certificado
openssl x509 -in certs/cert.pem -text -noout

# Verificar validez
openssl x509 -in certs/cert.pem -noout -dates

# Verificar SANs
openssl x509 -in certs/cert.pem -noout -ext subjectAltName

# Verificar par clave-certificado
openssl x509 -noout -modulus -in certs/cert.pem | openssl md5
openssl rsa -noout -modulus -in certs/key.pem | openssl md5
# Los hashes deben coincidir
```

## 🧪 Testing

### Test de HTTPS

```python
import requests

# Test conexión HTTPS (verificar=False para desarrollo)
response = requests.get('https://localhost:8443/', verify=False)
print(f"Status: {response.status_code}")
print(f"HTTPS: {response.url.startswith('https://')}")
```

### Test de Configuración

```python
from config import get_settings

def test_settings_validation():
    settings = get_settings()
    
    # Validar secrets configurados
    assert len(settings.jwt_secret) >= 32
    assert len(settings.jwt_refresh_secret) >= 32
    assert settings.jwt_secret != settings.jwt_refresh_secret
    
    # Validar entorno
    assert settings.environment in ["development", "staging", "production"]
    
    print("✅ Todas las validaciones pasaron")

test_settings_validation()
```

### Test del Endpoint de Seguridad

```python
import requests

response = requests.get('https://localhost:8443/api/security-status', verify=False)
data = response.json()

assert data['https_enabled'] == True
assert data['jwt_configured'] == True
assert data['certificate']['exists'] == True
assert data['certificate']['key_size'] == 4096

print("✅ Endpoint de seguridad funcionando correctamente")
```

## 🚀 Mejoras para Producción

### 🔐 Certificados
- [ ] **Let's Encrypt**: Certificados gratis de CA confiable
```bash
sudo certbot certonly --standalone -d yourdomain.com
```
- [ ] **Renovación automática**: Cron job para renovar antes de expiración
```bash
# Cada día a las 2 AM
0 2 * * * certbot renew --quiet
```
- [ ] **Monitoring de expiración**: Alertas 30 días antes
- [ ] **Certificados wildcard**: Para subdominios (`*.ecomarket.com`)

### 🔑 Secrets Management
- [ ] **Secrets Manager**: AWS Secrets Manager, Azure Key Vault, HashiCorp Vault
```python
import boto3

client = boto3.client('secretsmanager')
secret = client.get_secret_value(SecretId='ecomarket/jwt-secret')
```
- [ ] **Rotación automática**: Cambiar secrets periódicamente
- [ ] **Encriptación en reposo**: Encriptar .env si se almacena
- [ ] **Principio de menor privilegio**: Solo acceso necesario

### 🛡️ Seguridad Adicional
- [ ] **HSTS Header**: Forzar HTTPS en navegadores
```python
from fastapi.middleware.trustedhost import TrustedHostMiddleware

app.add_middleware(
    TrustedHostMiddleware,
    allowed_hosts=["ecomarket.com", "*.ecomarket.com"]
)

@app.middleware("http")
async def add_security_headers(request, call_next):
    response = await call_next(request)
    response.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
    return response
```
- [ ] **Certificate Pinning**: En aplicaciones móviles
- [ ] **TLS 1.3**: Versión más reciente y segura
- [ ] **Cipher Suites**: Configurar solo algoritmos seguros

### 📊 Observabilidad
- [ ] **Métricas de SSL**: Conexiones, handshakes, errores
- [ ] **Alertas de expiración**: Notificar administradores
- [ ] **Auditoría de accesos**: Log de cambios en secrets
- [ ] **Dashboard de seguridad**: Visualización en tiempo real

## 🐛 Troubleshooting

### Error: "Certificate verify failed"

**Causa**: Certificado autofirmado no confiable

**Solución**:
```python
# Opción 1: Deshabilitar verificación (solo desarrollo)
import requests
requests.get('https://localhost:8443', verify=False)

# Opción 2: Curl con -k
curl -k https://localhost:8443

# Opción 3: Agregar certificado a trusted store (Windows)
certutil -addstore -f "ROOT" certs\cert.pem
```

### Error: "JWT_SECRET muy corto"

**Causa**: Secret con menos de 32 caracteres

**Solución**:
```bash
# Generar secret válido
python config.py

# O con OpenSSL
openssl rand -hex 32
```

### Error: "Port 8443 already in use"

**Causa**: Otra aplicación usa el puerto

**Solución**:
```bash
# Windows
netstat -ano | findstr :8443
taskkill /PID <PID> /F

# Linux/Mac
lsof -ti:8443 | xargs kill -9

# O cambiar puerto en .env
PORT=8444
```

### Certificado Expirado

**Causa**: Pasaron más de 365 días

**Solución**:
```bash
# Eliminar certificados antiguos
rm certs/*.pem

# Regenerar
python generar_certificados.py
```

### Navegador Muestra "No Seguro"

**Normal en desarrollo** con certificados autofirmados

**Para desarrollo**:
1. Click en "Avanzado"
2. Click en "Continuar de todas formas"
3. El sitio funcionará normalmente

**Para producción**: Usar Let's Encrypt

## 📖 Referencias

- [RFC 5280 - X.509 Certificates](https://datatracker.ietf.org/doc/html/rfc5280)
- [RFC 8446 - TLS 1.3](https://datatracker.ietf.org/doc/html/rfc8446)
- [Pydantic Settings Documentation](https://docs.pydantic.dev/latest/concepts/pydantic_settings/)
- [Let's Encrypt](https://letsencrypt.org/)
- [OWASP Transport Layer Protection](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Protection_Cheat_Sheet.html)
- [FastAPI Security](https://fastapi.tiangolo.com/tutorial/security/)
- [Cryptography Package](https://cryptography.io/)

## 🎓 Notas de Aprendizaje

### Lo que aprendimos
1. **HTTPS es esencial**: Incluso en desarrollo, simular producción
2. **Secrets fuera del código**: NUNCA versionar credenciales
3. **Validación temprana**: Detectar errores al inicio
4. **Automatización**: Scripts para tareas repetitivas (certificados, secrets)
5. **Observabilidad**: Monitorear estado de seguridad

### Diferencias con semanas anteriores
- **Semana 1-7**: HTTP sin encriptación
- **Semana 8**: JWT pero transmitido por HTTP inseguro
- **Semana 9**: **HTTPS + gestión segura de secrets**

### Buenas prácticas aplicadas
- ✅ Separación de configuración y código
- ✅ Validaciones automáticas de secrets
- ✅ Certificados con SANs para flexibilidad
- ✅ Singleton para evitar lecturas repetidas
- ✅ Template `.env.example` para documentación
- ✅ Endpoint de monitoreo de seguridad

### Próximos pasos
- **Semana 10**: Base de datos con PostgreSQL/MongoDB
- **Semana 11**: Deploy con Docker + CI/CD
- **Semana 12**: Monitoring y alertas avanzadas

---

**Proyecto**: EcoMarket API - Semana 9  
**Autor**: [Tu Nombre]  
**Fecha**: Diciembre 2024  
**Versión**: 1.0.0
