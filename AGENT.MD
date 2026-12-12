# AGENT.MD — Cómo se monta y publica un artículo en EKO.RED

> Complementa `AGENTS.md` (arquitectura, comandos y convenciones técnicas del
> proyecto). Este archivo documenta el **flujo editorial**: de un documento
> que entregan los editores a un artículo publicado en el sitio.
>
> Última actualización: 11 de diciembre de 2026.

## 1. Regla de oro: el texto es del editor

- El contenido llega como `.docx` (o `.md`/`.txt`) desde los editores.
- **Se publica el texto exacto del documento.** Nunca se corrige ortografía,
  puntuación, acentuación, nombres propios, datos, cifras, hechos ni el tono.
  Los editores se encargan de mandar las correcciones.
- No se reescribe, se resume, se acorta ni se "mejora" ninguna frase.
- No se añaden subtítulos, destacados, negritas, enlaces ni énfasis que no
  estén en el original.
- Único cambio permitido de forma (nunca de contenido): quitar la sangría o
  tabulación inicial de los párrafos y los espacios sobrantes al final de
  línea. Los párrafos se respetan tal como vienen.
- Si el documento trae cabecera (nombre de la serie, subtítulo, firma, título
  de la entrega, fecha), no se duplica en el cuerpo: va al frontmatter y a la
  estructura de apertura (ver §5).
- Las dudas sobre contenido se le devuelven al editor; el agente no decide.

## 2. De dónde sale el contenido

- Los documentos suelen estar en `~/Downloads/` (p. ej.
  `1. Elecciones.docx`).
- Para extraer el texto de un `.docx` sin alterarlo:

```bash
cd /tmp && rm -rf docx_tmp && mkdir docx_tmp && cd docx_tmp
unzip -o "/Users/rafaelolivares/Downloads/<archivo>.docx" >/dev/null
python3 -c "
import re, html
s = open('word/document.xml', encoding='utf-8').read()
for p in re.findall(r'<w:p[ >].*?</w:p>', s, re.S):
    p = re.sub(r'<w:tab/>', '  ', p)
    print(html.unescape(re.sub(r'<[^>]+>', '', p)))
"
```

- Preferir generar el `.mdx` con un script desde el `.docx` (copiar/pegar a
  mano arriesga introducir correcciones accidentales) y luego verificar el
  texto con una comparación programa contra programa.

## 3. Ubicación y nombre del archivo

- Ruta: `data/blog/<slug>.mdx`
- El slug es el nombre del archivo sin extensión y define la URL:
  `/blog/<slug>`.
- Minúsculas, sin tildes ni eñes, palabras separadas por guiones. Descriptivo
  pero razonable; un título largo no obliga a un slug largo.
  Ej.: `Crónicas ibéricas: algunas reflexiones…` → `cronicas-ibericas-elecciones.mdx`.
- Un borrador se crea con `draft: true` (no aparece en listas, RSS ni
  sitemap).

## 4. Frontmatter

Campos obligatorios:

| Campo      | Qué poner                                                                 |
| ---------- | ------------------------------------------------------------------------- |
| `title`    | Titular. Si es una columna con serie, la cabecera de la serie + el tema.    |
| `date`     | Fecha y hora de publicación con offset local: `'YYYY-MM-DDTHH:MM:SS-04:00'`. |
| `tags`     | Etiquetas existentes cuando apliquen; crear una nueva solo si aporta.       |
| `draft`    | `false` para publicar.                                                     |
| `summary`  | 1–2 frases, ~160 caracteres, en tercera persona, sin juicios nuevos.       |
| `images`   | Ruta de la portada: `['/static/images/blog/<archivo>']`.                   |
| `authors`  | Slug de `data/authors/<slug>.md` (p. ej. `['marcostarre']`).               |

Campos opcionales (solo si el editor lo pide):

- `featured: true` — es la nota principal del home aunque no sea la más nueva.
- `excludeHero: true` — no entra en el layout del primer artículo (sí en
  listas, widgets, etiquetas, RSS y sitemap).
- `featuredOrder: N` — desempate entre varias destacadas (menor primero).
- `layout`, `canonicalUrl` — solo si hace falta.

Notas:

- El `date` con hora muestra la hora en la página del artículo; sin hora
  (formato legado `'YYYY-MM-DD'`) se muestra solo la fecha.
- Las etiquetas se normalizan a la URL: `España` → `/tags/espana`,
  `Crónicas Ibéricas` → `/tags/cronicas-ibericas`. Incluir siempre la sección
  a la que pertenece (`Mundo`, `Latinoamérica`, `Crimen`, `Ciberseguridad`,
  `Cultura`) para que el artículo aparezca en la barra de secciones y en el
  widget de secciones del sidebar.
