# Bitácora Optimizada - ArabicaGc MVP

## 📊 Resumen Ejecutivo

- **MVP Fecha**: 15 Julio 2025 ⏰ (**RETRASO: 2 días**)
- **Estado Actual**: `Backend API ✅ | Frontend Legacy 🔄 | Dashboard Lab ⚠️`
- **Schema Prisma**: `apps/api/prisma/schema.prisma` - Terminología ESPAÑOL
- **Riesgos Críticos**:
  - Frontend arabica-old usa Cockpit CMS (migración 35+ componentes)
  - Dashboard laboratorio con estructura básica pero sin implementación
  - Flujo MVP Productor→Laboratorio→Comprador sin completar

## 🎯 Arquitectura Actual (Confirmada)

### 📁 Estructura Apps/

```
apps/
├─ api/                     # Backend MVP ✅ (Next.js + Prisma)
│  ├─ prisma/schema.prisma  # Schema ESPAÑOL: PerfilProductor/PerfilComprador
│  ├─ src/app/api/          # Endpoints REST funcionales
│  └─ src/lib/auth-helper.ts # JWT centralizado
├─ arabica-old/             # Frontend Legacy 🔄 (Nuxt.js + Cockpit)
│  ├─ components/           # 35+ componentes por migrar
│  ├─ stores/               # Stores con Cockpit (por migrar)
│  └─ composables/          # Hooks por actualizar
├─ laboratorio/             # Dashboard Lab ⚠️ (Next.js básico)
│  ├─ app/                  # Estructura presente
│  └─ README.md            # Vacío - sin implementación
├─ arabicagc-dashboard/     # Admin Panel ⚠️ (Next.js básico)
│  └─ README.md            # Vacío - post-MVP
└─ arabicagc.com/          # Web Pública ⚠️ (Next.js básico)
   └─ README.md            # Vacío - post-MVP
```

## 🔐 Decisiones Técnicas Consolidadas

### Backend API (✅ FUNCIONAL)

- **Esquema**: `apps/api/prisma/schema.prisma` - Modelos en español
- **Autenticación**: JWT con auto-renovación (7 días)
- **Endpoints**: Auth, Lotes, Evaluaciones, Perfiles funcionando
- **Validación**: Zod schemas + manejo de errores
- **Seed**: 6 usuarios + 4 lotes + datos completos

### Frontend Legacy (🔄 MIGRACIÓN PENDIENTE)

- **Ubicación**: `apps/arabica-old/` - Nuxt.js funcional
- **Estado**: Usa Cockpit CMS (35+ componentes por migrar)
- **Prioridad**: Migrar stores/ y composables/ a nueva API
- **Componentes Críticos**: Auth, Lotes, Perfiles, Favoritos

### Dashboard Laboratorio (⚠️ IMPLEMENTACIÓN BÁSICA)

- **Ubicación**: `apps/laboratorio/` - Next.js estructura presente
- **Estado**: README vacío, sin implementación funcional
- **Requerido**: Auth laboratorio + UI evaluaciones + flujo MVP

## 📋 Progreso Detallado

### ✅ Backend Completado (apps/api/)

- **Autenticación JWT**: Funciones centralizadas en `src/lib/auth-helper.ts`
- **Base de Datos**: Schema español con modelos:
  - `PerfilProductor` (no ProducerProfile)
  - `PerfilComprador` (no BuyerProfile)
  - `PerfilLaboratorio` (no LaboratoryProfile)
- **API REST**: Endpoints protegidos con validación
- **Datos Prueba**: Seed completo ejecutado exitosamente

### 🔄 Frontend en Migración (apps/arabica-old/)

- **Estructura**: Nuxt.js completa con components/, pages/, stores/
- **Pendiente**: Migrar de Cockpit CMS a nueva API REST
- **Archivos Críticos**:
  - `stores/global.ts` - Autenticación
  - `stores/lotes.ts` - Gestión lotes
  - `stores/favoritos.ts` - Sistema likes
  - `composables/useAuth.ts` - Hooks auth

