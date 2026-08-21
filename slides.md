---
marp: true
theme: default
paginate: true
size: 16:9
title: De RAG simple a agentes · PyLatam 2026
author: Joaquín Bravo Contreras
footer: DOF–RAG · PyLatam 2026
style: |
  section {
    font-family: "Helvetica Neue", Arial, sans-serif;
  }
  h1 { color: #b3452a; }
  h2 { color: #333; }
  .kicker { color: #b3452a; font-size: 0.7em; text-transform: uppercase; letter-spacing: 0.12em; }
  table { margin: 0 auto; font-size: 0.72em; }
  th, td { padding: 0.25em 0.6em; }
  blockquote { font-size: 0.78em; margin: 0.5em 0; padding: 0.2em 0.8em; }
  pre { font-size: 0.7em; }
  section.compact { font-size: 26px; }
  section.compact img { display: block; margin: 0.3em auto; }
---

<!-- _footer: "" -->
<!-- _paginate: false -->

<span class="kicker">PyLatam 2026</span>

# De RAG simple a agentes

Lecciones construyendo sistemas de IA open source · capítulo 2

**Joaquín Bravo Contreras**
Codeando Guadalajara · DOF–RAG

![bg right:30% w:400](images/slide01.png)

Archivo computacional abierto — México · 1999–2026

<!--
Tiempo sugerido: 0:40

Abrir con continuidad: el capítulo 1 fue construir un RAG; este capítulo es descubrir qué se rompe cuando el prototipo crece, se mide y empieza a tomar decisiones. Prometer tres historias concretas: datos, búsqueda y un agente acotado.

[Sources]
- Repositorio DOF-RAG — https://github.com/CodeandoGuadalajara/dof-rag
- Sitio y bitácora del proyecto — https://codeandoguadalajara.github.io/dof-rag-website/es/
[/Sources]
-->
---

<span class="kicker">El DOF</span>

## El DOF publica la ley. Encontrarla sigue siendo difícil

- **Registro oficial** — leyes, decretos, reglamentos, acuerdos y normas desde 1930
- **El problema** — información pública, pero repartida entre años, formatos y dependencias
- **Pregunta ciudadana** — *"¿Qué permisos necesito para abrir un restaurante en Guadalajara?"*

**La respuesta existe. Está repartida.**

Nuestra misión: preguntas naturales, respuestas con citas verificables.

`dof-rag = buscar · leer · citar`

<!--
Tiempo sugerido: 1:30

Explicar el DOF sin asumir contexto jurídico: es el registro oficial donde México publica leyes, decretos, reglamentos, acuerdos y normas. La información es pública, pero una pregunta cotidiana puede exigir conectar publicaciones de distintos años y dependencias. La meta no es una respuesta convincente: es una respuesta que permita abrir la fuente y verificarla.

[Sources]
- Sitio DOF-RAG — https://codeandoguadalajara.github.io/dof-rag-website/es/
- Conversión de 657 mil documentos Word — https://codeandoguadalajara.github.io/dof-rag-website/es/blog/2026/04/657-mil-documentos-despues-cmo-convertimos-todo-el-dof-a-markdown/
- Pipeline histórico del proyecto — https://codeandoguadalajara.github.io/dof-rag-website/es/blog/2025/11/cuatro-pasos-para-domar-el-dof-conversin-limpieza-anlisis-y-estructura/
[/Sources]
-->
---

<span class="kicker">La escala</span>

## El prototipo dejó de caber

La pregunta cambió de *"¿funciona?"* a *"¿podemos verificarlo a escala?"*

| | |
|---|---|
| **657,867** | documentos Word convertidos e incorporados al corpus |
| **6.73 M** | chunks reconstruibles e indexables |
| **42** | preguntas curadas en Eval v4, con evidencia de referencia |

<!--
Tiempo sugerido: 1:00

Usar las cifras para cambiar la escala mental. Ya no son algunos PDFs: la era Word completa produjo cientos de miles de documentos y millones de chunks. Las 42 preguntas no pretenden cubrir el derecho mexicano; son el inicio de una evaluación de dominio pública, trazable y revisable.

[Sources]
- PR #62: construcción del corpus completo — https://github.com/CodeandoGuadalajara/dof-rag/pull/62
- Blog: bugs de escala del corpus — https://codeandoguadalajara.github.io/dof-rag-website/es/blog/2026/08/corpus-completo-bugs-de-escala/
- PR #65: publicación de Eval v4 — https://github.com/CodeandoGuadalajara/dof-rag/pull/65
- Eval v4 — https://codeandoguadalajara.github.io/dof-rag-website/es/evals/v4/
[/Sources]
-->
---

<span class="kicker">Recap · Capítulo 1</span>

## RAG en 60 segundos: buscar antes de responder

**DOF** (fuentes) → **Markdown** (texto limpio) → **Chunks** (pasajes) → **Retriever** (top-k) → **LLM** (respuesta citada)

> RAG = retrieval + generación: el modelo recibe evidencia, no todo el archivo.

<!--
Tiempo sugerido: 1:50

Definir RAG con una analogía sencilla. En vez de pedir al modelo que recuerde todo el DOF, primero buscamos pasajes y luego se los entregamos para responder. Chunk es un fragmento manejable; retriever es el componente que ordena fragmentos. El capítulo 1 era lineal: el mismo camino para cada archivo y la misma estrategia para cada pregunta.

[Sources]
- Paper original de RAG — https://arxiv.org/abs/2005.11401
- Repositorio DOF-RAG — https://github.com/CodeandoGuadalajara/dof-rag
[/Sources]
-->
---

<span class="kicker">Un año después</span>

## Tres historias, un hilo: medir antes de confiar

1. **Los datos** — un `.doc` pequeño hace explotar el chunker
2. **La búsqueda** — híbrido mejora relevancia; FTS5 deja de tardar 21 h
3. **El agente** — el LLM decide cómo buscar, dentro de un contrato
4. **El cierre** — agentes de código, Eval v4 pública y lo que sigue

<!--
Tiempo sugerido: 0:50

Presentar el mapa como tres historias y un cierre. En cada historia seguiremos el mismo patrón: qué parecía razonable, qué falló al escalar y qué regla de diseño quedó. Así el público puede separar las piezas sin perder el hilo.

[Sources]
- Repositorio DOF-RAG — https://github.com/CodeandoGuadalajara/dof-rag
- Bitácora del proyecto — https://codeandoguadalajara.github.io/dof-rag-website/es/
[/Sources]
-->
---

<span class="kicker">Escalón 1 · Corpus</span>

## 657,867 archivos: el RAG empieza como ingeniería de datos

1. **Descargar `.doc`** — SIDOF, rutas estables y metadatos por documento
2. **Convertir** — LibreOffice headless: `.doc` → `.docx`
3. **Extraer** — Pandoc + Lua: estructura, texto e imágenes
4. **Verificar** — hashes, tamaños, fallos y reanudación

> **Lección:** cobertura, fidelidad y reanudación son métricas distintas.

<!--
Tiempo sugerido: 2:10

Recorrer el pipeline como Python de producción. Cada etapa deja artefactos, registra fallos y permite reanudar. LibreOffice convierte el formato binario; Pandoc y un filtro Lua preservan estructura e imágenes; hashes y tamaños permiten verificar cobertura. Antes de discutir agentes, hay que construir un corpus observable y repetible.

[Sources]
- Blog: conversión de la era Word — https://codeandoguadalajara.github.io/dof-rag-website/es/blog/2026/04/657-mil-documentos-despues-cmo-convertimos-todo-el-dof-a-markdown/
- Blog: cuatro pasos del pipeline — https://codeandoguadalajara.github.io/dof-rag-website/es/blog/2025/11/cuatro-pasos-para-domar-el-dof-conversin-limpieza-anlisis-y-estructura/
- PR #53: enriquecimiento con captions de imágenes — https://github.com/CodeandoGuadalajara/dof-rag/pull/53
[/Sources]
-->
---

<!-- _footer: Profundiza: blog 'Bugs de escala' · PR #62 en notas -->

<span class="kicker">Bug de escala · Chunking</span>

## Un archivo de 6.2 MB produjo 21 GiB de chunks

**entrada 6.2 MB** → **21 GiB salida accidental**

- **519,113 chunks**
- **66 KB** — encabezado ASCII de una tabla gigante
- **≤ 0** — presupuesto de tokens; aparecieron chunks de 1 carácter
- **195** — chunks después del fix, generados en 4 segundos

<!--
Tiempo sugerido: 2:20

Contar la secuencia causal. Un documento de 6.2 MB tenía un encabezado de tabla ASCII de 66 KB. El chunker restó ese encabezado al límite de tokens; el presupuesto quedó en cero o negativo y un fallback produjo 519,113 chunks de un carácter. El resultado ocupó 21 GiB. El fix agregó invariantes y manejo específico de tablas gigantes: 195 chunks en cuatro segundos. Lección: valida propiedades del resultado, no sólo que la función termine.

[Sources]
- Blog: corpus completo y bugs de escala — https://codeandoguadalajara.github.io/dof-rag-website/es/blog/2026/08/corpus-completo-bugs-de-escala/
- PR #62: corpus completo, incidentes y correcciones — https://github.com/CodeandoGuadalajara/dof-rag/pull/62
- Blog: patrón de chunking del DOF — https://codeandoguadalajara.github.io/dof-rag-website/es/blog/2026/05/chunker-patron-dof/
- Blog: Custom vs Chonkie — https://codeandoguadalajara.github.io/dof-rag-website/es/blog/2026/07/custom-vs-chonkie-decision-chunker/
[/Sources]
-->
---

<span class="kicker">Escalón 2 · Búsqueda</span>

## Tres formas de buscar el mismo DOF

| Lexical / BM25 | Vectorial | Híbrida |
|---|---|---|
| "artículo 27" — exacto | "regla sobre agua" — semántico | ambas señales — fusiona |
| premia palabras, números y siglas | premia significado y contexto | combina dos rankings |
| rápido · explicable | tolera paráfrasis | mejor baseline medido |

> Python mental model: dos funciones de score, una fusión y una eval para elegir.

<!--
Tiempo sugerido: 2:15

Explicar BM25 como un contador sofisticado que premia coincidencias raras: títulos, números de artículo y siglas. Explicar embeddings como coordenadas: textos con significado parecido quedan cerca aunque no compartan palabras. La búsqueda híbrida fusiona ambos rankings. No presentar una como sustituto universal de la otra; el tipo de consulta cambia qué señal ayuda.

[Sources]
- BM25 and Beyond — https://doi.org/10.1561/1500000019
- Paper: Late Chunking — https://arxiv.org/abs/2409.04701
- Paper original de Reciprocal Rank Fusion — https://research.google/pubs/reciprocal-rank-fusion-outperforms-condorcet-and-individual-rank-learning-methods/
- PR #58: BM25, late chunking y benchmark — https://github.com/CodeandoGuadalajara/dof-rag/pull/58
[/Sources]
-->
---

<!-- _footer: Benchmark híbrido · PR #59 y corrida reproducible en notas -->
<!-- _class: compact -->

<span class="kicker">Evidencia · Eval propio</span>

## En nuestro dominio, híbrido superó a cada componente

![w:560](images/slide09-chart.png)

BM25 aporta exactitud; los vectores, paráfrasis. La fusión *weighted* α=0.5 combinó ambos errores (**+4.5 pts sobre BM25**). No elegimos por moda: medimos preguntas del dominio.

<!--
Tiempo sugerido: 1:50

Leer cuatro barras: Vector 56.1, BM25 61.6, RRF 63.3 e híbrido weighted 66.1 en MRR × 100. MRR recompensa que el documento correcto aparezca arriba. El híbrido ganó 4.5 puntos sobre BM25 sin cambiar de modelo: combinó errores distintos. Aclarar que es un resultado de nuestro conjunto de preguntas, no una ley universal.

[Sources]
- Blog: benchmark híbrido y throughput M3/GGUF — https://codeandoguadalajara.github.io/dof-rag-website/es/blog/2026/08/benchmark-hibrido-m3-gguf/
- PR #59: recuperación híbrida — https://github.com/CodeandoGuadalajara/dof-rag/pull/59
- Commit: evaluación de 499 documentos / 3,023 consultas — https://github.com/CodeandoGuadalajara/dof-rag/commit/2c9a890ea914b9c462f604a33407f61aefbe2192
- Paper original de Reciprocal Rank Fusion — https://research.google/pubs/reciprocal-rank-fusion-outperforms-condorcet-and-individual-rank-learning-methods/
[/Sources]
-->
---

<!-- _footer: Profundiza: evaluación BM25 · PR #63 en notas -->

<span class="kicker">Bug de escala · FTS5</span>

## El mismo benchmark: 21 horas → 34 minutos

**21 h** consulta con stopwords → **34 min** poda por IDF → **0.7 s** por consulta

top-50 igual: **99.97%**

- **"de"** aparecía en casi todos los documentos
- **df > N/2** — eliminar términos que no discriminan
- **top-50** — candidatos idénticos después de la poda

> La optimización fue semántica: pedirle menos al índice sin cambiar el resultado.

<!--
Tiempo sugerido: 2:20

Una corrida del benchmark tardaba unas 21 horas. En FTS5, palabras como ‘de’ aparecían en 99.97% de los documentos; atravesaban posting lists enormes sin ayudar a ordenar. Podamos términos con frecuencia documental mayor a N/2. La corrida bajó a 34 minutos y cada consulta a unos 0.7 segundos. La verificación fue comparar top-50 antes y después: idénticos. Optimizar fue entender la consulta, no cambiar de base de datos.

[Sources]
- Blog: evaluación BM25 en el corpus completo — https://codeandoguadalajara.github.io/dof-rag-website/es/blog/2026/08/eval-bm25-corpus-completo/
- PR #63: BM25 v3 y evaluación full-corpus — https://github.com/CodeandoGuadalajara/dof-rag/pull/63
- Documentación oficial de SQLite FTS5 — https://www.sqlite.org/fts5.html
[/Sources]
-->
---

<span class="kicker">Escalón 3 · Agentes</span>

## Tres caminos hacia la búsqueda agéntica

| Retrieval primero (buscador) | Agente al mando (harness) | Modelo entrenado (modelo) |
|---|---|---|
| mejor contexto | plan + herramientas | trazas → política |
| retriever y reranker ordenan la evidencia | decide consultas, herramientas y cuándo seguir | aprende a buscar con trayectorias de ejemplo |
| el LLM recibe mejores pasajes | límites y trazas importan | Toast-like · después |

> DOF-RAG hoy: retrieval híbrido + harness acotado; modelo especializado, después.

<!--
Tiempo sugerido: 2:20

Usar la taxonomía de Doug Turnbull para desambiguar ‘búsqueda agéntica’. Retrieval-first mejora lo que el buscador entrega. Harness-first permite que un loop elija consultas y herramientas. Model-first entrena un modelo con trayectorias de búsqueda. Ubicar el proyecto: hoy combinamos búsqueda híbrida con un harness acotado; un modelo especializado queda después.

[Sources]
- Three kinds of agentic search — https://softwaredoug.com/blog/2026/06/08/three-kinds-of-agentic-search
- Paper ReAct — https://arxiv.org/abs/2210.03629
- Toast-1: search model trained from trajectories — https://www.mixedbread.com/blog/toast-1
- PR #67: bounded agent loop — https://github.com/CodeandoGuadalajara/dof-rag/pull/67
[/Sources]
-->
---

<!-- _footer: Implementación abierta: PR #67 y commits de evidencia en notas -->

<span class="kicker">Agente acotado</span>

## Nuestro agente explora; el contrato decide si puede responder

**Pregunta** (intención + fecha) → **Plan** (qué falta saber) → **Buscar** (lexical · vector · leer) → **Respuesta** (sólo citas leídas)

```
CONTRATO
turnos <= 8
calls  <= 8
cutoff = fijo
citar  = leído
trace  = sí
```

> Agéntico no significa autónomo: significa decisiones explícitas y observables.

<!--
Tiempo sugerido: 2:30

Recorrer el diagrama. El LLM puede planear, escoger búsqueda lexical, vectorial o híbrida, listar publicaciones y leer pasajes. La frontera clave está entre descubrir y citar: un resultado de búsqueda no es evidencia; sólo lo leído puede sostener la respuesta. El contrato limita turnos y herramientas, fija fecha de corte y guarda la traza. Agéntico no significa sin límites.

[Sources]
- PR #67: loop agéntico acotado — https://github.com/CodeandoGuadalajara/dof-rag/pull/67
- Commit: exigir respuestas citadas — https://github.com/CodeandoGuadalajara/dof-rag/commit/5b612e7e902609d48db1e642dbfe27bdafcd5b7a
- Commit: cobertura multi-documento — https://github.com/CodeandoGuadalajara/dof-rag/commit/103f57286cb16eb605a4889a26a2043852cd4220
- Paper ReAct — https://arxiv.org/abs/2210.03629
[/Sources]
-->
---

<span class="kicker">Agente acotado · Ejemplo</span>

## Un buen agente también sabe cuándo no responder

- **Pregunta** — *"¿Cuándo se derogó esta norma?"*
- **Explora** — busca por título y fecha; luego lee los pasajes
- **Decide** — cita una fecha o declara evidencia insuficiente

> La búsqueda pone a prueba la premisa antes de producir una respuesta.

<!--
Tiempo sugerido: 1:35

Usar el ejemplo como protocolo, no como afirmación jurídica específica. Una pregunta puede contener una premisa falsa o no demostrada. El agente primero descubre publicaciones, luego lee evidencia y sólo entonces decide: devolver una fecha con cita o declarar evidencia insuficiente. Un sistema que se abstiene correctamente puede ser más útil que uno que siempre completa.

[Sources]
- PR #67: corrección de premisas y abstención — https://github.com/CodeandoGuadalajara/dof-rag/pull/67
- Commit: correcciones sustantivas de premisa — https://github.com/CodeandoGuadalajara/dof-rag/commit/eefdb1c3e618308bbd5656723239c3efbfe68b7b
- SURE-RAG: evidence sufficiency — https://arxiv.org/abs/2605.03534
- Survey de evaluación de RAG — https://arxiv.org/abs/2504.14891
[/Sources]
-->
---

<span class="kicker">Desarrollo asistido</span>

## Los agentes de código ampliaron el equipo, no la autoridad

ChatGPT / Codex con control remoto · **pi agent por SSH**

1. **Detectar gap** — fechas faltantes, métricas dudosas, riesgos de escala
2. **Acotar tarea** — un script, un benchmark o un PR revisable
3. **Exigir prueba** — diff, tests, reportes y comandos reproducibles
4. **Revisión humana** — interpretar resultados y decidir qué se integra

> **Regla del equipo:** el agente acelera la producción de evidencia; las personas conservan el criterio y el merge.

<!--
Tiempo sugerido: 1:40

Aterrizar el uso real: ChatGPT/Codex con control remoto y pi agent por SSH ayudaron a encontrar huecos de fechas, generar scripts de auditoría, revisar PRs y ejecutar tareas largas. El patrón fue detectar un gap, acotar un entregable revisable, exigir tests o reportes reproducibles y mantener la decisión de merge en una persona. El agente amplía throughput; no recibe autoridad sobre la calidad.

[Sources]
- Repositorio y PRs del proyecto — https://github.com/CodeandoGuadalajara/dof-rag
- PR #62: auditoría y bugs de escala — https://github.com/CodeandoGuadalajara/dof-rag/pull/62
- PR #63: benchmark reproducible — https://github.com/CodeandoGuadalajara/dof-rag/pull/63
- PR #67: agente acotado y revisión — https://github.com/CodeandoGuadalajara/dof-rag/pull/67
[/Sources]
-->
---

<!-- _footer: Eval v4 · enlace completo, reporte y PRs en notas -->

<span class="kicker">Producto + Comunidad</span>

## Eval v4: ayúdanos a mejorar las preguntas

- **UI + registro** — cualquiera puede probar consultas reales
- **Código + bitácora** — PRs, decisiones, métricas y bugs reproducibles
- **Eval v4 abierta** — 42 preguntas · fecha de corte · respuesta · evidencia

**No hace falta revisar las 42.**
Elige una y valida: claridad · vigencia · respuesta · evidencia.

`dof-rag-website/es/evals/v4`

<!--
Tiempo sugerido: 1:45

Hacer el llamado concreto. Abrir Eval v4, elegir una pregunta que la persona entienda y comprobar cuatro cosas: claridad, fecha de corte, respuesta de referencia y evidencia. No pedir revisar las 42. Una corrección pequeña mejora el benchmark con el que compararemos buscadores, rerankers y agentes posteriores. Dejar unos segundos para fotografiar la URL.

[Sources]
- Eval v4: página de revisión — https://codeandoguadalajara.github.io/dof-rag-website/es/evals/v4/
- Blog: evidencia y retrieval de Eval v4 — https://codeandoguadalajara.github.io/dof-rag-website/es/blog/2026/08/eval-v4-evidencia-retrieval/
- PR #65: publicar Eval v4 — https://github.com/CodeandoGuadalajara/dof-rag/pull/65
[/Sources]
-->
---

<!-- _footer: "" -->
<!-- _class: compact -->

<span class="kicker">Qué sigue</span>

## Historia, nuevas fuentes y mejor búsqueda

1. OCR pre-1999: recuperar la era escaneada
2. Más fuentes: Constitución, estados y jurisprudencia
3. Reranking neuronal y búsqueda dentro del documento
4. Modelo de búsqueda especializado, al estilo Toast-1
5. Eval v4 como puerta de calidad pública

**Tu siguiente paso:** Revisa una pregunta de Eval v4. Verifica la cita. Propón una corrección.

codeandoguadalajara.github.io/dof-rag-website/es/evals/v4/
github.com/CodeandoGuadalajara/dof-rag

**Preguntas**

<!--
Tiempo sugerido: 1:15 + preguntas

Cerrar con continuidad. OCR pre-1999 abre la era escaneada; más fuentes amplían el mapa legal; reranking mejora la evidencia dentro del documento. La apuesta de investigación es usar trazas y juicios del eval para entrenar un modelo de búsqueda especializado, al estilo Toast-1. Repetir una sola acción inmediata: revisar una pregunta de Eval v4. Dejar la slide visible durante preguntas.

[Sources]
- Conversión de la era Word: base para el OCR histórico — https://codeandoguadalajara.github.io/dof-rag-website/es/blog/2026/04/657-mil-documentos-despues-cmo-convertimos-todo-el-dof-a-markdown/
- Toast-1 — https://www.mixedbread.com/blog/toast-1
- Eval v4 — https://codeandoguadalajara.github.io/dof-rag-website/es/evals/v4/
- Repositorio DOF-RAG — https://github.com/CodeandoGuadalajara/dof-rag
[/Sources]
-->
