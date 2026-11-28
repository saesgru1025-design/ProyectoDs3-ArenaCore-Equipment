# ArenaCore - Equipment Service

Microservicio de Implementos Deportivos: catalogo, stock con bloqueo pesimista, kardex inmutable, prestamos ligados a sesionJuegoId y devoluciones con reporte de danos o perdidas.

## Especificaciones Técnicas
- **Java:** 21
- **Framework:** Spring Boot 3.5.14
- **Puerto:** `8082`
- **Base de datos:** PostgreSQL 16 — `db_equipment (puerto host 55435)`
- **Migraciones Flyway:** `V1-V3`
- **Contrato API:** ver [openapi.yaml](./openapi.yaml)

## Construcción y Ejecución con Docker

```bash
docker build -t arenacore-equipment-service .
```

Para levantar toda la arquitectura completa (4 microservicios + 4 bases PostgreSQL 16), usar el repositorio orquestador principal: `ProyectoDs3-ArenaCore`.