# Arquitectura API y Sistema de Autenticación - ArabicaGC

## 📋 Resumen Ejecutivo

Este documento describe la arquitectura completa del sistema de autenticación JWT optimizado y la estructura de endpoints de la API REST implementada en el proyecto ArabicaGC. Incluye las estrategias de seguridad, patrones de diseño y decisiones técnicas adoptadas.

---

## 🔐 Estrategia de Autenticación

### Sistema JWT Optimizado con Renovación Automática

**Filosofía**: Máxima seguridad con mínimas consultas a base de datos y renovación automática de tokens.

#### Estructura del Token JWT

```typescript
interface JWTPayload {
  sub: string; // User ID (extraído automáticamente)
  tipoUser: "COMPRADOR" | "PRODUCTOR" | "LABORATORIO" | "ADMIN";
  verificado: boolean; // Estado de verificación del usuario
  iat: number; // Timestamp de emisión
  exp: number; // Timestamp de expiración (7 días)
}
```

#### AuthResult Unificado

```typescript
interface AuthResult {
  success: boolean;
  error?: string;
  status?: number;
  userId?: string; // 🆕 ID extraído del JWT
  refreshedToken?: string; // 🆕 Token renovado automáticamente
}
```

### 🔒 Funciones JWT Centralizadas

Para garantizar la seguridad y mantenibilidad, toda la generación de JWT se maneja a través de funciones centralizadas en `apps/api/src/lib/auth-helper.ts`:

#### Funciones Disponibles

```typescript
// Función principal para generar JWT desde datos básicos
export function generateUserToken(userData: {
  id: string;
  tipoUser: "COMPRADOR" | "PRODUCTOR" | "LABORATORIO" | "ADMIN";
  verificado: boolean;
  perfilId?: string;
  perfilCompleto: boolean;
}): string;

// Genera JWT desde objeto User completo de Prisma
export function generateTokenFromUser(user: {
  id: string;
  tipoUser: "COMPRADOR" | "PRODUCTOR" | "LABORATORIO" | "ADMIN";
  verificado: boolean;
  perfilCompleto: boolean;
  perfilProductor?: {id: string} | null;
  perfilComprador?: {id: string} | null;
  perfilLaboratorio?: {id: string} | null;
}): string;

// Renueva tokens automáticamente (uso interno)
function generateRefreshedToken(payload: JWTPayload): string;
```

#### Uso en Endpoints

```typescript
// En login/google - user completo desde Prisma
import {generateTokenFromUser} from "@lib/auth-helper";
const token = generateTokenFromUser(user);

// En registro/perfiles - datos específicos
import {generateUserToken} from "@lib/auth-helper";
const token = generateUserToken({
  id: user.id,
  tipoUser: user.tipoUser,
  verificado: user.verificado,
  perfilId: perfil?.id,
  perfilCompleto: true,
});
```

#### Ventajas del Sistema Centralizado

- **🔒 Seguridad**: Secreto JWT nunca expuesto al frontend
- **🛠️ Mantenibilidad**: Un solo lugar para cambios en JWT
- **✅ Consistencia**: Mismo formato en todos los endpoints
- **🚀 Performance**: Eliminación de código duplicado
- **🎯 Developer Experience**: Funciones tipadas y reutilizables

### Funciones de Autenticación Core

#### 1. `requireRole(request, role)`

**Propósito**: Validar rol específico + renovar token automáticamente
**Retorna**: `{success, userId, refreshedToken}` o error
**Uso**: Endpoints que requieren rol específico (ej: solo productores)

#### 2. `requireAuthenticated(request)`

**Propósito**: Validar autenticación + renovar token automáticamente  
**Retorna**: `{success, userId, refreshedToken}` o error
**Uso**: Endpoints que requieren estar logueado (cualquier rol)

#### 3. `validateTokenJWT(request)`

**Propósito**: Validación pura sin renovación (solo lectura)
**Retorna**: `JWTPayload` o `null`
**Uso**: Validaciones internas sin necesidad de respuesta

