# # Endpoints

La API usa el prefijo `/api/v1` (configurado mediante `api-endpoint`). Los
códigos de error indicados son los que puede producir la implementación; los
errores de validación de Spring pueden tener un cuerpo distinto de los errores
de dominio descritos más abajo.

## Rutas implementadas

`Pública` significa que no requiere token. Las demás rutas requieren un JWT en
`Authorization: Bearer <token>` y los roles indicados.

| Método | Endpoint                           | Acceso           | Entrada                                                            | Respuesta correcta                                            | Errores relevantes        |
|:-------|:-----------------------------------|:-----------------|:-------------------------------------------------------------------|:--------------------------------------------------------------|:--------------------------|
| POST   | `/api/v1/auth/token`               | Público          | `username`, `password`                                             | `200`: token JWT                                              | `400`, `401`, `409`       |
| POST   | `/api/v1/auth/change-password`     | Público          | `username`, `currentPassword`, `newPassword`                       | `200`: token JWT                                              | `400`, `401`, `409`       |
| GET    | `/api/v1/products`                 | Público          | —                                                                  | `200`: productos activos, ordenados por nombre                | `500`                     |
| GET    | `/api/v1/admin/products`      | Token Bearer `ADMIN`                                               | Lista de productos activos e inactivos            | `200`: ok  | 401, 403, 500
| GET    | `/api/v1/products/{id}`            | Público          | ID de producto                                                     | `200`: producto                                               | `400`, `404`              |
| POST   | `/api/v1/products`                 | `ADMIN`          | `name`, `description`, `categoryId`, `price`, `imageUrl`, `status` | `201`: producto creado                                        | `400`, `401`, `403`, `404`, `409` |
| PUT    | `/api/v1/products/{id}`            | `ADMIN`          | ID y datos del producto                                            | `200`: producto actualizado                                   | `400`, `401`, `403`, `404`, `409` |
| DELETE | `/api/v1/products/{id}`            | `ADMIN`          | ID de producto                                                     | `204`: sin contenido; desactiva el producto (`status=false`) | `401`, `403`, `404`       |
| GET    | `/api/v1/categories`               | Público          | —                                                                  | `200`: categorías, ordenadas por nombre                       | `500`                     |
| GET    | `/api/v1/categories/{id}`          | Público          | ID de categoría                                                    | `200`: categoría                                              | `400`, `404`              |
| POST   | `/api/v1/categories`               | `ADMIN`          | `name`                                                             | `201`: categoría creada                                       | `400`, `401`, `403`, `409` |
| PUT    | `/api/v1/categories/{id}`          | `ADMIN`          | ID y `name`                                                        | `200`: categoría actualizada                                  | `400`, `401`, `403`, `404`, `409` |
| DELETE | `/api/v1/categories/{id}`          | `ADMIN`          | ID de categoría                                                    | `204`: sin contenido                                          | `401`, `403`, `404`, `409` |
| GET    | `/api/v1/tablets`                  | Público          | —                                                                  | `200`: lista de tablets/mesas, ordenada por nombre             | `500`                     |
| GET    | `/api/v1/tablets/{id}`             | Público          | ID de tablet                                                       | `200`: tablet                                                 | `400`, `500`              |
| GET    | `/api/v1/paymentmethod`             | Público          | —                                                                  | `200`: métodos de pago (actualmente `CASH`, `CARD`)            | `500`                     |
| POST   | `/api/v1/orders`                   | Público          | `tabletId`, `orderTypeName`, `paymentMethodName`, `items[]`        | `201`: pedido creado con líneas e invoice                      | `400`, `409`, `500`       |
| GET    | `/api/v1/orders`                   | `KITCHEN`, `ADMIN` | —                                                                | `200`: lista de pedidos                                       | `401`, `403`              |
| GET    | `/api/v1/orders/{id}`              | `KITCHEN`, `ADMIN` | ID de pedido                                                      | `200`: pedido y líneas                                        | `400`, `401`, `403`, `404` |
| PUT    | `/api/v1/orders/{id}/status`       | `KITCHEN`, `ADMIN` | ID y `statusName`                                                 | `200`: pedido actualizado                                    | `400`, `401`, `403`, `404`, `409` |
| GET    | `/api/v1/orders/{id}/invoice`      | `KITCHEN`, `ADMIN` | ID de pedido                                                      | `200`: invoice en JSON                                        | `400`, `401`, `403`, `404` |
| GET    | `/api/v1/invoices`                 | `ADMIN`          | —                                                                  | `200`: lista de invoices en JSON; `[]` si está vacía          | `401`, `403`              |

## Autenticación y autorización

#### POST /api/v1/auth/token

1. En Postman seleccionar método **POST** y esta URL:

```text
http://localhost:8080/api/v1/auth/token
```

2. En **Headers**, añadir `Content-Type: application/json`.
3. En **Body**, seleccionar **raw** y **JSON**, y enviar las credenciales:

```json
{
  "username": "Kitchen",
  "password": "tu-contraseña"
}
```

4. Con credenciales válidas, la respuesta es **200 OK**:

```json
{
  "token": "eyJ..."
}
```

Si el usuario o la contraseña no son válidos, responde **401 Unauthorized**. Los
campos vacíos responden **400 Bad Request**. No requiere autenticación previa.

