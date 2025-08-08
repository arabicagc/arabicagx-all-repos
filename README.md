# 🚀 ArabicaGC - Plataforma de Café MVP

Plataforma digital que conecta productores de café con compradores y laboratorios de calidad, optimizando la trazabilidad y comercialización del café.

**Flujo MVP**: `Productor → Laboratorio → Comprador`

## 📊 Estado Actual (v2.0)

- **Progreso**: ~50% completado
- **Arquitectura**: Backend 90% | Frontend 65% | Dashboard Lab 10%
- **Infraestructura**: VPS + Coolify (migrado desde Supabase + Vercel)
- **Contexto**: Arquitectura modular v2.0 (-60% redundancia)

### 🎯 Prioridades Inmediatas

1. 🏥 **Dashboard Laboratorio** (CRÍTICO - flujo MVP bloqueado)
2. 📊 **Sistema Lotes CRUD completo**
3. 💳 **Integración Stripe**
4. 💖 **Sistema Favoritos**

## 🛠️ Stack Tecnológico

- **Backend**: Next.js 15.3.2 + Prisma + PostgreSQL local
- **Frontend**: Nuxt.js 3.11.2 (SSR) - migración desde Cockpit CMS
- **Autenticación**: JWT custom (sin NextAuth)
- **DevOps**: VPS self-hosted + [Coolify](https://coolify.io/)
- **Monorepo**: Turborepo

## 📦 Estructura del Proyecto

```
arabica-mono-repo/
├── apps/
│   ├── api/                    # Backend ✅ (Next.js + Prisma)
│   ├── arabica-old/           # Frontend 🔄 (Nuxt.js legacy)
│   ├── laboratorio/           # Dashboard ⚠️ (Next.js básico)
│   ├── arabicagc-dashboard/   # Admin ⏸️ (Post-MVP)
│   └── arabicagc.com/         # Web Pública ⏸️ (Post-MVP)
├── packages/                  # Configuraciones compartidas
├── devops/                   # Documentación VPS + Coolify
└── .cursor/                  # Contexto inteligente v2.0
    ├── core/                 # Identidad + estándares
    ├── domains/              # Backend, Frontend, MVP, DevOps
    ├── workflows/            # Carga inteligente
    └── state/               # Estado dinámico + historial
```

## 🚀 Desarrollo

### Prerrequisitos

- Node.js 18+
- PostgreSQL local
- Yarn/NPM

### Instalación

```bash
# Instalar dependencias
yarn install

# Configurar BD local
cd apps/api
yarn db:seed

# Desarrollo
yarn dev:api         # Backend (puerto 3001)
yarn dev:arabica-old # Frontend (puerto 3000)
```

### Usuarios de Prueba

- **Productores**: `productor1@arabica.com` / `productor2@arabica.com`
- **Compradores**: `comprador1@arabica.com` / `comprador2@arabica.com`
- **Laboratorio**: `laboratorio@arabica.com`
- **Password**: `12345678` (todos)

## 🧠 Sistema de Contexto Inteligente

El proyecto utiliza un sistema de contexto modular v2.0 optimizado para Cursor IDE:

- **Carga selectiva**: Solo contexto relevante por tarea
- **-60% redundancia**: Información consolidada
- **Single Source of Truth**: Cada información en un lugar
- **Auto-actualización**: Estado dinámico del proyecto

Ver [`.cursor/instructions.mdc`](.cursor/instructions.mdc) para detalles.

## 📋 Comandos Útiles

```bash
# Base de datos
yarn prisma:generate    # Generar cliente Prisma
npx prisma studio      # Interfaz visual BD
yarn db:seed           # Poblar datos de prueba

# Desarrollo
yarn dev               # Todos los servicios
yarn build             # Build producción
yarn lint              # Linting

# DevOps (cuando tengamos VPS)
yarn deploy:coolify    # Deploy automático
```

## 🔐 Arquitectura de Autenticación

- **Sistema JWT custom** (NextAuth eliminado)
- **Autenticación dual**: Google + credenciales
- **Roles**: USER, PRODUCTOR, COMPRADOR, LABORATORIO, ADMIN
- **Stores reactivos**: user.ts, productor.ts, comprador.ts
- **SSR compatible**: Cookies + middleware

## 📊 Progreso MVP

| Componente    | Estado | Progreso | Archivos Críticos               |
| ------------- | ------ | -------- | ------------------------------- |
| Backend API   | ✅     | 90%      | `apps/api/src/app/api/`         |
| Schema Prisma | ✅     | 100%     | `apps/api/prisma/schema.prisma` |
| Frontend Auth | ✅     | 95%      | `apps/arabica-old/stores/`      |
| Dashboard Lab | ⚠️     | 10%      | `apps/laboratorio/app/`         |
| Sistema Lotes | ⚠️     | 30%      | Endpoints pendientes            |
| DevOps VPS    | 📋     | 80%      | `devops/`                       |

## 🚨 Bloqueadores Críticos

### Dashboard Laboratorio

- **Impacto**: Flujo MVP incompleto sin evaluación lotes
- **Estimación**: 1-2 días implementación
- **Archivos**: `apps/laboratorio/`, `/api/evaluaciones`

### Sistema Lotes CRUD

- **Impacto**: Productores no pueden gestionar inventario
- **Estimación**: 1 día endpoints + 1 día frontend
- **Archivos**: `/api/lotes/route.ts`, stores frontend

## 📚 Documentación

- **Contexto técnico**: `.cursor/` - Sistema modular inteligente
- **DevOps**: `devops/` - VPS + Coolify setup
- **API**: `apps/api/src/helper/respuestas.ts` - Sistema centralizado
- **Bitácora**: `docs/bitacora/bitacora-proyecto.md` - Historial desarrollo

## 🎯 Flujo MVP Target

```
✅ Productor registra → ✅ Crea perfil → ⚠️ Crea lotes
→ ⚠️ Laboratorio evalúa → ⚠️ Lotes marketplace
→ ✅ Comprador registra → ✅ Crea perfil → ⚠️ Ve/compra lotes
```

**MVP Completado cuando**: 50% → 85% (próximas 2 semanas)

---

**Versión**: v2.0 - Arquitectura modular + contexto inteligente
**Última actualización**: 23/07/2025