---

## 🛣️ Estructura de Endpoints

### `/api/auth/*` - Autenticación

#### POST `/api/auth/login`

**Propósito**: Login con credenciales (email + password)

```typescript
// Request example
{
  "email": "usuario@email.com",
  "password": "contraseña"
}

// Response Success
{
  "success": true,
  "token": "jwt_token_string",
  "dataUser": {
    "id": "user_id",
    "email": "email",
    "nombre": "nombre",
    "apellido": "apellido",
    "tipoUser": "PRODUCTOR|COMPRADOR|LABORATORIO|ADMIN",
    "verificado": boolean,
    "perfilCompleto": boolean,
    "perfil": ProducerProfile | BuyerProfile | LaboratoryProfile | null
  }
}
```

#### POST `/api/auth/register`

**Propósito**: Registro de nuevos usuarios

```typescript
// Request example
{
  "email": "nuevo@email.com",
  "password": "contraseña",
  "tipoUser": "PRODUCTOR|COMPRADOR",
  "nombre": "nombre",
  "apellido": "apellido",
  "tipoLogin": ["credentials"]
}

// Response Success
{
  "success": true,
  "token": "jwt_token_string",
  "user": {
    "id": "user_id",
    "email": "nuevo@email.com",
    "name": null,
    "nombre": "nombre",
    "apellido": "apellido",
    "tipoUser": "PRODUCTOR|COMPRADOR",
    "verificado": false,     // false para credentials, true para Google
    "perfilCompleto": false, // Siempre false en registro
    "perfilBase": false,
    "tipoLogin": ["credentials"],
    "picture": null,
    "perfil": null          // Sin perfil aún
  }
}
```

#### POST `/api/auth/jwt-validate`

**Propósito**: Validar token JWT simple (usado como middleware en frontend)
**Optimización**: Sin consultas a base de datos, solo validación criptográfica

```typescript
// Headers Required
Authorization: Bearer jwt_token

// Response Success
{
  "valid": true,
  "payload": {
    "userId": "user_id",
    "tipoUser": "PRODUCTOR|COMPRADOR|LABORATORIO|ADMIN",
    "verificado": boolean,
    "issuedAt": 1751060954,
    "expiresAt": 1751665754
  }
}

// Response Error
{
  "valid": false,
  "error": "INVALID_TOKEN|MISSING_TOKEN",
  "message": "Token inválido o expirado"
}
```

### `/api/perfiles/productores` - Perfiles de Productores

#### POST `/api/perfiles/productores`

**Propósito**: Crear perfil de productor (solo usuarios PRODUCTOR sin perfil)

**Autenticación**: `requireRole(request, "PRODUCTOR")`
**Seguridad**: userId extraído del JWT (no del request body)

```typescript
// Headers Required
Authorization: Bearer jwt_token

// Request Body example
{
  "nombre": "Nombre de la finca/cooperativa",
  "origen": "PERU",
  "ruc": "20123456789",
  "razonSocial": "Razón social completa",
  "correo": "contacto@finca.com",
  "tipoProductor": "INDIVIDUAL|COOPERATIVA|EMPRESA",
  "descripcion": "Descripción del productor",
  "address": {
    "direccion": "Dirección completa",
    "departamento": "Departamento",
    "provincia": "Provincia",
    "distrito": "Distrito",
    "codigoPostal": "12345"
  },
  "phoneNumber": {
    "numero": "987654321",
    "codigoArea": "+51"
  }
}

// Response Success
{
  "success": true,
  "perfil": {
    "id": "perfil_id",
    "userId": "user_id",
    "nombre": "...",
    "address": { /* datos de dirección */ },
    "phoneNumber": { /* datos de teléfono */ }
    // Nota: Campos de auditoría filtrados automáticamente
  },
  "refreshedToken": "nuevo_jwt_token" // 🆕 Token renovado automáticamente
}
```

