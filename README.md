# Pesebre personal interactivo

Aplicación web contenida en un único archivo `index.html`, desarrollada con HTML5, CSS3 y JavaScript puro. Es una tarjeta de Navidad interactiva: muestra un pesebre con una figura central (`Luz`) que, al pasar el cursor o tocarla, cambia la escena y reproduce un mensaje personalizado con jingle.

Incluye además el modo **Deseo secreto**: un botón permite pedir un deseo y convertirlo en una estrella persistente en la parte superior del pesebre.

- **Demo publicada:** <https://theteacherbot.github.io/-rbol-de-navidad-interactivo-/>
- No requiere instalación, dependencias ni proceso de compilación.

## Características

- Escena vertical 9:16, responsive, centrada en escritorio y a pantalla completa en móvil.
- Figura única `Luz` fijada en el centro del borde superior.
- Estado de reposo: `Fondos/Red.png` con el video genérico de «Feliz Navidad» visible en el pergamino.
- Al activar `Luz`: fondo `Fondos/Vil.png`, video personalizado `Jingles/Vil.mp4`, tarjeta y 5 vengalas de colores.
- El jingle **no se interrumpe** al retirar el cursor o el dedo: sigue sonando hasta terminar y luego vuelve solo al reposo.
- Pista inicial **“Toca la estrella”** que se oculta al primer toque o hover.
- Firma discreta en el borde inferior izquierdo: **“Diseñada por Edgar Herrera con tecnología Pollinations”**.
- Efecto de fundido entre fondos y tarjetas con `backdrop-filter`.
- Compatible con ratón y pantallas táctiles mediante Pointer Events.
- Modo **Deseo secreto** con estrellas persistentes guardadas en el navegador.
- Interfaz accesible: diálogo con foco atrapado, cierre con `Escape` y respeto a `prefers-reduced-motion`.

## Estructura de carpetas

```text
-pesebre-interactivo-/
├── index.html          # Toda la aplicación: CSS, HTML y JavaScript
├── README.md
├── LICENSE
├── Estrella/           # Imagen de la figura
│   └── Luz.png
├── Fondos/             # Fondos de la escena
│   ├── Red.png         # Reposo
│   └── Vil.png         # Escena al activar Luz
└── Jingles/            # Videos y pósters del pergamino
    ├── Red.png         # Póster del video genérico (reposo)
    ├── Luz.mp4         # Video genérico «Feliz Navidad»
    ├── Vil.png         # Póster del video personalizado
    └── Vil.mp4         # Video personalizado «El profesor Édgar Herrera…»
```

> Los nombres de los archivos no siempre coinciden con el nombre de la figura. Esa relación se define en `RECURSOS_FIGURA` y `ARCHIVO_JINGLE` (ver más abajo).

## Funcionamiento

### Escena inicial (reposo)

- El fondo es `Fondos/Red.png`.
- El pergamino muestra y deja listo el video genérico, hoy en `Jingles/Luz.mp4`, con póster `Jingles/Red.png`. El video está **visible desde el inicio pero pausado**.
- La figura `Luz` se coloca en el centro del borde superior y se agranda para que se lea mejor.
- No hay audio automático al cargar la página: el navegador exige una interacción.

### Activar el mensaje

- **Ratón:** al pasar el cursor sobre `Luz` se activa la escena y el jingle se reproduce automáticamente (`AUTO_REPRODUCIR_AL_HOVER = true`).
- **Táctil:** el toque activa la escena de inmediato y el audio se solicita al levantar el dedo (`pointerup`), que es el gesto que aceptan los navegadores móviles. Se usa `click` como respaldo.
- La escena activa incluye: fondo `Fondos/Vil.png`, video `Jingles/Vil.mp4` con póster `Jingles/Vil.png`, la tarjeta informativa y las 5 vengalas.
- **El jingle no se corta al retirar el cursor o el dedo.** Sigue sonando y, cuando termina de forma natural, la escena vuelve al reposo tras un margen de 500 ms.
- En táctil, un toque en una zona vacía restablece la escena de inmediato y detiene el jingle.
- Mientras el jingle suena, volver a pasar sobre `Luz` no lo reinicia.
- Si la pestaña se oculta, el audio se pausa.

