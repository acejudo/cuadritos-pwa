# Cuadritos: contexto del proyecto

El juego de puntos y cajas (Timbiriche): por turnos se unen dos puntos vecinos y quien cierra un cuadrito se lo queda y repite. Dos jugadores en el mismo móvil o contra el gato (4 niveles). Proyecto personal **sin anuncios, sin dependencias y sin paso de compilación**. Se publica en GitHub Pages y se instala como PWA.

## Principios (no romperlos)

- **Simple**: HTML + CSS + JS plano en un único `index.html`. Sin frameworks, sin npm, sin bundler.
- **Táctil primero**: móvil, vertical, una sola pantalla sin scroll, áreas táctiles de 44 px.
- **Funciona solo**: `index.html` funciona aunque se abra sin el resto de archivos. El resto sirve para la PWA.
- **Sin anuncios, analítica ni peticiones a terceros.**
- Textos de la interfaz en **español**.
- Por defecto se juega contra el gato en el nivel Gatito (fácil), tablero mediano.
- Sonido activado por defecto (interruptor en Ajustes, `opts.sound`).
- Ayudas: Deshacer activado por defecto (contra el gato deshace también sus jugadas hasta la última tuya). Mascota activada por defecto.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | Todo el juego: CSP, estilos, marcado y lógica. Al final del script registra el service worker. |
| `sw.js` | Service worker: caché para jugar sin conexión. Constante `CACHE` con la versión. |
| `manifest.webmanifest` | Manifiesto PWA. |
| `icon.svg`, `icon-192.png`, `icon-512.png` | Iconos. Los PNG se generan desde el SVG (`scripts/iconos.mjs` de la skill juego-web-pwa). |
| `herramientas/actualizar-csp.mjs` | Recalcula la CSP de `index.html`. |
| `herramientas/preparar-publicacion.mjs` | Antes de publicar: LF, CSP, `FILES` y subida de `CACHE` si hace falta. |
| `.gitattributes`, `.gitignore` | LF obligatorio (hashes de la CSP) y archivos locales ignorados. |

**Antes de publicar: `node herramientas/preparar-publicacion.mjs`** (sube `CACHE` en `sw.js` solo si hace falta; no editarla a mano). Si se añade un archivo, inclúyelo en `FILES`. La instalación usa `cache: 'reload'`; no quitarlo. Al activarse borra solo las cachés con su prefijo `cuadritos-`: el almacén de cachés lo comparten todos los juegos de `usuario.github.io`.

## Seguridad: Content-Security-Policy por hash

- **Después de cualquier cambio en el `<script>` o el `<style>`: `node herramientas/actualizar-csp.mjs`** (y `--comprobar` antes de un commit). Si no, el juego sale en blanco.
- Solo un `<script>` y un `<style>` en línea. Nada de `onclick=`, `style="…"` ni HTML como texto: `createElement(NS)`, `textContent`, `setAttribute` y `el.style` / `style.setProperty`.
- Saltos de línea LF siempre.
- Lo que se carga de `localStorage` se valida en `check()` y se reconstruye (lo comparten todas las páginas de `usuario.github.io`).
- Todo lo que cambie `S` empieza con `if(busy)return;` (`busy` está activo mientras juega el gato y antes de la tarjeta final).
- Live Server: su recarga automática queda bloqueada por la CSP; recargar a mano.
- No usar la clase `.x` para otra cosa: es la del botón de cerrar (posición absoluta).

## Estructura de `index.html`

- **constantes**: colores de jugador `P`, tamaños `SIZES` ([columnas, filas] de cuadritos), nombres de nivel `LVLS`, `names()`.
- **reglas** (puras): `geom(C,R)` numera las líneas (horizontales primero, luego verticales) y precalcula `boxEdges`, `lineBoxes` y `seg`; `apply(G,l)` pinta una línea, cierra cuadritos y cambia el turno si no cierra; `replay()` reconstruye la partida desde la lista de jugadas.
- **el gato como rival**: `cpuMove(G,lvl)`. 0 Gatito: azar, cierra solo el 50 %. 1 Gato: siempre cierra, 70 % evita regalar. 2 Gato listo: cierra, nunca regala si puede, si no regala lo mínimo (`giveaway`). 3 Gato sabio: como el listo más `doubleDeal` (en el final cede los dos últimos cuadritos de una cadena en dominó para no tener que abrir la siguiente).
- **estado y guardado**: `S = {size, mode, first, moves[], wins[3], opts{undo,pet,mode,size,lvl}}`. Solo se guardan las jugadas; `G` (tablero) se deriva con `rebuild()`. `opts.mode/size` se aplican a la siguiente partida si la actual ya empezó; `lvl` se aplica al momento. Cambiar de modo pone el marcador a cero.
- **dibujo**: SVG en unidades de cuadrito; líneas con una pequeña curva fija (`wob`) para parecer a mano; la última jugada más gruesa; la nueva se anima con `pathLength=1`.
- **interacción**: `lineAt()` elige la línea libre más cercana al dedo (≤ 0,42 cuadritos); previsualización en punteado mientras el dedo está apoyado; se juega al levantarlo. `move()` aplica, guarda y llama a `react()`; `cpuTurn()` mueve al gato con pausas.
- **sonido**: Web Audio sintetizado (sin archivos). `audio(true)` crea el contexto solo en un `pointerdown`. `sndLine(p,fill)` rasgueo de lápiz (más grave para el jugador 2) + nota que sube una octava al llenarse el tablero; `sndGood(k)` plop + nota que sube por la escala con la racha; `sndWin`; `sndBad` al tocar donde no hay raya (como mucho una vez cada 150 ms); `sndMeow` al tocar al gato y cuando gana el gato. Pico medido en una partida entera: 0,37 (mantener < 0,5).
- **victoria**, **ajustes**, **mascota** (`react()` decide qué dice el gato: final > doble/racha/mitad > cuadrito > regalo > ánimo).

## Probar

- Local: Live Server o abrir `index.html`. El service worker solo se registra en https.
- Caso más apretado: tablero grande 6×8 a 360 px de ancho.
- Fuerza relativa de los niveles: extraer la sección de reglas del script y enfrentar niveles en Node (400 partidas por tablero): cada nivel gana a su anterior; Gato sabio gana al listo ~70 %.

## Despliegue

Repositorio `cuadritos-pwa` en GitHub, Pages desde `main` en la raíz: `https://acejudo.github.io/cuadritos-pwa/`.

## Decisiones tomadas

- Tema claro de hoja de cuaderno (los colores azul/naranja vienen de la hoja de Timbiriche en papel). El gato lleva contorno oscuro para verse sobre fondo claro.
- Marcas de cuadrito con forma además de color (círculo / cruz) para que se distingan sin ver colores.
- Las rayas que cierran cuadrito tienen preferencia al tocar (`lineAt`): dentro de un cuadrito con 3 lados se elige el que falta, y cerca cuentan 0,25 más cerca. Tocar justo encima de otra raya (< 0,1) la respeta, para poder no cerrar a propósito. Motivo: al ir rápido se pintaba la raya vecina en lugar de cerrar.
- La siguiente partida la empieza el otro jugador; Reiniciar mantiene quién empieza.
- Sin fuente alojada: `system-ui`.

## Ideas pendientes

- Nombres de jugador editables.
- Mejorar al Gato sabio con la regla de las cadenas largas (paridad) y los bucles.
