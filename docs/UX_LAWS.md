# Las 20 leyes de UX — directrices de diseño y desarrollo

Aplican a todo lo que se construya: sitios en Next.js / React / HTML, y
composiciones de Remotion o motion graphics renderizados desde código. Cada ley
trae la regla concreta que hay que cumplir en código. Cuando una ley choque con
el sistema de diseño del proyecto, manda el sistema de diseño: se ajusta dentro
de sus tokens, no se inventan valores nuevos.

## Percepción y agrupación

### 1. Aesthetic-Usability Effect
Lo que se ve cuidado se percibe más fácil de usar y se le perdonan más fallos.
- Web: tokens del sistema de diseño para color, tipografía y espaciado; nada de
  valores sueltos (`#3a3a3a`, `margin: 13px`). Alineación a la retícula.
- Remotion: easing suave (`spring` o `Easing.bezier`), nunca interpolaciones
  lineales en movimientos de UI; tipografía con `font-display` cargada antes del
  primer frame (`delayRender` / `loadFont`).

### 7. Law of Proximity
Lo que está cerca se lee como un grupo.
- El espacio *dentro* de un grupo es siempre menor que el espacio *entre*
  grupos. Regla práctica: título→su texto ≤ ½ del espacio sección→sección.
- Etiqueta pegada a su campo (≤ 8px), no centrada entre dos campos.
- Remotion: los elementos que forman una idea entran juntos o con un `stagger`
  corto (≤ 4 frames a 30 fps); los de otra idea, separados en el tiempo.

### 8. Law of Similarity
Lo que se parece se interpreta como lo mismo.
- Un solo estilo por función: todos los enlaces iguales, todos los CTA primarios
  iguales, todas las tarjetas del mismo tipo con el mismo componente.
- Si dos cosas se comportan distinto, deben verse distintas (un enlace no puede
  parecer texto plano; un texto no puede parecer botón).

### 9. Common Region
Lo que comparte un contenedor (fondo, borde, tarjeta) se lee como un grupo.
- Agrupar con un contenedor cuando la proximidad sola no basta (formularios
  largos, tarjetas de precio, filtros).
- No anidar tarjetas dentro de tarjetas sin necesidad: diluye la región.

### 10. Visual Hierarchy
El ojo debe saber en qué orden leer.
- Un solo `h1` por página; escala tipográfica del sistema (no saltar niveles de
  encabezado; `h2` → `h3`, nunca `h2` → `h4`).
- Contraste de tamaño, peso y color de mayor a menor importancia; texto con
  contraste WCAG AA (4.5:1 cuerpo, 3:1 texto grande).
- Remotion: lo más importante entra primero y se queda más tiempo en pantalla;
  un solo foco de movimiento por momento.

### 13. Von Restorff Effect
Lo que es distinto se recuerda.
- El CTA principal de cada vista es el único elemento con el color de acento a
  máxima saturación. Máximo un CTA primario por bloque; el resto, secundarios.
- No usar el color de acento para decoración: le quita fuerza al CTA.
- Remotion: un único elemento "distinto" (color, escala o movimiento) por escena:
  el mensaje o la marca.

## Interacción y esfuerzo

### 3. Fitts's Law
El tiempo para alcanzar un objetivo depende de su tamaño y distancia.
- Área táctil mínima 44×44px (WCAG 2.5.5 / Apple HIG); 24×24 absoluto.
  Si el icono es pequeño, ampliar con `padding` o un pseudo-elemento, no con el
  icono.
- Separación ≥ 8px entre objetivos táctiles contiguos.
- Todo el bloque clicable cuando es una tarjeta-enlace, no solo el título.
- CTA principal cerca del contenido que lo motiva; en móvil, al alcance del
  pulgar.

### 2. Hick's Law
Más opciones = más tiempo para decidir.
- Navegación principal ≤ 7 elementos; el resto, agrupado o en el pie.
- Un CTA primario por vista; formularios con solo los campos imprescindibles.
- Remotion: una idea por escena; no presentar más de 3 opciones/claims a la vez.

### 5. Miller's Law
La memoria de trabajo sostiene unos 7 ± 2 elementos.
- Agrupar contenido largo en bloques (listas de ≤ 7 ítems, números de teléfono
  en grupos, pasos numerados).
- Remotion: ≤ 7 palabras por línea de texto en pantalla y no más de ~3 líneas a
  la vez; cada texto visible al menos ~0,3 s por palabra + 1 s.

### 17. Tesler's Law (conservación de la complejidad)
La complejidad no desaparece; alguien la absorbe. Que la absorba el sistema.
- Valores por defecto sensatos, autocompletado, formatos aceptados con
  flexibilidad, cálculo automático (fechas, totales, prefijos de país).
- Validar y normalizar en el servidor, no obligar al usuario a hacerlo.

