La web es un sitio estático, una carpeta de páginas, código, imágenes y datos que no necesita servidor propio ni base de datos. Cuando alguien la visita no consulta ningún servicio externo, porque todo lo que muestra viaja con ella. El trabajo pesado, como descargar datos o calcular órbitas, se hace antes, al construir el sitio.

Está escrita en TypeScript y se construye con Vite. La escena usa Three.js sin marcos adicionales, con un postprocesado de brillo de la biblioteca postprocessing, y las posiciones del Sol, la Luna y los planetas salen de astronomy-engine. El núcleo de mecánica orbital, que convierte coordenadas, integra trayectorias y genera las nubes de órbitas, está en `src/core/` y lo comparten la web y los scripts que preparan los datos. Así hay una sola implementación y un solo conjunto de pruebas. El módulo que arranca la escena coordina el estado y la selección, y delega en módulos propios los textos que describen cada vista, la coreografía del recorrido, los controles de cámara y teclado y la selección con el ratón. Los textos se prueban sin navegador. Los colores de la marca y la tipografía viven en un único archivo de tema, `src/tema.ts`, del que toman sus valores tanto los paneles como la escena y su leyenda, de modo que adaptar la web a la tienda es cambiar ese archivo.

Los datos que se editan a mano viven en `data/`, cada meteorito en su propio archivo y cada valor con su fuente. Los scripts de `pipeline/` generan a partir de ellos los archivos que usa la web, en `public/data/`, y esos archivos no se tocan a mano. Unos esquemas escritos con zod validan todo antes de cada build. Los textos de la interfaz están en un diccionario aparte, `src/i18n/es.json`, para poder traducir la web sin tocar el código. Los números y las fechas se escriben con un único formateador que sigue el idioma activo, porque en inglés cambian el separador decimal y el orden de la fecha. Cada idioma distinto del español tiene su propio diccionario y una revisión aparte, y solo entra en la web publicada cuando está aprobado. Los textos que vienen de los datos, como la justificación de cada asociación, se traducen junto con el original del que salieron, de modo que si el original cambia la traducción vieja deja de usarse.

La colección de ejemplares, que todavía no se muestra en la web, distingue el meteorito de la pieza concreta. El meteorito guarda lo científico, que comparten todos sus ejemplares, y el ejemplar guarda su código, la masa de esa muestra, sus fotos y su historia, sin copiar nunca los datos del meteorito. Si el meteorito tiene órbita publicada, el ejemplar lleva a su recorrido; si no, solo muestra la procedencia que corresponde a su clase, sin inventar una órbita. Lo privado, como costos, proveedores, notas y fotos originales, vive en una carpeta que git ignora, porque el repositorio es público. Antes de cada publicación el build comprueba que nada de esa carpeta ni ningún ejemplar sin aprobar haya llegado a los archivos publicados, y las fotos se vuelven a codificar sin datos de cámara ni de ubicación.

Las pruebas unitarias usan Vitest y cubren el núcleo orbital, los esquemas y el control de trazabilidad. Las pruebas de extremo a extremo usan Playwright en un navegador de escritorio y en un móvil emulado, e incluyen revisiones automáticas de accesibilidad con axe. Una prueba aparte mide la carga en una conexión 4G lenta, repetida tres veces para tomar la mediana, desde que aparece el texto hasta que la escena responde, y el build falla si lo que descarga el visitante crece más de lo previsto.

Para trabajar en local hace falta Node 24.

```
npm ci
npm run dev
npm test
npm run build
npm run e2e
```

El build valida los datos, ejecuta la auditoría de trazabilidad, comprueba los tipos, genera el sitio y verifica que ninguna ficha sin aprobar viaje en los archivos publicados. Si cualquiera de esos pasos falla, no hay sitio.

La publicación la hace GitHub Actions cada vez que llega un cambio a la rama principal. El sitio se construye una sola vez con la ruta de GitHub Pages, las pruebas se ejecutan sobre ese mismo resultado, y solo si todas pasan se publica exactamente lo que se probó. Antes de publicar se comprueba que no haya llegado un cambio más nuevo, y después se verifica que la web en línea sirve la versión correcta. Dependabot propone cada semana las actualizaciones de dependencias, que se integran a mano después de pasar las pruebas. Las máquinas de GitHub en las que corre todo esto usan una versión fija de Ubuntu, la 24.04, que también se cambia a mano cuando se comprueba que la nueva funciona.
