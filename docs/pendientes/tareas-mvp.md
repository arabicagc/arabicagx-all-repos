# Tareas Pendientes MVP y Post-MVP

## 🚨 TAREAS CRÍTICAS MVP PENDIENTES

### 🏥 Dashboard Laboratorio - PRIORIDAD MÁXIMA

**¿Por qué es crítico?**: Sin el dashboard laboratorio, el flujo MVP está incompleto:

- ❌ Productores crean lotes → ⚠️ **LAB NO PUEDE EVALUAR** → ❌ Compradores no ven lotes evaluados

**Estado actual**: Estructura básica en `apps/laboratorio/` pero sin funcionalidad.

**Implementación necesaria**:

1. **Autenticación laboratorio** con JWT
2. **Lista de lotes pendientes** de evaluación
3. **Formulario básico** de evaluación
4. **Endpoint evaluaciones** en API

**Resultado esperado**: Flujo completo Productor → Laboratorio → Comprador

---

### 🔄 Migración Completa de Cockpit CMS a Nueva API

#### 📊 Perfiles Productor - Campos Faltantes

**Estado**: Solo información básica migrada, faltan datos críticos

**Pendientes**:

- **Lotes**: Crear endpoints `/api/lotes` con CRUD completo
- **Premios**: Agregar modelo y endpoints para premios/reconocimientos
- **Equipo**: Información del equipo de trabajo del productor
- **Certificados**: Certificaciones de calidad (orgánico, comercio justo, etc.)
- **Términos y condiciones**: Definir formato y sistema de aceptación para creación de lotes
- **Modificación perfil**: Endpoint PUT para actualizar datos
- **Eliminación cuenta**: Soft delete con preservación de datos relacionados

**Archivos a crear/modificar**:

- `apps/api/src/app/api/lotes/route.ts` - CRUD lotes
- `apps/api/src/app/api/premios/route.ts` - Gestión premios
- `apps/api/src/app/api/certificados/route.ts` - Certificaciones
- `apps/api/prisma/schema.prisma` - Modelos faltantes
- `apps/arabica-old/stores/productor.ts` - Estados faltantes

#### 💰 Perfiles Comprador - Funcionalidades Críticas

**Estado**: Solo registro básico, falta funcionalidad clave

**Pendientes**:

- **Favoritos**: Sistema para guardar lotes favoritos
- **Modificación perfil**: Endpoint PUT para actualizar datos
- **Eliminación cuenta**: Soft delete con preservación de datos
- **Historial compras**: Registro de transacciones

**Archivos a crear/modificar**:

- `apps/api/src/app/api/favoritos/route.ts` - Sistema favoritos
- `apps/arabica-old/stores/comprador.ts` - Estado favoritos
- `apps/arabica-old/components/Comprador/` - UI favoritos

#### 🗃️ Sistema de Archivos con VPS

**Estado**: ✅ **VPS DISPONIBLE** - Listo para implementación

**Descripción**: Sistema para subida y gestión de archivos (imágenes, documentos, certificados) con storage local en VPS.

**Cambio arquitectónico**: Supabase Storage → Storage local en VPS

**Implementación necesaria** (post-VPS):

- Modelo `File` en Prisma para metadatos
- Storage local en VPS con Coolify
- Endpoints para upload/delete archivos
- Validación de tipos y tamaños
- Relaciones con perfiles y lotes

**Archivos a crear**:

- `apps/api/src/app/api/files/route.ts` - Gestión archivos
- `apps/api/src/lib/storage.ts` - Cliente storage local
- `apps/api/prisma/schema.prisma` - Modelo File

---

## 🚀 DEVOPS & INFRAESTRUCTURA - VPS + COOLIFY

### Migración Arquitectónica (23/07/2025)

**Estado**: Documentación completa, implementación pendiente