### 18. Postel's Law
Ser liberal con lo que se acepta y conservador con lo que se emite.
- Inputs tolerantes: espacios, guiones, mayúsculas, `+57`/sin prefijo; normalizar
  después. `type`, `inputMode` y `autoComplete` correctos en cada campo.
- Diseño robusto a contenido variable: textos largos, traducciones, imágenes que
  no cargan (`alt`, tamaños reservados), `prefers-reduced-motion`, cualquier
  ancho de pantalla desde 320px.

### 19. Occam's Razor
Entre dos soluciones, la más simple.
- Quitar todo elemento, efecto o paso que no ayude a la tarea. Si un adorno no
  aporta jerarquía ni significado, sobra.
- Componentes: menos props y variantes; reutilizar antes que crear.

### 4. Jakob's Law
Los usuarios pasan la mayor parte del tiempo en *otros* sitios.
- Respetar convenciones: logo arriba a la izquierda que lleva al inicio, menú
  hamburguesa en móvil, enlaces subrayados o claramente distinguibles, carrito /
  contacto arriba a la derecha, `Esc` cierra modales, el foco vuelve al
  disparador.
- Elementos nativos (`<button>`, `<a href>`, `<select>`) antes que `div`
  clicables.

### 12. Recognition over Recall
Mejor reconocer que recordar.
- Etiquetas visibles en los formularios (el `placeholder` no es etiqueta).
- Iconos acompañados de texto en navegación; estado activo visible en el menú;
  migas de pan en jerarquías profundas.

### 11. Progressive Disclosure
Mostrar lo necesario ahora; lo avanzado, cuando se pida.
- Acordeones / `<details>` para FAQs y detalles; "ver más" en vez de muros de
  texto; formularios en pasos cuando superan ~6 campos.
- Remotion: construir la escena por capas (fondo → titular → apoyo), no todo en
  el frame 0.

## Tiempo, memoria y emoción

### 6. Doherty Threshold
La productividad se dispara cuando el sistema responde en < 400 ms.
- Feedback visual en < 100 ms en toda interacción (`:hover`, `:active`,
  `:focus-visible`). Transiciones de UI entre 150 y 300 ms.
- Si algo tarda más de 400 ms: estado de carga (spinner, skeleton, botón
  deshabilitado con texto "Enviando…"). Imágenes con tamaño reservado para
  evitar saltos (CLS).
- Remotion: transiciones de UI de 6–12 frames a 30 fps; movimientos de cámara
  o escena hasta ~20 frames.

### 20. Feedback Loops
Cada acción debe tener una respuesta visible.
- Todos los elementos interactivos con estados `hover`, `active`,
  `focus-visible` y `disabled`. Nunca `outline: none` sin reemplazo.
- Formularios: éxito y error explícitos, junto al campo y anunciados
  (`aria-live`). Botones de envío bloqueados mientras se procesa.
- Remotion: cada aparición tiene una causa visual (un corte, un golpe de
  música, un elemento que la empuja); sincronizar con el audio.

### 14. Peak-End Rule
Se recuerda el pico y el final de la experiencia.
- Cuidar especialmente las páginas de "gracias", confirmaciones y estados de
  error: mensaje humano y siguiente paso claro.
- Remotion: el momento más fuerte (revelación de marca, claim) cerca del
  clímax, y un cierre limpio con logo y CTA sostenido ≥ 1,5 s.

### 15. Goal Gradient Effect
La motivación crece al acercarse a la meta.
- Mostrar progreso en procesos de varios pasos ("Paso 2 de 3", barra de
  progreso); dar la sensación de ventaja (el primer paso ya marcado).
- Remotion: ritmo que acelera hacia el final; contadores o barras que llegan
  a su meta.

### 16. Serial Position Effect
Se recuerda mejor lo primero y lo último de una lista.
- Navegación: las acciones más importantes al principio y al final (p. ej.
  inicio a la izquierda, contacto/CTA a la derecha).
- Listas de beneficios: el más fuerte primero, el segundo más fuerte al final.
- Remotion: marca o mensaje clave al principio *y* al final del video.

## Checklist de revisión (usar al crear o revisar componentes)

- [ ] Espacio intragrupo < espacio entre grupos (Proximity) y contenedores donde
      haga falta (Common Region).
- [ ] Un `h1`, sin saltos de encabezado, contraste AA (Visual Hierarchy).
- [ ] Un CTA primario por bloque, con el acento reservado para él (Von Restorff).
- [ ] Objetivos táctiles ≥ 44×44px y separados ≥ 8px (Fitts).
- [ ] Navegación ≤ 7 ítems, una idea por escena (Hick, Miller).
- [ ] `hover` / `active` / `focus-visible` / `disabled` en todo lo interactivo,
      transiciones 150–300 ms, estados de carga y de éxito/error (Feedback,
      Doherty).
- [ ] `prefers-reduced-motion` respetado; layout sin saltos de 320px en
      adelante (Postel).
- [ ] Etiquetas visibles y convenciones nativas (Recognition, Jakob).
