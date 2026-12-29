# Kate Studio — Catálogo Web

Catálogo interactivo de ropa, calzado y accesorios pensado para compartir en redes sociales y recibir pedidos directos por WhatsApp.

## Demo en vivo
- Netlify: `(https://katestudiostyle.netlify.app/)`

## Características
- Búsqueda y filtrado de productos.
- Vista de detalle con selección de talla y color.
- Carrito lateral con cálculo de subtotal.
- Flujo de compra por WhatsApp con resumen del pedido.
- Efectos y animaciones (preloader, cursor personalizado, fondo aurora/parallax, marquee, tilt 3D y botones shimmer).

## Stack técnico
- HTML5
- Tailwind CSS
- JavaScript (Vanilla)

## Configuración
Dentro de `index.html`, en el bloque `<script>`, ajusta:
- `WHATSAPP_NUMBER`: número con código de país (sin `+` ni espacios).
- `STORE_NAME`: nombre visible de la tienda.

## Actualización y despliegue
1. Edita `index.html` en local.
2. Sube los cambios a la rama `main` en GitHub.
3. Netlify compila y publica automáticamente.