#### POST /api/v1/auth/change-password

Este endpoint se usa solo cuando una cuenta tiene pendiente cambiar su
contraseña inicial. Antes de usarlo, `POST /api/v1/auth/token` debe responder
**409 Conflict** para esa cuenta.

1. En Postman seleccionar método **POST** y esta URL:

```text
http://localhost:8080/api/v1/auth/change-password
```

2. En **Headers**, añadir `Content-Type: application/json`.
3. En **Body**, seleccionar **raw** y **JSON**, y enviar:

```json
{
  "username": "Admin",
  "currentPassword": "contraseña-actual",
  "newPassword": "nueva-contraseña"
}
```

4. Si el cambio es correcto, responde **200 OK** y devuelve un token JWT:

```json
{
  "token": "eyJ..."
}
```

Si la contraseña actual no es correcta, responde **401 Unauthorized**. Si la
nueva contraseña no cumple la validación o es igual a la anterior, responde
**400 Bad Request**. Si la cuenta ya no tiene pendiente el cambio inicial,
responde **409 Conflict** y debe iniciar sesión en `POST /api/v1/auth/token`.

## Formatos de petición

### Productos y categorías

Las peticiones POST/PUT de productos usan `name`, `description`, `categoryId`,
`price`, `imageUrl` y `status`. `name` es obligatorio y admite hasta 100
caracteres; `categoryId` y `status` son obligatorios, y `price` debe ser mayor
que cero. `description` e `imageUrl` son opcionales. En JSON la propiedad se
escribe `imageUrl` (no `imageURL`).

Las peticiones POST/PUT de categorías reciben `name`, obligatorio, no vacío y
con un máximo de 50 caracteres.

### Crear un pedido

`POST /api/v1/orders` acepta `DINE IN` con `CASH` en esta versión. La tablet debe
existir, `items` debe contener al menos un elemento y no se puede repetir un
producto (se debe aumentar su cantidad):

```json
{
  "tabletId": 2,
  "orderTypeName": "DINE IN",
  "paymentMethodName": "CASH",
  "items": [
    {
      "productId": 4,
      "quantity": 2
    },
    {
      "productId": 7,
      "quantity": 1
    }
  ]
}
```

`productId` y `quantity` deben ser positivos. Un producto inexistente da
`400 Bad Request`; uno desactivado da `409 Conflict`. Los precios y subtotales
se calculan en el backend. La creación del pedido, sus líneas y su invoice se
realiza dentro de la misma transacción.

### Actualizar el estado de un pedido

`PUT /api/v1/orders/{id}/status` recibe:

```json
{
  "statusName": "ACCEPTED"
}
```

Se admiten `PENDING`, `CANCELLED`, `ACCEPTED`, `COMPLETED`, `DELAYED` e
`IN PROGRESS` (se normalizan espacios exteriores y mayúsculas/minúsculas).
`CANCELLED` solo se puede asignar mientras el estado actual sea `PENDING`.

## Errores y excepciones

- `GlobalExceptionHandler` convierte las excepciones de productos y categorías
  en `ApiErrorResponse` con los campos `status`, `error`, `message` y `timestamp`.
  Incluye producto/categoría no encontrados (`404`), nombres duplicados (`409`)
  y eliminación de categorías con productos (`409`).
- Las operaciones de pedidos, autenticación e invoices usan principalmente
  `ResponseStatusException`; Spring conserva el código HTTP, pero no se garantiza
  el mismo cuerpo `ApiErrorResponse`.
- Los errores de validación (`@Valid`), los IDs que no se pueden convertir y las
  excepciones no previstas tampoco están normalizados por un manejador global.
  Los fallos inesperados pueden responder `500`.
- En particular, `GET /api/v1/tablets/{id}` usa `orElseThrow()` sin traducir el
  caso de ID inexistente a `404`; actualmente cae en el tratamiento genérico de
  excepciones.

## Comportamiento de productos, pedidos e invoices

- `GET /api/v1/products` solo devuelve productos activos. El DELETE de producto
  es un soft delete: conserva la fila y cambia `status` a `false`.
- No existe un endpoint HTTP para borrar pedidos. Si se elimina un pedido
  directamente mediante SQL, `ON DELETE CASCADE` borra sus líneas y su invoice;
  estas claves foráneas se definen en las migraciones `V11__create_order_items`
  y `V12__create_invoices`. Los productos no se eliminan.
- La invoice se consulta usando el ID del pedido, no el ID de la invoice. Si el
  pedido no tiene una invoice asociada, `GET /api/v1/orders/{id}/invoice`
  responde `404`, no una lista vacía. El endpoint devuelve un objeto JSON, no un
  PDF.
- `GET /api/v1/invoices` sí devuelve una lista y responde `200` con `[]` cuando
  no hay registros.
- `createdAt` e `issuedAt` se serializan con el formato
  `yyyy-MM-dd'T'HH:mm:ss`.

## Rutas no implementadas

No se encontraron controladores/rutas para crear intents de pago de Stripe ni
para actualizaciones WebSocket de pedidos. Tampoco existe el endpoint
`PUT /api/v1/orders/{id}/pay`; su mención en la configuración de seguridad no
implica que haya una operación HTTP implementada. La única ruta HTTP relacionada
con métodos de pago es `GET /api/v1/paymentmethod`.
