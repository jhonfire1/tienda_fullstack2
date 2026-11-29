# Manual de usuario · Tienda de Videojuegos

Este manual explica cómo usar la tienda: buscar juegos, ver su ficha, armar el carrito, iniciar sesión, registrar una compra y, para el administrador, gestionar el catálogo.

> **Compra de demostración.** La tienda no cobra dinero ni pide datos de pago. Al pulsar **Pagar** se registra la compra y se descuentan las unidades del inventario, pero no hay una pasarela de pago real.

## 1. Antes de empezar

Para usar la tienda deben estar iniciados el backend (Spring Boot) y el frontend (React). Los pasos para encenderlos están en [`LEEME-PARCIAL-3.md`](../LEEME-PARCIAL-3.md). Cuando todo está listo, se abre en el navegador la dirección que muestra Vite (normalmente `http://localhost:5173`).

### Tipos de usuario

| Usuario | Qué puede hacer |
|---|---|
| **Visitante** (sin iniciar sesión) | Ver el catálogo, buscar, ver fichas y armar el carrito. No puede pagar. |
| **Cliente** (cuenta `cliente`) | Todo lo anterior y registrar compras. |
| **Administrador** (cuenta `admin`) | Todo lo anterior y crear, editar y eliminar productos. |

Las cuentas son `cliente` y `admin`. Sus contraseñas las eligió la persona que inició el backend por primera vez. Si no las conoces, consúltalas con ella.

## 2. La pantalla principal

La pantalla tiene tres zonas:

1. **Barra superior** (oscura): el nombre "Tienda de Videojuegos" y la barra de búsqueda.
2. **Catálogo**: una tarjeta por videojuego.
3. **Panel lateral**: el recuadro de sesión ("Iniciar sesión") y el **Carrito de compras**.

La pantalla se adapta al tamaño del dispositivo:

- **Escritorio** (992 px o más de ancho): el catálogo queda a la izquierda y el panel lateral a la derecha. Las tarjetas van de a 3 por fila cuando hay 1200 px o más.
- **Tablet:** las tarjetas van de a 2 por fila y el panel lateral queda debajo del catálogo.
- **Móvil:** 1 tarjeta por fila, y el panel lateral queda debajo del catálogo.

Mientras se cargan los juegos aparece "Cargando videojuegos...".

## 3. Buscar un juego

1. Haz clic en la barra superior, donde dice **Buscar videojuego...**.
2. Escribe parte del nombre. El catálogo se filtra mientras escribes y no importa si usas mayúsculas o minúsculas.
3. Si ningún juego coincide, aparece **No hay productos**.
4. Borra el texto para volver a ver los 20 juegos.

## 4. Las tarjetas del catálogo

Cada tarjeta muestra la portada, el nombre, el tipo de juego (por ejemplo Aventura o RPG), una descripción corta, el **precio** en pesos chilenos y el **stock** (las unidades disponibles). Para ver más información, pulsa **Ver detalles**.

## 5. Ver la ficha de un juego

Hay dos formas de abrirla:

- Pulsa **Ver detalles** en la tarjeta del catálogo.
- Pulsa el **nombre del juego** en el carrito.

La ficha se abre sobre la pantalla y muestra:

- La **portada** del juego.
- El **nombre**, el **tipo de juego** y el **precio**.
- La **descripción**.
- La **historia del juego**, una sinopsis breve.
- El botón **Agregar al carrito**.

Para cerrarla, pulsa la **X** de la esquina superior derecha o la tecla **Esc**.

## 6. Agregar juegos al carrito

Para agregar un juego, ábrelo en su ficha y pulsa **Agregar al carrito**. La ficha se cierra y el juego aparece en el carrito. Si ya estaba, se suma una unidad.

No puedes agregar más unidades que el stock disponible. Cuando ya agregaste todas, el botón **Agregar al carrito** se deshabilita y la ficha muestra "No hay más unidades disponibles para agregar.".

## 7. Usar el carrito

El **Carrito de compras** está en el panel lateral. Si no hay nada, dice "El carrito está vacío". Cuando hay juegos, cada línea muestra:

- El **nombre** del juego (púlsalo para abrir su ficha).
- El **subtotal** de esa línea.
- El precio **c/u** (por unidad).
- Los botones **−** y **+** con la cantidad entre ambos.

Para cambiar las cantidades:

- **+** suma una unidad, hasta el stock disponible.
- **−** resta una unidad. Cuando llega a 0, el juego sale del carrito.

Abajo se muestra el **Total** de todo el carrito.

## 8. Iniciar y cerrar sesión

Para pagar necesitas iniciar sesión. En el recuadro **Iniciar sesión** del panel lateral:

1. Escribe tu **Usuario** (`cliente` o `admin`).
2. Escribe tu **Contraseña**.
3. Pulsa **Ingresar**.

Si los datos son correctos, el recuadro pasa a decir "Sesión de *usuario* · *ROL*" y aparece el botón **Cerrar sesión**. Si no, verás el mensaje "Credenciales incorrectas o sesión vencida.".