#### GET `/api/perfiles/productores`

**Propósito**: Listar perfiles públicos de productores (con paginación)

```typescript
// Query Parameters
?page=1&limit=10&search=termino_busqueda

// Response
{
  "perfiles": ProducerProfile[],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 50,
    "pages": 5
  }
}
```

### `/api/lotes` - Gestión de Lotes

#### POST `/api/lotes`

**Propósito**: Crear nuevo lote (solo productores con perfil completo)

**Autenticación**: `requireRole(request, "PRODUCTOR")`
**Validación**:

- Schema Zod con todos los enums del negocio
- Usuario debe tener `perfilCompleto: true`
- Debe existir `ProducerProfile` asociado

```typescript
// Headers Required
Authorization: Bearer jwt_token

// Request Body (Schema Zod validado) example
{
  "nombre": "Nombre del lote",
  "variedad": ["GEISHA", "TYPICA"], // Array de variedades
  "proceso": "LAVADO|NATURAL|HONEY|...",
  "perfil": "FLORAL|FRUTAL|CITRICO|...",
  "cantidadLote": "LOTE|MICRO_LOTE|NANO_LOTE",
  "precio": 25.50,
  "descripcion": "Descripción del lote"
}

// Response Success
{
  "success": true,
  "lote": {
    "id": "lote_id",
    "status": "EN_EDICION", // Estado inicial
    "producerProfile": { /* datos del productor */ }
  },
  "refreshedToken": "nuevo_jwt_token" // 🆕 Token renovado
}

// Response Error - Perfil Incompleto
{
  "error": "Debes completar tu perfil de productor antes de crear lotes"
}
```

#### GET `/api/lotes`

**Propósito**: Listar lotes (público, con filtros y paginación)

```typescript
// Query Parameters
?status=AVAILABLE&productor=producer_id&page=1&limit=10

// Response
{
  "lotes": Lote[],
  "pagination": { /* info de paginación */ }
}
```

---

## 🗄️ Estrategias de Prisma

### 1. Creación Anidada (Nested Creation)

**Usado en**: Creación de perfiles con Address y PhoneNumber

```typescript
// ✅ ESTRATEGIA ACTUAL: Creación anidada automática
const profile = await prisma.producerProfile.create({
  data: {
    ...profileData,
    address: {create: addressData}, // Prisma maneja FK automáticamente
    phoneNumber: {create: phoneData}, // Prisma maneja FK automáticamente
  },
});

// ❌ EVITADO: Transacciones manuales con FKs
```

**Beneficios**:

- Prisma maneja automáticamente las foreign keys
- Operación atómica sin transacciones manuales
- Código más limpio y mantenible

### 2. Filtrado de Campos de Auditoría

**Implementado en**: Todas las respuestas públicas

```typescript
const cleanAuditFields = (data: Record<string, unknown> | null) => {
  if (!data) return null;
  const {createdAt, updatedAt, createdBy, updatedBy, ...cleanData} = data;
  return cleanData;
};
```

**Aplicado a**: Respuestas de perfiles, lotes, relaciones anidadas

### 3. Inclusión Selectiva con `_count`

**Usado en**: Listados que requieren estadísticas

```typescript
include: {
  _count: {
    select: {
      lote: true,        // Cantidad de lotes del productor
      loteLike: true,    // Cantidad de likes del lote
      loteReviews: true  // Cantidad de reviews del lote
    }
  }
}
```

### 4. Optimización de Consultas

**Patrón implementado**: Promise.all para consultas paralelas

```typescript
const [items, total] = await Promise.all([
  prisma.model.findMany(queryOptions),
  prisma.model.count(whereConditions),
]);
```

---

## 🔒 Patrones de Seguridad

### 1. Extracción Segura del UserID

```typescript
// ✅ SEGURO: ID extraído del JWT validado
const authResult = requireRole(request, "PRODUCTOR");
const userId = authResult.userId!; // No manipulable por el cliente

// ❌ INSEGURO: ID desde request body (evitado)
const {userId} = await request.json(); // Cliente podría mentir
```

