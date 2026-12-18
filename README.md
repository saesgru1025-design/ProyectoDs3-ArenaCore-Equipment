# ArenaCore - Equipment Service

Microservicio de Implementos Deportivos: catálogo, stock con bloqueo pesimista, kardex inmutable, préstamos ligados a `sesionJuegoId` y devoluciones con reporte de daños o pérdidas.

Es la fuente de verdad de este microservicio y es autocontenido: incluye su código, `Dockerfile`, `pom.xml`, migraciones Flyway, script de inicialización de su base de datos y su propio `docker-compose.yml`.

## Especificaciones técnicas

| Elemento | Valor |
| --- | --- |
| Java | 21 |
| Framework | Spring Boot 3.5.14 |
| Puerto de la app | `8082` |
| Base de datos | PostgreSQL 16 — `db_equipment` (puerto host `55435`) |
| Migraciones Flyway | `V1`–`V3` |
| Healthcheck | `GET /actuator/health` |
| Contrato API | [openapi.yaml](./openapi.yaml) |
| Red Docker compartida | `arenacore-net` (externa) |

## Ejecución aislada (servicio + su BD)

Requisitos: Docker Engine y Docker Compose v2.20+ (o Podman con proveedor Compose).

```bash
# Una sola vez en el host: red compartida para que los 4 servicios se resuelvan por hostname
docker network create arenacore-net

# Opcional: personalizar puertos/credenciales (los defaults funcionan sin .env)
cp .env.example .env

docker compose up --build -d
docker compose ps
curl http://localhost:8082/actuator/health
```

Detener sin borrar datos:

```bash
docker compose down
```

Detener y borrar datos (arranque limpio):

```bash
docker compose down -v
```

Al arrancar, `docker/postgres/init-equipment.sh` crea los roles `equipment_migrator` (Flyway) y `equipment_app` (JPA) desde variables de entorno y aplica sus permisos. Flyway ejecuta `V1`–`V3` automáticamente.

### Comportamiento cuando faltan otros servicios

Equipment arranca y responde `/actuator/health` con solo su base de datos. Las llamadas salientes se resuelven por hostnames de `arenacore-net`:

| Destino | Variable | Uso |
| --- | --- | --- |
| Identity | `ARENACORE_IDENTITY_URL` | Obtener token `SERVICE_INTERNAL` |
| Identity (JWKS) | `ARENACORE_SECURITY_JWKS_URI` | Validar los JWT de usuarios y de servicios |
| Courts | `ARENACORE_COURTS_URL` | Validar que la sesión de juego esté `ACTIVA` o `LIQUIDACION_SOLICITADA` antes de un préstamo |

Si un servicio destino no está disponible, la llamada falla de forma controlada con `503` (servicio no disponible) o `502` (respuesta inválida del destino) en formato JSON de error; el proceso de Equipment no se cae y sigue respondiendo en los endpoints que no dependen de ese servicio. Si cambias el puerto de Identity o Courts en sus `.env`, actualiza estas URLs.

> Para levantar los 4 servicios juntos usa el Umbrella Workspace (`ProyectoDs3-ArenaCore`). No ejecutes a la vez el compose de este repo y el del Umbrella: los nombres de contenedor y puertos son fijos y colisionarían.

## Variables de entorno

Copia `.env.example` a `.env` (nunca versiones `.env`). Todos tienen valores por defecto en `docker-compose.yml`.

| Variable | Default | Uso |
| --- | --- | --- |
| `EQUIPMENT_PORT` | `8082` | Puerto host → 8082 del contenedor |
| `DB_EQUIPMENT_PORT` | `55435` | Puerto host → 5432 de PostgreSQL |
| `POSTGRES_SUPERUSER` / `POSTGRES_SUPERUSER_PASSWORD` | `postgres` / `arenacore_pg_root` | Usuario maestro de inicialización |
| `EQUIPMENT_MIGRATOR_USER` / `EQUIPMENT_MIGRATOR_PASSWORD` | `equipment_migrator` / `equipment_mig_pass` | Rol DDL de Flyway |
| `EQUIPMENT_APP_USER` / `EQUIPMENT_APP_PASSWORD` | `equipment_app` / `equipment_app_pass` | Rol de aplicación JPA |
| `ARENACORE_SECURITY_JWKS_URI` | `http://identity-service:8081/.well-known/jwks.json` | JWKS de Identity |
| `ARENACORE_IDENTITY_URL` | `http://identity-service:8081` | Base URL de Identity |
| `ARENACORE_COURTS_URL` | `http://courts-service:8080` | Base URL de Courts |
| `INTERNAL_CLIENT_EQUIPMENT_SECRET` | `equipment-internal-secret-2026` | Secreto del cliente `equipment-service` |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:5173` | Orígenes CORS permitidos |

> **Secreto compartido:** `INTERNAL_CLIENT_EQUIPMENT_SECRET` debe coincidir exactamente con `INTERNAL_CLIENT_EQUIPMENT_SECRET` en el repo Identity. Identity sincroniza el hash de ese cliente en cada arranque.

Los valores por defecto son solo para desarrollo local. Cámbialos antes de cualquier despliegue compartido.

## Resiliencia de tokens de servicio

`ServiceTokenClient` obtiene el token `SERVICE_INTERNAL` de Identity y lo cachea hasta poco antes de expirar. Si una llamada interna responde `401` (por ejemplo, porque Identity rotó su clave o se reinició), invalida el token cacheado y reintenta la llamada **una sola vez** con un token nuevo.

## Pruebas

```bash
docker run --rm -v "$PWD":/app:Z -w /app maven:3.9-eclipse-temurin-21 mvn test
```

## Solución de problemas

- **Red no encontrada:** ejecuta `docker network create arenacore-net`.
- **Fedora/SELinux:** los bind mounts del compose usan `:Z` para reetiquetar el contexto SELinux. Con Podman usa un proveedor Compose compatible (`podman compose` o `docker-compose`).
- **Conflicto de puertos:** ajusta `EQUIPMENT_PORT` o `DB_EQUIPMENT_PORT` en tu `.env`.
- **Cambios en `init-equipment.sh` no se aplican:** los scripts de inicialización solo corren con el volumen de datos vacío; usa `docker compose down -v` y vuelve a subir.
