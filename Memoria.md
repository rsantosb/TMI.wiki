# BUSHO

## GRUPO 06

### Autores

* Carlos Gavidia Ortiz
* Iván Monterrubio Cerezo
* Rocío Santos Buitrago
* Paloma Gutiérrez Merino

### Introducción

Busho es una aplicación para móvil Android, nativa, su misión es poder reconocer y dar información de un cuadro al usuario que la use. Para ello una vez abierta la aplicación, se apuntará al cuadro en cuestión con la cámara del móvil, y automáticamente reconocerá que cuadro es, dando información sobre el cuadro, el pintor... Su ámbito de aplicación idóneo son los museos, pero se puede usar en cualquier otro lugar que haya un cuadro al que poder apuntar con la cámara del móvil. También se podrá seleccionar una foto de la galería del móvil para su reconocimiento.
Pero esta aplicación no solo reconocerá el cuadro, también sacará la información de este mediante realidad aumentada, dando una experiencia superior que solo mostrándolo en el móvil. Por último, también habrá una función de juego en la aplicación, ya que se podrá poner filtros (similar a Snapchat), al cuadro que se esté apuntando, haciendo así una aplicación educativa, a la par que divertida. 

### ¿Cómo instalar la aplicación?

Para poder instalar nuestra aplicación es necesario instalar el framework de diseño de aplicaciones Android, **Android Studio**. Una vez instalado, habrá que abrir el proyecto, que se puede descargar desde GitHub, y conectar el móvil al ordenador con un cable USB. A continuación, ejecutar el proyecto en el móvil. Con esto se podrá probar el reconocedor de cuadros.
La realidad aumentada y los filtros también se podrán probar desde el móvil pero es fundamental que dicho móvil tenga una API mayor a 24 y sea Android 7.0 o superior. Si no, será necesario crear un emulador en Android Studio y probar esos casos de uso en dicho emulador. Pero para ello es necesario que el emulador tenga una API mayor que 24.

### Misión principal del proyecto

Nuestra misión principal cuando comenzamos a desarrollar el proyecto fue crear una aplicación Android que facilitara al usuario el reconocimiento de cuadros mediante la cámara del móvil. Como añadido, también quisimos que la información que saliese del cuadro se viera reflejada mediante realidad aumentada, además de añadir la opción de se pudieran poner filtros a los cuadros, algo similar a lo que hace la aplicación Snapchat. 

Las implementaciones que quisimos realizar se basan en estas 3 funciones básicas:
* Reconocedor de imágenes utilizando la API Google Cloud Vision. Para ello, una vez se haga la foto, la app se comunica con dicha API para poder comparar la similitud en la base de datos de Google con la imagen enviada, devolviendo la API la que más parecido tenga junto a la información del cuadro en concreto.
* Mostrar la información del cuadro mediante realidad aumentada con la API de de Google ARCore.
* Realizar la función de flitros mediante la API Lens de Snapchat.

Al desarrollar una aplicación Android se facilita la interacción del usuario con la aplicación debido a que nuestra propia app sugiere al usuario las funcionalidades que puede hacer, mediante botones intuitivos.
Más adelante se desarrollará las funcionalidades en profundidad.

### Implementación

Para realizar el proyecto se decidió hacer uso del framework Android Studio, debido al conocimiento de su uso. Android Studio es la plataforma más utilizada para el desarrollo de este tipo de aplicaciones en lenguaje Java. Además, cuenta con un emulador integrado para poder probar la aplicación desarrollada.
También cuenta con un desarrollador de la interfaz de usuario para facilitar la interacción con el usuario, como por ejemplo para poner botones, cuadros de texto, etc., en la pantalla de la aplicación.

Para poder reconocer las imágenes lo hicimos mediante la API Google Cloud Vision utilizando tanto puntos de referencia como detección de páginas web, para poder determinar si la foto se trata de un cuadro o no.
Con esa consulta, utilizamos JSON para poder recibir la información del cuadro una vez se haya enviado la imagen (que se envía mediante un mapa de bits), y luego tratando ese JSON más tarde.

