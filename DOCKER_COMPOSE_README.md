# Docker Compose Setup - Modo Desarrollo

Este docker-compose configura el stack de gimnasio para **desarrollo con hot-reload**:
- **PostgreSQL**: Usa tu contenedor `postgres16` existente (puerto 5432)
- **wsproxy**: Proxy WebSocket-to-TCP en el puerto 8080 (métricas en 2112)
- **gimnasio-dashboard**: Dashboard Next.js en modo desarrollo con hot-reload (puerto 3000)

## Características de Desarrollo

✅ **Hot-reload habilitado**: Los cambios en el código se reflejan automáticamente
✅ **Usa PostgreSQL existente**: Conecta a tu contenedor `postgres16` del host
✅ **Volúmenes montados**: El código se monta desde `../gimnasio-dashboard`
✅ **node_modules aislado**: Evita conflictos entre el host y el contenedor

## Prerequisitos

- Docker y Docker Compose instalados
- Contenedor PostgreSQL corriendo: `docker ps | grep postgres16`
- Credenciales de Firebase y otros servicios

## Configuración Inicial

1. **Crear archivo de variables de entorno:**
   ```bash
   cp .env.docker.example .env.docker
   ```

2. **Editar `.env.docker` con tus credenciales:**
   - Generar `AUTH_SECRET`: `openssl rand -base64 32`
   - Copiar credenciales de Firebase desde Firebase Console
   - (Opcional) Añadir credenciales de Wompi

3. **Iniciar los servicios:**
   ```bash
   docker-compose --env-file .env.docker up -d
   ```

   Nota: La primera vez instalará las dependencias automáticamente.

## Comandos Útiles

### Iniciar servicios
```bash
docker-compose up -d
```

### Ver logs
```bash
# Todos los servicios
docker-compose logs -f

# Un servicio específico
docker-compose logs -f gimnasio-dashboard
docker-compose logs -f wsproxy
docker-compose logs -f postgres
```

### Detener servicios
```bash
docker-compose down
```

### Detener y eliminar volúmenes (⚠️ borra la base de datos)
```bash
docker-compose down -v
```

### Reconstruir un servicio específico
```bash
docker-compose up -d --build gimnasio-dashboard
```

### Ejecutar comandos en un contenedor
```bash
# Acceder a PostgreSQL
docker-compose exec postgres psql -U postgres -d gimnfit-stagging

# Shell en el dashboard
docker-compose exec gimnasio-dashboard sh

# Ver estadísticas de contenedores
docker-compose stats
```

## Acceso a los Servicios

- **Dashboard**: http://localhost:3000 (hot-reload habilitado)
- **PostgreSQL**: localhost:5432 (tu contenedor existente `postgres16`)
  - Usuario: `postgres`
  - Contraseña: `123456`
  - Base de datos: `gimnfit-stagging`
- **wsproxy**: ws://localhost:8080/v1?address=host.docker.internal:5432
- **Métricas Prometheus**: http://localhost:2112/metrics

## Estructura de Red

- Los servicios se conectan a PostgreSQL en el host usando `host.docker.internal`
- No hay red interna de Docker, todo se conecta al host
- Ideal para desarrollo ya que puedes acceder a todos los servicios directamente

## Persistencia de Datos

### Bind Mounts:
- `../gimnasio-dashboard`: Todo el código fuente (hot-reload)

### Volúmenes Docker:
- `gimnasio_node_modules`: node_modules aislado del host
- `gimnasio_next`: Build cache de Next.js (.next/)

Esto permite que los cambios en tu código se reflejen instantáneamente sin reconstruir la imagen.

## Hot-Reload en Acción

Simplemente edita cualquier archivo en `../gimnasio-dashboard` y Next.js recargará automáticamente:

```bash
# Ver los logs en tiempo real
docker-compose logs -f gimnasio-dashboard
```

Verás mensajes como:
- `✓ Compiled /app/page.tsx in XXXms`
- `⚠ Fast Refresh had to perform a full reload`

## Troubleshooting

### El dashboard no puede conectarse a la base de datos
```bash
# 1. Verificar que postgres16 esté corriendo en el host
docker ps | grep postgres16

# 2. Verificar conectividad desde el dashboard
docker-compose exec gimnasio-dashboard sh
ping host.docker.internal
```

### Cambios en el código no se reflejan
```bash
# Reiniciar el servicio (no necesita rebuild)
docker-compose restart gimnasio-dashboard

# Ver logs para diagnosticar
docker-compose logs -f gimnasio-dashboard
```

### Error "Cannot find module" después de instalar paquetes
```bash
# Reinstalar dependencias en el contenedor
docker-compose exec gimnasio-dashboard npm install

# O reiniciar el contenedor
docker-compose restart gimnasio-dashboard
```

### Error con Firebase Private Key
Asegúrate de que la clave privada en `.env.docker` esté correctamente escapada:
```bash
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nYOUR_KEY_HERE\n-----END PRIVATE KEY-----\n"
```

### Reiniciar desde cero
```bash
# Detener todo y eliminar volúmenes
docker-compose down -v

# Eliminar imágenes
docker-compose down --rmi all

# Reconstruir todo
docker-compose up -d --build
```

## Instalando Nuevas Dependencias

Si necesitas instalar nuevos paquetes npm:

**Opción 1: Dentro del contenedor (recomendado)**
```bash
docker-compose exec gimnasio-dashboard npm install nombre-paquete
docker-compose restart gimnasio-dashboard
```

**Opción 2: En el host y sincronizar**
```bash
cd ../gimnasio-dashboard
npm install nombre-paquete
docker-compose restart gimnasio-dashboard
```

## Desarrollo Alternativo

Si prefieres ejecutar Next.js localmente (sin Docker):

```bash
# Solo levantar wsproxy
docker-compose up -d wsproxy

# En otra terminal, en el directorio gimnasio-dashboard
cd ../gimnasio-dashboard
npm run dev
```

## Producción

Para producción, considera:

1. **Cambiar credenciales**: Usar secretos seguros en `.env.docker`
2. **HTTPS**: Configurar un reverse proxy (nginx, Caddy, Traefik)
3. **Backups**: Implementar backups automáticos de PostgreSQL
4. **Monitoring**: Usar las métricas de Prometheus del wsproxy
5. **Logs**: Configurar log rotation o enviar logs a un servicio centralizado

### Ejemplo de backup de PostgreSQL:
```bash
# Crear backup
docker-compose exec postgres pg_dump -U postgres gimnfit-stagging > backup_$(date +%Y%m%d_%H%M%S).sql

# Restaurar backup
docker-compose exec -T postgres psql -U postgres gimnfit-stagging < backup.sql
```
