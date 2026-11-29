# Tienda de Videojuegos

Proyecto de la Evaluación Parcial N°3 de DSY1104 Desarrollo Fullstack II (DuocUC). Es una tienda de videojuegos con frontend en React y backend en Spring Boot: catálogo de 20 juegos con ficha de detalle, búsqueda en tiempo real, carrito, inicio de sesión con roles y una compra de demostración que descuenta el stock.

## Tecnologías

| Capa | Tecnología |
|---|---|
| Frontend | React 19, Vite 8, Bootstrap 5.3.3 (solo el CSS), Vitest 5, ESLint |
| Backend | Java 21, Spring Boot 3.5, Spring Web, Spring Data JPA, Spring Security (JWT), Bean Validation, Maven |
| Documentación de la API | springdoc-openapi (Swagger UI) |
| Base de datos | H2 en archivo local (`backend/data/`) |

## Qué hace

- Muestra el catálogo de 20 videojuegos, que React obtiene desde la API REST de Spring Boot. Los datos se guardan en H2.
- Filtra los juegos por nombre mientras se escribe en la barra de búsqueda.
- Abre una ficha de cada juego con portada, tipo de juego, descripción, precio en pesos chilenos (CLP) e historia del juego. Se abre con **Ver detalles** en el catálogo o con el nombre del juego en el carrito, y desde ella se agrega el juego al carrito.
- Permite subir y bajar cantidades en el carrito (limitadas por el stock) y muestra el total.
- Inicia sesión con JWT y recupera la sesión al recargar la página.
- Maneja tres tipos de usuario:
  - **Visitante:** consulta el catálogo y arma el carrito.
  - **Cliente:** además registra compras.
  - **Administrador:** además crea, edita (incluida la historia) y elimina productos.
- Registra la compra de demostración al pulsar **Pagar**: el backend consulta el precio real, valida el stock, guarda la compra y descuenta las unidades.
- Documenta y permite probar la API con Swagger.
- Se adapta a móvil, tablet y escritorio con Bootstrap.

## Requisitos

- **Java 21** o superior y **Maven 3.9** (backend).
- **Node.js** (frontend). El entorno verificado usa Node 24 LTS. Vite 8 pide `^20.19.0` o `>=22.12.0` y Vitest 5 pide `^22.12.0`, `^24.0.0` o `>=26.0.0`, así que conviene Node 22.12 o superior (comprobar con `node -v`).
- Git.

## Cómo ejecutarla

Se necesitan dos terminales. Las instrucciones completas están en [LEEME-PARCIAL-3.md](LEEME-PARCIAL-3.md) y en [backend/README.md](backend/README.md).

**Terminal 1: backend** (carpeta `backend/`, ejemplo en PowerShell). Sustituye los ejemplos por dos contraseñas locales distintas y de hasta 72 bytes:

```powershell
$env:TIENDA_ADMIN_PASSWORD = '<contraseña-elegida-para-admin>'
$env:TIENDA_CLIENTE_PASSWORD = '<contraseña-elegida-para-cliente>'
mvn spring-boot:run
```

El servidor queda en el puerto 8080. Swagger: <http://localhost:8080/swagger-ui/index.html>.

**Terminal 2: frontend** (raíz del repositorio):

```bash
npm ci
npm run dev
```

Abre la dirección que muestre Vite (normalmente <http://localhost:5173>). El proxy de Vite reenvía las peticiones de `/api` al backend.

Otros comandos del frontend: `npm run build` (versión final en `dist/`), `npm run preview` (revisar la compilación con Spring activo) y `npm run lint`.

## Cuentas

Hay dos cuentas, `admin` y `cliente`. Sus contraseñas no están en el repositorio: se eligen con las variables `TIENDA_ADMIN_PASSWORD` y `TIENDA_CLIENTE_PASSWORD` al iniciar el backend por primera vez, y se guardan con BCrypt. Las variables solo se usan para crear cuentas que aún no existen.

## API REST

Todas las rutas empiezan con `/api`.

| Método y ruta | Quién puede usarla |
|---|---|
| `GET /productos` y `GET /productos/{id}` | Cualquiera |
| `POST /productos`, `PUT /productos/{id}` y `DELETE /productos/{id}` | Administrador |
| `POST /compras` | Cliente o administrador (con JWT) |
| `POST /auth/login`, `POST /auth/renovar` y `POST /auth/logout` | Cualquiera, con el encabezado `X-Tienda-Cliente: tienda` |

Swagger UI (`/swagger-ui/index.html`) y la descripción OpenAPI (`/v3/api-docs`) son públicas. Cualquier otra ruta se rechaza.

## Seguridad

- El JWT dura 5 minutos y React lo conserva solo en memoria.
- Al iniciar sesión, Spring crea una sesión de renovación con una cookie HttpOnly y SameSite=Strict (30 minutos de inactividad). Al recargar, React pide un JWT nuevo con esa cookie.
- El backend comprueba los permisos en cada petición. React solo oculta las acciones administrativas a clientes y visitantes.
- La compra se ejecuta en una transacción: toma el precio de la base de datos, bloquea cada producto, valida el stock y descuenta las unidades.

El detalle de estas decisiones está en [backend/README.md](backend/README.md).

## Pruebas

```bash
npm test              # 2 pruebas del frontend (Vitest), en la raíz
mvn test              # 3 pruebas de integración del backend, en backend/
```

El detalle de cada prueba está en [PRUEBAS.md](PRUEBAS.md).

## Estructura

```
backend/                       API REST con Spring Boot
  src/main/java/cl/duoc/tienda/
    TiendaApplication.java       Arranque y carga inicial (catálogo y cuentas)
    Producto.java                Entidad y datos del producto
    ProductoRepository.java      Acceso a la base de datos
    ProductoController.java      Endpoints de productos
    CompraController.java        Compras (entidad, repositorio y endpoint)
    AuthController.java          Login, renovación y cierre de sesión
    Seguridad.java               Reglas de acceso, JWT, roles y Swagger
    Usuario.java                 Cuentas
    Errores.java                 Respuestas de error
  src/main/resources/catalogo.json   Catálogo inicial (20 juegos)
  src/test/java/cl/duoc/tienda/      Pruebas de integración
src/                           Frontend React
  main.jsx                       Punto de entrada; importa el CSS de Bootstrap
  App.jsx                        Estado principal y composición de componentes
  useSesion.js                   Inicio, renovación y cierre de sesión
  api/productosApi.js            Llamadas fetch a la API
  utils/                         Funciones puras (filtrarProductos, calcularTotal) y sus pruebas
  components/                    Barra de búsqueda, catálogo, ficha, carrito, sesión y administración
docs/
  MANUAL-USUARIO.md              Manual de usuario
GUIA_PRESENTACION.md           Guía para la presentación
PRUEBAS.md                     Documento de pruebas
LEEME-PARCIAL-3.md             Instrucciones para ejecutar la Parcial 3
db.json, prototipo-html/       Material de la Parcial 2, solo como referencia
```

## Documentación

- [Manual de usuario](docs/MANUAL-USUARIO.md)
- [Instrucciones de la Parcial 3](LEEME-PARCIAL-3.md)
- [README del backend](backend/README.md)
- [Documento de pruebas](PRUEBAS.md)
- [Guía de presentación](GUIA_PRESENTACION.md)