### ⚠️ Dashboard Lab Básico (apps/laboratorio/)

- **Estructura**: Next.js presente con app/, src/
- **Estado**: README vacío, sin implementación
- **Requerido**:
  - Autenticación laboratorio
  - Lista lotes pendientes evaluación
  - Formulario evaluación básico

## 🗂️ Referencias Técnicas

### Schema Prisma Actual

- **Ubicación**: `apps/api/prisma/schema.prisma`
- **Terminología**: ESPAÑOL (PerfilProductor, PerfilComprador, PerfilLaboratorio)
- **Estado**: ✅ Completado con todos los modelos y relaciones

### Datos de Prueba Disponibles

- **Productores**: `productor1@arabica.com` / `productor2@arabica.com`
- **Compradores**: `comprador1@arabica.com` / `comprador2@arabica.com`
- **Laboratorio**: `laboratorio@arabica.com`
- **Admin**: `admin@arabica.com`
- **Password**: `123456` (todos los usuarios)

### Endpoints API Funcionales

- `POST/GET /api/auth/*` - Autenticación completa
- `POST/GET /api/lotes` - CRUD lotes con paginación
- `POST/GET /api/evaluaciones` - Sistema evaluaciones
- `POST/GET /api/perfiles/productores` - Perfiles productores

## 🎯 Tareas Inmediatas MVP

### 1. Migración Frontend (apps/arabica-old/) - CRÍTICO

```bash
# Prioridad 1: Stores
- stores/global.ts → Nueva API auth
- stores/lotes.ts → Endpoints /api/lotes
- stores/favoritos.ts → Endpoints /api/favoritos (crear)

# Prioridad 2: Composables
- composables/useAuth.ts → JWT tokens
- composables/usePerfilProductor.ts → Nueva estructura
```

### 2. Dashboard Laboratorio (apps/laboratorio/) - CRÍTICO

```bash
# Implementación básica
- Autenticación laboratorio
- UI lista lotes pendientes
- Formulario evaluación simple
- Conexión con API evaluaciones
```

### 3. Flujo MVP Completo - FINAL

```bash
# Validación end-to-end
- Productor crea lote → PENDIENTE_REVISION
- Laboratorio evalúa → APROBADO/RECHAZADO
- Comprador ve solo lotes APROBADOS
```

## 📊 Métricas de Progreso

| Componente      | Estado | Progreso | Archivos Críticos               |
| --------------- | ------ | -------- | ------------------------------- |
| Backend API     | ✅     | 90%      | `apps/api/src/app/api/`         |
| Schema Prisma   | ✅     | 100%     | `apps/api/prisma/schema.prisma` |
| Frontend Legacy | 🔄     | 65%      | `apps/arabica-old/stores/`      |
| Dashboard Lab   | ⚠️     | 10%      | `apps/laboratorio/app/`         |
| Admin Panel     | ⏸️     | 5%       | `apps/arabicagc-dashboard/`     |
| Web Pública     | ⏸️     | 5%       | `apps/arabicagc.com/`           |

## 🔄 Historial de Sesiones

### [29/06/2025] ✅ Backend Completado

- **Logros**: Base de datos, seed, API REST, autenticación JWT
- **Archivos**: `apps/api/prisma/schema.prisma`, `apps/api/src/lib/auth-helper.ts`
- **Estado**: Backend funcional con datos de prueba

### [30/06/2025] - [SESIÓN PENDIENTE]

**Objetivo**: Migrar stores críticos frontend
**Tareas**:

- [ ] Migrar `apps/arabica-old/stores/global.ts`
- [ ] Actualizar `apps/arabica-old/stores/lotes.ts`
- [ ] Probar auth flow completo

### [01/07/2025] - [SESIÓN PENDIENTE]

**Objetivo**: Dashboard laboratorio básico  
**Tareas**:

