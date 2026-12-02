# Implantación de Aplicaciones Web (0376) — ASIR 2º

## Bloque RA3: Administración de gestores de contenidos (WordPress)

Este es mi repositorio para las prácticas del bloque RA3. Aquí tengo montado el entorno con Docker Compose y los scripts que he ido creando para levantar, mantener, actualizar y auditar mi instalación de **WordPress** sobre un stack LEMP (**Linux, Nginx, MariaDB y PHP-FPM**).

## Cómo está montado el stack

Todo corre en contenedores definidos en `docker-compose.yml`, divididos en cuatro partes:

* **Servidor Web (`nginx`):** Hace de proxy inverso, sirve los estáticos y pasa las peticiones PHP al contenedor de WordPress. Guarda los logs de acceso y errores en `./logs/`.
* **Aplicación (`wordpress`):** Corre **PHP 8.4-FPM** y ejecuta el código de WordPress desde un volumen persistente.
* **Base de datos (`db`):** Un contenedor **MariaDB** con los datos del sitio, entradas, usuarios y configuración.
* **WP-CLI (`wp` / `wordpress:cli-php8.4`):** Uso el script `./wp` como atajo para lanzar comandos de WP-CLI sin tener que meterme dentro del contenedor cada vez.

## Estructura de carpetas

```text
.
├── docker-compose.yml       # Definición de los contenedores, redes y volúmenes
├── nginx/                   # Configuración del virtual host y logs de Nginx
├── scripts/                 # Scripts propios de administración
│   ├── backup.sh            # Copia de seguridad completa (BD + ficheros)
│   ├── restore.sh           # Restauración de copias
│   └── informe-accesos.sh   # Resumen de logs por consola e informe HTML con GoAccess
├── wp                       # Wrapper para ejecutar WP-CLI
├── INFORME_RA3.md           # Memoria de las prácticas, pruebas y resultados
└── README.md                # Este archivo
```

> **Sobre los archivos que no subo a Git:** En el `.gitignore` tengo excluidas las carpetas `backups/`, `logs/`, `informes/` y `exportaciones/` para no llenar el repositorio con volcados pesados ni registros locales.

## Cómo arrancar el entorno

1. **Levantar los contenedores:**
   ```bash
   docker compose up -d
   ```

2. **Comprobar que todo está arriba y ver versiones:**
   ```bash
   docker compose ps
   docker compose exec wordpress php -v
   ./wp core version --extra
   ```

3. **URLs de acceso:**
   * **Web pública:** `http://localhost:8080`
   * **Panel de administración:** `http://localhost:8080/wp-admin`
   * **Feed RSS:** `http://localhost:8080/feed/`

## Chuleta de administración y mantenimiento

### Copias de seguridad
Siempre antes de tocar nada o actualizar, lanzo una copia de seguridad:
```bash
./scripts/backup.sh
```

Si algo rompe y toca volver atrás, restauro indicando la fecha y hora del backup:
```bash
./scripts/restore.sh AAAAMMDD-HHMMSS
```

### Actualizaciones por capas
Para actualizar sin riesgos trabajo sobre una rama aparte (`ra3-actualizacion`) y voy capa por capa:
1. **Plugins:** `./wp plugin update --all --dry-run` y luego `./wp plugin update --all`
2. **Imagen de PHP:** Cambio la versión en `docker-compose.yml`, hago `docker compose pull` y recreo con `docker compose up -d`
3. **Núcleo de WordPress:** `./wp core update --minor`, `./wp core update-db` y compruebo integridad con `./wp core verify-checksums`

### Informes de acceso
Para sacar las estadísticas de visitas y ver los intentos de login desde el log de Nginx:
```bash
./scripts/informe-accesos.sh
```
Esto me saca un resumen rápido en la terminal y me deja un reporte visual en `informes/accesos_AAAAMMDD-HHMM.html` generado con GoAccess.

## Memoria del bloque

Todas las capturas, explicaciones de los pasos, análisis de los logs (cruzando Nginx con *Simple History*) y las tablas de versiones están recogidas en [`INFORME_RA3.md`](INFORME_RA3.md).