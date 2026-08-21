# De RAG simple a agentes · PyLatam 2026

Presentación en formato [Marp](https://marp.app/) (Markdown) convertida desde
[DOF-RAG-PyLatam-2026.pptx](DOF-RAG-PyLatam-2026.pptx). Incluye las 16 láminas,
el logo original y las notas del presentador (tiempos sugeridos, guion y
fuentes).

## Archivos

| Archivo | Descripción |
|---|---|
| `slides.md` | La presentación. Un solo archivo Markdown; `---` separa láminas |
| `images/` | Recursos (logo de la portada) |
| `index.html` | Exportación HTML estática (lista para publicar) |
| `slides.pdf` | Exportación PDF |
| [`DOF-RAG-PyLatam-2026.pptx`](DOF-RAG-PyLatam-2026.pptx) | Archivo PowerPoint original |

## Requisitos

```bash
npm install -g @marp-team/marp-cli
```

O sin instalar, con `npx @marp-team/marp-cli` delante de cada comando.

## Uso diario

### Editar con vista previa (recomendado)

Abre la carpeta en VS Code con la extensión **Marp for VS Code**:
la vista previa se actualiza al guardar y las notas aparecen en el panel
de notas del presentador.

### Exportar

```bash
# HTML estático (GitHub Pages, etc.)
marp slides.md --html -o index.html

# PDF (requiere --allow-local-files por las imágenes locales)
marp slides.md --allow-local-files -o slides.pdf

# PowerPoint editable (conserva las notas del presentador)
marp slides.md --allow-local-files --pptx -o slides.pptx
```

### Modo watch mientras editas

```bash
marp -w slides.md --html -o index.html
```

### Presentar

Abre `index.html` en el navegador:

- Flechas / espacio — avanzar y retroceder
- **`P`** — modo presentador (ventana con notas y temporizador)
- `F` — pantalla completa

## Publicar en GitHub Pages

El repositorio incluye un workflow en `.github/workflows/pages.yml` que
publica automáticamente `index.html` y los recursos estáticos cada vez que se
actualiza `main`. En el repositorio de GitHub, selecciona *Settings → Pages*
y elige **GitHub Actions** como fuente la primera vez.

## Estructura de `slides.md`

- **Frontmatter** (primer bloque `---`): tema, paginación, tamaño 16:9,
  pie de página global y estilos CSS personalizados (clase `.kicker`,
  color de títulos).
- **Directivas por lámina** con guion bajo, p. ej. `<!-- _footer: "" -->`
  para ocultar el pie en la portada.
- **Notas del presentador**: comentarios HTML `<!-- ... -->` al final de
  cada lámina. No se muestran en las diapositivas; sí en el modo
  presentador y en las notas del PPTX exportado.
- **Imágenes**: rutas relativas a `images/`. En la portada se usa
  `![bg right:30% w:400]` para colocar el logo al fondo.

## Regenerar desde el PPTX original

La conversión se hizo con `python-pptx` (texto, imágenes y notas). Si el
PPTX cambia, hay que reejecutar la extracción; los ajustes de formato
Markdown (tablas, estilos) se hicieron a mano y conviene reaplicarlos.