La información del cuadro mostrada mediante realidad aumentada la hemos implementado a través de la API ARCore de Google. Obtenemos el JSON devuelto por la API Google Cloud Vision y extraemos de él la información más relevante, como el título o el pintor. De esta manera, si el usuario elige la opción de ver la información en realidad aumentada, se abrirá de nuevo la cámara del móvil mostrando sobre la imagen la información relativa al cuadro que se acaba de detectar.
(completar paloma con lo vuestro)

### Casos de uso

Cuando el usuario inicia la aplicación, podrá observar las dos funcionalidades principales:
* **Filtros**: donde podrá poner filtros, como en la aplicación Snapchat, encima de los cuadros mediante la cámara.
* **Reconocedor de cuadros**: la funcionalidad principal, donde a partir de una imagen mostrará la información de dicho cuadro.

Más adelante de desarrollarán más en profundidad ambas funcionalidades.
Como se puede observar en la siguiente imagen, este será el aspecto de la pantalla principal, mostrando claramente ambas funcionalidades para que interactúe el usuario de una forma lo más intuitiva posible.
Para favorecer visualmente al usuario se han añadido colores, fondos y tipografías especiales para dar un aspecto más cercano al usuario:

<img src="https://user-images.githubusercontent.com/47639466/57150934-e3dbc700-6dcf-11e9-83a5-aeaacf94da10.png" width="300" height="500" />

#### Reconocedor de cuadros

Si en la pantalla principal mostrada anteriormente se pulsa el botón de reconocedor, la aplicación te redirigirá a la pantalla que se puede ver la siguiente imagen, donde hay un botón flotante en la parte inferior derecha para poder seccionar la foto que queremos reconocer. Puede ser que se tome con la cámara o seleccionar una foto de la galería del propio móvil:

<img src="https://user-images.githubusercontent.com/47639466/57151650-bdb72680-6dd1-11e9-9c1f-a3b649acbd75.png" width="300" height="500" />
<img src="https://user-images.githubusercontent.com/47639466/57151713-e2130300-6dd1-11e9-8dd4-24970a27a24f.png" width="300" height="500" />

En caso de seleccionar la cámara, se abrirá la cámara del dispositivo móvil. Para ello se tendrá que haber dado permiso a la aplicación a permitir a acceder a la cámara del móvil.
A continuación, se tomará la foto del cuadro, habrá que tener cuidado con el brillo, y el enfoque de la foto para optimizar el reconocimiento del cuadro:

<img src="https://user-images.githubusercontent.com/47639466/57151915-5fd70e80-6dd2-11e9-8c2a-3de600f42c6e.png" width="300" height="500" />

Una vez se haya hecho la foto, se convertirá en un mapa de bits y se enviará a la API de Google Cloud Vision para que pueda categorizar la foto. Tras el reconocimiento, devolverá un JSON con diferentes resultados y puntuaciones de todos ellos. Nosotros mostramos el que más puntuación tenga, debido a que este suele ser el resultado que más acierto suele tener.
Después de conseguir el resultado devolvemos mediante una WebView la página de la Wikipedia buscando en ella el resultado seleccionado.
El resultado se puede observar en la siguiente imagen, donde se puede ver la foto que hemos realizado, el nombre del cuadro y toda la información de este, pudiendo bajar en la pantalla debido a la mucha información que se posee:

<img src="https://user-images.githubusercontent.com/47639466/57152214-1c30d480-6dd3-11e9-9ca2-87f82d47fdd1.png" width="300" height="500" />
<img src="https://user-images.githubusercontent.com/47639466/57152217-1fc45b80-6dd3-11e9-9f85-e4d684a68a63.png" width="300" height="500" />
<img src="https://user-images.githubusercontent.com/47639466/57152224-2226b580-6dd3-11e9-8dd2-b10b68c272b6.png" width="300" height="500" />

Como se puede apreciar, en todo momento seguirá apareciendo el botón flotante, para poder seccionar otro cuadro.
En caso de que repitamos el proceso anterior, y hagamos una foto a algo que no detecte que es un cuadro, se notificará al usuario tal y como se puede ver en la siguiente imagen en la que se envía una foto en negro:

<img src="https://user-images.githubusercontent.com/47639466/57152379-a9742900-6dd3-11e9-8684-77679143564a.png" width="300" height="500" />
<img src="https://user-images.githubusercontent.com/47639466/57152375-a5e0a200-6dd3-11e9-9b2a-db8ce451c442.png" width="300" height="500" />

