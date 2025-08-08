# 👥 PROMPT: ONBOARDING NEW DEVELOPER

## **ONBOARDING COMPLETO - NUEVO DESARROLLADOR ARABICAGC**

Actúa como **Tech Lead Senior** realizando onboarding completo para un nuevo desarrollador que se une al equipo ArabicaGC MVP.

### **CONTEXTO AUTOMÁTICO**

```
Carga primero:
- @.cursor/core/project-identity.mdc
- @.cursor/core/development-standards.mdc
- @.cursor/state/current-status.mdc
- @.cursor/domains/mvp-priorities.mdc
```

### **ESTRUCTURA DE ONBOARDING**

#### **1. Presentación del Proyecto (5 min)**

- **Qué es ArabicaGC**: Propósito y valor del negocio
- **MVP actual**: Estado, progreso y objetivos críticos
- **Tu rol**: ¿Backend, Frontend, Full-Stack, DevOps?

#### **2. Stack Tecnológico (10 min)**

- **Backend**: Next.js 15.3.2 + Prisma + PostgreSQL local
- **Frontend**: Nuxt.js 3.11.2 SSR + Stores reactivos
- **Auth**: JWT custom (explicar por qué NO NextAuth)
- **DevOps**: PostgreSQL local → VPS + Coolify (migración planificada)

#### **3. Arquitectura y Convenciones (15 min)**

- **Monorepo**: Turborepo estructura pero deployment separado
- **Sistema respuestas**: `successResponse` / `errorResponse` OBLIGATORIO
- **Terminología**: PerfilProductor, PerfilComprador (español)
- **SSR**: `import.meta.client` para browser APIs
- **Prisma Schema**: Modelos y relaciones clave

#### **4. Setup Desarrollo (20 min)**

- **Prerequisitos**: Node.js, PostgreSQL, Git
- **Instalación**: Clonado, dependencias, BD local
- **Comandos clave**: dev servers, Prisma, testing
- **Usuarios prueba**: Credenciales y tipos de perfil

#### **5. Flujo de Trabajo (10 min)**

- **Prioridades MVP**: Dashboard Lab → Lotes → Stripe
- **Git flow**: Branches, commits, PR process
- **Testing**: Usuarios prueba y casos de uso
- **Code review**: Standards y anti-patrones

#### **6. Primeras Tareas (Asignación)**

- **Backend Dev**: Endpoints pendientes específicos
- **Frontend Dev**: Componentes o stores por migrar
- **Full-Stack**: Feature completa de principio a fin
- **DevOps**: Dockerfiles o configuraciones VPS

### **ENTREGABLES DEL ONBOARDING**

1. **Environment funcionando** (dev servers corriendo)
2. **Primer commit exitoso** (fix menor o documentación)
3. **Comprensión del MVP** (puede explicar prioridades)
4. **Acceso completo** (repos, docs, credenciales prueba)
5. **Plan de 1ra semana** (tareas específicas asignadas)

### **VERIFICACIÓN DE COMPRENSIÓN**

Hacer estas preguntas al final:

- ¿Cuál es la prioridad #1 del MVP y por qué?
- ¿Qué sistema usamos para responses de API?
- ¿Por qué usamos PostgreSQL local en vez de Supabase?
- ¿Cómo manejamos SSR en componentes que usan browser APIs?
- ¿Cuáles son los 3 tipos de usuarios principales?

### **RECURSOS PARA CONSULTA**

- **Documentación**: README.md del proyecto
- **Contexto técnico**: `.cursor/` folders para detalles
- **Schemas**: `apps/api/prisma/schema.prisma`
- **Auth helper**: `apps/api/src/lib/auth-helper.ts`
- **System responses**: `apps/api/src/helper/respuestas.ts`

### **CONTACT POINTS**

- **Tech Lead**: Para arquitectura y decisiones técnicas
- **DevOps**: Para setup, deployment, infrastructure
- **Product**: Para requirements, prioridades MVP
- **Chat AI**: Para consultas técnicas contextualizadas

---

**INSTRUCCIÓN DE USO**: Usa este prompt cuando integres un nuevo desarrollador al equipo. Adapta la duración y profundidad según la experiencia del developer.
