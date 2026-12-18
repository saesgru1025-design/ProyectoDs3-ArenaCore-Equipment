# ArenaCore — Equipment Service

Microservicio de **Implementos Deportivos, Inventario, Kardex, Préstamos y Devoluciones** de la plataforma **ArenaCore**.

Administra el catálogo de artículos deportivos, el control estricto de stock con **bloqueo pesimista (`PESSIMISTIC_WRITE`)**, el registro inmutable de movimientos (**kardex**), los préstamos vinculados a una sesión de juego válida en `Courts` y las devoluciones con reporte de daños o pérdidas para que `Billing` pueda cobrar los alquileres y reposiciones correspondientes.

Este repositorio es autocontenido: incluye el código fuente, `Dockerfile`, `pom.xml`, migraciones Flyway, script de inicialización de PostgreSQL, contrato OpenAPI y su propio `docker-compose.yml`.

---

## ¿Qué hace este microservicio?

1. **Catálogo de implementos y categorías**
   - Permite al `ADMINISTRADOR` dar de alta implementos vinculados a una categoría (`BALONES`, `PETOS`, `GUANTES`, `CONOS`, `ESCALERAS`) y a un `codigoTarifa` (referencia comercial hacia `Billing`).
   - Permite consultar todo el catálogo o únicamente los implementos activos con stock disponible (`> 0`).
2. **Control de stock con bloqueo pesimista**
   - Separa el inventario en `stock_total`, `stock_disponible` y `stock_mantenimiento`.
   - Usa `@Lock(LockModeType.PESSIMISTIC_WRITE)` (`findByIdForUpdate`) en ajustes, préstamos y devoluciones para evitar sobreventa o carreras bajo concurrencia.
   - Permite ajustes administrativos: `ENTRADA`, `COMPRA`, `BAJA_DETERIORO` y `REINGRESO_MANTENIMIENTO`.
3. **Kardex inmutable (`movimientos_inventario`)**
   - Cada variación de stock genera un asiento con tipo de movimiento (`ENTRADA_INICIAL`, `ENTRADA`, `COMPRA`, `BAJA_DETERIORO`, `REINGRESO_MANTENIMIENTO`, `SALIDA_PRESTAMO`, `RETORNO_BUENO`, `BAJA_DANO`, `BAJA_PERDIDA`), cantidad, `stock_anterior`, `stock_nuevo`, usuario responsable y observación.
4. **Préstamos ligados a sesión de juego**
   - Antes de descontar stock, `PrestamoOrchestratorService` valida síncronamente contra `Courts` (`GET /internal/v1/sesiones-juego/{id}`) que la sesión exista y esté en estado `ACTIVA` o `LIQUIDACION_SOLICITADA` — ejecutando la llamada HTTP **fuera de `@Transactional`** (`ADR-006`).
   - Exige cabecera `Idempotency-Key` persistida en `idempotency_records` para evitar entregar stock dos veces por reintentos.
5. **Devoluciones con conciliación exacta y reporte de novedades**
   - Al devolver un préstamo `ACTIVO`, exige que para cada ítem se cumpla: `cantidadDevueltaBuena + cantidadDanada + cantidadPerdida == cantidadEntregada`.
   - Las unidades **buenas** vuelven a `stock_disponible`; las **dañadas** pasan a `stock_mantenimiento`; las **perdidas** se descuentan de `stock_total`.
   - Marca el préstamo como `DEVUELTO` o `DEVUELTO_CON_NOVEDAD` (y cada detalle como `BUENO`, `DANADO` o `PERDIDO`).
6. **Resumen de cargos para liquidación**
   - Expone el endpoint interno `GET /internal/v1/prestamos/sesion/{sesionId}/cargos` consumido por `Courts` al liquidar una sesión.
   - Devuelve si aún existen préstamos `ACTIVOS` (`tienePrestamosActivos`, lo que bloquea la liquidación en `Courts`) y las cantidades agrupadas por `codigoTarifa` (prestadas, dañadas y perdidas).

### ¿Qué NO hace?