### Pista «Toca la estrella»

- Es una etiqueta pequeña centrada bajo `Luz`; aparece unos 0,7 s después de cargar la página.
- Se oculta definitivamente al primer toque/clic en la tarjeta o al pasar el cursor sobre la figura.
- No bloquea la interacción (`pointer-events: none`) y su animación respeta `prefers-reduced-motion`.
- El texto está directamente en el elemento `#pistaJingle` de `index.html`.

## Nombres lógicos y archivos

Las figuras y los jingles pueden tener nombres lógicos distintos de sus archivos. Hay dos mapeos al comienzo del JavaScript:

```js
// Recursos (fondo y jingle) asociados a cada figura.
const RECURSOS_FIGURA = {
  Luz: { fondo: "Vil", jingle: "Vil" }
};

// El estado de reposo se llama "Red" (por su póster), pero su video
// genérico está en Jingles/Luz.mp4.
const ARCHIVO_JINGLE = {
  Red: { video: "Luz", poster: "Red" }
};
```

- `Luz` usa `Fondos/Vil.png` y `Jingles/Vil.mp4`.
- El reposo (`jingleInicial: "Red"`) usa `Jingles/Luz.mp4` y el póster `Jingles/Red.png`.
- Si un video falla, un jingle de figura vuelve al jingle de reposo; si falla el de reposo, se conserva el póster.

## Modo Deseo secreto

### Cómo se usa

1. Pulsa el botón **✦ Pide un deseo** de la esquina superior derecha.
2. La escena entra en calma: se detiene el jingle, se retira la tarjeta y las luces se atenúan.
3. Cruza una estrella fugaz y aparece el formulario.
4. Escribe un deseo o elige una de las sugerencias rápidas.
5. Pulsa **Colocar mi estrella ✦**. El deseo se guarda y se dibuja como una estrella en el pesebre.
6. Puedes pulsar **Verlo en el pesebre** para cerrar el diálogo y resaltar la nueva estrella.

### Detalles

- Al tocar una estrella aparece una burbuja con el texto del deseo; se oculta sola a los pocos segundos.
- El botón **Pide un deseo** muestra un contador con el número de estrellas.
- **Ubicación:** las estrellas se colocan en el **área central del 25 % superior** de la escena (banda horizontal centrada), evitando la figura `Luz`, el pergamino/video, el botón de deseo y las demás estrellas.
- Las posiciones se recalculan al cargar para mantenerlas en esa franja; no se reutilizan coordenadas fijas de visitas anteriores.
- Se pueden guardar hasta **24 deseos**.
- **Borrar todos** pide una segunda confirmación antes de eliminar los deseos.
- El diálogo se puede cerrar con la **✕**, con **Ahora no**, con **Cerrar**, pulsando fuera del panel o con `Escape`.
- El texto de los deseos se inserta en la interfaz con `textContent`, nunca como HTML.

### Dónde se guardan los deseos

Los deseos se almacenan en `localStorage` bajo la clave:

```text
arbolNavidadDeseos.v1
```

Cada deseo guarda `texto`, `fecha` y una posición `x`/`y` en porcentaje, pero al cargar la página las posiciones se recalculan según el tamaño actual de la pantalla.

> **Importante:** los deseos son locales a cada navegador y dispositivo. No se comparten entre visitantes ni se envían a ningún servidor. Si se borran los datos del sitio o se navega en modo privado, los deseos desaparecen. Para un pesebre compartido haría falta un backend o un almacenamiento común.

## Cómo actualizar la lista de figuras

La aplicación no puede listar automáticamente el contenido de una carpeta desde el navegador. Por eso, la lista se encuentra al comienzo del JavaScript de `index.html`, en la constante `FIGURAS`:

```js
const FIGURAS = [
  "Luz"
];
```

Esta tarjeta usa una sola figura. Para añadir otra, por ejemplo `Chile2`, deben existir estos archivos:

