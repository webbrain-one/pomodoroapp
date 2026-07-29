

# Frontend Mentor: Desafío del Temporizador Pomodoro

**Desafío**: https://www.frontendmentor.io/challenges/pomodoro-app-KBFnycJ6G

> Los desafíos de FrontendMentor se proporcionan como diseños listos para implementar y con funcionalidad descrita. Recientemente descubrí y experimenté un poco con los frameworks AlpineJS y Tailwind, y este proyecto parece algo que puedo intentar construir utilizando estas tecnologías.

![Pomodoro App Preview](./pomodoro-app.gif)

- [Descripción general](#overview)
- [Lo que aprendí](#what-i-learned)
- [Desarrollo](#development)

## Descripción general

La idea de la [técnica Pomodoro](https://en.wikipedia.org/wiki/Pomodoro_Technique) es que, durante el día, puedes bloquear bloques de tiempo de 25 minutos y tratar de concentrarte en hacer una sola cosa, sin interrupciones.

En el diseño de FrontendMentor, la idea se ha evolucionado para incluir 3 valores predefinidos que establecen bloques de tiempo comunes de 25, 5 y 15 minutos. Además, estos valores se pueden cambiar en la configuración de la aplicación.

El diseño original proporciona una barra de progreso circular que se ejecuta en el sentido de las agujas del reloj y el tiempo aumenta en consecuencia, sin embargo, cambié esta parte a mi gusto: la barra de progreso y el tiempo reducen los valores en lugar de aumentarlos. Así que, en lugar de ir de 00:00 a 25:00, esta implementación va de 25:00 a 00:00 al final.

Características principales:

- Capacidad para iniciar 3 tipos de temporizadores
- Capacidad para cambiar la apariencia visual de la aplicación
- Capacidad para pausar, iniciar y reiniciar el temporizador
- Capacidad para personalizar cada uno de los temporizadores

## Lo que aprendí

### Navegadores móviles y 100VH

Que 100vh en los navegadores móviles es una experiencia dolorosa hasta la fecha; no respetan esta propiedad y la página parece cortada cuando la barra de direcciones es visible. Con este proyecto fue súper crítico poder mostrar el botón de configuración en una sola pantalla sin que se recorte (Firefox) o sin hacer scroll de píxeles extra (Chrome).

Encontré un gran artículo [CSS Tricks: The trick to viewport units on mobile ](https://css-tricks.com/the-trick-to-viewport-units-on-mobile/) y lo usé con AlpineJS, aunque sin conversión a unidades VH, ya que fue suficiente para mi caso de uso.

### Barra de progreso SVG

Una de las partes más desafiantes de este proyecto es el botón grande con una barra de progreso radial y texto sobre él. Pensé que construirlo con CSS podría ser complicado y, como desarrolladores, tenemos una gran tecnología SVG.

Por ahora, no estoy completamente satisfecho con el resultado, el movimiento entre puntos es un poco entrecortado incluso con las transiciones. Y hay algunas excelentes demostraciones/artículos que me ayudaron a construir esta funcionalidad

- [CodePen Demo using SVG Path](https://codepen.io/web-tiki/pen/qEGvMN)
- [CSS-Tricks article with using SVG Circle](https://css-tricks.com/building-progress-ring-quickly)

### Tailwind

Inicialmente era escéptico sobre el framework basado en utilidades, pero sorprendentemente terminé pasando mucho menos tiempo escribiendo CSS y el tamaño del CSS generado también es bastante bueno: ¡solo ~20 Kb!

#### Sistema de diseño

Aprendí que realmente puedes implementar tu sistema de diseño específico editando el [tailwind.config.js](./tailwind.config.js). Una buena idea para varios sitios con marca es tener una configuración de tailwind compartida, lo cual parece poder ayudar a mantener estilos consistentes para todas las pequeñas landing pages de una empresa.

#### Clases base

Me preguntaba si había un lugar para establecer todos los colores de texto en un valor específico y, de esa manera, limpiar el HTML eliminando clases innecesarias, y de hecho puedes hacerlo escribiendo [estilos base](https://tailwindcss.com/docs/adding-base-styles#using-css)!

#### Extensiones de VSCode

Suelo usar IDEs de JetBrains en el trabajo y estoy bastante acostumbrado a ellos, pero descubrir estas increíbles extensiones para VSCode me hizo mucho más productivo

- [TailwindCSS IntelliSense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)
  Esta extensión te muestra dinámicamente qué clases de tailwind puedes usar. Pero lo que no esperaba es que, cuando definas una paleta de colores para tu proyecto, realmente genere nombres de clases con las cosas definidas en el [tailwind.config.js](./tailwind.config.js)
- [Headwind](https://marketplace.visualstudio.com/items?itemName=heybourn.headwind)
  Encontré esta extensión un poco más adelante en el camino, pero es exactamente con lo que me estaba batallando: ordenar automáticamente las clases en los elementos HTML. ¡Una herramienta que me salvó la vida!

### AlpineJS

#### Patrón de aplicación

AlpineJS no está diseñado realmente para construir aplicaciones, sino más bien para añadir un poco de interactividad a las páginas estáticas. Añadimos esta funcionalidad creando componentes bastante pequeños, y cada componente puede tener un estado acotado si usas `x-data` En el caso de este proyecto, pensé que tenía sentido tener

#### Formularios

Es de esperar que este framework tan pequeño no incluya funcionalidad para formularios, pero aquí hay algunas cosas: primero, existe la increíble propiedad [x-model](https://github.com/alpinejs/alpine/#x-model) que te permite sincronizar datos de ida y vuelta entre el componente y la entrada del formulario. Sin embargo, con la validación todo comienza a volverse desordenado muy rápidamente. Para este proyecto estaba bien usar un poco de código duro para que funcionaran 3 entradas numéricas idénticas y trabajar con la validación, sin embargo, para un formulario más grande añadiría una biblioteca extra/úser un framework diferente.

## Desarrollo

Las herramientas principales que usé con este proyecto:

- [Alpine JS](https://github.com/alpinejs/alpine) - Un micro framework frontend con sintaxis similar a Vue JS. Increíble lo fácil que puedes añadir interacciones a las aplicaciones de una sola página sin frameworks pesados. En este proyecto un framework más grande podría haber encajado mejor (mayormente porque el manejo de formularios y validación no es un punto fuerte de alpine), pero al final el framework hizo su trabajo y bastante bien.

- [Tailwind CSS](https://tailwindcss.com) - Es un framework CSS basado en utilidades. Idealmente necesitas configurar tu sistema de diseño en el archivo [tailwind.config.js](./tailwind.config.js) y usar solo funciones de utilidad en el código, sin necesidad de escribir clases en CSS. Se ve feo a primera vista -> 10-20 clases puestas en el elemento HTML, pero hay un gran beneficio de los estilos acotados localmente y de que tu CSS no crece a medida que añades nuevas características a la aplicación. En este proyecto, en mi opinión, Tailwind fue un gran alivio para mí, permitiendo estilizar la ventana modal con toda la configuración en menos de una hora.

### Herramientas de felicidad para el desarrollo

También usé algunas herramientas que añaden alegría al proceso de desarrollo :)

- [Husky](https://github.com/typicode/husky) - Una herramienta realmente útil para ejecutar el formateo y el linting automáticamente antes de confirmar (commit) el código, hace que tu historial de git sea una experiencia agradable
- [Prettier](https://prettier.io) - Formateador de código con opiniones propias, me gusta mucho que ya no necesite preocuparme por el código mal formateado. ¡Y un gran beneficio es que también puede formatear archivos CSS y HTML!
- [Snowpack](https://www.snowpack.dev) - Como webpack pero mucho más rápido y requiere menos configuración. Inicialmente planeaba usar [Parcel](https://parceljs.org/) - mi herramienta de compilación favorita que requiere cero configuración, pero lamentablemente el soporte para PostCSS v8 no estaba allí, y la recarga en caliente (hot-reload) de estilos no funcionaba en absoluto para la parte de Tailwind del proyecto. Me sorprendió gratamente lo bien que Snowpack manejó la parte de PostCSS sin muchos problemas.

### Cómo ejecutar el proyecto

1. Primero que todo, necesitarás tener Node instalado. Consulta las instrucciones más recientes [aquí](https://nodejs.org/en/download/). Una vez completado este paso, verifica que la herramienta [NPM](https://www.npmjs.com/get-npm) esté disponible para ti ejecutando el comando `npm -v`, lo cual debería mostrar en la consola la versión de NPM instalada actualmente.

1. Luego, necesitarás instalar las dependencias del proyecto desde el archivo [package.json](./package.json), ejecutando el comando `npm install`. Este comando instalará las dependencias del proyecto para ejecutarlo localmente, así como todas las herramientas de desarrollo que hacen que el desarrollo de este proyecto sea más agradable.

1. `npm run dev` iniciará el servidor de desarrollo y abrirá automáticamente la página `localhost:8080` en tu navegador predeterminado, por lo que deberías poder ver el proyecto de inmediato y probar haciendo cambios en el código base.
