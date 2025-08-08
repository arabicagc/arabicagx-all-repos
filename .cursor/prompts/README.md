# 📚 BIBLIOTECA DE PROMPTS - ARABICAGC

Esta carpeta contiene prompts especializados y reutilizables para diferentes tipos de sesiones de trabajo en el proyecto ArabicaGC MVP.

## 🎯 **PROMPTS DISPONIBLES**

### **🧠 Context Engineer Role** (`context-engineer-role.md`)

**Cuándo usar**: Cuando necesites auditar, refactorizar u optimizar el sistema de contexto del proyecto.

**Propósito**:

- Análisis completo del contexto existente
- Identificación y eliminación de redundancias
- Refactorización hacia arquitectura modular
- Implementación de mejores prácticas de contexto

**Resultado**: Sistema de contexto optimizado, modular y escalable.

---

### **🚀 New Chat Initialization** (`new-chat-initialization.md`)

**Cuándo usar**: Al iniciar cualquier nuevo chat para trabajar en ArabicaGC.

**Propósito**:

- Carga automática de contexto completo del proyecto
- Establece rol de Tech Lead Senior
- Confirma estado actual del MVP
- Carga anti-patrones críticos

**Resultado**: Chat completamente inicializado con contexto v2.0.

---

### **👥 Onboarding Developer** (`onboarding-developer.md`)

**Cuándo usar**: Cuando un nuevo desarrollador se une al equipo.

**Propósito**:

- Presentación completa del proyecto y stack
- Setup del environment de desarrollo
- Explicación de convenciones y flujo de trabajo
- Asignación de primeras tareas

**Resultado**: Developer productivo en primer día.

---

### **🔧 Debugging & Troubleshooting** (`debugging-troubleshooting.md`)

**Cuándo usar**: Cuando tienes un problema técnico específico que resolver.

**Propósito**:

- Metodología sistemática de debugging
- Recolección estructurada de evidencia
- Análisis por área (Backend, Frontend, Auth, BD)
- Soluciones para problemas frecuentes

**Resultado**: Problema resuelto eficientemente con documentación.

---

### **🎯 MVP Focus Session** (`mvp-focus-session.md`)

**Cuándo usar**: Para sesiones de trabajo dedicadas específicamente al MVP.

**Propósito**:

- Enfoque en funcionalidades críticas MVP
- Priorización basada en flujo completo
- Metodología time-boxed
- Evitar over-engineering

**Resultado**: Progreso medible hacia MVP funcional.

---

### **👀 Code Review Expert** (`code-review-expert.md`)

**Cuándo usar**: Para hacer o solicitar code reviews detallados.

**Propósito**:

- Standards específicos del proyecto ArabicaGC
- Identificación de anti-patrones críticos
- Optimizaciones y mejores prácticas
- Templates de feedback estructurado

**Resultado**: Código que cumple standards del proyecto.

## 📋 **CÓMO USAR LOS PROMPTS**

### **Método de Aplicación**

1. **Copia el prompt completo** del archivo `.md`
2. **Pégalo al inicio del chat**
3. **Agrega contexto específico** si es necesario
4. **Sigue la estructura** propuesta en el prompt

### **Combinación de Prompts**

- **Inicio de sesión**: Siempre usar `new-chat-initialization.md` primero
- **Problema específico**: Combinar con `debugging-troubleshooting.md`
- **Sesión enfocada MVP**: Usar `mvp-focus-session.md` después de inicialización
- **Review de código**: `code-review-expert.md` para PRs importantes

### **Personalización**

Cada prompt puede adaptarse:

- **Timeframe**: Ajustar duración según disponibilidad
- **Scope**: Enfocar en área específica (Backend/Frontend)
- **Experiencia**: Adaptar profundidad según nivel del developer

## 🛠️ **MEJORES PRÁCTICAS**

### **Antes de Usar un Prompt**

- ✅ Define objetivo específico de la sesión
- ✅ Estima tiempo disponible
- ✅ Ten claro el scope del trabajo
- ✅ Prepara información de contexto relevante

### **Durante la Sesión**

- ✅ Sigue la metodología propuesta en el prompt
- ✅ Documenta decisiones importantes
- ✅ Mantén enfoque en el objetivo
- ✅ Update status real del proyecto

### **Después de la Sesión**

- ✅ Actualiza `current-status.mdc` si hay progreso significativo
- ✅ Documenta blockers o próximos pasos
- ✅ Commit el trabajo completado
- ✅ Planifica próxima sesión

## 🔄 **EVOLUCIÓN DE PROMPTS**

### **Versioning**

Los prompts evolucionan con el proyecto:

- **v1.0**: Prompts básicos iniciales
- **v2.0**: Incorporan contexto modular y MVP focus
- **v3.0**: (Futuro) Post-MVP y scaling considerations

### **Feedback y Mejoras**

- Documenta qué prompts funcionan mejor
- Identifica gaps o prompts adicionales necesarios
- Refina prompts basado en resultados reales
- Comparte mejores prácticas con el equipo

## 🎨 **PROMPTS ADICIONALES RECOMENDADOS**

### **Futuros Prompts Sugeridos**

- **Performance Optimization**: Para sesiones de optimización
- **Security Audit**: Para revisiones de seguridad
- **Deployment Specialist**: Para configuración DevOps
- **User Testing**: Para validación con usuarios reales
- **Architecture Planning**: Para decisiones técnicas grandes
- **Refactoring Session**: Para limpieza de código técnico debt

### **Prompts de Dominio**

- **Stripe Integration**: Específico para pagos
- **Image Upload**: Para sistema de archivos
- **Dashboard Lab**: Para interfaz laboratorio
- **Store Migration**: Para migración de Cockpit a API

---

**📌 TIP**: Mantén esta biblioteca actualizada y agrega nuevos prompts según evolucione el proyecto. Los prompts efectivos son una inversión en productividad del equipo.