### 2. Validación de Ownership

```typescript
// Verificar que el usuario es dueño del recurso
const existingProfile = await prisma.producerProfile.findUnique({
  where: {userId}, // userId del JWT, no del request
});
```

### 3. Headers de Autenticación RFC 6750

```typescript
// Convención estándar implementada
Authorization: Bearer<jwt_token>;

// Validación en backend
const authHeader = request.headers.get("authorization");
if (!authHeader || !authHeader.startsWith("Bearer ")) {
  return null;
}
```

---

## 📊 Esquemas de Validación Zod

### Perfil de Productor

```typescript
const producerProfileSchema = z.object({
  nombre: z.string().min(1),
  origen: z.enum(["PERU"]),
  ruc: z.string().min(11).max(11),
  tipoProductor: z.enum(["INDIVIDUAL", "COOPERATIVA", "EMPRESA"]),
  address: z.object({
    direccion: z.string().min(1),
    departamento: z.string().min(1),
    provincia: z.string().min(1),
    distrito: z.string().min(1),
    codigoPostal: z.string().min(1),
  }),
  phoneNumber: z.object({
    numero: z.string().min(1),
    codigoArea: z.string(),
  }),
});
```

### Lote de Café

```typescript
const createLoteSchema = z.object({
  variedad: z.array(
    z.enum(["GEISHA", "TYPICA", "BOURBON", "CATURRA", "CATUAI" /* ... */])
  ),
  proceso: z.enum(["LAVADO", "NATURAL", "HONEY", "ANAEROBICO" /* ... */]),
  perfil: z.enum(["FLORAL", "FRUTAL", "CITRICO", "CHOCOLATE" /* ... */]),
  cantidadLote: z.enum(["LOTE", "MICRO_LOTE", "NANO_LOTE"]),
  precio: z.number().min(0),
});
```

---

## ⚡ Optimizaciones de Performance

### 1. Validación JWT Sin DB

- **Token validation**: Solo usando `process.env.AUTH_SECRET`
- **Sin consultas**: No se consulta la tabla User en cada request
- **Cache automático**: JWT payload cacheado en memoria durante la request

### 2. Respuestas Optimizadas

- **Campos filtrados**: Sin timestamps ni IDs internos
- **Datos mínimos**: Solo información necesaria para el frontend
- **Estructura plana**: Evita anidamiento innecesario

### 3. Consultas Eficientes

- **Promise.all**: Consultas paralelas para listing + count
- **Select específico**: Solo campos necesarios en includes
- **Paginación**: Implementada en todos los listados

---

## 🚀 Flujo de Desarrollo Recomendado

### Para Nuevos Endpoints:

1. **Definir Schema Zod** para validación de entrada tomando en cuenta schema.prisma
2. **Implementar Autenticación** usando `requireRole()` o `requireAuthenticated()`
3. **Extraer userId** del `authResult.userId!`
4. **Aplicar Lógica de Negocio** con validaciones necesarias
5. **Responder con Token Renovado** en endpoints que modifican datos
6. **Filtrar Campos de Auditoría** en respuestas públicas

### Para Modificar Endpoints Existentes:

1. **Verificar Patrón de Auth** (debe usar nuevas funciones optimizadas)
2. **Validar Respuesta** (debe incluir `refreshedToken` si aplica)
3. **Revisar Seguridad** (userId del JWT, no del request)
4. **Testing** con curl o herramienta similar

### Para Implementar Middleware en Frontend:

1. **Verificar Token al Iniciar**: Usar `/api/auth/jwt-validate` antes de cargar cualquier componente
2. **Gestión de Storage**: Verificar JWT en localStorage/cookies (preferir HttpOnly cookies)
3. **Limpieza Automática**: Si token inválido, limpiar storage y redirigir a login
4. **Renovación Automática**: Actualizar token cuando endpoints lo devuelvan en `refreshedToken`

