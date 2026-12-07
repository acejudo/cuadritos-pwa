# Cuadritos

El juego de unir puntos y cerrar cuadritos (Timbiriche), para dos en el mismo móvil o contra el gato. Sin anuncios. Se instala como app (PWA) y funciona sin conexión.

Juega en: https://acejudo.github.io/cuadritos-pwa/

## Cómo se juega

Por turnos, cada jugador une dos puntos vecinos con una raya. Quien traza el cuarto lado de un cuadrito se lo queda (círculo azul o cruz naranja) y vuelve a jugar. Cuando no quedan cuadritos, gana quien tenga más.

Toca cerca de la raya que quieres trazar: mientras mantienes el dedo se ve en punteado y puedes corregirla arrastrando; se pinta al levantarlo.

Por defecto juegas contra el gato en su nivel más fácil (Gatito). En Ajustes puedes cambiar a dos jugadores en el mismo móvil o subirle el nivel (Gato, Gato listo y Gato sabio) y elegir tablero pequeño (4×4), mediano (5×6) o grande (6×8). Los sonidos (lápiz, cuadritos, maullidos) se pueden quitar ahí mismo.

## Instalar en el móvil

- **iPhone / iPad**: abre la página en Safari → Compartir → Añadir a pantalla de inicio.
- **Android**: abre la página en Chrome → ⋮ → Instalar app.

## Detalles

- Los sonidos se generan en el propio juego (Web Audio), sin archivos de audio. En iPhone, el modo silencio puede apagarlos.
- La partida y el marcador se guardan en el navegador. No hay anuncios, analítica ni peticiones a terceros.

## Actualizar

Antes de cada publicación ejecuta `node herramientas/preparar-publicacion.mjs`: recalcula la Content-Security-Policy (que autoriza el script y el CSS de `index.html` por hash) y sube la versión de `CACHE` en `sw.js` para que los móviles descarguen la nueva versión. Mientras desarrollas, tras cambiar el script o el CSS basta con `node herramientas/actualizar-csp.mjs`.
