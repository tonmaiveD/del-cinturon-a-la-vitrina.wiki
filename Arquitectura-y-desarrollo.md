La web es un sitio estático, una carpeta de páginas, código, imágenes y datos que no necesita servidor propio ni base de datos. Cuando alguien la visita no consulta ningún servicio externo, porque todo lo que muestra viaja con ella. El trabajo pesado, como descargar datos o calcular órbitas, se hace antes, al construir el sitio.

Está escrita en TypeScript y se construye con Vite. La escena usa Three.js sin marcos adicionales, con un postprocesado de brillo de la biblioteca postprocessing, y las posiciones del Sol, la Luna y los planetas salen de astronomy-engine. El núcleo de mecánica orbital, que convierte coordenadas, integra trayectorias y genera las nubes de órbitas, está en `src/core/` y lo comparten la web y los scripts que preparan los datos. Así hay una sola implementación y un solo conjunto de pruebas.

Los datos que se editan a mano viven en `data/`, cada meteorito en su propio archivo y cada valor con su fuente. Los scripts de `pipeline/` generan a partir de ellos los archivos que usa la web, en `public/data/`, y esos archivos no se tocan a mano. Unos esquemas escritos con zod validan todo antes de cada build. Los textos de la interfaz están en un diccionario aparte, `src/i18n/es.json`, para poder traducir la web sin tocar el código.

Las pruebas unitarias usan Vitest y cubren el núcleo orbital, los esquemas y el control de trazabilidad. Las pruebas de extremo a extremo usan Playwright en un navegador de escritorio y en un móvil emulado, e incluyen revisiones automáticas de accesibilidad con axe.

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