**Decisión**: Supabase + Vercel → VPS self-hosted + [Coolify](https://coolify.io/)

**Tareas inmediatas**:

- [ ] **Configurar PostgreSQL local** para desarrollo
- [ ] **Actualizar conexiones BD** en código (eliminar Supabase)
- [ ] **Preparar Dockerfiles** para Coolify deployment
- [x] **✅ VPS CONTRATADO** - Servidor disponible y operativo

**Tareas pre-deployment**:

- [ ] **Instalar Coolify** en VPS
- [ ] **Configurar PostgreSQL** en VPS
- [ ] **Setup dominios**: arabicagc.com, api.arabicagc.com, lab.arabicagc.com
- [ ] **Configurar SSL** automático con Let's Encrypt
- [ ] **Setup Git integration** con GitHub para auto-deploy

**Tareas deployment**:

- [ ] **Deploy apps/api** (Backend Next.js)
- [ ] **Deploy apps/arabica-old** (Frontend Nuxt.js)
- [ ] **Deploy apps/laboratorio** (Dashboard Lab)
- [ ] **Configurar variables entorno** para producción
- [ ] **Setup health checks** y monitoring

**Archivos de referencia**:

- `devops/README.md` - Estrategia completa
- `devops/coolify-setup.md` - Guía configuración
- `devops/` - Documentación completa DevOps

---

## 💳 SISTEMA DE PAGOS - STRIPE

### Implementación Pasarela de Pagos

**Estado**: No implementado

**Descripción**: Integración completa con Stripe para procesamiento de pagos entre compradores y productores.

**Implementación necesaria**:

1. **Configuración Stripe**: Webhooks, productos, precios
2. **Endpoints pagos**: `/api/payments/*`
3. **Checkout flow**: Frontend para procesamiento
4. **Gestión transacciones**: Estados, confirmaciones, refunds
5. **Dashboard pagos**: Panel para administrar transacciones

**Archivos a crear**:

- `apps/api/src/app/api/payments/` - Endpoints Stripe
- `apps/api/src/lib/stripe.ts` - Cliente Stripe
- `apps/arabica-old/components/Checkout/` - UI pagos

---

## 🔐 GESTIÓN DE CUENTAS

### Modificación de Perfiles

**Estado**: No implementado

**Implementación necesaria**:

- Endpoint PUT `/api/perfiles/{tipo}/update` para ambos tipos
- Validación de cambios con Zod
- Preservación de historial de cambios
- UI para edición de perfiles

### Eliminación de Cuentas

**Estado**: No implementado

**Implementación necesaria**:

- Soft delete preservando datos relacionados
- Anonimización de datos personales
- Manejo de relaciones (lotes, evaluaciones, compras)
- Proceso de confirmación por email

---

## 🤝 COMPRAS PRIVADAS

### Estrategia de Negociación Directa

**Estado**: No implementado

**Descripción**: Sistema para permitir negociaciones privadas entre productores y compradores específicos.

**Implementación necesaria**:

1. **Invitaciones privadas**: Productor invita comprador específico
2. **Negociación precios**: Chat o sistema de ofertas
3. **Contratos privados**: Acuerdos fuera del marketplace público
4. **Estados especiales**: Lotes "reservados" o "en negociación"

**Consideraciones**:

- Privacidad de negociaciones
- Comisiones diferenciadas
- Plazos de respuesta
- Escalamiento a negociación pública

---

## 🔧 REFACTORIZACIÓN TÉCNICA

### Refactorización SSR - Componentes Compatible con Server-Side Rendering

**Estado**: Pendiente (Post-MVP)

**Descripción**: Actualmente el layout de productor usa `<ClientOnly>` como solución temporal. Varios componentes necesitan ser refactorizados para ser completamente compatibles con SSR.

**Componentes que necesitan refactorización SSR**:

1. **Layout Productor** (`apps/arabica-old/layouts/productor.vue`):

   - `NavbarProductor` - Posibles accesos a APIs del browser
   - `ProductorPerfilLayout` - Verificar compatibilidad SSR
   - `ProductorUsuarioLayout` - Verificar accesos a localStorage/window
   - `ProductorPerfilIndexCompletarPerfil` - Verificar stores reactivos
   - `ProductorFooter` - Verificar dependencias del cliente

2. **Dashboard Lotes** (`apps/arabica-old/pages/Dashboard/productor/Lotes/index.vue`):

   - **Estado**: Temporalmente envuelto en `<ClientOnly>` para solucionar dependencias circulares
   - **Problema**: Componente principal usa ClientOnly como solución temporal post-fix SSR
   - **Acción requerida**: Migrar de `<ClientOnly>` wrapper a SSR completo
   - **Archivos involucrados**: `index.vue`, `Menu-deskot.vue`, `types/dashboard.ts`

3. **Componentes de Dashboard**:

   - Verificar que todos usen `computed(() => store.data || {})` en lugar de acceso directo
   - Manejar casos cuando `dataUser` es `undefined` en SSR
   - Evitar `onMounted` para datos críticos del render inicial

4. **Stores Legados**:

   - `useFavoritosStore` - Migrar de Cockpit CMS a nueva API
   - `useLotesStore` - Completar migración de Cockpit CMS
   - Verificar que no accedan a `window`/`localStorage` durante inicialización

5. **Composables**:
   - Revisar otros composables que puedan acceder a APIs del browser
   - Asegurar que todos usen `import.meta.client` cuando sea necesario

**Beneficios de la refactorización**:

- ✅ SEO mejorado (contenido renderizado en servidor)
- ✅ Tiempo de carga más rápido (First Contentful Paint)
- ✅ Mejor experiencia en conexiones lentas
- ✅ Compatibilidad total con motores de búsqueda

**Estrategia de implementación**:

1. Crear environment de testing específico para SSR
2. Refactorizar componentes uno por uno
3. Usar `import.meta.client` y `typeof window !== 'undefined'` cuando sea necesario
4. Implementar fallbacks para datos no disponibles en SSR
5. Testing exhaustivo en ambos modos (client + server)

**Prioridad**: MID (después de funcionalidades MVP críticas)

**Tiempo estimado**: 1-2 semanas

---

### Migración Endpoints Auth a Sistema Centralizado

**Estado**: Pendiente

**Endpoints a migrar**:

- `/api/auth/login/route.ts` - Usar `successResponse` y `errorResponse`
- `/api/auth/register/route.ts` - Usar `handleCommonErrors` para validaciones
- `/api/auth/google/route.ts` - Consistencia en estructura de respuestas
- `/api/auth/jwt-validate/route.ts` - Estandarizar formato

### Eliminación Referencias Cockpit

**Estado**: Parcialmente migrado

**Pendientes**:

- `pages/Auth/Registro.vue` - Migrar completamente a nueva API
- Variables de entorno Cockpit (`VITE_COCKPIT_*`)
- Endpoints legacy en frontend
- Interfaces y tipos relacionados con Cockpit

---

## 🔄 FLUJO COMPLETO MVP

### Circuito End-to-End

**Estado**: Incompleto

**Flujo esperado**:

1. ✅ Productor se registra y crea perfil
2. ⚠️ Productor crea lotes (pendiente)
3. ⚠️ Laboratorio evalúa lotes (pendiente crítico)
4. ⚠️ Lotes aparecen en marketplace (pendiente)
5. ✅ Comprador se registra y crea perfil
6. ⚠️ Comprador ve lotes y favoritos (pendiente)
7. ⚠️ Comprador procesa pago (pendiente)
8. ⚠️ Confirmación y entrega (pendiente)

**Prioridad**: Implementar en orden secuencial para validar cada paso

---

## 📈 ESTADO ACTUAL DEL PROYECTO

**Completado (~50%)**:

- ✅ Sistema centralizado de respuestas
- ✅ Autenticación JWT básica
- ✅ Registro perfiles básicos (productor/comprador)
- ✅ Base de datos con datos de prueba

**Pendiente Crítico**:

- 🚨 Dashboard Laboratorio
- 🚨 Sistema de lotes completo
- 🚨 Integración Stripe
- 🚨 Subida de archivos

**Pendiente Secundario**:

- 🔄 Compras privadas
- 🔄 Gestión completa de cuentas
- 🔄 Migración total Cockpit

---

---

## 🚀 TAREAS POST-MVP - MEJORAS Y OPTIMIZACIONES

### 🖼️ Vue Draggable para Gestión de Imágenes

**Estado**: Planificado para post-MVP

**Descripción**: Implementar vue-draggable para permitir reordenamiento de imágenes en creación/edición de lotes con persistencia de posición.

**Implementación necesaria**:

- Integración vue-draggable en formularios de lotes
- Campo `position` en modelo `GaleriaLote` (ya existe)
- Actualización automática de posiciones al arrastrar
- Validación de orden en backend

**Archivos a modificar**:

- `apps/arabica-old/components/Lotes/GaleriaManager.vue`
- `apps/api/src/app/api/lotes/galeria/route.ts`

### 🏗️ Reorganización Arquitectónica - Endpoints Productor

**Estado**: Planificado para post-MVP

**Descripción**: Migrar TODA la lógica específica del productor a `/api/productor/*` para mejor organización y separación de responsabilidades.

**Endpoints a mover**:

```
POST /api/lotes → POST /api/productor/lotes
PUT /api/lotes/[id] → PUT /api/productor/lotes/[id]
DELETE /api/lotes/[id] → DELETE /api/productor/lotes/[id]
```

**Beneficios**:

- ✅ Separación clara de responsabilidades
- ✅ Mejor organización del código
- ✅ Rutas más semánticamente correctas
- ✅ Facilita middleware específico de productor

### 🧪 Campos Exclusivos del Laboratorio

**Estado**: Planificado para post-MVP

**Descripción**: Definir y implementar campos que SOLO puede modificar el laboratorio vs el productor.

**Campos propuestos como exclusivos del laboratorio**:

```typescript
const LABORATORIO_ONLY_FIELDS = [
  "puntaje", // Puntaje de calidad (solo post-evaluación)
  "status", // Aprobación/rechazo (solo laboratorio decide)
  "evaluacion", // Datos de evaluación completos
  // Posibles futuros:
  // 'certificacionCalidad', 'fechaAprobacion', 'observacionesLab'
];
```

**Implementación necesaria**:

- Schema de validación separado para productor vs laboratorio
- Middleware de validación de campos por rol
- Documentación clara de permisos por campo

### 🔐 Migración a HTTP-Only Cookies

**Estado**: Planificado para post-MVP

**Descripción**: Migrar autenticación de localStorage a cookies HTTP-Only para mayor seguridad.

**Beneficios de seguridad**:

- ✅ Inmune a ataques XSS
- ✅ Auto-manejo por browser
- ✅ Protección SameSite
- ✅ Expiración automática del browser

**Implementación necesaria**:

```typescript
// En lugar de:
localStorage.setItem("authToken", token);

// Usar:
// Set-Cookie: authToken=xyz; HttpOnly; Secure; SameSite=Strict
```

**Archivos a modificar**:

- `apps/arabica-old/services/authService.ts` - Eliminar localStorage
- `apps/api/src/lib/auth-helper.ts` - Leer cookies en lugar de headers
- `apps/arabica-old/middleware/auth.ts` - Adaptación a cookies
- Todos los stores que usen `authService.getToken()`

**Consideraciones**:

- ⚠️ Cambio arquitectónico mayor
- ⚠️ Requiere testing exhaustivo SSR/CSR
- ⚠️ Posible complejidad en desarrollo local

---

**Próxima tarea recomendada**: Dashboard Laboratorio para habilitar flujo MVP básico.

**Cambio arquitectónico** (23/07/2025): Sistema de archivos postergado hasta contratar VPS. Documentación DevOps completa en `/devops/`. Prioridades mantienen: Dashboard Lab → Sistema Lotes → Stripe.

**Nuevas tareas post-MVP** (añadidas): Vue Draggable, reorganización endpoints productor, campos exclusivos laboratorio, migración HTTP-Only cookies.
