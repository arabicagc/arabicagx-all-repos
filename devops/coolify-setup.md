# Coolify Setup Guide - ArabicaGC

## 🎯 **¿Por qué Coolify?**

Coolify es la alternativa self-hosted perfecta a Heroku/Netlify/Vercel con:

- **Push to deploy** automático con Git
- **SSL automático** con Let's Encrypt
- **Base de datos PostgreSQL** incluida
- **Monitoreo** y alertas built-in
- **API robusta** para automatización
- **Terminal en tiempo real** desde browser

## 🚀 **Configuración Inicial**

### **1. Instalación en VPS**

```bash
# Instalar Coolify (cuando tengamos el VPS)
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash
```

### **2. Configuración Base de Datos**

```bash
# PostgreSQL será manejado por Coolify
# Variables de conexión automáticas
```

### **3. Configuración Aplicación**

**Apps a deployar**:

- `apps/api` - Backend Next.js
- `apps/arabica-old` - Frontend Nuxt.js
- `apps/laboratorio` - Dashboard Lab
- PostgreSQL Database

### **4. Variables de Entorno**

```bash
# Para apps/api
DATABASE_URL=postgresql://[auto-generated-by-coolify]
JWT_SECRET=[to-be-configured]
UPLOAD_PATH=/var/www/uploads

# Para apps/arabica-old
NUXT_API_BASE_URL=https://api.arabicagc.com
```

## 🔧 **Configuración por Aplicación**

### **Backend API** (`apps/api`)

- **Tipo**: Next.js Application
- **Puerto**: 3001
- **Build Command**: `yarn build`
- **Start Command**: `yarn start`
- **Healthcheck**: `/api/health`

### **Frontend Nuxt** (`apps/arabica-old`)

- **Tipo**: Nuxt.js Application
- **Puerto**: 3000
- **Build Command**: `yarn build`
- **Start Command**: `yarn preview`
- **SSR**: Habilitado

### **Dashboard Laboratorio** (`apps/laboratorio`)

- **Tipo**: Next.js Application
- **Puerto**: 3002
- **Build Command**: `yarn build`
- **Start Command**: `yarn start`

## 📊 **Monitoreo y Alertas**

### **Métricas a Monitorear**

- CPU y RAM usage
- Disk space
- Database connections
- Response times
- Error rates

### **Alertas**

- **Discord/Telegram**: Para notificaciones
- **Email**: Para alertas críticas
- **Webhooks**: Para integración CI/CD

## 🔄 **CI/CD Pipeline**

### **Git Integration**

- **Repository**: GitHub (arabica-mono-repo)
- **Branch**: `main` para producción
- **Auto-deploy**: Push to main → auto deploy
- **Environment**: Variables manejadas por Coolify

### **Deploy Process**

1. Push to `main` branch
2. Coolify detecta cambios
3. Build automático
4. Health check
5. Switch traffic si OK
6. Notificación resultado

## 🔐 **Backup Strategy**

### **Base de Datos**

- **Automático**: Backups diarios configurados en Coolify
- **Storage**: S3-compatible (o local VPS)
- **Retención**: 30 días

### **Archivos Uploaded**

- **Manual**: Scripts de backup usando rsync
- **Frecuencia**: Diario
- **Destino**: Storage separado o S3

## 📋 **Tareas Coolify Pendientes**

### **Pre-Setup**

- [ ] Contratar VPS con especificaciones mínimas
- [ ] Configurar dominio principal (arabicagc.com)
- [ ] Configurar subdominios (api.arabicagc.com, lab.arabicagc.com)

### **Setup Inicial**

- [ ] Instalar Coolify en VPS
- [ ] Configurar PostgreSQL database
- [ ] Setup Git integration con GitHub
- [ ] Configurar SSL automático
- [ ] Configurar monitoreo básico

### **Apps Deployment**

- [ ] Deploy apps/api backend
- [ ] Deploy apps/arabica-old frontend
- [ ] Deploy apps/laboratorio dashboard
- [ ] Configurar variables de entorno
- [ ] Setup health checks

### **Optimización**

- [ ] Configurar CDN para assets estáticos
- [ ] Setup Redis para sessions (opcional)
- [ ] Configurar log aggregation
- [ ] Setup alertas personalizadas
