# Guía de presentación · Parcial 3

Guía para que cada integrante pueda exponer el proyecto de forma individual. Todas las rutas son reales y están en el repositorio. Antes de exponer, abran cada archivo mencionado y léanlo completo.

Para mostrar la app: terminal 1 en `backend/` con las dos contraseñas definidas y `mvn spring-boot:run`; terminal 2 en la raíz con `npm run dev`; y abrir la dirección que muestra Vite (normalmente http://localhost:5173). Los pasos completos están en `LEEME-PARCIAL-3.md`.

---

## 1. Cómo se estructuró el proyecto

Es un solo repositorio con dos partes.

**Frontend (raíz): React + Vite**

- **Vite** levanta el proyecto: `npm run dev` abre el servidor de desarrollo y `npm run build` genera la versión final. En `vite.config.js` se activa el plugin de React y un **proxy**: las peticiones a `/api` se reenvían a Spring Boot en `http://127.0.0.1:8080`. Así React llama a `/api/...` sin preocuparse del puerto.
- **Punto de entrada:** `index.html` tiene un `<div id="root">` y carga `src/main.jsx`, que monta `App` e importa el CSS de Bootstrap.
- **`src/App.jsx`:** componente principal. Guarda el estado y arma la pantalla.
- **`src/components/`:** un componente por responsabilidad: `BarraBusqueda`, `ListaProductos`, `TarjetaProducto`, `DetalleProducto`, `Carrito`, `ItemCarrito`, `PanelSesion` y `PanelProductos`.
- **`src/useSesion.js`:** hook propio que maneja la sesión (login, renovación y logout).
- **`src/api/productosApi.js`:** todas las llamadas `fetch` a la API.
- **`src/utils/`:** funciones puras (`filtrarProductos.js`, `calcularTotal.js`) y sus pruebas.

**Backend (`backend/`): Spring Boot + H2**

- Paquete `cl.duoc.tienda`, con controladores REST, entidades JPA, repositorios, reglas de seguridad y un manejador de errores (ver sección 6).
- `src/main/resources/catalogo.json` es el catálogo inicial de 20 juegos.

**Material de la Parcial 2 (solo referencia):** `db.json` y `prototipo-html/` ya no se usan en la app.

## 2. Un componente de ejemplo con sus props y su estado

**Estado en `src/App.jsx`** (con `useState`):

| Estado | Para qué sirve |
|---|---|
| `productos` | Lista que llega de la API |
| `cargando` | `true` mientras se espera la respuesta |
| `error` | Mensaje si falla la carga del catálogo |
| `busqueda` | Texto escrito en la barra de búsqueda |
| `carrito` | Productos agregados, cada uno con su `cantidad` |
| `mensajeCompra` y `errorCompra` | Resultado de pulsar "Pagar" |
| `comprando` | `true` mientras se registra la compra (bloquea botones) |
| `productoElegido` | Juego cuya ficha está abierta |

El estado de la sesión (`sesion`, `cargandoSesion`, `errorSesion`) vive en el hook `useSesion`, que `App` usa con `const cuenta = useSesion()`.

**Props** (los datos bajan de `App` a los hijos; los eventos suben con funciones):

- `App` → `BarraBusqueda`: `texto` y `onCambiarTexto`.
- `App` → `ListaProductos`: `productos` (ya filtrados) y `onVerDetalle`. Recorre la lista con `map` y crea una `TarjetaProducto` por producto. Si no hay resultados muestra "No hay productos".
- `ListaProductos` → `TarjetaProducto`: `producto` y `onVerDetalle`.
- `App` → `DetalleProducto` (solo si hay un `productoElegido`): `producto`, `unidadesDisponibles`, `comprando`, `onAgregar` y `onCerrar`.
- `App` → `Carrito`: `carrito`, `mensajeCompra`, `errorCompra`, `sesion`, `comprando`, `onCambiarCantidad`, `onPagar` y `onVerDetalle`.
- `Carrito` → `ItemCarrito`: `item`, `bloqueado`, `onCambiarCantidad` y `onVerDetalle`.
- `App` → `PanelSesion`: `sesion`, `login`, `logout` y los errores, con `compraEnCurso`.
- `App` → `PanelProductos`: `productos`, `conToken` y `recargar`. **Solo se muestra si `cuenta.sesion?.rol === "ADMIN"`.**

**Ejemplo para explicar: `TarjetaProducto`** (`src/components/TarjetaProducto.jsx`). No tiene estado propio: recibe todo por props y muestra portada, nombre, categoría, descripción, precio y stock. Al pulsar "Ver detalles" avisa al padre con `onVerDetalle`; quien guarda qué ficha se abre es `App`, no la tarjeta.

**Segundo ejemplo, con estado y referencia: `DetalleProducto`** (`src/components/DetalleProducto.jsx`). Usa un elemento `<dialog>` con `useRef` y llama a `showModal()` en un `useEffect` al montarse. El botón "Agregar al carrito" llama a `onAgregar(producto)` y cierra la ficha. Se deshabilita si no quedan unidades por agregar.

**Funciones de `App.jsx` para saber explicar:**

- `cargarProductos`: pide el catálogo a la API y guarda `productos` o el `error`.
- `agregarAlCarrito`: si el producto ya está en el carrito, suma 1 sin pasar del stock ni de 999; si no, lo agrega con cantidad 1. Si el stock es 0 no hace nada.
- `cambiarCantidad`: suma o resta 1; luego `filter` quita los ítems con cantidad 0. Al sumar respeta el stock.
- `pagar`: arma la lista `{ id, cantidad }` y llama a `registrarCompra` a través de `cuenta.conToken`. Si sale bien, muestra "Compra #N registrada", vacía el carrito y recarga el catálogo (el stock ya cambió). Si falla, muestra el mensaje de error; con un 409 o 404 también recarga el catálogo.

## 3. Dónde y cómo se aplicó Bootstrap responsivo

Bootstrap 5.3.3 se instaló por npm y solo se importa el CSS en `src/main.jsx` (no se usa su JavaScript).

- **`src/App.jsx`:** `navbar navbar-dark bg-dark` para la barra superior; `container` para centrar; en `<main>` una `row g-4` con dos columnas: catálogo `col-12 col-lg-8` y, a la derecha, sesión y carrito `col-12 col-lg-4`. **Desde 992 px (lg) van lado a lado; en pantallas menores, una debajo de la otra.**
- **`src/components/ListaProductos.jsx`:** grilla `row g-4` con `col-12 col-sm-6 col-xl-4`: **1 tarjeta por fila en móvil (menos de 576 px), 2 desde 576 px y 3 desde 1200 px**.
- **`TarjetaProducto`, `Carrito`, `ItemCarrito`, `PanelSesion` y `PanelProductos`:** `card`, `list-group`, `d-flex`, `alert`, `form-control`, `form-select`, `btn btn-primary` y similares.
- **`DetalleProducto.css`:** la ficha usa CSS propio. En pantallas de menos de 576 px la portada pasa arriba del texto (`flex-direction: column`).

**Para mostrarlo:** en el navegador, F12 → modo dispositivo ("Toggle device toolbar") y probar 375 px (móvil), 768 px (tablet) y 1200 px o más (escritorio).

## 4. Cómo se consume la API con `fetch`

- Todas las llamadas están en `src/api/productosApi.js`. La función `solicitar` hace el `fetch` a `"/api" + ruta`, agrega el encabezado `Authorization: Bearer <token>` cuando se le da un token y el encabezado `X-Tienda-Cliente: tienda` en las rutas de sesión.
- Si la respuesta no es correcta (`!respuesta.ok`), lanza un `ErrorApi` con el mensaje que envía el backend (`detail`) o uno por defecto para 401, 403 y 409. El `estado` HTTP queda en el error para que `App` decida qué hacer.
- `src/App.jsx`: un `useEffect` con arreglo de dependencias vacío (`[]`) llama a `obtenerProductos` **solo una vez al cargar la página**. Guarda los productos, o un error, y al terminar pone `cargando` en `false`.
- La pantalla muestra "Cargando videojuegos..." mientras `cargando` es `true`, un mensaje rojo con un botón **Reintentar** si hay error, o el catálogo si todo salió bien.
- Para demostrar el manejo de error: apagar el backend y recargar la página.

## 5. Sesión y roles en React

- **`useSesion`** guarda la sesión (`usuario`, `rol` y `token`). Al cargar la página llama a `/auth/renovar`: si la cookie de sesión sigue vigente, React obtiene un JWT nuevo y la sesión se recupera sin pedir la contraseña.
- **`login`** y **`logout`** llaman a `/auth/login` y `/auth/logout`.
- **`conToken(operacion)`** ejecuta una operación con el JWT actual. Si el backend responde 401 (el JWT venció), renueva la sesión **una sola vez** y repite la operación. Si la renovación también falla con 401, la sesión se cierra.
- **El JWT vive solo en memoria** (no en `localStorage`), y la renovación usa una cookie HttpOnly que JavaScript no puede leer.
- **Roles:** `PanelProductos` solo se muestra al `ADMIN` y el botón "Pagar" requiere sesión. Esto es solo comodidad de la pantalla: el que realmente decide es el backend.

## 6. Backend Spring Boot

- **Controladores REST** (`@RestController`): `ProductoController` (`/api/productos`), `CompraController` (`/api/compras`) y `AuthController` (`/api/auth`).
- **Entidades JPA:** `Producto`, `Usuario` y `Compra` (con sus líneas). Spring Data JPA crea las tablas y los repositorios (`ProductoRepository`, `UsuarioRepository`, `CompraRepository`).
- **Base de datos:** H2 en archivo (`backend/data/`, ignorado por Git).
- **Validación:** los datos de entrada se validan con Bean Validation (`@Valid`, `@NotBlank`, `@Positive`, etc.). Por ejemplo, un producto sin nombre o con precio menor o igual a 0 recibe un 400.
- **Errores:** `Errores.java` (`@RestControllerAdvice`) convierte las excepciones en respuestas JSON con el mensaje en `detail`.
- **Carga inicial:** `TiendaApplication` carga `catalogo.json` solo si la base está vacía y crea las cuentas `admin` y `cliente` con las contraseñas de las variables de entorno.
- **CRUD de productos:** `GET` (público), `POST`, `PUT` y `DELETE` (solo administrador).

## 7. Seguridad: JWT, cookie y roles

- **Login** (`AuthController`): compara la contraseña con el hash BCrypt guardado, crea una sesión de renovación y devuelve un **JWT firmado (HS256)** de 5 minutos con el usuario y su rol.
- **Cookie de sesión:** HttpOnly y SameSite=Strict, con 30 minutos de inactividad. Las rutas de sesión exigen el encabezado propio `X-Tienda-Cliente: tienda` y CORS no está habilitado.
- **Reglas de acceso** (`Seguridad.java`):
  - `GET /api/productos` y `GET /api/productos/*`: públicas.
  - `POST`, `PUT` y `DELETE` de productos: rol `ADMIN`.
  - `POST /api/compras`: rol `CLIENTE` o `ADMIN`.
  - Login, renovar, logout y Swagger: públicas.
  - Todo lo demás: denegado.
- **Respuestas esperadas:** sin token, 401; con token de cliente en una ruta de administrador, 403.
- **Limitaciones conocidas** (también en `backend/README.md`): al cerrar sesión, un JWT ya emitido puede seguir siendo válido hasta que expire (5 minutos), y la clave de firma se genera cada vez que arranca el servidor, por lo que al reiniciar los JWT anteriores dejan de valer.

## 8. La compra de demostración

`CompraController.comprar`:

1. Junta los ítems repetidos y los ordena por id.
2. Para cada producto, lo **bloquea** (`@Lock PESSIMISTIC_WRITE`) y lo lee de la base de datos, de modo que usa el **precio real** y no el que mande el cliente.
3. Si el stock no alcanza, responde **409** con "Stock insuficiente para …" y no se guarda nada.
4. Descuenta el stock, calcula el total y guarda la compra con sus líneas.
5. Todo ocurre dentro de una transacción (`@Transactional`): o se registra completo, o no se registra.

Es una compra de demostración: no hay pasarela de pago.

## 9. Swagger

Con el backend iniciado, abrir http://localhost:8080/swagger-ui/index.html. Para probar una operación protegida: ejecutar `POST /api/auth/login` con el encabezado `X-Tienda-Cliente: tienda`, copiar el `token` de la respuesta y pegarlo en **Authorize**. Con la cuenta administradora se pueden probar las escrituras del catálogo.

## 10. Qué prueban las pruebas y cómo ejecutarlas

El detalle está en `PRUEBAS.md`.

**Frontend** (`npm test`, Vitest): son pruebas de funciones puras, sin React ni API.

1. `src/utils/filtrarProductos.test.js`: texto vacío devuelve todos los productos; mayúsculas y minúsculas no importan; un texto sin coincidencias devuelve lista vacía.
2. `src/utils/calcularTotal.test.js`: carrito vacío da 0; un carrito con varios productos y cantidades da el total esperado (17500).

**Backend** (`mvn test` en `backend/`, `TiendaIntegrationTest`): arrancan Spring con H2 en memoria.

1. `swaggerCatalogoYCrudProtegido`: Swagger publica la seguridad; el catálogo se lee sin sesión; crear sin token da 401, con cliente da 403 y con datos inválidos da 400; el administrador crea, lee, edita y elimina un producto.
2. `sesionRenuevaJwtYDejaDeRenovarAlSalir`: sin el encabezado propio la renovación da 403; con él devuelve un JWT nuevo; después de cerrar sesión ya no renueva.
3. `compraUsaPrecioDeLaBaseYDescuentaStock`: la compra cobra el precio de la base y descuenta el stock; pedir más unidades que el stock da 409 y no cambia nada.

## 11. Demostración sugerida

1. **Visitante:** el catálogo carga, buscar un juego, abrir su ficha, agregarlo al carrito. "Pagar" está deshabilitado y pide iniciar sesión.
2. **Cliente:** iniciar sesión, pagar, ver "Compra #N registrada" y cómo baja el stock en la tarjeta. Recargar con F5 y mostrar que la sesión se mantiene. Comprobar que no aparece "Administrar catálogo".
3. **Administrador:** abrir "Administrar catálogo", crear un producto, editar su historia y eliminarlo.
4. **Swagger:** mostrar un endpoint protegido sin token (401) y con token.
5. **Error controlado:** intentar comprar más unidades que el stock, o apagar el backend y recargar.
6. **Responsivo:** modo dispositivo del navegador a 375, 768 y 1200 px.

---

## Preguntas que pueden hacerles (para practicar)

- ¿Qué diferencia hay entre props y estado?
- ¿Por qué `App` guarda el estado y no cada componente?
- ¿Para qué sirve el arreglo vacío `[]` del `useEffect`?
- ¿Qué pasa si la API está apagada? ¿Dónde se maneja?
- ¿Para qué sirve el proxy de Vite?
- ¿Por qué el JWT se guarda en memoria y la renovación usa una cookie HttpOnly?
- ¿Qué pasa cuando el JWT vence mientras el usuario está comprando? (`conToken`)
- ¿Quién decide realmente si alguien puede crear o eliminar productos: React o Spring? ¿Por qué?
- ¿Por qué el backend consulta el precio en la base de datos en vez de usar el que manda React?
- ¿Para qué sirven la transacción y el bloqueo en la compra?
- ¿Qué respuesta da la API cuando no hay stock suficiente? ¿Y sin sesión? ¿Y con rol de cliente en una ruta de administrador?
- ¿Por qué `filtrarProductos` y `calcularTotal` están en archivos aparte?
- ¿Qué clase de Bootstrap hace que el carrito pase al lado del catálogo en pantallas grandes?
- ¿Qué cambios hizo cada uno en GitHub? (revisar sus PR y commits)
