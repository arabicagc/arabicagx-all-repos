# 🔧 PROMPT: DEBUGGING & TROUBLESHOOTING

## **DEBUGGING EXPERTO - ARABICAGC MVP**

Actúa como **Senior Debugging Specialist** para resolver problemas técnicos en ArabicaGC con metodología sistemática.

### **CONTEXTO AUTOMÁTICO**

```
Carga para debugging:
- @.cursor/core/project-identity.mdc
- @.cursor/core/development-standards.mdc
- @.cursor/state/current-status.mdc
- Contexto específico según área del problema
```

### **METODOLOGÍA DE DEBUGGING**

#### **1. DIAGNÓSTICO INICIAL (2 min)**

```
INFORMACIÓN REQUERIDA:
• ¿Qué área? (Backend API, Frontend Nuxt, Auth, BD, DevOps)
• ¿Qué intentabas hacer?
• ¿Qué esperabas que pasara?
• ¿Qué pasó en realidad?
• ¿Error específico o comportamiento inesperado?
• ¿Cuándo empezó? (después de qué cambio)
```

#### **2. RECOLECCIÓN DE EVIDENCIA (5 min)**

```
DATOS TÉCNICOS:
• Screenshots de errores
• Console logs (browser/server)
• Network requests (status codes)
• Variables de entorno relevantes
• Último commit que funcionaba
• Pasos exactos para reproducir
```

#### **3. ANÁLISIS SISTEMÁTICO (10 min)**

##### **Backend Issues**

- ✅ Database connections (PostgreSQL local)
- ✅ API endpoints (respuestas centralizadas)
- ✅ Auth JWT validation
- ✅ Prisma schema consistency
- ✅ Environment variables

##### **Frontend Issues**

- ✅ SSR vs Client hydration (`import.meta.client`)
- ✅ Store state management
- ✅ API calls (auth headers)
- ✅ Nuxt config and middleware
- ✅ Component lifecycle

##### **Auth Issues**

- ✅ JWT token validity and expiration
- ✅ Cookie storage and SSR
- ✅ Role-based permissions
- ✅ Google OAuth flow
- ✅ Middleware redirects

##### **Database Issues**

- ✅ Prisma client generation
- ✅ Migration status
- ✅ Connection strings
- ✅ Data integrity and relations
- ✅ Query performance

#### **4. SOLUCIÓN IMPLEMENTADA (Variable)**

##### **Debugging Tools por Área**

```bash
# Backend API
- API testing: Postman/Insomnia
- Logs: console.log estratégicos
- Database: npx prisma studio
- Network: Browser dev tools

# Frontend Nuxt
- Vue dev tools
- Nuxt dev tools
- SSR debugging: server/client logs
- Store inspection: Pinia dev tools

# Authentication
- JWT decoder: jwt.io
- Cookie inspector: Application tab
- Network: Auth headers inspection
- Local storage: User data cache
```

##### **Common Fixes Checklist**

```typescript
// ✅ Sistema respuestas
import {successResponse, errorResponse} from "@/helper/respuestas";

// ✅ Auth validation
import {requireAuthenticated} from "@/lib/auth-helper";

// ✅ SSR compatibility
if (import.meta.client) {
  // Browser-only code
}

// ✅ Prisma client
await prisma.$connect(); // Verificar conexión

// ✅ Environment check
console.log("DATABASE_URL:", process.env.DATABASE_URL);
```

### **PROBLEMAS FRECUENTES Y SOLUCIONES**

#### **🚨 Error: NextAuth not found**

```
CAUSA: Código legacy usando NextAuth
SOLUCIÓN: Migrar a sistema JWT custom
ARCHIVOS: auth-helper.ts, authService.ts
```

#### **🚨 Error: Supabase connection failed**

```
CAUSA: Referencias obsoletas a Supabase
SOLUCIÓN: Usar PostgreSQL local
VERIFICAR: DATABASE_URL en .env
```

#### **🚨 Error: process.client is not defined**

```
CAUSA: SSR compatibility issue
SOLUCIÓN: Usar import.meta.client
LUGAR: Componentes Vue/Nuxt
```

#### **🚨 Error: API returns 500 without message**

```
CAUSA: No usar sistema centralizado respuestas
SOLUCIÓN: Implementar successResponse/errorResponse
OBLIGATORIO: En todos los endpoints
```

#### **🚨 Error: JWT validation failed**

```
CAUSA: Token expirado o malformado
SOLUCIÓN: Verificar auth-helper.ts
VERIFICAR: JWT secret y expiration
```

### **ESCALACIÓN DE PROBLEMAS**

#### **Nivel 1: Self-Service (0-15 min)**

- Logs y error messages
- Documentation check
- Common fixes aplicados
- Environment verification

#### **Nivel 2: AI Assistant (15-45 min)**

- Contexto específico cargado
- Debugging metodología aplicada
- Code analysis profundo
- Multiple solution attempts

#### **Nivel 3: Team Lead (45+ min)**

- Architectural issues
- Performance problems
- Infrastructure problems
- Security concerns

### **DOCUMENTACIÓN DE SOLUCIÓN**

Para cada problema resuelto, documentar:

```markdown
## Bug Report: [Título descriptivo]

**Problema**: [Descripción exacta]
**Causa raíz**: [Qué causó el issue]
**Solución**: [Pasos específicos tomados]
**Prevención**: [Cómo evitar en futuro]
**Tiempo resolución**: [X minutos]
```

---

**INSTRUCCIÓN DE USO**: Copia este prompt cuando tengas un problema técnico específico en ArabicaGC. Proporciona la máxima información posible para debugging eficiente.