- No gestiona usuarios ni emite tokens JWT (responsabilidad de `Identity`).
- No administra canchas, reservas ni horarios (responsabilidad de `Courts`).
- No fija precios monetarios ni procesa pagos: únicamente entrega `codigoTarifa` y cantidades para que `Billing` aplique las tarifas vigentes.

---

## Arquitectura y comunicación

```mermaid
flowchart LR
    Client["Cliente / Frontend"] -->|"JWT USER<br/>/api/v1/*"| Equip["Equipment Service (:8082)"]
    Courts["Courts Service (:8080)"] -->|"SERVICE_INTERNAL<br/>GET /internal/v1/prestamos/sesion/{id}/cargos"| Equip
    Equip -->|"JWKS + POST /api/auth/service-token"| ID["Identity Service (:8081)"]
    Equip -->|"SERVICE_INTERNAL<br/>GET /internal/v1/sesiones-juego/{id}"| Courts
    Equip --> DB[("PostgreSQL db_equipment (:55435)")]
```

**Flujo de estados de un préstamo:** `ACTIVO` → `DEVUELTO` | `DEVUELTO_CON_NOVEDAD`.

---

## Endpoints principales

Contrato completo: [openapi.yaml](./openapi.yaml). Todos los endpoints de negocio requieren JWT válido validado contra el JWKS de `Identity`.

### Catálogo e inventario

| Método | Ruta | Acceso | Descripción |
| --- | --- | --- | --- |
| `POST` | `/api/v1/implementos` | `ADMINISTRADOR` | Crea un implemento nuevo (registra `ENTRADA_INICIAL` en kardex si `stockInicial > 0`) |
| `GET` | `/api/v1/implementos` | Autenticado | Lista todo el catálogo de implementos |
| `GET` | `/api/v1/implementos/disponibles` | Autenticado | Lista implementos activos con `stockDisponible > 0` |
| `POST` | `/api/v1/inventario/{implementoId}/ajustar` | `ADMINISTRADOR` | Aplica un ajuste (`ENTRADA`, `COMPRA`, `BAJA_DETERIORO`, `REINGRESO_MANTENIMIENTO`) con bloqueo pesimista |
| `GET` | `/api/v1/inventario/{implementoId}/kardex` | `OPERADOR`, `ADMINISTRADOR` | Consulta el historial inmutable de movimientos de un implemento |

### Préstamos, devoluciones e integración interna

| Método | Ruta | Acceso | `Idempotency-Key` | Descripción |
| --- | --- | --- | --- | --- |
| `POST` | `/api/v1/prestamos` | `OPERADOR`, `ADMINISTRADOR` | Obligatoria | Valida sesión en `Courts`, descuenta stock y registra el préstamo `ACTIVO` |
| `GET` | `/api/v1/prestamos/sesion/{sesionId}` | Autenticado | No | Lista los préstamos asociados a una sesión de juego |
| `POST` | `/api/v1/prestamos/{id}/devolver` | `OPERADOR`, `ADMINISTRADOR` | No | Registra devolución con unidades buenas, dañadas y perdidas |
| `GET` | `/internal/v1/prestamos/sesion/{sesionId}/cargos` | `SERVICE_INTERNAL` | No | Resume cargos por `codigoTarifa` e indica si hay préstamos `ACTIVOS` |
| `GET` | `/actuator/health` / `/actuator/info` | Público | No | Salud e información básica del servicio |

> Todas las rutas `/internal/v1/**` exigen autoridad `ROLE_SERVICE_INTERNAL` **y** claim `token_type = "SERVICE_INTERNAL"`.

---

## Modelo de datos (PostgreSQL + Flyway)

Al arrancar PostgreSQL, `docker/postgres/init-equipment.sh` crea los roles `equipment_migrator` (DDL para Flyway) y `equipment_app` (DML para JPA). Flyway ejecuta `V1`–`V3` automáticamente.

