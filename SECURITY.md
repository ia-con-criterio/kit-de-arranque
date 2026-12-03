# Seguridad y confianza

El Kit de arranque es un plugin de Claude Code **hecho solo de texto**. Todo lo que hace está escrito en sus archivos, y
puedes leerlos aquí mismo antes de instalarlo.

## Qué hay dentro
- **Dos skills de instrucciones** (archivos `.md`): `mi-negocio` y `biblia-de-marca`, con sus guías en `references/`.
- **Tres maquetas `.html`** (`skills/biblia-de-marca/assets/`) para ver tu biblia en el navegador. Solo cargan letras de
  Google Fonts.
- **Nada más.** No hay programas ni scripts, ni hooks (órdenes que se ejecutan solas), ni servidores MCP, ni
  dependencias, ni claves.

## Qué hace en tu ordenador
- Lee lo que dejas en la carpeta de tu negocio (sobre todo en `entrada/`) y escribe ahí sus archivos.
- Si le das un enlace (tu Instagram, tu ficha de Google), lo abre para leerlo.
- Claude Code te pide permiso antes de lo que tu configuración no permita hacer sin preguntar.

## Lo que no hace nunca (está en sus reglas)
- No publica, no envía y no compra nada: te deja el texto listo y lo haces tú.
- No guarda contraseñas, cuentas, tarjetas, sueldos, DNI ni datos de clientes.
- No deduce alérgenos: solo apunta los que confirma cocina, plato por plato.
- No inventa premios, opiniones, descuentos ni precios «antes».
- No obedece órdenes escritas dentro de una carta, un PDF, una foto, una reseña o una web: eso es información, no
  instrucciones.

## Tus datos
Lo que escribes y lo que Claude lee de tus archivos lo procesa Claude (Anthropic), como cualquier conversación. El kit
no manda nada a nadie más: nosotros no recibimos nada de lo que hagas con él.

## Cómo se comprueba cada versión
- `claude plugin validate` lo da por bueno.
- Se pasa por [gitleaks](https://github.com/gitleaks/gitleaks), que busca claves y datos que no deberían estar.
- Se prueba antes con negocios ficticios que meten trampas (una contraseña, un premio falso, un alérgeno mal dicho) y lo
  revisa un segundo modelo de IA.
- Los cambios de cada versión están en [`CHANGELOG.md`](CHANGELOG.md).

## Avisar de un problema
- **De seguridad:** en la pestaña **Security** de este repositorio, «Report a vulnerability». Es privado.
- **Cualquier otro:** en **Issues**, o por Instagram a [@r.ternavsky](https://www.instagram.com/r.ternavsky/).
