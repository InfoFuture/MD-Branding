# Branding — Mecánica Digital

> Sistema de marca extraído del feed de Instagram (@mecanicadigital.oficial) y del posicionamiento del Máster en Mecánica Digital (Otoño 2026). Documento de referencia para diseño, copy y producción de contenido.

---

## 1. Esencia de marca

Mecánica Digital forma **asistentes virtuales técnicos** (mujeres +40, principalmente) para acompañar a clientes en automatizaciones y configuraciones de software. No es una marca "tech fría": es cercana, humana y desmitificadora. El hilo conductor es convertir lo técnico en algo accesible y digno, alejándose del estereotipo del "informático".

**Posicionamiento en una frase:** la nueva profesión digital para quien quiere trabajar desde casa con criterio técnico, sin ser programadora.

---

## 2. Paleta de color

Tokens autoritativos del sistema de marca (handoff de diseño · landings MD26). En Elementor se definen como **Global Colors** con estos nombres exactos.

| Rol | Nombre (global) | HEX | Uso |
|-----|-----------------|-----|-----|
| Fondo principal | `paper` | `#F4F0E6` | Fondo de la página y de la mayoría de secciones |
| Fondo secundario | `paper · 2` | `#ECE6D6` | Cards, paneles laterales y sección CTA (un tono más oscuro) |
| Texto principal | `ink` | `#0E0E10` | Texto principal y bloques en negativo. No es negro puro |
| Texto secundario | `ink · 2` | `#2A2A2C` | Párrafos largos y texto secundario, una pizca más suave |
| Apoyo / metadatos | `mute` | `#6B675C` | Etiquetas mono, captions, metadatos. Nunca para cuerpo |
| Acento único | `orange · señal` | `#E2622B` | Enlaces, botón CTA, palabra clave en titular, eyebrow |

**Reglas de color**
- **Un solo acento:** `#E2622B` es el único color de marca. Se usa con disciplina extrema (un enlace, un CTA, una palabra clave en el titular, el eyebrow). Nunca rellena bloques grandes.
- **Sistema cálido y sobrio:** la base es crema (`paper` / `paper · 2`) con tinta casi negra (`ink`). Nada de negro puro ni azulados.
- En piezas de feed, el acento aparece también en badges sólidos con texto blanco en mayúsculas (ej. "TÍPICO ERROR", "QUÉ ES", "ZAPIER").
- Las fotos llevan viraje cálido (tierra/coral), nunca frío. Coherencia térmica en todo el feed.

---

## 3. Tipografía

Dos familias, ambas gratuitas en Google Fonts. En Elementor se cargan como **Global Fonts** (Inter para títulos/cuerpo, JetBrains Mono para etiquetas y datos).

**Titulares y cuerpo — Inter**
| Rol | Familia | Peso | Tamaño | Line-height | Letter-spacing | Color |
|-----|---------|------|--------|-------------|----------------|-------|
| h1 · hero | Inter | 450 | clamp 40 → 76 px | 1.02 | −0.03em | `ink` (palabra clave en `orange`) |
| h2 · sección | Inter | 450 | clamp 32 → 52 px | 1.08 | −0.025em | `ink` |
| body · párrafo | Inter | 400 | 17–19 px | 1.55 | — | `ink · 2` |

- Los titulares usan Inter en peso **450** (regular tirando a medium), tracking negativo apretado y máx. ~16ch de ancho.
- El acento naranja resalta **una sola palabra clave** dentro del titular.

**Etiquetas y datos — JetBrains Mono**
| Rol | Familia | Peso | Tamaño | Letter-spacing | Transform | Color |
|-----|---------|------|--------|----------------|-----------|-------|
| eyebrow · label | JetBrains Mono | 500 | 12 px | 0.16em | uppercase | `orange` |
| mono · captions | JetBrains Mono | 400 / 500 | 11–13 px | 0.06em | — | `mute` |

- La mono se reserva para eyebrows, captions y metadatos. Aporta el matiz "técnico" de la marca sin recargar.

> Nota sobre el feed de Instagram: las portadas de redes usan además una **sans geométrica condensada pesada** en mayúsculas (estilo Druk/Heading Pro) mezclando redonda + itálica para titulares de impacto, y el punto final como recurso gráfico. Es un registro editorial de feed; para web/landings el sistema oficial es **Inter + JetBrains Mono**.

**Wordmark — "mecánica digital"**
- Siempre en minúsculas, sans humanista ligera. La tilde de "mecánica" se estiliza a veces como acento gráfico.

---

## 3b. Espaciado y layout (web)

Escala consistente para las landings. En Elementor: Site Settings → Layout.

