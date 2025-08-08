# DevOps - ArabicaGC VPS Infrastructure

## 🎯 **Estrategia de Infraestructura**

**Decisión**: Migración de Supabase + Vercel → VPS Self-Hosted + Coolify

**Beneficios**:

- Control total de infraestructura
- Costos predecibles
- Sin vendor lock-in
- Escalabilidad manual

## 🛠️ **Stack Tecnológico**

### **Desarrollo Local**

- **Base de Datos**: PostgreSQL local
- **Archivos**: Sistema de archivos local
- **Servidor**: Next.js dev server

### **Producción VPS**

- **Orchestrator**: [Coolify](https://coolify.io/)
- **Base de Datos**: PostgreSQL en VPS
- **Archivos**: Storage local VPS
- **Proxy**: Nginx (vía Coolify)
- **SSL**: Let's Encrypt automático
- **Monitoring**: Coolify built-in

## 📋 **Tareas Pendientes**

### **Inmediatas**

- [ ] Configurar PostgreSQL local para desarrollo
- [ ] Actualizar conexiones BD en código
- [ ] Documentar schema de archivos para VPS
- [ ] Crear scripts de migración/backup

### **Pre-Deployment**

- [ ] Contratar VPS (especificaciones por definir)
- [ ] Configurar Coolify en VPS
- [ ] Configurar PostgreSQL en VPS
- [ ] Setup dominio y DNS
- [ ] Configurar backups automáticos

### **Post-Deployment**

- [ ] Migrar datos de desarrollo a producción
- [ ] Configurar monitoring y alertas
- [ ] Documentar procesos de backup/restore
- [ ] Setup CI/CD pipelines

## 🔧 **Configuraciones**

### **Variables de Entorno**

```bash
# Desarrollo
DATABASE_URL="postgresql://user:password@localhost:5432/arabicagc_dev"
UPLOAD_PATH="/uploads"

# Producción
DATABASE_URL="postgresql://user:password@vps-ip:5432/arabicagc_prod"
UPLOAD_PATH="/var/www/arabicagc/uploads"
```

### **Docker Configuration** (para Coolify)

```dockerfile
# Pendiente: Configurar Dockerfile optimizado para producción
```

## 📊 **Especificaciones VPS Recomendadas**

**Mínimo MVP**:

- CPU: 2 cores
- RAM: 4GB
- Storage: 50GB SSD
- Bandwidth: 2TB/mes

**Escalabilidad**:

- CPU: 4-8 cores
- RAM: 8-16GB
- Storage: 100-200GB SSD
