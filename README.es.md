[Read in English](README.md)

# YOLSEM Motos

Tienda online de accesorios, equipamiento y repuestos para motos, con venta al público en Resistencia, Argentina. En vivo en https://yolsem.com.ar.

> Esto es una vitrina. El código es privado porque es un trabajo comercial para un cliente. Podemos mostrarlo en una llamada.

## Capturas

| | |
|---|---|
| ![Inicio en escritorio](screenshots/01-home-desktop.png) | ![Catálogo por línea](screenshots/02-catalog-desktop.png) |
| Inicio de la tienda. | Catálogo por línea de productos, con rango de precio, filtro de lo que hay en stock y orden. |
| ![Producto con opciones](screenshots/03-product-options-desktop.png) | ![Inicio en el celular](screenshots/04-home-mobile.png) |
| Un producto, muchos diseños: el comprador elige la opción dentro de la ficha. | La misma tienda en el celular. |
| ![Producto en el celular](screenshots/05-product-mobile.png) | ![Carrito en el celular](screenshots/06-cart-mobile.png) |
| Ficha del producto en el celular. | Carrito en tres pasos: pedido, datos, entrega y pago. |

Capturas de la tienda pública solamente. Los pedidos y los datos de los compradores quedan en la gestión del dueño y no se muestran acá.

## El problema

El dueño ya tenía stock, precios y un sistema de gestión para venderle a comercios. Quería una tienda con marca propia para venderle al público, con precio de venta al público, sin llevar un segundo stock a mano y sin el riesgo de vender dos veces lo mismo.

## Qué hace

- Unos 680 productos en 11 líneas, con fotos, precio al público y ofertas con fecha.
- Búsqueda por nombre sin importar las tildes, filtros por línea, rango de precio y stock, y orden.
- Un producto con sus opciones (colores, medidas, diseños) como botones dentro de la ficha, cada opción con su propio stock.
- Pedido sin cuenta: carrito, nombre y WhatsApp, retiro o envío, transferencia o efectivo. El pedido sale con un número y el dueño lo confirma por WhatsApp.
- El pedido reserva el stock en el momento.
- Un enlace de seguimiento del envío que muestra solo el número del pedido y en qué está, sin datos personales.
- Fichas de producto armadas en el servidor, con direcciones legibles y datos para buscadores.
- Las siete páginas legales que pide la ley de defensa del consumidor, con el botón de arrepentimiento.

## Cómo está hecha

- Cloudflare Pages para la tienda, Pages Functions para la API, D1 (SQLite) para los datos, R2 para las fotos.
- Módulos de JavaScript sin framework ni paso de build. Las letras se sirven desde el propio sitio y las imágenes van en WebP.
- Tests con `node --test`, lint, control de tipos sobre el JavaScript y una compuerta de calidad que corre antes de cada publicación.

Decisiones que podemos explicar:

- **Un solo stock, una sola gestión.** La tienda lee los mismos productos, fotos y stock que el sistema de gestión del dueño, que también hicimos nosotros. Un pedido del público cae en la misma lista de pedidos, marcado según la tienda, así nada se carga dos veces.
- **El servidor decide el precio, el total y el stock.** El navegador solo manda qué productos y cuántos. El servidor calcula cada línea con la lista al público y sus ofertas, reserva el stock y recién ahí da el número de pedido. Doce pedidos al mismo tiempo por la última unidad dejan uno solo.
- **La tienda solo ve la lista al público.** Las reglas de precio viven en una sola función, y la tienda la llama solo con la lista al público, así que nunca puede mostrar otra lista por error.
- **Pedidos sin cuenta, con frenos.** Cualquiera puede pedir sin registrarse, así que cada pedido pasa por una verificación contra bots y un límite por IP antes de escribir nada.
- **El catálogo se arma de antemano.** El catálogo completo queda guardado en el borde y se vuelve a armar solo cuando cambia un producto, un precio o una oferta, así la tienda no se pasa de los límites del plan gratis.

## Estado

En producción desde noviembre de 2026. Las reseñas de compradores y el aviso de ofertas por mail están planeados y todavía no están hechos.

## Contacto

Hecho por Celfar, Resistencia, Argentina. https://celfar.com.ar
