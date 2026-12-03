# Plantillas

Solo aparecen los apartados que tienen algo. Cada línea acaba con su origen y su fecha.

## `NEGOCIO.md`
```markdown
# <Negocio> · qué vendemos
Última revisión del dueño: <AAAA-MM-DD>

## Lo básico
- Nombre: … (dueño, AAAA-MM-DD)
- Dirección y contacto público: …
- Horario: una línea por día
- Reservas o pedidos: …
- Pago: …

## Carta
| Nº | Plato o producto | Precio | Descripción literal | Origen |

## Alérgenos comprobados
| Plato (una fila por plato, nunca un grupo) | Alérgenos que confirma el dueño | Fecha |
Los platos que no están en esta tabla: **sin comprobar**.

## Lo que más nos preguntan
- Pregunta → respuesta

## Lo que no hacemos
## Lo que podemos contar (con su prueba)
```

## `CASA.md`
```markdown
# <Negocio> · cómo trabajamos
Última revisión del dueño: <AAAA-MM-DD>

## Quién hace qué
- <Nombre de pila>, <puesto>: …
## Quién decide
## El primer día
## Apertura (en orden)
- [ ] …
## Cierre (en orden)
- [ ] …
## Briefing: lo fijo
## Si se llena · Si falta algo · Si hay una queja
## Proveedores
| Proveedor | Qué | Días | Hora límite |
## Normas de la casa
## Errores que se repiten
```

## `CLAUDE.md` (si la carpeta ya tiene uno, lo mismo va en `MI_NEGOCIO.md`)
Lleva rutas y maneras de pedir, no copia los datos: así no hay dos versiones.
```markdown
<!-- Kit de arranque: inicio -->
# <Negocio>
Esta carpeta es de <negocio> (<ciudad>). Antes de contestar o preparar algo del negocio, usa la skill `mi-negocio`.
- Quién somos y cómo hablamos: KIT_DE_MARCA.md
- Qué vendemos: NEGOCIO.md
- Cómo trabajamos: CASA.md
- Lo que falta o no está confirmado: PENDIENTE.md · Lo que ha cambiado: CAMBIOS.md
Reglas: nada inventado; alérgenos, solo los comprobados y «confírmalo con cocina»; nada se publica ni se envía; nada de bancos, sueldos, contraseñas
ni datos de clientes.
<!-- Kit de arranque: fin -->
```
Quita las líneas de los archivos que aún no existen.

## `PENDIENTE.md`
```markdown
# Pendiente
## Falta
## No coincide
- <fuente> dice … y el dueño dice … → corrígelo en <sitio>
## Sin confirmar
```

## `CAMBIOS.md`
```markdown
- AAAA-MM-DD · <dato>: antes «…» → ahora «…» (dueño). Cambiado en: …
```