```typescript
// Ejemplo de middleware en frontend
const validateAuth = async () => {
  const token = localStorage.getItem("token");
  if (!token) return redirectToLogin();

  const response = await fetch("/api/auth/jwt-validate", {
    method: "POST",
    headers: {Authorization: `Bearer ${token}`},
  });

  if (!response.ok) {
    localStorage.removeItem("token");
    return redirectToLogin();
  }

  return true; // Token válido, continuar
};
```

---

## 📝 Notas Importantes

### Variables de Entorno Requeridas

```bash
AUTH_SECRET=your_jwt_secret_key_here
DATABASE_URL=postgresql://...
```

### Dependencias Clave

- `jsonwebtoken`: Manejo de JWT
- `bcryptjs`: Hash de contraseñas
- `zod`: Validación de schemas
- `@prisma/client`: ORM y consultas a BD

### Estados del Sistema

- **Usuario Nuevo**: `perfilCompleto: false`, `perfil: null`
- **Usuario con Perfil**: `perfilCompleto: true`, `perfil: ProfileData`
- **Token Válido**: Automáticamente renovado en cada request autenticado

---

**Fecha de Última Actualización**: 27/06/2025  
**Versión**: 1.0  
**Estado**: Producción Ready ✅

## 🔒 Funciones JWT Centralizadas

Para garantizar la seguridad y mantenibilidad, toda la generación de JWT se maneja a través de funciones centralizadas en `apps/api/src/lib/auth-helper.ts`:

### Funciones Disponibles

```typescript {file="apps/api/src/lib/auth-helper.ts"}
// Función principal para generar JWT desde datos básicos
export function generateUserToken(userData: {
  id: string;
  tipoUser: "COMPRADOR" | "PRODUCTOR" | "LABORATORIO" | "ADMIN";
  verificado: boolean;
  perfilId?: string;
  perfilCompleto: boolean;
}): string;

// Genera JWT desde objeto User completo de Prisma
export function generateTokenFromUser(user: {
  id: string;
  tipoUser: "COMPRADOR" | "PRODUCTOR" | "LABORATORIO" | "ADMIN";
  verificado: boolean;
  perfilCompleto: boolean;
  perfilProductor?: {id: string} | null;
  perfilComprador?: {id: string} | null;
  perfilLaboratorio?: {id: string} | null;
}): string;

// Renueva tokens automáticamente (uso interno)
function generateRefreshedToken(payload: JWTPayload): string;
```

### Uso en Endpoints

```typescript {file="apps/api/src/app/api/auth/login/route.ts"}
import {generateTokenFromUser} from "@lib/auth-helper";

// En login - user completo desde Prisma
const token = generateTokenFromUser(user);
```

```typescript {file="apps/api/src/app/api/auth/register/route.ts"}
import {generateUserToken} from "@lib/auth-helper";

// En registro - datos específicos
const token = generateUserToken({
  id: user.id,
  tipoUser: user.tipoUser,
  verificado: user.verificado,
  perfilId: undefined, // Sin perfil aún
  perfilCompleto: user.perfilCompleto,
});
```

### Ventajas del Sistema Centralizado

- **🔒 Seguridad**: Secreto JWT nunca expuesto al frontend
- **🛠️ Mantenibilidad**: Un solo lugar para cambios en JWT
- **✅ Consistencia**: Mismo formato en todos los endpoints
- **🚀 Performance**: Eliminación de código duplicado
- **🎯 Developer Experience**: Funciones tipadas y reutilizables

### Migración Completada

Todos los endpoints han sido migrados para usar estas funciones:

- ✅ `/api/auth/login` → `generateTokenFromUser()`
- ✅ `/api/auth/register` → `generateUserToken()`
- ✅ `/api/auth/google` → `generateTokenFromUser()`
- ✅ `/api/perfiles/productores` → `generateUserToken()`
