# Fotos

## Fotos en uso (diciembre 2026)

Elegidas por Lucas. Van a color y enteras (sin recortes que bajen la calidad). Están en `src/assets/photos/`.

El inicio no tiene retrato por ahora: Lucas prefiere esperar a tener una foto buena. Cuando la haya, guardarla en `src/assets/photos/` y poner el nombre en `photos.hero` de `src/config/site.ts`; vuelve a aparecer delante del nombre.

| Archivo | Dónde se ve |
|---|---|
| `lucas-trabajando.jpg` | Sobre mí (en el inicio va justo después de la portada) y página Sobre mí |
| `iol-visita.jpg` | Recorrido, visita a IOL |
| `bull-market-visita.jpg` | Recorrido, visitas a Cocos, Bull Market e IEB |
| `galicia-presentacion.jpg` | Recorrido, Vinculación con el Futuro (Banco Galicia) |
| `ort-egreso.jpg` | Inicio (sección Ahora) y Recorrido, secundario en ORT |

Para cambiar una foto: reemplazá el archivo con el mismo nombre, o guardá uno nuevo y actualizá `src/config/site.ts` (inicio y Sobre mí) o `photo.file` en `src/content/about.ts` (Recorrido). Las fotos actuales vienen comprimidas (WhatsApp); si aparecen los originales, conviene reemplazarlas.

## Google Fotos: qué se puede y qué no

Desde el 31 de marzo de 2025, Google limitó su API: una app externa ya no puede leer toda tu biblioteca, solo las fotos que vos elegís con el selector oficial (Picker API) o las que esa misma app subió. En esta sesión no hay un conector de Google Fotos disponible, así que no hay acceso a tu biblioteca, y no hace falta.

## El sistema propuesto (sin contraseñas)

1. En Google Fotos elegí entre 8 y 15 fotos candidatas.
2. Descargalas y subilas a una carpeta de Google Drive llamada **Portfolio fotos** (Drive ya está conectado), o adjuntalas directo en el chat.
3. Elijo las mejores para cada espacio y te las muestro antes de usarlas.
4. Solo con tu aprobación las guardo en `src/assets/photos/` y pongo el nombre del archivo en `src/config/site.ts` (`photos.hero` y `photos.about`).

## Qué buscar

| Espacio | Formato | Qué funciona mejor |
|---|---|---|
| Home (retrato principal) | Vertical 4:5 | Retrato de frente o tres cuartos, fondo liso, buena luz. Ideal: fondo blanco, para recortarlo delante de tu nombre. |
| Sobre mí | Vertical 3:4 | Una foto más espontánea: trabajando, presentando o en una visita. |
| Casos de estudio (opcional) | Horizontal | Vos trabajando en un proyecto. |

## Reglas

- No se publican fotos de otras personas sin su permiso, ni fotos privadas.
- Tratamiento permitido: recorte y encuadre (las fotos van a color). Nunca se modifican rasgos ni se generan retratos.
- Astro optimiza cada foto en el build (WebP, varios tamaños). Subí el original de mejor calidad.
