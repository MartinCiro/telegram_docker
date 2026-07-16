# Telegram-Container Docker Environment

Un entorno de **Telegram Desktop** accesible completamente a través del navegador web, ejecutado dentro de un contenedor Docker basado en la imagen oficial de LinuxServer.io. Utiliza una pila moderna (Wayland/Selkies) para ofrecer una experiencia de escritorio fluida, persistente y con baja latencia.

## 🚀 Características

- **Telegram Desktop en el navegador**: Interfaz gráfica completa accesible vía web.
- **Persistencia de datos**: Tu sesión, chats, medios y configuraciones se guardan en un volumen Docker, sobreviviendo a reinicios y actualizaciones de la imagen.
- **Rendimiento optimizado**: Soporte nativo para aceleración por hardware (GPU) y codificación de video de baja latencia (cuando el host lo permite).
- **Gestión de permisos**: Variables `PUID` y `PGID` para evitar conflictos de propiedad en los archivos del volumen.

## 📦 Requisitos

- Docker y Docker Compose instalados en el host.
- Un navegador web moderno (Chrome, Firefox, Edge, Safari) que soporte WebCodecs (requerido para la transmisión fluida de video/llamadas).
- **⚠️ IMPORTANTE**: El acceso debe ser estrictamente a través de **HTTPS**. Los navegadores modernos bloquean funcionalidades críticas de escritorio web (como WebCodecs y WebRTC) en conexiones HTTP no seguras.

## 🛠️ Configuración

### 1. Crea la carpeta del proyecto

```bash
mkdir telegram-container && cd telegram-container
```

### 2. Configura las variables de entorno

Crea un archivo `.env` en la raíz del proyecto para personalizar la ejecución de forma segura:

```bash
nano .env
```

Pega la siguiente configuración (ajusta los valores según tu sistema). Los siguientes son los valores por defecto:

```env
# Obtén tus IDs ejecutando el comando `id` en tu terminal del host
PUID=1000
PGID=1000
# Zona horaria (ej. America/Bogota, Europe/Madrid, America/Mexico_City)
TZ=America/Bogota
```

### 3. Archivo `docker-compose.yml`

Crea el archivo `docker-compose.yml` con la siguiente configuración:

```yaml
services:
  telegram:
    image: lscr.io/linuxserver/telegram:latest
    container_name: telegram
    environment:
      - PUID=${PUID:-1000}        
      - PGID=${PGID:-1000}
      - TZ=${TZ:-America/Bogota}
      # Descomenta la siguiente línea si tu CPU es antigua y no soporta instrucciones AVX2
      # - PIXELFLUX_WAYLAND=false
    volumes:
      - telegram-data:/config
    ports:
      - "3001:3001"
    shm_size: "1gb"
    restart: unless-stopped
    deploy:
      resources:
        limits:
          cpus: '1.5'
          memory: 2048M
        reservations:
          memory: 512M

volumes:
  telegram-data:
    driver: local
```

## 🔧 Variables de entorno

| Variable | Valor por defecto | Descripción |
|----------|-------------------|-------------|
| `PUID` | `1000` | ID de usuario del host para mapear permisos correctos en el volumen. |
| `PGID` | `1000` | ID de grupo del host para mapear permisos correctos en el volumen. |
| `TZ` | `America/Bogota` | Zona horaria del contenedor. |
| `PIXELFLUX_WAYLAND` | `true` (implícito) | Si tu CPU no tiene instrucciones AVX2 (ej. Intel anteriores a 2013 o ciertos VPS baratos), cámbialo a `false` para forzar el modo X11 heredado y evitar crashes. |

## 🏃 Uso

### Iniciar el contenedor

```bash
docker compose up -d
```

### Acceder a Telegram

Abre tu navegador y ve a:

```text
https://<IP_DE_TU_SERVIDOR_O_DOMINIO>:3001
```

> **🔒 Nota sobre el certificado SSL**: La imagen utiliza un certificado autofirmado por defecto. Tu navegador mostrará una advertencia de seguridad ("Su conexión no es privada" o "ERR_CERT_AUTHORITY_INVALID"). Esto es **esperado y seguro** en este contexto. Debes hacer clic en "Avanzado" y "Aceptar el riesgo y continuar" para que la interfaz funcione correctamente.

### Comandos útiles

```bash
# Ver logs del contenedor en tiempo real
docker compose logs -f

# Detener y eliminar el contenedor (los datos en el volumen 'telegram-data' se conservan)
docker compose down

# Reiniciar el contenedor
docker compose restart

# Acceder a la terminal interna del contenedor (bash)
docker exec -it telegram /bin/bash

# Generar contenedor del proyecto
docker compose up -d
```

## 🔧 Solución de problemas (Troubleshooting)

- **La página no carga o da "ERR_CONNECTION_TIMED_OUT"**: Verifica que el puerto `3001` esté abierto en el firewall de tu proveedor de VPS (Security Groups / Firewalls) y en el firewall local del SO (ej. `sudo ufw allow 3001/tcp`).
- **Pantalla negra o el contenedor se reinicia constantemente (Crash Loop)**: Es muy probable que tu CPU no soporte las instrucciones AVX2 requeridas por el stack Wayland moderno. Edita el `docker-compose.yml`, descomenta `- PIXELFLUX_WAYLAND=false`, y ejecuta `docker compose up -d` nuevamente.
- **El texto o la interfaz se ven borrosos**: En la barra lateral de la interfaz web de Selkies, busca la configuración de codificación y activa "FullColor 4:4:4" o cambia a modo de codificación JPEG.

## ⚠️ Consideraciones de seguridad

- **Exposición a Internet**: Si planeas acceder a esto desde fuera de tu red local, **no expongas el puerto 3001 directamente al público**. Se recomienda encarecidamente colocar el contenedor detrás de un Reverse Proxy (como Nginx Proxy Manager, Traefik o SWAG) con un certificado SSL válido (Let's Encrypt) y autenticación adicional.
- **Túnel SSH (Método más seguro y recomendado)**: La forma más segura de acceder sin configurar un proxy es mediante un túnel SSH desde tu máquina local:
  ```bash
  ssh -L 3001:localhost:3001 usuario@tu_vps
  ```
  Luego accede en tu navegador local a `https://localhost:3001`.

## 📄 Licencia y Soporte

Este proyecto utiliza la imagen oficial mantenida por [LinuxServer.io](https://docs.linuxserver.io/images/docker-telegram).

- Documentación oficial de la imagen: [LinuxServer.io - Telegram](https://docs.linuxserver.io/images/docker-telegram)
- Soporte de la comunidad: [LinuxServer.io Discord](https://discord.gg/linuxserver)
