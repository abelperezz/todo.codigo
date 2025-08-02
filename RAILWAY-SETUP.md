# TuCita.IA - Setup Mínimo para Railway

## Archivos Necesarios
✅ `railway.json` - Creado
✅ `package.json` - Ya existe
✅ Tu código completo

## Variables de Entorno en Railway
Configura estas en Railway > Settings > Environment:

```
NODE_ENV=production
DATABASE_URL=postgresql://...  (Se configura automáticamente con PostgreSQL addon)
STRIPE_SECRET_KEY=sk_live_...
GMAIL_USER=tu-email@gmail.com
GMAIL_APP_PASSWORD=tu-password-app
PORT=5000
```

## Pasos Simples
1. Sube código a GitHub
2. Conecta en railway.app
3. Agrega PostgreSQL addon
4. Configura variables de entorno
5. Deploy automático

¡Listo para producción!