Para realizar este proceso, hemos combinado dos opciones al enviar la foto a la API de Google Cloud Vision. De esta manera, cuando se envíe la foto, se comprueban los resultados mediante la función puntos de referencia (LandsMarks) y detección web (Web Detection), y si ambos resultados coinciden, querrá decir que es un posible cuadro, en caso contrario, detectamos que el usuario no ha hecho una foto al cuadro y se lo hacemos saber como hemos visto anteriormente.

#### Realidad Aumentada

Este proyecto incluye realidad aumentada con el objetivo de acercar la información al usuario mediante tecnologías multimedia tradicionalmente menos utilizadas pero en auge. De esta manera, se podrá acceder a información relacionada con el cuadro consultado de una manera más dinámica y atractiva para los usuarios y aficionados al arte.

Como es evidente, tan solo se podrá tener acceso a esta función si se ha reconocido un cuadro correctamente. Una vez reconocido, la aplicación muestra, junto al título del cuadro y la información extraída de la Wikipedia, un botón situado en la parte superior de la pantalla en el que se puede leer "Ver información en Realidad Aumentada", el cual se puede pulsar para abrir de nuevo la cámara y probar esta funcionalidad.

Al abrir la cámara del dispositivo, el usuario ve junto al cuadro que acaba de consultar (enfocándolo con la cámara) la información relativa a este. En concreto verá su título y el nombre del artista.

Para que esto se produzca se ha utilizado la API ARCore, como se ha mencionado anteriormente, junto a Sceneform, una herramienta muy ligada a esta API que posibilita el diseño, la creación y la visualización de imágenes, textos y objetos en 3D para su proyección en realidad aumentada sin tener que utilizar herramientas de diseño como OpenGL.

Para poder mostrar una imagen en realidad aumentada con Sceneform es necesario transformarla previamente dándole la extensión necesaria para tal fin. En este caso, hacemos uso de un objeto de la clase ViewRenderable, el cual es capaz de renderizar un objeto asociado a él. La forma en que hemos conseguido que el objeto mostrado sea texto ha sido mediante un TextView. Hemos creado un layout que contiene un único TextView y ha sido este layout el que hemos asociado al objeto ViewRenderable, que al renderizarse muestra el contenido del TextView. El contenido de este TextView es el título y el artista del cuadro reconocido, logrando así que, finalmente, el usuario pueda apuntar al cuadro con la cámara del dispositivo y visualizar a su vez su título y su autor de una manera sencilla, cómoda y haciendo uso de las novedosas tecnologías multimedia.

A continuación se puede observar una imagen de la visualización de la realidad aumentada:

<img src="https://user-images.githubusercontent.com/47639466/57587211-c7dbd200-7501-11e9-8ac6-f68382faed6c.jpg" width="300" height="500" />

#### Filtros de imágenes 

Una de nuestras motivaciones era acercar la cultura a nuestros usuarios y no solo de una manera teórica o histórica sino también de "postureo" o de divertida. Se nos ocurrió la idea de poder crear una especie de Snapchat en nuestra aplicación para que todo el mundo se lo pasase bien añadiendo filtros a los cuadros. 

A la hora de implementarlo se ha probado de diferentes maneras sin llegar a buen puerto en ningún caso; a causa de la poca experiencia con Android de algunos integrantes del grupo y de la falta de documentación y ejemplos de las APIs empleadas. Aunque hemos aprendido a buscar documentación y a encontrar APIs.

También comentar como un punto muy interesante que casi todas las búsquedas de una API que añadiese filtros en imágenes lo que te enseñaban era cómo crear tus propios filtros usando librerías para crear gráficos en tu aplicación y también encontrábamos muchas aplicaciones dedicadas al diseño de las máscaras y filtros pero sin posibilidad de integrarlos, los creas y los exportas. 

Ahora vamos a contar un poco el proceso seguido: 

El primero de nuestros problemas fue que perdimos mucho tiempo intentando integrar esta funcionalidad, precisamente usando la API Lens de Snapchat.
Esta API se puede encontrar en: https://lensstudio.snapchat.com/api/
Tras mucha investigación e intentos de integración descubrimos que realmente lo que proporciona Snapchat no es más que una cámara para añadirla en tu aplicación pero aún teniendo documentación para añadir la cámara no fuimos capaces. Tampoco encontramos ningún ejemplo donde se hubiera incluido esta cámara en un proyecto Android.

