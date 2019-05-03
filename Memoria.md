# BUSHO

## GRUPO 06

### Autores:

* Carlos Gavidia Ortiz
* Iván Monterrubio Cerezo
* Rocío Santos Buitrago
* Paloma Gutiérrez Merino

### Introducción:

Busho es una aplicación para móvil Android, nativa, su misión es poder reconocer y dar información de un cuadro al usuario que la use. Para ello una vez abierta la aplicación, se apuntará al cuadro en cuestión con la cámara del móvil, y automáticamente reconocerá que cuadro es, dando información sobre el cuadro, el pintor... Su ámbito de aplicación idóneo son los museos, pero se puede usar en cualquier otro lugar que haya un cuadro al que poder apuntar con la cámara del móvil. También se podrá seleccionar una foto de la galería del móvil para su reconocimiento.
Pero esta aplicación no solo reconocerá el cuadro, también sacará la información de este mediante Realidad Virtual, dando una experiencia superior que solo mostrándolo en el móvil. Por último también habrá una función de juego en la aplicación, ya que se podrá poner filtros (similar a Snatchap), al cuadro que se esté apuntando, haciendo así una aplicación educativa, a la par que divertida. 

### ¿Cómo instalar la aplicación?:

Para poder instalar nuestra aplicación es necesario instalar el framework de diseño de aplicaciones Android, **Android Studio**, una vez instalado habrá que abrir el proyecto que se puede descargar desde el GitHub, y conectar el móvil al ordenador con un cable USB, a continuación ejecutar el proyecto en el móvil. Con esto se podrá probar el reconocedor de cuadros.
Para probar la Realidad Aumentada y los filtros, también se podrá probar desde el móvil pero es fundamental que dicho móvil tenga una API mayor a 26 y sea Android 6.0 o superior. Si no será necesario crear un emulador en Android Studio y probar esos casos de uso en dicho emulador. Pero para ello es necesario que ese emulador tenga una API mayor que 26.

### Misión principal del proyecto:

Nuestra misión principal cuando comenzamos a desarrollar el proyecto, fue crear una aplicación Android que facilitara al usuario el reconocimiento de cuadros mediante la cámara del móvil. Como añadido también quisimos que la información que saliese del cuadro, se viera reflejada mediante Realidad Virtual. Y además añadir la opción de se pudieran poner filtros a los cuadros, algo similar a lo que hace la aplicación Snatchap. 

Las implementaciones que quisimos realizar se basan en estas 3 funciones básicas:
* Reconocedor de imágenes utilizando la API Google Cloud Visión, para ellos una vez se haga la foto, se comunica con dicha API para poder realizar la similitud en la base de datos de Google con la imagen que más parecido tenga, luego devolverñá la información en concreto.
* Mostrar la información del cuadro mediante la API de de Google ARCore.
* Realizar la función de flitros mediante la API Snatchap Developers

Al desarrollar una aplicación Android se facilita la interacción del usuario con la aplicación debido a que nuestra propia app sugiere al usuario las funcionalidades que puede hacer, mediante botones intuitivos.
Más adelante se desarrollará las funcionalidades en profundidad.