```text
Estrella/Chile2.png
Fondos/Chile2.png     (o el fondo indicado en RECURSOS_FIGURA)
Jingles/Chile2.mp4    (o el jingle indicado en RECURSOS_FIGURA)
```

Después se añade el nombre a `FIGURAS`:

```js
const FIGURAS = ["Luz", "Chile2"];
```

Si sus recursos tienen otro nombre, se declara la relación:

```js
const RECURSOS_FIGURA = {
  Luz: { fondo: "Vil", jingle: "Vil" },
  Chile2: { fondo: "Costa", jingle: "Costa" }
};
```

El nombre de la figura debe coincidir exactamente con la imagen `Estrella/<figura>.png`, incluyendo mayúsculas y minúsculas.

## Información de las figuras

La información de las tarjetas se configura en el objeto `MAPA_FIGURAS`, dentro de `index.html`:

```js
const MAPA_FIGURAS = {
  Red: {
    nombre: "Proyecto Descartes",
    frase: "Una esfera navideña que reúne a toda la red.",
    detalle: "Esfera del proyecto"
  },
  Luz: {
    nombre: "",
    frase: "Navidad cisnereña: Alegría, amor férreo, olor a miel.",
    detalle: "Natilla, buñuelos y manjar blanco"
  }
};
```

Si `nombre` está vacío, la tarjeta usa el nombre de la figura. Si una figura está incluida en `FIGURAS` pero no tiene una entrada en `MAPA_FIGURAS`, la tarjeta mostrará únicamente su nombre. La entrada `Red` no se usa como figura: documenta el estado de reposo y su póster.

## Constantes de configuración visual

Las principales zonas configurables están al comienzo del JavaScript de `index.html`. Sus coordenadas son porcentajes del escenario o de la imagen de fondo, según se indica.

### Zona del pesebre

`ZONA_ARBOL` define el polígono donde se colocan las figuras con el algoritmo general. Sus coordenadas son porcentajes de la imagen del fondo:

```js
const ZONA_ARBOL = [
  { x: 17.5, y: 13.5 },
  { x: 31, y: 31 },
  { x: 47, y: 55 },
  { x: 53, y: 79 },
  { x: -2, y: 79 },
  { x: 0, y: 55 },
  { x: 8, y: 32 }
];
```

Con una sola figura (`Luz`), la aplicación la fija directamente en el centro del borde superior, sin usar este polígono.

### Zona de la estrella decorativa

`ESTRELLA` indica el centro y el radio de exclusión de la estrella de la punta:

```js
const ESTRELLA = { x: 18, y: 8.2, radio: 7.5 };
```

### Video del pergamino

`ZONA_VIDEO` controla la posición y el tamaño del pergamino. El video conserva su proporción 9:16 y se muestra completo (sin recortar contenido):

```js
const ZONA_VIDEO = {
  x: 0,
  y: 0,
  ancho: 28,
  alto: 28
};
```

- `alto` es el porcentaje de la altura del escenario y define el tamaño del pergamino (`--vid-h`).
- `ancho` delimita la zona que deben evitar las estrellas de deseos; el ancho real del video lo define su proporción 9:16.

### Tarjeta glassmorphism

`ZONA_TARJETA` controla su posición, ancho y altura máxima:

```js
const ZONA_TARJETA = {
  x: 4,
  inferior: 2.5,
  ancho: 92,
  altoMax: 17.5
};
```

La tarjeta conserva las variables, transparencias, desenfoque, bordes, sombras y alternativa de compatibilidad definidos en `.glass` (`--glass-fondo: rgba(12, 42, 102, 0.34)`, `--glass-blur: 14px`).

### Zona reservada inferior

`ZONA_REPRODUCTOR` es un nombre histórico: la aplicación ya no muestra controles Play/Pause, pero la constante se conserva como zona reservada para que las figuras no ocupen esa esquina:

```js
const ZONA_REPRODUCTOR = {
  x: 58.5,
  y: 85,
  ancho: 37.5,
  alto: 12
};
```

### Colocación de figuras

`COLOCACION` agrupa los parámetros del algoritmo:

```js
const COLOCACION = {
  margenEntreBolas: 0.06,
  margenBordeZona: 0.012,
  margenBordeEscenario: 0.012,
  diametroMaxPctAlto: 9,
  diametroMinPctAlto: 2.4,
  pasoPctAlto: 0.35,
  reintentosPorTamano: 5,
  candidatosPorBola: 160
};
```

### Comportamiento del jingle

```js
const AUTO_REPRODUCIR_AL_HOVER = true; // Reproduce al pasar el cursor (ratón)
const RETARDO_SALIDA_MS = 500;         // Margen antes de volver al reposo
const RUTAS = {
  fondos: "Fondos",
  bolas: "Estrella",
  jingles: "Jingles",
  fondoInicial: "Red",
  jingleInicial: "Red"
};
```

- Con `AUTO_REPRODUCIR_AL_HOVER = false` el audio solo se iniciaría con un clic/toque explícito.
- El jingle continúa aunque el puntero o el dedo se retiren; `RETARDO_SALIDA_MS` solo controla la vuelta al reposo una vez terminado (o al pedirla explícitamente en táctil).

### Vengalas

`VENGALAS` define las cinco luces que se encienden solo con `Luz`. Cada entrada tiene posición (porcentaje del escenario) y color RGB:

```js
const VENGALAS = [
  { x: 10, y: 50, color: [255, 210, 90] },   // dorado
  { x: 50, y: 27, color: [255, 90, 120] },   // rojo
  { x: 18, y: 30, color: [90, 215, 255] },   // cian
  { x: 84, y: 28, color: [185, 120, 255] },  // violeta
  { x: 96, y: 55, color: [120, 255, 150] }   // verde
];
```

Se dibujan en un `<canvas>` transparente (`#vengalas`), con `mix-blend-mode: screen` y `pointer-events: none`. La cantidad máxima de chispas se controla con `MAX_PARTICULAS_VENGALA`. Con `prefers-reduced-motion: reduce` solo se muestran los núcleos, sin chispas.

## Personalizar el modo Deseo secreto

Al comienzo del bloque del modo deseo se encuentran estas constantes:

```js
const CLAVE_DESEOS = "arbolNavidadDeseos.v1";
const MAX_DESEOS = 24;
const SUGERENCIAS_DESEOS = [
  "Salud para mi familia",
  "Un año con más risas",
  "Aprender algo nuevo",
  "Paz para el mundo",
  "Viajar y conocer",
  "Reencontrarme con los míos"
];
```

- `CLAVE_DESEOS`: clave de `localStorage`. Cámbiala si quieres empezar de cero sin borrar datos.
- `MAX_DESEOS`: número máximo de estrellas.
- `SUGERENCIAS_DESEOS`: textos de los botones de sugerencia.

La franja de colocación de las estrellas está en `posicionParaDeseo()`:

```js
const xMin = geo.W * 0.22;   // centro horizontal
const xMax = geo.W * 0.78;
const yMin = Math.max(tamEstrella * 1.15, geo.H * 0.07);
const yMax = Math.max(yMin + tamEstrella, geo.H * 0.25 - tamEstrella * 0.8);
```

Ajusta esos valores si quieres mover las estrellas dentro del 25 % superior.

Los estilos del botón, las estrellas, la burbuja, el panel y la estrella fugaz están agrupados bajo el comentario **MODO DESEO SECRETO** en el CSS.

## Cómo probar la aplicación

Algunos navegadores restringen la carga de imágenes y videos cuando se abre un HTML directamente mediante `file://`. Se recomienda iniciar un servidor local.

### Con Python

Abre una terminal dentro de la carpeta del proyecto y ejecuta:

```bash
python -m http.server 8000
```

Después abre en el navegador:

```text
http://localhost:8000/
```

También puede utilizarse otro puerto:

```bash
python -m http.server 8123
```

En ese caso, la dirección será:

```text
http://localhost:8123/
```

## Publicación en GitHub Pages

El proyecto se publica desde la rama `main`:

1. Haz commit y push de los cambios a `main`.
2. GitHub Pages reconstruye el sitio automáticamente.
3. La URL publicada es <https://theteacherbot.github.io/-rbol-de-navidad-interactivo-/>.