- El `summary` es también la meta description y el texto de las tarjetas.

## 5. Estructura del cuerpo

En este orden, y sin nada más:

```markdown
![<descripción objetiva de la imagen>](/static/images/blog/<archivo>)

*<crédito de la imagen>*

**<antetítulo de la entrega si el documento lo trae>**

[<Nombre del autor>](<su Twitter>)

<texto exacto del documento, respetando sus párrafos>
```

- La imagen de portada va primero; después el crédito en cursiva
  (`*Foto: Autor / Unsplash*`, `*Wikimedia Commons*`, `*Imagen generada con
  IA*`).
- El antetítulo en negrita identifica la entrega cuando el titular es la
  cabecera de la serie.
- La firma enlaza al Twitter del autor. El nombre debe coincidir con el
  archivo de autor.
- El sitio ya muestra fecha, autor en el sidebar y etiquetas: no hace falta
  repetirlos en el cuerpo.

## 6. Imágenes

- Guardar en `public/static/images/blog/` y referenciar como
  `/static/images/blog/...` (sin el prefijo `public/`).
- Portada horizontal, idealmente ≥1200 px de ancho; el hero la recorta a
  700×300.
- **Crédito obligatorio** en la línea de cursiva y descripción objetiva en el
  `alt`.
- Imágenes disponibles ya en el repo: `public/static/images/blog/`.
- Para generar una imagen con IA se usa la herramienta de generación. Requiere
  saldo en OpenCode; si falla por saldo, se usa una imagen existente del repo
  y **se avisa al editor** para que decida.
- No subir imágenes sin verificar que el editor autoriza su uso.

## 7. Checklist de publicación

1. Extraer el texto del documento y montar `data/blog/<slug>.mdx`.
2. Verificar programa contra programa que el cuerpo sea idéntico al original.
3. Elegir imagen y escribir el crédito.
4. Instalar dependencias si hace falta: `yarn install` (no hay `npm`).
5. Compilar: `yarn build` (genera también `public/feed.xml` y
   `public/sitemap.xml`).
6. Comprobar:
   - `/blog/<slug>` carga y muestra el texto completo.
   - `/tags/<cada-tag>` existe.
   - `public/sitemap.xml` y `public/feed.xml` incluyen la URL.
   - El artículo aparece en el home (y es el hero si corresponde).
   - Meta description y fecha visibles en el HTML.
7. Si se tocó JavaScript: `yarn lint`.
8. Commit en una rama nueva (ver §10). Husky ejecuta lint-staged (eslint +
   prettier sobre lo cambiado).
9. Push y crear un PR contra `master` (ver §10). El editor revisa, aprueba y
   hace el merge.

Para editar contenido con recarga automática: `yarn start`.

## 8. Qué no se toca

- `public/feed.xml` y `public/sitemap.xml`: se generan en cada build.
- `data/sections.js`, `data/siteMetadata.js`, `data/widgets.js`,
  `data/portadaWidgets.js`: solo si el editor pide cambiar secciones, barra
  superior o portada.
- Artículos ya publicados: no se editan sin orden del editor.
- La MDX pipeline (`lib/mdx.js`) es compartida por todo el sitio: no se
  modifican plugins sin autorización.

## 9. Indicaciones del editor

> Los editores añaden aquí sus indicaciones con fecha. Todo agente debe leer
> este archivo antes de montar un artículo. Las indicaciones son acumulativas:
> la última palabra sobre el contenido es siempre del editor.

- **2026-12-11** — Publicar el texto exacto del documento original. No
  corregir nada (ortografía, puntuación, datos, nombres, tono). Los editores
  se encargan de mandar las correcciones.
- _(nuevas indicaciones se añaden debajo, con fecha)_

## 10. Ramas y pull requests

- Todo cambio se hace en una rama nueva, **nunca directamente en `master`**.
  Nombre sugerido: `contenido/<slug>` para artículos, `fix/<tema>` para
  correcciones.
- **Al completar los cambios se crea un PR contra `master`.** El editor
  revisa, aprueba y hace el merge; el agente nunca hace merge ni push a
  `master`.

```bash
git checkout -b contenido/<slug>
git add <archivos>
git commit -m "contenido: publica <slug>"
git push -u origin contenido/<slug>
gh pr create --base master --title "contenido: <slug>" --body "..."
```

- En el cuerpo del PR: qué se publica, ruta del artículo, fecha, etiquetas y
  cualquier cosa que el editor deba revisar (imagen pendiente, dudas de
  contenido).
- Los archivos generados por el build (`public/feed.xml`,
  `public/sitemap.xml`, `public/tags/*/feed.xml`) se incluyen en el commit.
