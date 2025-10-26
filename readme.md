# n8n en Render

Instancia auto-hospedada de n8n desplegada en Render con PostgreSQL.

## Características
- ✅ Imagen Docker oficial de n8n
- ✅ Base de datos PostgreSQL
- ✅ Autenticación básica
- ✅ SSL automático
- ✅ Health checks configurados

## Configuración Post-Deploy
Después del despliegue, configura:
1. La variable `WEBHOOK_URL` con tu URL de Render
2. Configura un servicio de keep-alive (UptimeRobot)

## Acceso
URL: https://tu-servicio.onrender.com
Usuario: [el que configuraste]
Contraseña: [la que configuraste]