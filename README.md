# 📁 FileBrowser Quantum - Gestor de Archivos Web Autohospedado

[![GitHub release](https://img.shields.io/github/v/release/genbyte/filebrowser-quantum-docker?include_prereleases&style=flat-square)](https://github.com/genbyte/filebrowser-quantum-docker/releases)
[![Docker Pulls](https://img.shields.io/docker/pulls/gtstef/filebrowser?style=flat-square)](https://hub.docker.com/r/gtstef/filebrowser)
[![License](https://img.shields.io/github/license/genbyte/filebrowser-quantum-docker?style=flat-square)](LICENSE)

## 📋 Descripción general

FileBrowser Quantum es una aplicación web de código abierto para gestionar archivos desde el navegador. Es un fork masivo del proyecto original filebrowser que añade características avanzadas manteniendo una instalación sencilla mediante un único binario o imagen Docker. Permite acceder y administrar archivos con una interfaz responsiva, soporte para múltiples fuentes de almacenamiento, autenticación mediante OIDC, LDAP, JWT, contraseña con 2FA y proxy, y una API documentada con Swagger. El proyecto está escrito en Go, licenciado bajo Apache-2.0 y se distribuye gratuitamente. Combina potencia y simplicidad: configuración por archivo YAML, búsqueda en tiempo real, miniaturas para oficina, vídeo, audio y modelos 3D, WebDAV, permisos granulares y compartición avanzada, todo en una imagen Docker de 180 MB con ffmpeg incluido.

## ✨ Características principales

- Múltiples fuentes de almacenamiento con reglas de inclusión y exclusión por ruta
- Autenticación flexible: OIDC, LDAP, JWT, contraseña con 2FA y autenticación por proxy
- Interfaz responsiva y personalizable con temas, marca propia y modo oscuro
- Configuración centralizada mediante un único archivo config.yaml
- Búsqueda eficiente en tiempo real con filtros por tamaño de archivo y carpeta
- Listado avanzado con miniaturas para documentos ofimáticos, vídeo, portadas de álbumes y modelos 3D
- Soporte WebDAV nativo y permisos granulares por usuario, grupo y ruta de origen
- Compartición altamente configurable con expiración, usuarios permitidos (incluyendo anónimos) y permisos de visualización, edición y subida
- API para desarrolladores con tokens de larga duración y documentación Swagger en /swagger
- Sin comandos de shell (funcionalidad eliminada por seguridad)

## 📋 Requisitos del sistema

- Arquitectura compatible con binarios Go (Linux, Windows, macOS)
- Mínimo 512 MB de RAM recomendados
- Docker (opcional, para despliegue en contenedor)
- ffmpeg incluido en la imagen Docker para generación de miniaturas de vídeo y audio

## 🐳 Instalación

### Docker Compose

```yaml
version: "3.8"
services:
  filebrowser:
    image: gtstef/filebrowser:latest
    container_name: filebrowser
    ports:
      - "8080:8080"
    volumes:
      - ./config:/config
      - ./data:/data
    restart: unless-stopped
```

### Binario independiente

```bash
wget https://github.com/gtsteffaniak/filebrowser/releases/download/v2.0.0/filebrowser-linux-amd64.tar.gz
tar -xzf filebrowser-linux-amd64.tar.gz
chmod +x filebrowser
./filebrowser --config /ruta/a/config.yaml
```

## ⚙️ Configuración

1. Crear el directorio de configuración y datos: `mkdir -p config data`
2. Montar los volúmenes `./config:/config` y `./data:/data` en el contenedor
3. Definir múltiples fuentes en `config.yaml` con rutas base, reglas include/exclude y permisos
4. Configurar autenticación OIDC, LDAP, JWT o contraseña con 2FA según necesidades
5. Habilitar WebDAV para montar el almacenamiento como unidad de red
6. Configurar plantillas de compartición con expiración, temas y permisos granulares

## 🚀 Primeros pasos

1. Clonar o descargar este repositorio y crear los directorios `config` y `data`
2. Ejecutar `docker compose up -d` para desplegar el contenedor
3. Acceder a `http://IP_DEL_SERVIDOR:8080` tras iniciar el contenedor
4. Crear el usuario administrador según la configuración o mediante la UI de inicialización
5. Explorar la documentación interactiva de la API en `http://IP_DEL_SERVIDOR:8080/swagger`
6. Configurar fuentes de almacenamiento y usuarios a través del archivo `config.yaml` o la interfaz web

## 💡 Casos de uso

- Gestor de archivos personal o familiar autohospedado
- Acceso remoto a archivos del servidor mediante navegador o WebDAV
- Compartición controlada de documentos con expiración y permisos granulares
- Integración en infraestructuras con autenticación corporativa (LDAP, OIDC, SSO)
- Previsualización y edición de archivos ofimáticos, multimedia y modelos 3D desde el navegador
- Desarrollo de aplicaciones que requieren API de gestión de archivos con tokens de larga duración

## 🔒 Acceso remoto seguro (opcional)

Para acceder de forma segura desde fuera de la red local se recomienda:
- Colocar un proxy inverso (Nginx Proxy Manager, Traefik, Caddy) con SSL/TLS (Let's Encrypt)
- Autenticación adicional mediante OIDC, LDAP o proxy
- Restringir el acceso al puerto 8080 mediante firewall o redes privadas (VPN, Tailscale, WireGuard)
- Habilitar 2FA en las cuentas de usuario

## 🛠️ Gestión y mantenimiento

### Actualización de la imagen Docker

```bash
docker compose pull
docker compose up -d
```

### Copia de seguridad de la configuración

```bash
tar -czf filebrowser-config-$(date +%F).tar.gz ./config
```

### Limpieza de miniaturas y caché

```bash
find /data/thumbnails -type f -mtime +30 -delete
```

## 📝 Licencia

Este proyecto está bajo la Licencia Apache-2.0. Consulta el archivo `LICENSE` para más detalles.

> 📖 Artículo original: [FileBrowser Quantum: Gestor de archivos web autohospedado](https://genbyte.blogspot.com/2026/12/filebrowser-quantum-gestor-de-archivos.html)