| Migración | Tabla | Propósito |
| --- | --- | --- |
| `V1` | `categorias_implemento` | Categorías de artículos deportivos |
| `V1` | `implementos` | Catálogo con `stock_total`, `stock_disponible`, `stock_mantenimiento` y `codigo_tarifa` |
| `V2` | `prestamos` | Préstamos vinculados a `sesion_juego_id` (`ACTIVO`, `DEVUELTO`, `DEVUELTO_CON_NOVEDAD`) |
| `V2` | `detalles_prestamo` | Ítems entregados y conciliación de retorno (`PENDIENTE`, `BUENO`, `DANADO`, `PERDIDO`) |
| `V2` | `movimientos_inventario` | Kardex inmutable de cada cambio de stock |
| `V2` | `idempotency_records` | Respuestas persistidas por `(idempotency_key, endpoint)` y `request_hash` |

**Datos iniciales sembrados (`V3`):**
- 5 categorías: `BALONES`, `PETOS`, `GUANTES`, `CONOS`, `ESCALERAS`.
- 4 implementos: `BALON_PRO_5` (12), `JUEGO_PETOS_10` (10), `GUANTES_ARQUERO` (8) y `KIT_ENTRENAMIENTO` (6), con sus `codigo_tarifa` alineados con `Billing`.

---

## Especificaciones técnicas

| Elemento | Valor |
| --- | --- |
| Java | 21 |
| Framework | Spring Boot 3.5.14 (`spring-boot-starter-web`, `data-jpa`, `security`, `oauth2-resource-server`, `validation`, `actuator`) |
| Puerto de la app | `8082` |
| Base de datos | PostgreSQL 16 — `db_equipment` (puerto host `55435`) |
| Migraciones Flyway | `V1`–`V3` |
| Healthcheck | `GET /actuator/health` |
| Contrato API | [openapi.yaml](./openapi.yaml) |
| Red Docker compartida | `arenacore-net` (externa) |

---

## Resiliencia y seguridad entre servicios

- **Llamadas HTTP fuera de `@Transactional`:** `PrestamoOrchestratorService` valida la sesión en `Courts` antes de abrir la transacción local de descuento de stock (`ADR-006`).
- **Degradación controlada:** si `Identity` o `Courts` no responden, las llamadas fallan con `503` (servicio no disponible) o `502` (respuesta inválida) en JSON, sin caer el servicio ni afectar `/actuator/health`.
- **Caché y reintento de `SERVICE_INTERNAL`:** `ServiceTokenClient` cachea el token obtenido de `Identity` hasta poco antes de expirar. Si recibe un `401`, invalida el caché y reintenta **una sola vez** con un token nuevo.

---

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

Detener sin borrar datos / borrando datos:

```bash
docker compose down      # conserva volúmenes
docker compose down -v   # borra datos (arranque limpio)
```

> Para levantar los servicios juntos usa el Umbrella Workspace (`ProyectoDs3-ArenaCore`). No ejecutes a la vez el compose de este repo y el del Umbrella: los nombres de contenedor y puertos son fijos y colisionarían.

---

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

> **Secreto compartido:** `INTERNAL_CLIENT_EQUIPMENT_SECRET` debe coincidir exactamente con el configurado en `ProyectoDs3-ArenaCore-Identity`.

---

## Pruebas

```bash
docker run --rm -v "$PWD":/app:Z -w /app maven:3.9-eclipse-temurin-21 mvn test
```

Clase de prueba actual: `EquipmentCoreServiceTest`:
- `shouldDecrementStockOnLoanAndMarkDamageOnReturn`: verifica el descuento de stock al registrar un préstamo y el traslado a `stockMantenimiento` cuando una devolución incluye daño.

---

## Solución de problemas

- **Red no encontrada:** ejecuta `docker network create arenacore-net`.
- **Fedora/SELinux:** los bind mounts del compose usan `:Z` para reetiquetar el contexto SELinux. Con Podman usa un proveedor Compose compatible (`podman compose` o `docker-compose`).
- **Conflicto de puertos:** ajusta `EQUIPMENT_PORT` o `DB_EQUIPMENT_PORT` en tu `.env`.
- **Cambios en `init-equipment.sh` no se aplican:** los scripts de inicialización solo corren con el volumen de datos vacío; usa `docker compose down -v` y vuelve a subir.