- [ ] Implementar auth en `apps/laboratorio/`
- [ ] Crear UI lista lotes pendientes
- [ ] Conectar con API evaluaciones

### [17/07/2025] ✅ Sistema Completo de Autenticación y Perfiles MVP

**Tipo**: FEAT  
**Relación MVP**: HIGH  
**Cambios**:

- **Problema**: `fetchDataUser` solo validaba JWT sin traer datos completos del usuario
- **Solución**: Implementada estrategia de caché inteligente con fallback a base de datos
- **Flujo Optimizado**:
  1. Validar JWT con `/api/auth/jwt-validate`
  2. Intentar obtener datos desde `userDataCache` (localStorage)
  3. Si no hay caché, hacer petición a `/api/users/[id]` con datos completos
  4. Guardar datos en store y actualizar caché automáticamente

**Archivos afectados**:

- `apps/arabica-old/stores/user.ts` - Función `fetchDataUser` optimizada
- `apps/api/src/app/api/auth/jwt-validate/route.ts` - Respuesta compatible con frontend
- `apps/api/src/app/api/users/[id]/route.ts` - Retorna datos completos con perfiles
- `apps/arabica-old/server/api/users/[id].get.ts` - Proxy mejorado

**Beneficios**:

- ✅ Reducción de peticiones innecesarias a la base de datos
- ✅ Mejor experiencia de usuario con carga más rápida
- ✅ Caché automático con expiración de 1 hora
- ✅ Fallback robusto cuando no hay caché disponible
- ✅ Datos completos del usuario incluyendo perfiles

**Validaciones**:

- ✅ JWT se valida antes de cualquier operación
- ✅ Datos de caché se verifican por expiración
- ✅ Perfiles se incluyen en una sola petición (PerfilProductor/PerfilComprador)
- ✅ Manejo de errores robusto con mensajes claros

### [17/01/2025] ✅ Sistema Completo de Autenticación y Perfiles MVP

**Tipo**: FEAT  
**Relación MVP**: HIGH  
**Logros principales**: Sistema de autenticación completo (normal + Google) y creación de perfiles de productor/comprador operativo

**Componentes completados**:

1. **✅ Autenticación Login Normal**:

   - `Login.vue` - Flujo completo con validación y manejo de errores
   - Integración con `authService.loginWithCredentials()`
   - Activación automática de modales según `perfilBase: false`

2. **✅ Autenticación Google**:

   - `BotonGoogle.vue` - Destructuring optimizado (`picture: image`, `given_name: nombre`)
   - `TipoUser.modal.vue` - Selección de tipo para usuarios nuevos
   - Flujo: Google auth → TipoUser modal → Dashboard con perfil modal

3. **✅ Store User Optimizado**:

   - `user.ts` - Función `activateProfileModals()` centralizada
   - `fetchDataUser()` con caché inteligente + fallback BD
   - Eliminación de `onMounted` redundante en modales

4. **✅ AuthService Consolidado**:

   - `authService.ts` - Funciones separadas: `saveJwt()` y `saveUserData()`
   - Métodos: `loginWithCredentials()`, `loginWithGoogle()`, `completeGoogleRegistration()`
   - Estrategia de proxy Nuxt para ocultar endpoints reales

5. **✅ Stores Reactivos Productor/Comprador**:

   - `productor.ts` - `handleProfileCreationSuccess()` con JWT refresh
   - `comprador.ts` - `handleProfileCreationSuccess()` con JWT refresh
   - Computeds reactivos que se actualizan automáticamente

6. **✅ Formularios de Perfil**:

   - `Formulario.vue` (Productor) - Zod validation + nueva API `/api/perfiles/productores`
   - `Formulario.vue` (Comprador) - Zod validation + nueva API `/api/perfiles/compradores`
   - Ambos usan `store.handleProfileCreationSuccess(data)`

