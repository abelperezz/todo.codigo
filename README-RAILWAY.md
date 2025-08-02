# TuCita.IA - Despliegue en Railway

## 🚀 Configuración para Railway

### Variables de Entorno Requeridas

En Railway, configura estas variables de entorno:

```bash
# Base de datos (Railway PostgreSQL)
DATABASE_URL=postgresql://usuario:password@host:puerto/database

# Stripe
STRIPE_SECRET_KEY=sk_live_...

# Gmail (para entrega automática)
GMAIL_USER=tu-email@gmail.com
GMAIL_APP_PASSWORD=tu-app-password

# Entorno
NODE_ENV=production
```

### 📦 Pasos para Deploy

1. **Conecta tu repositorio a Railway**
   - Sube tu código a GitHub
   - Conecta el repo en Railway

2. **Configura la base de datos PostgreSQL**
   - Agrega PostgreSQL addon en Railway
   - La variable DATABASE_URL se configura automáticamente

3. **Configura las variables de entorno**
   - Ve a Settings > Environment
   - Agrega todas las variables listadas arriba

4. **Dominio personalizado**
   - Ve a Settings > Domains
   - Agrega tu dominio personalizado
   - Configura los DNS records que te proporcione Railway

### 🛠️ Comandos de Build

Railway detectará automáticamente:
- `npm install` para instalar dependencias
- `npm run build` para construir la aplicación
- `npm run start` para ejecutar en producción

### 📊 Costos Estimados en Railway

- **Starter Plan**: $5/mes
- **Developer Plan**: $20/mes (recomendado)
- Base de datos PostgreSQL incluida
- Dominio personalizado incluido
- SSL automático

### ✅ Verificación Post-Deploy

Después del deploy, verifica:
- [ ] Landing page carga correctamente
- [ ] Formulario de checkout funciona
- [ ] Integración con Stripe activa
- [ ] Entrega de emails automática
- [ ] Dominio personalizado funcionando

### 🔧 Troubleshooting

Si tienes problemas:
1. Revisa los logs en Railway Dashboard
2. Verifica que todas las variables de entorno estén configuradas
3. Confirma que la base de datos esté conectada
4. Prueba el flujo completo de compra

¡Tu aplicación TuCita.IA estará lista para producción!