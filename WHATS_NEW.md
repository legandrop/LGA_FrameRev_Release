# What's new in LGA FrameRev

## v1.20 (2026-12-04)

- **New:** Al seleccionar un rectángulo, una elipse o un trazo aparece una manija violeta en su esquina: arrastrala y soltá donde va la nota para crear la flecha y el texto juntos; si después movés el texto, la flecha lo sigue apuntando a la marca.
- **Fixed:** Arrastrar el punto del medio de una línea o una flecha la dobla en curva; para moverla, arrastrá el trazo.

## v1.19 (2026-12-02)

- **Improved:** La pantalla de inicio aprovecha todo el ancho de la ventana: cuanto más ancha, más miniaturas por fila.
- **Improved:** En la pantalla de inicio ya no aparecen las herramientas ni los botones de edición: quedan New Project y Open a la izquierda, y al abrir o crear algo vuelve todo el editor.
- **Fixed:** Un proyecto dibujado sobre el lienzo en blanco, sin ninguna imagen, ya no queda tapado por la pantalla de inicio al abrirlo.
- **Fixed:** La pantalla de inicio se ve completa al abrir FrameRev: antes quedaba un recuadro negro arriba a la izquierda y el lienzo vacío. (Windows only)

## v1.18 (2026-11-20)

- **New:** Al abrir FrameRev sin una captura aparece todo lo que abriste antes, guardado o no, agrupado por día y con su miniatura: un clic lo reabre con las anotaciones intactas, aunque hayas cerrado el editor sin guardar.
- **Improved:** El aviso de una versión nueva espera un poco más las novedades cuando la conexión tarda, así que ya no aparece sin la lista de cambios.
- **Improved:** El DMG viene firmado y verificado por Apple: la app se abre sin pasar por la Terminal. La primera vez después de actualizar, macOS vuelve a pedir el permiso de Grabación de pantalla. (macOS only)
- **Fixed:** En Save Image As, el botón Browse ya no guarda la imagen adentro de una subcarpeta que quedó marcada sin querer: ahora abre la ventana de guardar de Windows, y debajo de Location se ve la ruta completa donde va a quedar el archivo.
- **Fixed:** Al tocar Open System Settings en el aviso de Grabación de pantalla, FrameRev ya aparece en la lista de Ajustes, lista para prender. (macOS only)
- **Fixed:** El primer tooltip después de abrir la app ya no aparece encima del puntero tapando el botón: sale debajo, como los siguientes. (macOS only)

## v1.17 (2026-11-08)

- **New:** FrameRev arranca solo al iniciar sesión, así los atajos de captura y de Draw on Screen funcionan siempre, también después de reiniciar la Mac. Se activa o desactiva con Start with the system, en Settings. (macOS only)
- **Improved:** Con Select, al pasar el mouse sobre un objeto aparecen sus handles, así ves qué vas a seleccionar y podés estirarlo, rotarlo o moverlo sin hacer click antes. Si el objeto seleccionado se superpone con otro, manda el seleccionado.
- **Improved:** Con la herramienta Text, un click sobre un texto ya escrito lo edita donde clickeaste, en vez de empezar otro texto encima; al pasar el mouse sobre un texto se ven sus handles.
- **Improved:** Click izquierdo sobre el icono de FrameRev en la barra de tareas o en la barra de menú inicia una captura; el menú con Capture, Draw on Screen, Settings y Quit se abre con click derecho.
- **Improved:** Si la conexión falla al buscar o bajar una actualización, la app espera y vuelve a probar sola hasta tres veces.
- **Fixed:** Al escribir un texto ahora se ve el cursor, una barra fina y parpadeante del color del texto, a cualquier zoom.
- **Fixed:** El menú de captura, Draw on Screen y sus barras ya no quedan detrás de avisos y notificaciones de otras apps: ahora están por encima de todo.

## v1.014

- **New:** En Draw on Screen, Ctrl+S guarda el monitor donde está el mouse con tu dibujo en la misma carpeta que tus capturas, Ctrl+Shift+S pregunta dónde guardarlo y Ctrl+C lo copia.
- **New:** En Draw on Screen, Ctrl+V o el botón Paste agregan una imagen de referencia desde el portapapeles o desde un archivo, y queda en pantalla mientras trabajás con el escritorio liberado (Ctrl+Esc).
- **Improved:** Ya no hace falta salir de Draw on Screen para capturar mientras dibujás: la captura incluye tu dibujo sin las barras de herramientas, y Edit la abre en el editor.
- **Improved:** Delete ahora borra el elemento seleccionado en Draw on Screen.
- **Fixed:** Los atajos globales como Ctrl+Alt+3 ya se pueden asignar en teclados donde esa combinación escribe un símbolo. (Windows only)

## v1.003

- **Fixed:** The tool options bar no longer flickers while you resize the window.

## v1.002

- **Improved:** The window can't be made shorter than 810 pixels anymore, unless your screen is smaller than that.

## v1.001

- **Improved:** Projects are now saved as .frrev files, and they open with a double-click and show the FrameRev icon as soon as you open the updated app. Your existing .frproj projects still open as before.

## v1.000

- **Improved:** Double-clicking a FrameRev project while the app is running opens it in that window, or in a separate window if you already have something in the editor, so nothing gets replaced.
- **Fixed:** Opening FrameRev again while it is already running in the tray now brings up the open window instead of starting another copy of the app.

## v0.275

- **New:** The update window now shows what's new in the version it offers, and Help has a What's new link with the full history.

## v0.274 (2026-10-04)

- **Fixed:** Arrow opacity now works on tapered arrows, and on the other arrow styles the line, head and tail no longer look darker where they meet: the whole arrow reads as one shape.

## v0.273

- **Improved:** The Ruler now snaps to whole numbers while you draw it or drag one of its ends, and its label no longer shows decimals.

## v0.272

- **Fixed:** When the canvas gets smaller while zoomed in (Fit canvas, Crop, rotate, or undoing a paste beside the canvas), the area left outside no longer keeps showing the old canvas.

## v0.271

- **Improved:** FrameRev now checks for updates every few hours while it stays open or in the tray, not only at startup. Remind me later waits one day instead of a week, and closing the update window won't ask again until you restart FrameRev.

## v0.270

- **New:** Type an opacity on the numeric keypad: 5, 50 or 100 sets the fill of shapes that have fill and stroke (or the only opacity of the rest), and Shift with the keypad sets the stroke.

## v0.265

- **Improved:** Save on an image you opened from a file writes back into that same file, and the title bar shows which file Save will write to.
- **Fixed:** Save on a new capture now asks where to save it, instead of silently overwriting the last image you saved.