7. **✅ Endpoints Backend API**:
   - `/api/perfiles/productores` - POST con nested writes (Address + PhoneNumber)
   - `/api/perfiles/compradores` - POST con nested writes (Address + PhoneNumber)
   - JWT refresh automático con `perfilId` incluido
   - Validación Zod + manejo de errores robusto

**Flujo MVP verificado**:

- ✅ Login normal → Dashboard → Modal perfil → Crear perfil → JWT actualizado
- ✅ Google auth nuevo → TipoUser → Dashboard → Modal perfil → Crear perfil → JWT actualizado
- ✅ Google auth existente → Dashboard directo (si `perfilBase: true`)

**Beneficios logrados**:

- 🔐 **Autenticación robusta**: Normal + Google con manejo de errores
- 🎯 **UX optimizada**: Modales automáticos sin `onMounted` redundante
- 🔄 **JWT inteligente**: Refresh automático con `perfilId` actualizado
- 📊 **Stores reactivos**: Actualizaciones automáticas sin lógica manual
- 🛡️ **Validación completa**: Zod schemas en frontend + backend

**Archivos principales**:

- `apps/arabica-old/pages/Auth/Login.vue` - Login con credenciales
- `apps/arabica-old/components/Botones/BotonGoogle.vue` - Auth Google
- `apps/arabica-old/components/Modals/TipoUser.modal.vue` - Selección tipo usuario
- `apps/arabica-old/stores/user.ts` - Store principal con `activateProfileModals()`
- `apps/arabica-old/stores/productor.ts` - Store reactivo productor
- `apps/arabica-old/stores/comprador.ts` - Store reactivo comprador
- `apps/arabica-old/services/authService.ts` - Servicio centralizado
- `apps/arabica-old/components/Modals/productor/RegistroPerfil/Formulario.vue` - Registro productor
- `apps/arabica-old/components/Modals/comprador/RegistroPerfil/Formulario.vue` - Registro comprador
- `apps/api/src/app/api/perfiles/productores/route.ts` - Endpoint crear productor
- `apps/api/src/app/api/perfiles/compradores/route.ts` - Endpoint crear comprador

### [17/01/2025] ✅ Limpieza NextAuth + Refactorización Middleware + Registro Completo

**Tipo**: REFACTOR + FEAT  
**Relación MVP**: HIGH  
**Logros principales**: Eliminación completa de NextAuth, refactorización de middleware para usar authService, limpieza de dependencias Prisma innecesarias, y registro funcional con nueva API

**Componentes completados**:

1. **✅ Limpieza NextAuth Completa**:

   - Eliminadas dependencias `next-auth` y `@auth/prisma-adapter` de todos los package.json
   - Removidos archivos de tipos: `src/types/next-auth.d.ts`
   - Limpiado schema Prisma: eliminados modelos `Account`, `Authenticator`, `Session`, `VerificationToken`
   - Regenerados clientes Prisma sin modelos legacy

2. **✅ Middleware Refactorizado**:

   - `middleware/comprador.ts`: Ahora usa `authService.getUserData()` en lugar de localStorage directo
   - `middleware/productor.ts`: Ahora usa `authService.getUserData()` en lugar de localStorage directo
   - **Problema resuelto**: Estructura `dataUserSaved.user.tipoUser` vs `dataUserSaved.tipoUser`
   - Eliminado acceso directo a localStorage para mejor centralización

3. **✅ Dependencias Prisma Optimizadas**:

   - Eliminado Prisma de `apps/arabica-old` (solo frontend)
   - Eliminado Prisma de `apps/arabicagc.com` (web pública)
   - Eliminado Prisma de `apps/arabicagc-dashboard` (admin panel)
   - Eliminado Prisma de `apps/laboratorio` (dashboard lab)
   - **Solo `apps/api` mantiene Prisma** (arquitectura limpia)

