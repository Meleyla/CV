// ---------- Estilo Harvard: una columna, serif, sin colores ----------

#set par(justify: false, leading: 0.55em)
#set list(indent: 0.8em, body-indent: 0.5em, spacing: 0.5em)

// Títulos de sección
#show heading.where(level: 2): it => block(above: 1.1em, below: 0.6em)[
  #text(size: 11pt, weight: "bold")[#upper(it.body)]
  #v(-0.55em)
  #line(length: 100%, stroke: 0.5pt)
]

#show link: set text(fill: rgb("#1a3d7c"))

// Encabezado: datos a la izquierda, foto circular a la derecha
#let encabezado(nombre, contacto, foto) = grid(
  columns: (1fr, 3cm),
  column-gutter: 1cm,
  align: horizon,
  [
    #text(size: 22pt, weight: "bold")[#nombre]
    #v(0.3em)
    #contacto
  ],
  box(
    width: 3cm, height: 3cm, radius: 50%, clip: true,
    image(foto, width: 3cm, height: 3cm, fit: "cover"),
  ),
)

// Entrada: título y lugar a la izquierda, fecha a la derecha
#let entrada(titulo, lugar, fecha) = block(above: 0.8em, below: 0.4em, breakable: false)[
  #grid(
    columns: (1fr, auto),
    [#strong(titulo), #lugar],
    emph(fecha),
  )
]

// Anexos: imágenes en cuadrícula de 2 columnas
#let anexos(titulo, ..archivos) = [
  #heading(level: 2)[#titulo]
  #grid(
    columns: 2,
    gutter: 0.6cm,
    ..archivos.pos().map(a => image(a, width: 100%)),
  )
]