Tras descartar esta API ya entrado el proyecto comenzamos una nueva búsqueda de API. 

Seguimos empeñados en usar Snapchat ya que entendimos que de alguna manera tendrían que dar ese servicio. Encontramos lo que llaman SnapKit. Aparentemente también fácil de integrar y de usar. Creamos una aplicación en Snapchat y comenzamos a mirar ejemplos para integrarlo. Todos los ejemplos en nuestros ordenadores no funcionaban. Intentamos crear un ejemplo de cero siguiendo la API de SnapKit https://docs.snapchat.com/docs pero hiciésemos lo que hiciésemos no lográbamos que la aplicación hiciese nada. 

Después de un tiempo insistiendo decidimos descartar también esta API y seguir buscando.

Más adelante, encontramos una que parecía bastante buena para lo que queríamos que se llama: DeepAR. Podemos ver información sobre esta en su web: https://www.deepar.ai/
En su web podemos ver que anuncian que Android es una de las plataformas con las que trabajan. Esta API es de pago 
y nos daban una muestra gratuita de 30 días. Al tratarse de 4 en el grupo decidimos intentarlo; tras ponernos en contacto con ellos, tardaron un tiempo en contestarnos, nos enviaron un contrato para rellenar con datos de una empresa que nosotros no teníamos. Volvimos a ponernos en contacto con ellos para explicarles la situación y que no teníamos empresa y nos volvieron a enviar el contrato para rellenarlo. 

Desistimos y buscamos nuevas alternativas en las que ya renunciábamos a que los filtros fuesen animados y simplemente metiésemos filtros de luces o colores par las imágenes. Encontramos dos PhotoFiltersSDK y Photo Filter for Android. 

Respecto al Photo Filter for Android, podemos encontrar la documentación en: https://github.com/mukeshsolanki/photofilter cuando intentamos ejecutar el proyecto de ejemplo que propone su creador nos daba errores de dependencias en Android Studio y tras solucionar todas e instalar todos los paquetes que exigía, pasábamos una foto y no aplicaba filtros. 

Respecto a PhotoFiltersSDK, no llegamos a intentar implementarlo simplemente vimos que había poca documentación para usarla y lo dejamos en la recámara para volver si fuese necesario. Se puede ver la documentación en: https://github.com/Zomato/AndroidPhotoFilters

Por último intentamos usar ARCore para crear aunque fuese una zona para poner stickers o pegatinas en las imágenes pero por falta de tiempo no se ha llegado a buen puerto.

Como conclusiones de esta parte, hemos descubierto que la parte de investigación de las APIs es fundamental en un proyecto. También creemos que es muy recomendable ser muy experto en un lenguaje para comenzar a emplear APIs ya que en nuestro caso, el encargado de la parte de filtros sabía únicamente los conceptos básicos de Android y le costaba muchísimo cada intento de integración. 

### Problemas

* **Reconocedor de imágenes**: aunque en la mayoría de las ocasiones funciona correctamente, algunas veces detecta el cuadro con otro nombre diferente. Aunque esto no es problema al ver el título del cuadro, si que lo es para devolver la información del cuadro, debido a que dependemos de la información de la Wikipedia para mostrar esa información y en ocasiones no existe un artículo con el nombre devuelto. Lo malo es que no habría solución a esto último, habría que buscar una solución de contingencia como crear una base de datos, para que cuando reconozca el cuadro, dependiendo de los posibles nombres que pueda devolver la API del cuadro, buscar el cuadro en la base de datos y devolver la información directamente (para ello se debería haber insertado esa información a mano en la base de datos).