GitHub Pages puede mantener el HTML en caché hasta 10 minutos (`Cache-Control: max-age=600`). Si no ves los cambios, recarga con `Ctrl+F5` o abre la URL con un parámetro nuevo, por ejemplo `?v=2`.

## Compatibilidad

- Navegadores modernos con soporte para HTML5, CSS3, video MP4 y Pointer Events.
- Compatible con ratón y pantallas táctiles.
- Usa `localStorage` para los deseos; si el navegador lo bloquea, los deseos solo duran la visita actual.
- El escenario utiliza `touch-action: none` para evitar desplazamientos y zooms accidentales durante la interacción.
- `backdrop-filter` tiene alternativa visual para navegadores que no lo admiten.
- Las animaciones (pista, vengalas) respetan `prefers-reduced-motion`.

## Solución de problemas

### No aparece un fondo

Comprueba que el archivo exista en `Fondos/` y que su nombre coincida con el valor de `fondoInicial` o con el `fondo` de `RECURSOS_FIGURA`.

### No aparece un jingle

Comprueba que exista el archivo `.mp4` válido y que el mapeo sea correcto:

- La figura `Luz` usa `Jingles/Vil.mp4`.
- El reposo usa `Jingles/Luz.mp4` por medio de `ARCHIVO_JINGLE`.
- Si un video de figura falla, se carga el jingle de reposo; si falla el de reposo, se conserva el póster `Jingles/Red.png`.

### El navegador no reproduce el audio

El audio solo se inicia tras una interacción del usuario. En móvil, toca la estrella y levanta el dedo; si el navegador bloquea el primer intento, vuelve a tocar la estrella. Revisa también el volumen del dispositivo.

### El jingle se corta al retirar el cursor

No debería: la escena se mantiene y el audio continúa hasta terminar. Si ocurre, verifica que no haya una versión antigua en caché (recarga con `Ctrl+F5`).

### Las figuras no coinciden con el pesebre

Ajusta `ZONA_ARBOL` y vuelve a cargar la página. Con una sola figura, revisa el caso especial de `Luz` en `generarYRenderizar()`.

### Una bola queda demasiado cerca de la estrella

Aumenta el valor `radio` de `ESTRELLA`.

### El pergamino se ve recortado o muy grande

Ajusta `ZONA_VIDEO.alto`. El video conserva la proporción 9:16 con `object-fit: contain`, así que el contenido nunca se recorta; solo cambia el tamaño.

### La tarjeta está mal ubicada

Ajusta `ZONA_TARJETA`.

### Los deseos no aparecen o no se guardan

- Comprueba que el navegador permite `localStorage` (no está en modo privado ni con el almacenamiento del sitio bloqueado).
- Revisa la clave `arbolNavidadDeseos.v1` en las herramientas de desarrollo.
- Si el pesebre ya tiene 24 estrellas, borra algún deseo antes de añadir otro.

### Una estrella de deseo tapa un elemento

Las estrellas se colocan en la franja superior evitando la figura, el pergamino, el botón y las demás estrellas. Si cambias el tamaño del escenario o los valores de `posicionParaDeseo()`, borra y vuelve a crear los deseos para recalcular sus posiciones.

### La pista «Toca la estrella» no aparece

- Se muestra 0,7 s después de cargar y desaparece en cuanto hay un toque/clic o un hover sobre la figura.
- Si ya interactuaste, recarga la página para verla de nuevo.
- El texto se edita directamente en `#pistaJingle` dentro de `index.html`.

### Los cambios publicados no aparecen

GitHub Pages cachea el HTML hasta 10 minutos. Fuerza la recarga o usa una URL con un parámetro nuevo.

## Tecnologías utilizadas

- HTML5
- CSS3 (variables, animaciones, `backdrop-filter`)
- JavaScript vanilla
- Pointer Events
- Canvas 2D para las vengalas
- Video y audio HTML5
- `localStorage` para la persistencia de los deseos
- SVG en línea para las estrellas

## Licencia

Consulta el archivo [LICENSE](LICENSE) del repositorio.