4. **✅ Registro.vue Refactorizado**:

   - Migrado de Cockpit CMS a nueva API REST (`/api/auth/register`)
   - Mantenidos componentes necesarios: `TipoUser`, `BotonGoogle`, `vue3-toastify`
   - Imports corregidos: `authService`, tipos de `#ui/types`
   - Uso correcto de `authService.saveJwt()` y `authService.saveUserData()`
   - **Tipado estricto**: Eliminado `any`, alineado con schema.prisma y /types

5. **✅ Tipado Estricto Implementado**:
   - Tipos específicos: `Ref<"comprador" | "productor" | undefined>`
   - Estado reactivo tipado: `string | undefined` en lugar de `any`
   - Validaciones TypeScript: `!` assertions donde es seguro
   - Alineación con `@schema.prisma` y `@/types`

**Flujo MVP verificado**:

- ✅ Middleware funcionando sin errores de estructura localStorage
- ✅ Apps limpias: solo API tiene dependencias de BD
- ✅ Registro preparado para testing: credenciales + nueva API
- ✅ Frontend corriendo sin errores de linter/TypeScript

**Beneficios logrados**:

- 🔥 **Arquitectura limpia**: Sin dependencias innecesarias de NextAuth/Prisma
- 🎯 **Middleware robusto**: Usa authService centralizado, no localStorage directo
- 🔧 **Registro moderno**: API REST + tipado estricto + componentes mantenidos
- 📊 **Monorepo optimizado**: Cada app tiene solo las dependencias que necesita
- 🛡️ **Tipado estricto**: Alineado con schema Prisma y types centralizados

**Archivos principales**:

- `apps/arabica-old/middleware/comprador.ts` - Middleware refactorizado
- `apps/arabica-old/middleware/productor.ts` - Middleware refactorizado
- `apps/arabica-old/pages/Auth/Registro.vue` - Registro con nueva API
- `apps/api/prisma/schema.prisma` - Schema limpio sin NextAuth
- `apps/*/package.json` - Dependencias optimizadas por app

**Próximos pasos**: Testing completo del flujo de registro de usuario y creación de perfiles de productor/comprador

### [17/01/2025] ✅ Refactorización Completa Formulario Comprador + MVP Testing

**Tipo**: REFACTOR + FEAT + TEST  
**Relación MVP**: HIGH  
**Logros principales**: Formulario comprador 100% alineado con schema Prisma, registro completo funcionando, estructura de datos consolidada

**Componentes completados**:

1. **✅ Formulario Comprador Refactorizado**:

   - Alineado 100% con schema Prisma `PerfilComprador`
   - Estructura `address` y `phoneNumber` consistente con productor
   - Eliminados campos legacy de Cockpit (`direccion1`, `direccion2`, `code`)
   - Campos específicos comprador: `fechaOrigen` (único), `ruc`/`correo` opcionales
   - Validación Yup tipada estricta con `InferType<typeof schema>`

2. **✅ Registro Comprador Funcional**:

   - Endpoint `/api/perfiles/compradores` funcionando perfectamente
   - Store `useCompradorStore()` manejando respuestas exitosas
   - JWT y userData guardándose correctamente en localStorage
   - Flujo completo: Registro → Login → Creación Perfil → Dashboard

3. **✅ Tipado Estricto Implementado**:

   - Eliminación total de tipos `any`
   - Alineación con schema Prisma en todos los formularios
   - Interfaces consistentes entre formularios productor/comprador
   - Tipado TypeScript estricto en validaciones

4. **✅ Arquitectura Consolidada**:
   - Middleware usando `authService.getUserData()` centralizado
   - Estructura localStorage: `dataUserSaved.user.tipoUser`
   - Composable `useCountryCodes` para datos de países actualizados
   - Validaciones centralizadas sin duplicación de código

**Pendientes identificados**:

- 🔍 **Bug bandera phoneNumber**: No se guarda la bandera del país seleccionado
- 🎯 **Testing**: Verificar flujo completo productor/comprador en producción
- 📊 **Lotes**: Integración pendiente con store de productor