Otros puntos a tener en cuenta:

- Al **recargar la página**, la sesión se recupera sola ("Recuperando sesión…") y no tienes que volver a escribir la contraseña.
- Si pasas **mucho tiempo sin actividad** (unos 30 minutos), la sesión vence y debes volver a iniciar sesión. Tu carrito se mantiene mientras no recargues ni cierres la página.
- Para salir, pulsa **Cerrar sesión**.

## 9. Pagar (registrar una compra)

1. Agrega los juegos al carrito.
2. Inicia sesión como `cliente` (o `admin`).
3. Pulsa **Pagar** (el botón verde del carrito). Mientras se registra dice "Registrando compra…" y los botones del carrito se bloquean unos instantes.

Si todo sale bien:

- Aparece un mensaje verde: **Compra #número registrada. Total: $monto**.
- El carrito queda vacío.
- El stock de los juegos comprados baja en el catálogo.

Si el botón **Pagar** está deshabilitado y abajo dice "Inicia sesión para registrar la compra.", falta iniciar sesión.

El monto lo calcula el sistema con el precio real de cada juego. Esta versión no muestra un historial de compras.

## 10. Administrar el catálogo (solo administrador)

Con la cuenta `admin`, arriba del catálogo aparece el recuadro desplegable **Administrar catálogo**. Pulsa su título para abrirlo. Los clientes y visitantes no lo ven.

Primero elige en la lista **Producto** qué quieres hacer:

- **Crear producto**, para agregar un juego nuevo.
- El **nombre de un juego** existente, para editarlo o eliminarlo.

### Campos del formulario

| Campo | Qué es | Condiciones |
|---|---|---|
| **Nombre** | Nombre del juego | Obligatorio, máximo 150 caracteres |
| **Categoría** | Tipo de juego (Aventura, RPG, etc.) | Obligatorio, máximo 100 caracteres |
| **Descripción** | Texto corto que se ve en la tarjeta | Obligatorio, máximo 1000 caracteres |
| **URL de imagen** | Dirección de la portada | Opcional, máximo 2048 caracteres |
| **Precio (CLP)** | Precio en pesos chilenos, sin decimales | Obligatorio, mínimo 1 |
| **Stock** | Unidades disponibles | Obligatorio, mínimo 0 |
| **Historia del juego** | Sinopsis que se ve en la ficha | Opcional, máximo 2000 caracteres |

### Crear un producto

1. En **Producto**, deja seleccionado **Crear producto**.
2. Completa los campos obligatorios.
3. Pulsa **Guardar producto**. Aparece "Producto guardado." y el juego se suma al catálogo.

### Editar un producto (incluida su historia)

1. En **Producto**, elige el juego. El formulario se llena con sus datos.
2. Cambia lo que necesites, por ejemplo la **Historia del juego**.
3. Pulsa **Guardar producto**. Aparece "Producto guardado." y los cambios se ven de inmediato en el catálogo y en la ficha.

### Eliminar un producto

1. En **Producto**, elige el juego.
2. Pulsa **Eliminar producto**.
3. Para confirmar, pulsa **Confirmar eliminación**. Si te arrepientes, pulsa **Cancelar**.
4. Aparece "Producto eliminado." y el juego desaparece del catálogo.

La eliminación no se puede deshacer.

El administrador también puede armar un carrito y pagar, igual que un cliente.

## 11. Mensajes y problemas frecuentes

| Qué ves | Qué significa | Qué hacer |
|---|---|---|
| "No se pudo cargar el catálogo. Comprueba que Spring Boot esté iniciado y vuelve a intentar." | La tienda no logra comunicarse con el backend. | Verifica que el backend esté encendido y pulsa **Reintentar**. |
| "Credenciales incorrectas o sesión vencida." | El usuario o la contraseña no coinciden, o la sesión caducó. | Revisa los datos e inicia sesión de nuevo. |
| "Inicia sesión para registrar la compra." | Estás sin sesión y no puedes pagar. | Inicia sesión como `cliente`. |
| "Stock insuficiente para *juego*." (o "No hay stock suficiente.") | Otra compra dejó menos unidades que las que tienes en el carrito. | Baja la cantidad con **−** y vuelve a pagar. El catálogo se actualiza solo. |
| "Producto no encontrado" | El juego fue eliminado mientras lo tenías en el carrito. | Quítalo del carrito y continúa con los demás. |
| "Tu cuenta no tiene permiso para esta acción." | La cuenta no tiene el rol necesario. | Usa la cuenta `admin` para gestionar el catálogo. |
| "No hay productos" | La búsqueda no encontró ningún juego. | Revisa lo que escribiste o borra el texto. |
| No aparece **Administrar catálogo** | Estás sin sesión o con la cuenta `cliente`. | Inicia sesión con `admin`. |

Si ninguna de estas soluciones funciona, recarga la página. Si el catálogo sigue sin cargar, revisa en la terminal que el backend esté funcionando.
