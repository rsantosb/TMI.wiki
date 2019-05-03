# BUSHO

## GRUPO 06

### Autores

* Carlos Gavidia Ortiz
* Iván Monterrubio Cerezo
* Rocío Santos Buitrago
* Paloma Gutiérrez Merino

### Introducción

Busho es una aplicación para móvil Android, nativa, su misión es poder reconocer y dar información de un cuadro al usuario que la use. Para ello una vez abierta la aplicación, se apuntará al cuadro en cuestión con la cámara del móvil, y automáticamente reconocerá que cuadro es, dando información sobre el cuadro, el pintor... Su ámbito de aplicación idóneo son los museos, pero se puede usar en cualquier otro lugar que haya un cuadro al que poder apuntar con la cámara del móvil. También se podrá seleccionar una foto de la galería del móvil para su reconocimiento.
Pero esta aplicación no solo reconocerá el cuadro, también sacará la información de este mediante Realidad Virtual, dando una experiencia superior que solo mostrándolo en el móvil. Por último también habrá una función de juego en la aplicación, ya que se podrá poner filtros (similar a Snatchap), al cuadro que se esté apuntando, haciendo así una aplicación educativa, a la par que divertida. 

### ¿Cómo instalar la aplicación?

Para poder instalar nuestra aplicación es necesario instalar el framework de diseño de aplicaciones Android, **Android Studio**, una vez instalado habrá que abrir el proyecto que se puede descargar desde el GitHub, y conectar el móvil al ordenador con un cable USB, a continuación ejecutar el proyecto en el móvil. Con esto se podrá probar el reconocedor de cuadros.
Para probar la Realidad Aumentada y los filtros, también se podrá probar desde el móvil pero es fundamental que dicho móvil tenga una API mayor a 26 y sea Android 6.0 o superior. Si no será necesario crear un emulador en Android Studio y probar esos casos de uso en dicho emulador. Pero para ello es necesario que ese emulador tenga una API mayor que 26.

### Misión principal del proyecto

Nuestra misión principal cuando comenzamos a desarrollar el proyecto, fue crear una aplicación Android que facilitara al usuario el reconocimiento de cuadros mediante la cámara del móvil. Como añadido también quisimos que la información que saliese del cuadro, se viera reflejada mediante Realidad Virtual. Y además añadir la opción de se pudieran poner filtros a los cuadros, algo similar a lo que hace la aplicación Snatchap. 

Las implementaciones que quisimos realizar se basan en estas 3 funciones básicas:
* Reconocedor de imágenes utilizando la API Google Cloud Visión, para ellos una vez se haga la foto, se comunica con dicha API para poder realizar la similitud en la base de datos de Google con la imagen que más parecido tenga, luego devolverñá la información en concreto.
* Mostrar la información del cuadro mediante la API de de Google ARCore.
* Realizar la función de flitros mediante la API Snatchap Developers

Al desarrollar una aplicación Android se facilita la interacción del usuario con la aplicación debido a que nuestra propia app sugiere al usuario las funcionalidades que puede hacer, mediante botones intuitivos.
Más adelante se desarrollará las funcionalidades en profundidad.

### Implementación

Para realizar el proyecto, se decidió hacer uso del framework Android Studio, debido al conocimiento de su uso. Android Studio, es la plataforma más utilizada para el desarrollo de este tipo de aplicaciones en lenguaje Java. Además cuenta con un emulador integrado para poder probar la aplicación desarrollada.
Además también cuenta con un desarrollador de pantallas de Android para facilitar la interacción con el usuario, como por ejemplo para poner botones, cuadros de texto... en la pantalla de la aplicación.

Para poder reconocer las imágenes lo hicimos mediante la API Google Cloud Visión utilizando tanto puntos de referencia como detección de páginas web, para poder determinar si la foto se trata de un cuadro o no.
Con esa consulta, utilizamos JSON para poder recibir la información del cuadro una vez se haya enviado la imagen (que se envían mediante un mapa de bits), y luego tratando ese JSON más tarde.
(completar ivan y paloma con lo vuestro)

### Casos de uso

