# Nolca — demo de e-commerce

Página demo para **Nolca**, cafetería y chocolatería artesanal con tres sucursales
en Buenos Aires. Hecha como pieza de venta: muestra cómo puede verse el
e-commerce de un local de barrio antes de armarlo en Tienda Nube.

**Demo en vivo:** https://ikicillof.github.io/nolca-demo/

## Qué incluye

- Catálogo de 24 productos con filtros por categoría (café, chocolatería, combos)
- Carrito con cantidades, total y persistencia en `localStorage`
- Checkout que arma el pedido como mensaje de WhatsApp
- Carta de barra con los precios de mostrador
- Las tres sucursales con foto de fachada e interior
- Sección de donaciones y formulario de contacto
- Tema claro y oscuro automáticos, según la preferencia del sistema

## Cómo está hecho

Un solo `index.html` sin dependencias ni build. Todo el CSS y el JS van inline;
las únicas cargas externas son las tipografías de Google Fonts
(Fraunces, Karla, DM Mono). Las imágenes están en `img/` en formato WebP.

```
index.html      la página entera
img/            39 imágenes optimizadas
```

Para verla en local alcanza con abrir `index.html` en el navegador.

## Configuración

Estos valores están al principio del `<script>`, al final del archivo:

| Qué | Dónde | Valor actual |
|-----|-------|--------------|
| WhatsApp de pedidos | `var WA` | `5491128397462` |
| Mail de contacto | `var MAIL` | `ikicillof@gmail.com` |
| Alias de donaciones | `<b id="alias">` en el HTML | `ivan260909` |

## Paleta y tipografía

Primario `#3E2417` · secundario `#79452F` · fondo `#FBF6E7` · acento pistacho `#6F8144`

Fraunces para títulos, Karla para el cuerpo, DM Mono para precios y etiquetas.

## Licencia

Proyecto propio. Las imágenes fueron generadas con IA para esta demo.