| Token | Valor | Uso |
|-------|-------|-----|
| xs | 16 px | Separación dentro de cards y listas |
| sm | 32 px | Entre elementos del mismo bloque |
| md | 56 px | Título de sección → contenido |
| lg | 96 px | Padding vertical de cada sección |
| xl | 120 px | Sección CTA (más aire arriba y abajo) |
| radius | 10 / 16 px | 10 para cards, 16 para el iframe de vídeo |
| container | 1100 px | Ancho máximo de contenido |
| gutter | 32 px | Padding lateral en desktop |

Breakpoints responsive de las landings: **960 px** y **760 px**.

---

## 4. Estilo visual

- **Formato:** vertical 4:5 / Reels, feed pensado como cuadrícula coherente (storytelling por filas).
- **Dos familias de pieza:**
  - *Retrato hablado:* persona del equipo o invitado gesticulando, fondo difuminado cálido, titular superpuesto. Transmite conversación y autoridad cercana.
  - *Objeto/concepto:* bodegón (teléfono naranja, portátil, papel con clip) o fondo abstracto (anillos concéntricos "flujodramas") con tipografía protagonista.
- **Tratamiento fotográfico:** luz cálida, viraje tierra/coral, viñeteado suave, profundidad de campo. Personas reales, naturales, sin postureo corporativo de stock.
- **Recursos gráficos:** flechas dibujadas a mano (captación → conversión → venta), líneas finas, círculos/anillos, clip de papel, subrayados orgánicos. Trazo manual que humaniza lo técnico.
- **Composición:** mucho aire, texto a la izquierda o centrado, jerarquía clara. Una idea por pieza.

---

## 5. Tono de voz

**Personalidad:** directa, desmitificadora, con criterio. Habla de tú a tú, sin condescendencia. Reivindica una profesión y dignifica a quien la ejerce. Tiene opinión y la dice ("esto es inmoral", "ya no buscamos informáticos").

**Atributos:**
- **Clara, no técnica:** traduce la jerga (Zapier, automatización, flujos) a lenguaje cotidiano.
- **Provocadora con criterio:** titulares que confrontan un error común o un mito ("el teléfono roto", "típico error antes de un lanzamiento").
- **Aspiracional y realista a la vez:** habla de cifras concretas (2000 €/mes, 4h/día) sin promesas vacías.
- **Inclusiva y respetuosa:** dignifica a las "antiguas administrativas" → "las nuevas mecánicas digitales".

**Recursos de copy:**
- Titular corto + palabra clave resaltada en coral.
- Preguntas que abren curiosidad: "¿Cuál es la demanda real?", "¿Qué es mecánica digital?", "¿Cómo piensa la máquina?".
- Reencuadre: tomar una etiqueta negativa o antigua y darle la vuelta.
- Uso del punto final como golpe seco de cierre.

---

## 6. Frases que NUNCA uso

- ❌ "Informático/a" como descriptor propio → se sustituye por **mecánica digital** / asistente técnica.
- ❌ Jerga sin traducir o tecnicismos gratuitos para aparentar nivel.
- ❌ Promesas de enriquecimiento rápido o tono "hazte rico" ("gana miles sin esfuerzo", "fórmula secreta", "ingresos pasivos garantizados").
- ❌ Lenguaje corporativo frío, anglicismos de relleno ("disruptivo", "sinergia", "best-in-class").
- ❌ Tono condescendiente o paternalista hacia el público (+40, mujeres que reinician carrera).
- ❌ Emojis en exceso o lenguaje infantilizado.
- ❌ Estética/copy tipo "gurú de marketing" agresivo (countdowns con presión, mayúsculas gritonas en todo el texto).
- ❌ Imágenes de stock genéricas, frías o azuladas que rompen la coherencia cálida.

---

## 7. Checklist rápido antes de publicar

- [ ] ¿El coral aparece como acento (1-2 palabras / badge), no como relleno masivo?
- [ ] ¿La foto tiene viraje cálido y coherente con el resto del feed?
- [ ] ¿El titular mezcla peso/itálica y resalta UNA palabra clave?
- [ ] ¿Una sola idea por pieza?
- [ ] ¿El copy traduce lo técnico en vez de presumir de jerga?
- [ ] ¿El tono dignifica al público y a la profesión?
- [ ] ¿Evito promesas vacías y lenguaje de gurú?

---

*Nota: la paleta, tipografía y escala de espaciado son los tokens autoritativos del sistema de marca, extraídos del handoff de diseño de las landings MD26 (Inter + JetBrains Mono, acento `#E2622B`). El registro tipográfico de impacto del feed de Instagram (sans condensada en mayúsculas) es un recurso editorial de redes y se documenta como tal; para web y landings rige Inter + JetBrains Mono. La web mecanicadigital.com está en Kajabi y carga vía JavaScript, por lo que su contenido textual no se extrajo automáticamente.*