Cuando el usuario inicia la aplicación, podrá observar las dos funcionalidades principales:
* **Filtros**: donde podrá poner filtros, como en la aplicación Snatchap, encima de los cuadros mediante la cámara.
* **Reconocedor de cuadros**: la funcionalidad principal, donde a partir de una imagen mostrará la información de dicho cuadro.

Más adelante de desarrollará, más en profundidad ambas funcionalidades.
Como se puede observar en la siguiente imagen, este será el aspecto de la pantalla principal, mostrando claramente ambas funcionalidades para que interactue el usuario de una forma los más intuitiva posible.
Para favorecer visualmente al usuario se han añadido colores, fondos y tipografías especiales para dar un aspecto más cercano al usuario:

<img src="https://user-images.githubusercontent.com/47639466/57150934-e3dbc700-6dcf-11e9-83a5-aeaacf94da10.png" width="300" height="500" />

#### Reconocedor de cuadros

Si en la pantalla principal mostrada anteriormente, se pulsa el botón de reconocedor, la aplicación te redirigirá a la pantalla de a continuación, en donde a habrá un botón flotante abajo a la derecha, para poder seccionar la foto que se va a tomar con la cámara o seleccionar una foto de la galería del propio móvil:

<img src="https://user-images.githubusercontent.com/47639466/57151650-bdb72680-6dd1-11e9-9c1f-a3b649acbd75.png" width="300" height="500" />
<img src="https://user-images.githubusercontent.com/47639466/57151713-e2130300-6dd1-11e9-8dd4-24970a27a24f.png" width="300" height="500" />

Si por ejemplo selecciona la cámara, se abrirá la cámara del dispositivo móvil para ello se tendrá que haber dado permiso a la aplicación a permitir a acceder a la cámara del móvil:
A continuación se tomará la foto del cuadro, respetando el brillo, y el enfoque de la foto para optimizar el reconocimiento del cuadro:

<img src="https://user-images.githubusercontent.com/47639466/57151915-5fd70e80-6dd2-11e9-8c2a-3de600f42c6e.png" width="300" height="500" />

Una vez se haya hecho la foto, se convertirá en un mapa de bits, y se enviará a la API de Google Cloud Visión, para que pueda categorizar la foto. Tras el reconocimiento, devolverá un JSON con diferentes resultados, y puntuaciones de todos ellos. Nosotros mostramos el que más puntuación tenga, debido a que este suele ser el resultado que más acierto suele tener.
Después de conseguir el resultado, devolvemos mediante WebView la página de la wikipedia buscando en ella dicho resultado seleccionado.
El resultado se puede observar en la siguiente imagen, donde se puede ver la foto que hemos realizado, el nombre del cuadro y toda la información de este, pudiendo bajar en la pantalla debido a la mucha información que se posee:

<img src="https://user-images.githubusercontent.com/47639466/57152214-1c30d480-6dd3-11e9-9ca2-87f82d47fdd1.png" width="300" height="500" />
<img src="https://user-images.githubusercontent.com/47639466/57152217-1fc45b80-6dd3-11e9-9f85-e4d684a68a63.png" width="300" height="500" />
<img src="https://user-images.githubusercontent.com/47639466/57152224-2226b580-6dd3-11e9-8dd2-b10b68c272b6.png" width="300" height="500" />

Como se puede observar, en todo momento seguirá apareciendo el botón flotante, para poder seccionar otro cuadro.
En caso de que repitamos el proceso anterior, y hagamos una foto a algo que no detecte que es un cuadro, se notificará al usuario como se puede ver en la siguiente imagen que se envía una foto negra:

<img src="https://user-images.githubusercontent.com/47639466/57152379-a9742900-6dd3-11e9-8684-77679143564a.png" width="300" height="500" />
<img src="https://user-images.githubusercontent.com/47639466/57152375-a5e0a200-6dd3-11e9-9b2a-db8ce451c442.png" width="300" height="500" />

Para realizar este proceso, hemos combinado dos opciones al enviar la foto a la API de Google Cloud Visión. De esta manera, cuando se envié la foto, se comprueban los resultados mediante la función puntos de referencia (LandsMarks) y detección web (Web Detection), y si ambos resultados coinciden, querrá decir que es un posible cuadro, en caso contrario, detectamos que el usuario no ha hecho una foto al cuadro y se lo hacemos saber como hemos visto anteriormente.