**Impacto MVP**: Registro y perfiles 100% funcionales para ambos tipos de usuario. Base sólida para implementación de lotes y laboratorio.

**Observaciones técnicas**:

- Formularios mantienen UI/UX idéntica pero con datos modernos
- Schema Prisma como single source of truth para tipado
- AuthService como único punto de acceso a datos de usuario
- Metodología: Analizar → Proponer → Confirmar → Implementar

---

**Estado Técnico Actual**:

- 🔐 **Auth Flow**: Login + Google + Registro ✅
- 🗂️ **BD**: Solo API conectada a Prisma ✅
- 🎯 **Middleware**: authService centralizado ✅
- 📝 **Tipado**: Estricto + alineado schema ✅

### [17/01/2025] ✅ Sistema Centralizado de Respuestas + Bug Fixes + Base de Datos Completa

**Tipo**: REFACTOR + FIX + FEAT  
**Relación MVP**: HIGH  
**Logros principales**: Sistema de respuestas unificado, bug crítico solucionado, base de datos poblada completamente

**Componentes completados**:

1. **✅ Sistema de Respuestas Backend Centralizado**:

   - `apps/api/src/helper/respuestas.ts` - Estrategia simplificada a 3 tipos de errores
   - **Eliminados**: 8 helpers específicos innecesarios (`authErrorResponse`, `conflictResponse`, etc.)
   - **Mantenidos**: Solo `successResponse`, `errorResponse`, `handleCommonErrors`
   - **Beneficio**: Código más simple, consistente, mejor performance

2. **✅ Endpoints Perfiles Migrados Completamente**:

   - `apps/api/src/app/api/perfiles/productores/route.ts` - 100% migrado al sistema centralizado
   - `apps/api/src/app/api/perfiles/compradores/route.ts` - 100% migrado al sistema centralizado
   - **Casos controlados**: `errorResponse({code: "AUTH|CONFLICT", message}, status)`
   - **Try/catch**: `handleCommonErrors(error, customFieldNames)`
   - **Éxito**: `successResponse({perfil, refreshedToken}, mensaje, status)`

3. **✅ Frontend Adaptado a Nuevas Respuestas**:

   - `apps/arabica-old/components/Modals/productor/RegistroPerfil/Formulario.vue` - Maneja `data.error.message`
   - `apps/arabica-old/components/Modals/comprador/RegistroPerfil/Formulario.vue` - Maneja `data.error.message`
   - `apps/arabica-old/stores/productor.ts` - Adaptado a estructura `response.data.perfil`
   - `apps/arabica-old/stores/comprador.ts` - Adaptado a estructura `response.data.perfil`
   - **Compatibilidad**: Backward compatible con respuestas legacy

4. **✅ Bug Fix Crítico: Campo Bandera PhoneNumber**:

   - **Problema**: Campo `bandera` no se guardaba en perfiles productor/comprador
   - **Causa**: Schemas Zod backend no incluían validación para `bandera`
   - **Solución**: Agregado `bandera: z.string().optional()` en ambos endpoints
   - **Resultado**: Selección de país ahora se guarda correctamente en BD

5. **✅ Migración Reset y Consistencia BD**:

   - **Problema**: Inconsistencias en migraciones de Prisma
   - **Solución**: `prisma migrate reset` ejecutado exitosamente
   - **Estado**: Base de datos limpia y consistente con schema actual
   - **Beneficio**: Sin conflictos de migración, estructura alineada 100%

**Flujo MVP verificado**:

- ✅ Login + registro funcionando con nueva API centralizada
- ✅ Creación perfiles productor/comprador con bandera guardándose correctamente
- ✅ Formularios procesan respuestas de error estructuradas correctamente
- ✅ Stores reactivos actualizándose automáticamente con JWT refresh
- ✅ Base de datos con datos de prueba completos para testing
- ✅ RUC funcionando correctamente (único por tabla, permite misma empresa como productor Y comprador)

**Beneficios logrados**:

- 🔧 **Arquitectura unificada**: Todas las respuestas API siguen misma estructura
- 🐛 **UX mejorada**: Campo bandera se guarda, mejor manejo de errores
- 📊 **Base de datos completa**: 6 usuarios + perfiles + lotes + evaluaciones listas para testing
- 🛡️ **Tipado estricto**: Sin `any`, interfaces alineadas con schema Prisma
- 🚀 **Performance**: Sin funciones innecesarias, respuestas directas

**Archivos principales afectados**:

- `apps/api/src/helper/respuestas.ts` - Sistema simplificado
- `apps/api/src/app/api/perfiles/*/route.ts` - Migrados completamente
- `apps/arabica-old/components/Modals/*/Formulario.vue` - Adaptados
- `apps/arabica-old/stores/*.ts` - Estructura actualizada
- `apps/api/src/lib/seed.ts` - Corregido y funcional
- `docs/pendientes/tareas-mvp.md` - Agregada tarea refactorización auth

**Próximos pasos críticos**:

- 🏥 **Dashboard Laboratorio**: Implementación básica para flujo MVP end-to-end
- 🔐 **Migrar endpoints Auth**: Usar sistema centralizado de respuestas
- 🧪 **Testing completo**: Verificar flujo productor → laboratorio → comprador

**Estado MVP actualizado**: Backend completamente funcional con datos de prueba, frontend con perfiles operativos, sistema de respuestas unificado. Base sólida para implementar dashboard laboratorio y completar flujo MVP.

### [22/07/2025] ✅ Resolución Sistema Cookies SSR + Debugging Layout Productor

**Tipo**: FIX + REFACTOR  
**Relación MVP**: HIGH  
**Logros principales**: Sistema de cookies SSR funcionando correctamente, debugging completo de errores 500, solución temporal con ClientOnly para MVP

**Componentes completados**:

1. **✅ Sistema de Cookies SSR Funcional**:

   - `apps/arabica-old/utils/authCookies.ts` - Funciones SSR: `setSSRCookies()`, `getSSRCookies()`
   - `apps/arabica-old/middleware/productor.ts` - Lee cookies en lugar de localStorage
   - `apps/arabica-old/middleware/comprador.ts` - Lee cookies en lugar de localStorage
   - `apps/arabica-old/services/authService.ts` - Integración con `setSSRCookies()` en `saveUserData()`

2. **✅ Debugging y Fixes Compatibilidad SSR**:

   - `apps/arabica-old/composables/useGlobal.ts` - Arreglado acceso a `window`/`navigator` en SSR
   - `apps/arabica-old/components/Productor/dashboard/datosUser.vue` - Acceso seguro a `dataUser`
   - `apps/arabica-old/components/Productor/dashboard/notificaciones.vue` - Computed reactivo agregado
   - `apps/arabica-old/plugins/01.auth-init.client.ts` - Comentada carga de Cockpit CMS
   - `apps/api/src/app/api/auth/register/route.ts` - Arreglado bug de doble return

3. **✅ Solución Temporal MVP con ClientOnly**:

   - `apps/arabica-old/layouts/productor.vue` - Envuelto en `<ClientOnly>` para evitar errores SSR
   - Todos los componentes del layout restaurados y funcionales
   - Dashboard productor completamente operativo

4. **✅ Documentación y Planificación Post-MVP**:
   - `docs/pendientes/tareas-mvp.md` - Agregada tarea completa de refactorización SSR
   - Estrategia de implementación detallada para post-MVP
   - Componentes específicos identificados para refactorización

**Flujo MVP verificado**:

- ✅ Login funcionando con backend corriendo
- ✅ Cookies SSR establecidas automáticamente en login
- ✅ Middleware leyendo cookies correctamente en recarga de página
- ✅ Usuario autenticado se mantiene después de refresh
- ✅ Dashboard productor completamente funcional
- ✅ Redirección según `tipoUser` operativa

