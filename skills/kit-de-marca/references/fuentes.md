# Las 12 parejas de letras (Google Fonts, gratis)

**Si el negocio ya tiene sus letras** (las dice el dueño o se ven en su rótulo, su carta o su logo), **esas son las
oficiales**: se escriben en el kit de marca con su origen [P#] o [H#], y de esta lista se propone **una** pareja como
alternativa para la web. Si no sabes cómo se llama una letra que ves, descríbela («la de palo seco y estrecha de tu
rótulo») y pregúntale si sabe el nombre: no lo adivines.

**Si no tiene letras propias**, lista cerrada: se elige **una** de estas 12 y no otra. Todas son de Google Fonts,
gratuitas para uso comercial (licencia SIL Open Font License), con acentos, eñe, ¿ y ¡. Se instalan gratis en el
ordenador y se usan en la web. En Canva, búscala por su nombre; si no aparece, subir una letra propia es función de
los planes de pago de Canva.

**Cómo se elige:** por lo que dijo el dueño en el bloque «Lo que ves» (P17-P20) y su registro al hablar (P13, P16).
En el kit de marca se escribe el número de la pareja, las dos familias y la razón, citando de dónde sale: «Pareja 6, porque
el local es una antigua taberna con rótulo pintado a mano [P2] [H8]».

**Columna `css2`:** es el texto exacto que va en la página `kit-de-marca.html` (campos `titulos_css2` y `texto_css2`).
Se comprobó una a una el 25-nov-2026 contra `fonts.googleapis.com/css2` (todas devolvieron 200). No añadas pesos: si
se pide un peso que la familia no tiene, Google rechaza la petición entera y la página sale con la letra del sistema.

| N.º | Titulares | Texto | Carácter | Para qué negocio va | Cuándo no |
|---|---|---|---|---|---|
| 1 | Fraunces | Inter | Editorial con calidez; serifa blanda, se lee moderna | Cafetería de especialidad, bistró, panadería de barrio nueva | Si el dueño quiere algo seco y sin adorno |
| 2 | Cormorant Garamond | Work Sans | Clásica y fina, de libro antiguo | Restaurante de mantel, vinoteca, hotel pequeño | En carteles vistos de lejos: el trazo fino se pierde |
| 3 | DM Serif Display | DM Sans | Clásica con mucho contraste, directa | Marisquería, brasería, restaurante de producto | Si el humor es alto (P16 ≥ 4) |
| 4 | Archivo Black | Archivo | Rotunda, de cartel; mucho peso | Hamburguesería, bar de barrio con carácter, comida para llevar | En un sitio tranquilo y de mantel |
| 5 | Libre Caslon Text | Libre Franklin | Tradición de imprenta, seria y amable | Casa de comidas, ultramarinos, librería con café | Si el local es nuevo y lo quiere parecer |
| 6 | Alfa Slab One | Lato | Rótulo antiguo, popular, de feria | Taberna, bocatería, churrería, bodega a granel | Si el dueño huye de lo antiguo (P5) |
| 7 | Bodoni Moda | Jost | Moda, contraste alto, lujo sobrio | Coctelería, pastelería fina, tienda gourmet | En un bar de menú del día: aleja al cliente |
| 8 | Young Serif | Instrument Sans | Amable, redondeada, de ilustración | Panadería, cafetería familiar, sitio de desayunos | Si busca seriedad |
| 9 | Oswald | Source Serif 4 | Condensada, de periódico y de mercado | Bar de tapas, mercado, taberna urbana | En textos largos de titular: cansa |
| 10 | Instrument Serif | Inter Tight | Fina y actual, de revista | Restaurante de autor, bar de vinos, estudio de catas | En pantallas pequeñas a menos de 24 px |
| 11 | Big Shoulders Display | Barlow | Industrial, de nave y de taller | Cervecería artesana, asador en nave, tostadero de café | En un sitio pequeño y doméstico |
| 12 | Unbounded | Manrope | Ancha, joven, de pantalla | Heladería, poke, bar de cócteles para público joven | Si el cliente medio es mayor (P9) |

## El texto exacto para la página (`css2`)

| N.º | `titulos_css2` | `texto_css2` |
|---|---|---|
| 1 | `Fraunces:wght@400;700` | `Inter:wght@400;600` |
| 2 | `Cormorant+Garamond:wght@500;700` | `Work+Sans:wght@400;600` |
| 3 | `DM+Serif+Display` | `DM+Sans:wght@400;600` |
| 4 | `Archivo+Black` | `Archivo:wght@400;600` |
| 5 | `Libre+Caslon+Text:wght@400;700` | `Libre+Franklin:wght@400;600` |
| 6 | `Alfa+Slab+One` | `Lato:wght@400;700` |
| 7 | `Bodoni+Moda:wght@500;700` | `Jost:wght@400;600` |
| 8 | `Young+Serif` | `Instrument+Sans:wght@400;600` |
| 9 | `Oswald:wght@500;700` | `Source+Serif+4:wght@400;600` |
| 10 | `Instrument+Serif` | `Inter+Tight:wght@400;600` |
| 11 | `Big+Shoulders+Display:wght@700;900` | `Barlow:wght@400;600` |
| 12 | `Unbounded:wght@500;800` | `Manrope:wght@400;600` |

Los nombres de familia (`titulos` y `texto` en la página) se escriben con espacios, tal cual la columna «Titulares» y
«Texto» de la primera tabla.

## Reglas de uso (van al kit de marca)
- Titulares con la primera, todo lo demás con la segunda. No se mezcla una tercera.
- Los titulares, cortos: 2 a 6 palabras.
- Mayúsculas solo en titulares cortos y si la familia lo aguanta (4, 6, 9, 11 y 12 sí; 2, 7 y 10, mejor no).
- Si una herramienta no tiene la familia, se instala o se sube desde Google Fonts. No se cambia por «una parecida»
  sin apuntarlo en el kit de marca.
