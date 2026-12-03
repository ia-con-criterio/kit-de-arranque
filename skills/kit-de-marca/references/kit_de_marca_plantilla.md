# Plantilla de `KIT_DE_MARCA.md` y cómo se rellena `kit-de-marca.html`

## Reglas de escritura
- **Corto y solo suyo.** Que no pueda ser de otro negocio. Prueba: tapa el nombre; si podría ser del bar de enfrente,
  esa línea sobra.
- **Cada regla cita su origen:** `[H#]` (de `HUELLA.md`), `[P#]` o `[D#]` (de `RESPUESTAS.md`). Una regla sin cita no
  entra.
- **Palabras vetadas fuera** (`palabras_vetadas.md`) de los textos para el negocio, salvo citando a un cliente. En
  «Palabras no» y en las prohibiciones sí se nombran: ahí es donde se vetan.
- Frases cortas. Nada de «somos», «ofrecemos» ni «nuestra filosofía».
- Lo que no se sabe se escribe como `[FALTA: …]` en `KIT_DE_MARCA.md`. No se rellena a ojo. En `kit-de-marca.html` no sale: la
  página deja fuera los bloques vacíos.

## La plantilla (copia la estructura; el contenido es solo suyo)

```markdown
# Kit de marca · [Nombre del negocio]
Versión 1 · [fecha] · Hecho con tu huella (`HUELLA.md`) y tus respuestas (`RESPUESTAS.md`).

## 1. Tu negocio en una frase
[Una frase de 20 palabras como mucho, con un dato concreto.] [P#] [H#]

## 2. Lo que NO eres
- [No somos X: lo dice tu respuesta] [P#]
- … (3 a 5)

## 3. Para quién
- **Quién viene hoy:** [cliente real] [P9] [H#]
- **A quién quieres atraer:** [cliente que falta y lo que le frena] [P10]
- **Lo que dicen de ti:** [2-3 palabras que repiten las reseñas, entre comillas] [H#]

## 4. La voz
**Las 5 reglas**
1. [Regla concreta, p. ej. «De tú siempre»] [P13]
2. …
**Palabras sí:** [las suyas y las de sus clientes] [P14] [H#]
**Palabras no:** [las vetadas que más se le escapan a su sector + las que él odia] [P8]

**Tus textos** (solo se reescribe lo que existe; el «antes», literal y entre comillas)
- **Bio de Instagram** (N caracteres de 150): [texto]. Antes: «[bio actual, literal]» [H#]
  Sin la bio actual: **Bio nueva** (N caracteres de 150): [texto]. Texto nuevo, sin comparar.
  Sin Instagram: **Descripción de la ficha de Google** (N de 750), o de lo que use para presentarse.
- **Respuesta a una reseña de verdad:** reseña [H#] → [respuesta]. Sin reseñas, no hay: va a «Lo que no he podido
  comprobar».
- **Un plato o producto de la carta:** antes: «[texto de la carta, literal]» [H#] → [texto nuevo]
  Sin la carta: **Texto nuevo** de un plato que él ha descrito [P#]. Un resumen nunca va como «antes».

Si la huella y el dueño no dicen lo mismo, aquí manda el dueño; la contradicción va a `MEJORAS.md`.

## 5. El color (propuesto: confírmalo)
| Color | Hex | Para qué | De dónde sale |
|---|---|---|---|
| [nombre corto] | #RRGGBB | fondo / texto / acento / apoyo | [foto o captura] [H#] |
| [nombre corto] | #RRGGBB · **aproximado, sin foto** | … | [lo que él nombra] [P#] · mándame una foto de [eso] |
(3 a 6 colores, más un neutro para la letra si hace falta, cada uno de algo que se ve o que él nombra. Sin foto, el hex es aproximado y se dice en la misma
celda; no deja de serlo aunque él diga «valen».)

## 6. Las letras
Pareja N.º [n]: **[Titulares]** + **[Texto]**. Por qué: [razón] [P#].
Si el negocio ya tiene sus letras: **Tus letras: [las suyas]** [P#] o [H#] (son las oficiales). Alternativa para la
web: pareja N.º [n], **[Titulares]** + **[Texto]**, porque [razón].

## 7. Las prohibiciones (hasta 10)
1. [Lo que haría que pareciera genérico en su caso, con su fuente] [P#] [H#]
… (hasta 10, cada una suya: si valdría para cualquier negocio de su tipo, fuera. Aquí van también las reglas de foto
y de piezas: qué no se fotografía, qué filtro no, qué no se pone en un cartel)

*Y las de cualquier negocio, que no cuentan en tu lista: no se inventan horarios, precios, platos, premios ni
opiniones de clientes, y no se publica nada que no hayas leído tú.*

## 8. El resumen para pegar
(15 líneas como mucho. Para las instrucciones de ChatGPT, de Canva o de cualquier IA. Sin citas `[H#]`, que ahí no
sirven; todo lo demás, igual que arriba.)
```

## Cómo se rellena `kit-de-marca.html`

1. **Elige la maqueta** con el bloque «Lo que ves» (P17-P20) y el humor (P16). Di cuál y por qué en una frase.
   - `sobria.html` (editorial sobria): pocas cosas, materiales nobles, local moderno o de autor, «menos es más».
   - `calida.html` (cálida tradicional): oficio, familia, madera, barrio, recetas heredadas, rótulo antiguo.
   - `grafica.html` (gráfica popular): color, calle, ruido, humor alto (P16 ≥ 4), público joven, rótulos grandes.
   Si dos encajan igual, la sobria: es la que menos se equivoca.
2. **Copia la maqueta** de la carpeta `assets/` de esta skill y llámala `kit-de-marca.html`.
3. **Cambia solo el bloque de datos**, lo que va entre `<!--DATOS-INICIO-->` y `<!--DATOS-FIN-->`. No toques nada
   más: el diseño, el contraste y la impresión dependen de ese código.
4. Escribe el JSON con código si puedes (`json.dumps(datos, ensure_ascii=False)` y luego cambia `</` por `<\/`).
   Si no puedes ejecutar código, escríbelo a mano con cuidado: comillas dobles y sin comas al final.
5. Pon `"plantilla": false`. Mientras esté en `true`, la página enseña un aviso de «maqueta sin rellenar».

### Los campos

```json
{
  "plantilla": false,
  "negocio": "Nombre tal cual lo escribe el dueño",
  "lugar": "Ciudad · barrio",
  "fecha": "25 de noviembre de 2026",
  "maqueta_por_que": "Una frase: por qué esta maqueta [P18]",
  "logo": "",
  "frase": {"texto": "…", "cita": "[P1] [H3]"},
  "no_eres": [{"texto": "…", "cita": "[P5]"}],
  "para_quien": [{"titulo": "Quién viene hoy", "texto": "…", "cita": "[P9]"}],
  "voz": {
    "reglas": [{"texto": "…", "cita": "[P13]"}],
    "si": ["palabra", "otra"],
    "no": ["palabra", "otra"],
    "textos": [{"titulo": "Bio de Instagram", "antes": "…", "despues": "…", "cita": "[H4]"}]
  },
  "colores": [{"nombre": "…", "hex": "#RRGGBB", "uso": "fondo", "de_donde": "Foto de la barra [H7]",
               "confirmado": false, "sin_foto": false}],
  "letras": {"pareja": 1, "titulos": "Fraunces", "texto": "Inter",
             "titulos_css2": "Fraunces:wght@400;700", "texto_css2": "Inter:wght@400;600",
             "por_que": "…", "cita": "[P17]", "alternativa": ""},
  "prohibiciones": [{"texto": "…", "cita": "[P6]"}],
  "resumen": "Las 15 líneas para pegar, separadas por \n"
}
```

- `uso` es uno de: `fondo`, `texto`, `acento`, `apoyo`. Lo ideal: un fondo, un texto, un acento y el resto apoyo.
- `sin_foto`: `true` si el color sale de lo que dijo y no de una imagen. La página pone «aproximado, sin foto» y pide
  la foto.
- `textos`: sin original, `"antes": ""` y la página lo marca «Texto nuevo». Un texto que no se puede escribir (no hay
  reseñas) no se pone; si se queda con `[FALTA: …]`, la página no lo enseña.
- `prohibiciones`: hasta 10. La página pone sola el pie fijo de las normas de oficio: no lo repitas en la lista.
- `letras` con las letras propias del negocio: `"pareja": 0`, sus nombres en `titulos` y `texto`, y en `titulos_css2`
  y `texto_css2` el nombre con `+` en vez de espacios y sin pesos (`Anton`), solo si está en Google Fonts; si no, vacío
  (la página usa la letra del sistema). En `alternativa`, una frase: «Alternativa para la web: pareja 9, Oswald +
  Source Serif 4, porque…».
- `logo`: vacío si no hay. Si tienes el archivo y puedes ejecutar código, mételo como `data:image/png;base64,…`
  (así la página funciona sola, sin archivos al lado). Si no, el nombre del archivo (`logo.png`) y avisa de que tiene
  que estar en la misma carpeta. Si falla, la página pone el nombre del negocio en su lugar.
- Los colores que no lleguen a 4,5:1 entre sí los marca la propia página; la página nunca pone texto en un color que
  no se lea: usa el negro o el blanco que mejor contraste (es la regla de respaldo). Cuéntaselo al dueño así: «tu
  [color] no se lee como letra sobre [color]: úsalo para fondos o detalles, no para texto».
