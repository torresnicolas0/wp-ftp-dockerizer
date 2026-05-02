# wp-ftp-dockerizer

Herramienta para clonar un WordPress desde una carpeta remota por FTP/FTPS, exportar su base de datos desde el propio hosting y generar un Docker local listo para ejecutar.

## Requisitos

- `lftp`
- `curl`
- `docker` con Compose v2

Opcional:

- `php`, solo para validar sintaxis del exportador antes de subirlo.

## Configuración

```sh
cp .env.example .env
```

Completar como mínimo:

```env
FTP_USER=
FTP_DOMAIN=
FTP_PASSWORD=
FTP_REMOTE_PATH=/www
REMOTE_PUBLIC_URL=https://example.com
PROJECT_DIR=./local-wordpress
LOCAL_PORT=8080
```

`REMOTE_PUBLIC_URL` debe apuntar al dominio público que sirve la carpeta configurada en `FTP_REMOTE_PATH`. La herramienta sube temporalmente un exportador PHP a esa carpeta, lo invoca por HTTP(S), descarga el `.sql.gz` resultante y luego borra ambos archivos remotos.

## Uso

```sh
./bin/wp-ftp-dockerize --env .env
```

Al terminar:

```sh
cd ./local-wordpress
docker compose up -d
```

Si `RUN_DOCKER_UP=true`, el script ya levanta Docker automáticamente.

## Qué genera

Dentro de `PROJECT_DIR`:

- `site/`: copia local del WordPress remoto.
- `db/wordpress.sql.gz`: dump comprimido de la base.
- `docker-compose.yml`: WordPress + MariaDB + WP-CLI.
- `docker/php.ini`: ajustes PHP locales.
- `README.md`: instrucciones del entorno generado.

## Notas de seguridad

El exportador remoto se genera con nombre y token aleatorios. No guarda credenciales propias: lee `wp-config.php` en el servidor. Por defecto se elimina del servidor junto con el dump remoto al finalizar.

No subas `.env`, dumps SQL ni copias completas de WordPress a repositorios públicos.
