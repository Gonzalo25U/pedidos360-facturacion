# Pedidos360 · facturacion-ms

Microservicio de **facturación**. Genera una factura automática por cada pedido creado.

- **Puerto:** 8085
- **Stack:** Java 21 · Spring Boot 4.1.1 · Maven · MySQL (`facturacion_db`) · RabbitMQ

## Funciones

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| GET | `/api/facturas` | Autenticado | Facturas del usuario |
| GET | `/api/facturas/{id}` | Autenticado | Detalle de una factura propia |
| GET | `/api/facturas/admin/todas` | Admin | Todas las facturas |

### Mensajería
- **Consume:** cola `facturacion.generar` (routing key `pedido.creado`, exchange `pedidos.eventos`).
- Crea la factura con número `FAC-<pedidoId>-<timestamp>` y la guarda en `facturacion_db`.

## Variables de entorno

| Variable | Descripción |
|---|---|
| `SERVER_PORT` | Por defecto 8085 |
| `DB_HOST` · `DB_PORT` · `DB_NAME` · `DB_USER` · `DB_PASSWORD` | Conexión a MySQL |
| `AZURE_CLIENT_ID` · `AZURE_API_AUDIENCE` | Validación de tokens |
| `RABBITMQ_*` | Conexión a RabbitMQ |
| `FRONTEND_URL` | Origen permitido por CORS |

## Ejecución

```bash
./mvnw spring-boot:run

docker build -t pedidos360-facturacion-ms .
docker rm -f facturacion-ms
docker run -d --name facturacion-ms --restart unless-stopped -p 8085:8085 \
  --env-file facturacion.env pedidos360-facturacion-ms
```

La base `facturacion_db` se crea con `init-scripts/05-facturacion-schema.sql` de db-ms (o con el script manual `agregar-facturacion.sql` en instancias ya creadas).

## Dependencias
MySQL (`facturacion_db`) · RabbitMQ.