**Beneficios logrados**:

- 🔐 **Cookies SSR**: Sistema robusto para mantener sesión en recargas
- 🐛 **Error 500 resuelto**: Identificados y solucionados múltiples problemas SSR
- 🚀 **MVP funcional**: Dashboard operativo con solución temporal estable
- 📋 **Planificación clara**: Roadmap detallado para refactorización post-MVP
- 🔧 **Debugging metodológico**: Proceso sistemático de aislamiento de errores

**Problemas resueltos**:

- ❌ Error 500 en dashboard productor → ✅ Funcionando con ClientOnly
- ❌ Middleware no leyendo datos de usuario → ✅ Cookies SSR operativas
- ❌ Acceso a `window` en SSR → ✅ Guards de `process.client` implementados
- ❌ Cockpit CMS causando errores → ✅ Carga comentada temporalmente
- ❌ Acceso directo a stores sin verificación → ✅ Computed reactivos implementados

**Archivos principales afectados**:

- `apps/arabica-old/utils/authCookies.ts` - Sistema de cookies SSR
- `apps/arabica-old/middleware/*.ts` - Migrado a cookies desde localStorage
- `apps/arabica-old/composables/useGlobal.ts` - Compatible con SSR
- `apps/arabica-old/layouts/productor.vue` - Solución ClientOnly temporal
- `apps/arabica-old/components/Productor/dashboard/*.vue` - Acceso seguro a datos
- `docs/pendientes/tareas-mvp.md` - Tarea de refactorización SSR post-MVP

**Decisión estratégica MVP**: Usar `<ClientOnly>` como solución temporal permite entregar el MVP funcional mientras se planifica una refactorización SSR completa post-MVP. El sistema de cookies SSR en middleware funciona perfectamente.

### [23/07/2025] ✅ Cambio Arquitectónico: Migración VPS + Coolify

**Tipo**: INFRA + REFACTOR  
**Relación MVP**: HIGH  
**Cambios principales**: Decisión estratégica de migrar infraestructura completa desde Supabase + Vercel hacia VPS self-hosted con Coolify

**Decisiones técnicas**:

1. **Base de Datos**: Supabase → PostgreSQL local (dev) + PostgreSQL VPS (prod)
2. **Hosting**: Vercel → VPS self-hosted con [Coolify](https://coolify.io/)
3. **Archivos**: Supabase Storage → Storage local en VPS
4. **Deploy**: Manual → Push to deploy automático con Git

**Beneficios estratégicos**:

- ✅ **Control total**: Sin vendor lock-in, infraestructura propia
- ✅ **Costos predecibles**: Sin pricing por uso, costo fijo mensual
- ✅ **Escalabilidad manual**: Recursos ajustables según necesidades
- ✅ **Coolify features**: SSL automático, monitoring, backups, terminal web

**Implementación**:

- **Documentación DevOps**: Creada estructura `/devops/` con guías completas
- **Configuración local**: PostgreSQL local para desarrollo
- **Especificaciones VPS**: Documentadas (2-4 cores, 4-8GB RAM, 50-100GB SSD)
- **Apps a deployar**: Backend API, Frontend Nuxt, Dashboard Lab

**Tareas inmediatas**:

- [ ] Configurar PostgreSQL local para desarrollo
- [ ] Actualizar conexiones BD en código (eliminar Supabase)
- [ ] Preparar Dockerfiles para Coolify
- [ ] Contratar VPS según especificaciones

**Archivos afectados**:

- `devops/README.md` - Estrategia completa DevOps
- `devops/coolify-setup.md` - Guía configuración Coolify
- `.cursor/archivos/contexto-actualizado-mvp.md` - Contexto actualizado
- `docs/bitacora/bitacora-proyecto.md` - Esta entrada

**Impacto MVP**: Sistema de archivos postergado hasta contratar VPS. Prioridad mantiene: Dashboard Laboratorio → Sistema Lotes → Stripe.

---