* **Realidad aumentada**: el primer reto que suponía utilizar esta tecnología era el desconocimiento de todo el equipo sobre la misma. Rápidamente, decidimos usar la API de Google por tener mucha documentación y tener una excelente integración con Android.
Aunque ya habíamos trabajado con Android anteriormente, desde el principio nos dimos cuenta de que esta tecnología requería unos conocimientos de programación Android algo más avanzados de los que nosotros poseíamos, pero eso no iba a ser inconveniente para lanzarnos a aprender nuevas tecnologías.
Partimos de ejemplos que Google proporciona para hacer la primera toma de contacto con ARCore y con Sceneform, y aquí nos dimos cuenta del principal problema que nos ha acompañado durante todo el desarrollo: para poder probar la aplicación necesitábamos un dispositivo que soportara la ejecución de ARCore, y ninguno de nosotros tenía un móvil capaz de hacerlo.
En el siguiente enlace podemos ver un [listado de los dispositivos capaces de soportar ARCore](https://developers.google.com/ar/discover/supported-devices).
Para solventar este inconveniente utilizamos el emulador que incorpora Android Studio para poder ejecutar la aplicación y comprobar cómo funcionaba el proyecto que ofrecía Google. El proyecto se ejecutaba y la aplicación se iniciaba, pero la realidad aumentada no aparecía por ningún sitio. Pensábamos que era porque no sabíamos cómo funcionaba la aplicación y la estábamos probando de manera incorrecta, pero más tarde descubrimos que, a pesar de que el emulador utilizado está incluido en los dispositivos que soportan ARCore (Google Pixel 2) y que lo habíamos configurado correctamente según ponía en los manuales, este tampoco era capaz de ejecutar la realidad aumentada tal y como era de esperar. Además, al no tener el emulador una cámara física, su uso no era sencillo, se simulaba mostrando una habitación virtual sobre la que se debería proyectar la realidad aumentada. 

Finalmente, nos vimos a ciegas sin poder hacer pruebas en ningún dispositivo.
Sin un móvil para poder depurar los ejemplos de Google no nos resultaba sencillo saber la funcionalidad de cada parte del código, ya que como hemos dicho, su comprensión no era sencilla. Pasamos a hacerlo de la manera tradicional, estudiarnos la documentación de la API y tratar de hacer la aplicación desde cero sin partir de ningún proyecto que hiciese de plantilla. Tras mucho leer, investigar y probar, finalmente hicimos un proyecto que seguía todos los pasos necesarios para ejecutar ARCore y mostrar texto en realidad aumentada, aunque seguíamos sin poder ejecutarlo en un móvil y sin comprobar que realmente habíamos llegado a una solución correcta.
Por fin, a última hora, tuvimos acceso a un móvil en el que nos era posible ejecutar la aplicación y comprobar que, salvo algunos detalles que tuvimos que corregir, todo funcionaba como deseábamos.

A continuación se puede ver el error de soporte que ocurre cuando no se tiene un dispositivo de las características dichas anteriormente. Y la foto de la derecha, un ejemplo de la visualización de la realidad aumentada:

<img src="https://user-images.githubusercontent.com/47639466/57587161-d970aa00-7500-11e9-8e59-032392572505.PNG" width="300" height="500" />
<img src="https://user-images.githubusercontent.com/47639466/57587190-6451a480-7501-11e9-9c84-5f026cb0badc.PNG" width="300" height="500" />

* **Filtros**: todos los problemas con los filtros ya se han descrito en el apartado del desarrollo de la misma.

### Organización

La organización principal ha sido la división de tareas. Primero se analizó entre todos los integrantes todos los casos de uso que habría que realizar y se dividieron en 3 grandes bloques, reconocimiento de cuadros, realidad aumentada y filtros.
Y cada uno de los integrantes realizó de manera independiente cada tarea, con el fin de no sobreescribir código y de que cada persona pudiera controlar y ejecutar su parte de código.

Las tareas en un principio se añadieron en la plataforma GitHub con los issues correspondientes describiendo las tareas que se iban completando, sin embargo, al final como cada miembro tenía que realizar las tareas de manera independiente solo fue usado de manera informativa. Semanalmente se hacían reuniones para saber cómo se iba desarrollando el proyecto.

### Continuación del proyecto

Por ahora, las funcionalidades de este proyecto son las que hemos mencionado anteriormente: reconocimiento de cuadros, ilustración de la información mediante realidad aumentada y adición de filtros sobre los cuadros. Estas tareas podrían extenderse y perfeccionarse o incluso añadir otras nuevas.

En el caso del reconocimiento de cuadros podría ampliarse la tarea del reconocimiento a otras entidades, como esculturas o música si seguimos en el ámbito del arte, o a cualquier otro tipo de reconocimiento si se quisiese crear una aplicación más general. Google Cloud Vision permite que esto sea un trabajo bastante sencillo gracias a la extensa documentación que ofrece y al excelente algoritmo de reconocimiento de imágenes que Google posee. La estructura del proyecto diferencia con claridad la parte del código destinada a cada una de las funcionalidades, así que simplemente habría que modificar el paquete orientado a esta funcionalidad y añadir los tipos de imágenes que se desean reconocer (ahora únicamente están seleccionados Landmarks y Web Detection, pero se pueden incluir todos los que sean necesarios).

En cuanto a la realidad aumentada, está distribuida igualmente en un paquete destinado a esta funcionalidad, por lo que resulta sencillo saber qué parte del código debe ser modificada. En el estado actual solamente se muestra texto, pero podría ampliarse esta función añadiendo otro tipo de ilustraciones, como, por ejemplo, una foto del pintor del cuadro o cuadros relacionados con el que se está consultando. La tarea consistiría en realizar una búsqueda del objeto que se quiere representar, transformarlo para darle la extensión que precisa ARCore y representarla de la manera que el desarrollador crea más conveniente. Puede ser una tarea algo compleja si no se ha trabajado antes con este tipo de tecnología multimedia pero que gracias a la documentación que ofrece la API ARCore puede realizarse sin tener que modificar en gran medida el proyecto actual.

En lo relativo a los filtros, la principal tarea con la que se podría continuar el proyecto es añadiendo los graciosos atributos a los cuadros del mismo modo que lo hace Snapchat, lo cual nos ha resultado imposible de implementar debido a la dificultad de encontrar una API apropiada para esta tarea. 
Recomendaríamos continuar intentando la integración con SnapKit o con la que nosotros dejamos en la recámara PhotoFiltersSDK o comenzar con una nueva búsqueda de una API apropiada para esta función a partir de la documentación que dejamos sobre los problemas que hemos tenido nosotros para intentar integrar en el proyecto aquellas que hemos encontrado. También recomendamos que quien quiera dedicarse a esta parte conozca muy bien Android para que no se encuentre con un stopper por esa parte.

### Conclusiones

Como conclusión creemos que hemos realizado un gran trabajo, debido a que hemos conseguido desarrollar la mayor parte de todo lo que nos propusimos desde un inicio.
Encontramos con bastantes problemas a la hora de trabajar con las APIs, como la falta de documentación en cuanto a la API de filtros o la de realidad aumentada, pero sobre todo, la falta de ejemplos que hay de ambos. Aunque es cierto que algunas de las funciones que queríamos desarrollar no están tan pulidas como queríamos, debido a la falta de tiempo final que tuvimos y a desconocimiento de las APIs, estamos seguros de que con más tiempo hubiéramos conseguido terminar todos los objetivos que nos propusimos.

Para nosotros este proyecto, nos ha ayudado sobretodo a ampliar conocimientos en base a cómo integrar diferentes APIs a un mismo proyecto y a adquirir conocimientos que en este momento son muy utilizados como el tema del reconocimiento o la realidad aumentada.

También nos hemos organizado muy bien durante el desarrollo de este, debido a que teníamos muy bien definido qué partes tenía que hacer cada uno y cómo hacerlo. Como nos dividimos las tareas conseguimos que nadie pisara el trabajo del otro, y esto facilitó el desarrollo continuo del proyecto, además de ayudarnos entre todos cuando había cierto desconocimiento sobre algún aspecto.

A día de hoy la aplicación reconoce correctamente los cuadros, por lo que el objetivo principal estaría cubierto, y en cuanto a los objetivos secundarios que pusimos como la realidad aumentada y los filtros también, aunque no en el estado que imaginábamos que conseguiríamos. Pero con más tiempo hubiéramos conseguido un mejor alcance del proyecto.

En resumen, creemos que hemos conseguido los objetivos que nos propusimos, aunque con más tiempo y enfocando el proyecto con otras APIs, o con una base de datos con nuestros propios datos hubiéramos conseguido tener mejores resultados y subsanar mejor los problemas que se nos presentaron.