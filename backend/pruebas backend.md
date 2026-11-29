# Pruebas del backend

Proyecto: Tienda de Videojuegos (DSY1104, Evaluación Parcial N°3).
Alcance: **3 pruebas de integración** del backend Spring Boot (`backend/`), que arrancan la aplicación completa con una base H2 en memoria y envían peticiones HTTP simuladas a la API.

## 1. Entorno de pruebas

| Elemento | Detalle |
|---|---|
| Archivo de pruebas | `backend/src/test/java/cl/duoc/tienda/TiendaIntegrationTest.java` |
| Framework | Spring Boot Test (`@SpringBootTest` y `@AutoConfigureMockMvc`) con JUnit 5 (JUnit Platform) |
| Cliente HTTP simulado | MockMvc: no abre un puerto de red ni necesita el servidor iniciado |
| Base de datos | H2 en memoria (`jdbc:h2:mem:tienda_pruebas`, versión 2.3.232), con las tablas recreadas en cada ejecución (`create-drop`) |
| Datos iniciales | El catálogo de `src/main/resources/catalogo.json` (20 juegos) y las cuentas `admin` y `cliente` |
| Contraseñas | Las define la propia clase de pruebas (`test-admin-local` y `test-cliente-local`); no hace falta configurar variables de entorno |
| Comando | `mvn test` (en la carpeta `backend/`) |
| Spring Boot | 3.5.16 (Hibernate ORM 6.6.53.Final) |
| Maven | 3.10.2, con el plugin Surefire 3.5.6 |
| Java | 21.0.12.1 LTS (Oracle) |
| Sistema | Windows 10 (10.0.19045), zona horaria America/Santiago |

Las pruebas no tocan la base de datos local de la aplicación (`backend/data/`).

## 2. Pruebas y qué verifican

### Prueba 1 · `swaggerCatalogoYCrudProtegido`

Comprueba el catálogo, los permisos por rol y el CRUD de productos.

| Paso | Petición | Resultado esperado |
|---|---|---|
| 1 | `GET /v3/api-docs` | 200. `POST /api/productos` declara la seguridad `jwt` |
| 2 | `GET /api/productos` sin sesión | 200. El primer producto trae `historia` |
| 3 | `POST /api/productos` sin token | 401 |
| 4 | `POST /api/productos` con el token de `cliente` | 403 |
| 5 | `POST /api/productos` con el token de `admin` y `precio_nuevo` = -1 | 400 |
| 6 | `POST /api/productos` con `admin` y datos válidos | 201 (producto "Prueba CRUD", stock 3) |
| 7 | `GET /api/productos/{id}` del producto creado | 200, stock 3 y la historia enviada |
| 8 | `PUT /api/productos/{id}` con `admin` (stock 4 y otra historia) | 200 con los valores nuevos |
| 9 | `DELETE /api/productos/{id}` con `admin` | 204 |
| 10 | `GET /api/productos/{id}` | 404 |

### Prueba 2 · `sesionRenuevaJwtYDejaDeRenovarAlSalir`

Comprueba el ciclo de sesión: inicio, renovación y cierre.

| Paso | Petición | Resultado esperado |
|---|---|---|
| 1 | `POST /api/auth/login` como `cliente`, con el encabezado `X-Tienda-Cliente: tienda` | 200 y se crea la sesión |
| 2 | `POST /api/auth/renovar` con la sesión, sin el encabezado | 403 |
| 3 | `POST /api/auth/renovar` con la sesión y el encabezado | 200, rol `CLIENTE` y un `token` nuevo |
| 4 | `POST /api/auth/logout` con la sesión y el encabezado | 204 |
| 5 | `POST /api/auth/renovar` con el encabezado y sin sesión | 401 |

### Prueba 3 · `compraUsaPrecioDeLaBaseYDescuentaStock`

Comprueba la compra: precio real, descuento de stock y rechazo por falta de stock. Usa el producto con id 1 del catálogo inicial.

| Paso | Petición | Resultado esperado |
|---|---|---|
| 1 | `GET /api/productos/1` | 200. Guarda el stock y el precio actuales |
| 2 | `POST /api/compras` como `cliente`, 2 unidades del producto 1 | 201. `total` = precio × 2 |
| 3 | `GET /api/productos/1` | El stock bajó en 2 |
| 4 | `POST /api/compras` con 999 unidades del producto 1 | 409 (stock insuficiente) |
| 5 | `GET /api/productos/1` | El stock sigue igual que en el paso 3: la compra rechazada no cambió nada |

## 3. Resultado de `mvn test`

Ejecutado el 29-nov-2026 a las 20:41 (hora de Chile). Extracto de la salida del comando:

```
[INFO] Running cl.duoc.tienda.TiendaIntegrationTest
...
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 13.47 s -- in cl.duoc.tienda.TiendaIntegrationTest
[INFO]
[INFO] Results:
[INFO]
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  18.121 s
[INFO] Finished at: 2026-11-29T20:42:01-03:00
```

**Análisis:** las 3 pruebas pasan (3 de 3, sin fallos ni errores) y la construcción termina en `BUILD SUCCESS`. Los tiempos varían en cada ejecución.

La salida también muestra advertencias que no afectan el resultado:

- **SpringDoc:** avisa que `/v3/api-docs` y `/swagger-ui.html` están habilitados por defecto. Para una publicación real se pueden desactivar con `springdoc.api-docs.enabled=false` y `springdoc.swagger-ui.enabled=false`.
- **Mockito y la JVM:** avisan que Mockito se carga como agente de Java de forma dinámica, algo que las versiones futuras de Java dejarán de permitir por defecto. Son advertencias de herramientas de prueba, no de la aplicación.

## 4. Qué no cubren estas pruebas

- Un inicio de sesión con contraseña incorrecta, o con un usuario que no existe.
- Una compra sin token, o con un producto que no existe.
- La validación de cada uno de los campos del producto (solo se prueba un precio negativo).
- Compras simultáneas sobre el mismo producto.
- En el paso 5 de la prueba 2 no se reutiliza la sesión ya cerrada: comprueba que sin sesión no se puede renovar, pero no verifica directamente que `logout` invalide la sesión anterior.

## 5. Cómo ejecutarlas

Requisitos: Java 21 o superior y Maven 3.9 (consulta [`backend/README.md`](backend/README.md)).

```
cd backend
mvn test
```

`mvn package` también las ejecuta antes de generar el `.jar`.
