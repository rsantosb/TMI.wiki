# BUSHO #

## Grupo 6 ##
### PARTICIPANTES: ###
* Carlos Gavidia Ortiz
* Iván Monterrubio Cerezo
* Rocío Santos Buitrago
* Paloma Gutiérrez Merino

## Motivación del proyecto ##


La búsqueda del arte ha existido desde el principio de los tiempos. Los primeros hombres que poblaron la Tierra ya tenían entre sus actividades la elaboración de material artístico en forma de pintura y escultura, y aunque su intención no era la misma que la de los artistas que les sucedieron en épocas posteriores, ha servido de estudio y motivación para cualquier aficionado al arte.

Esta necesidad de crear arte ha crecido de manera exponencial hasta nuestros días. Actualmente, el arte es una manera de expresarnos, de comunicarnos, una manera de disfrutar del talento de los demás, y en algunos casos, una forma de vida.

De igual manera, el ser humano incorpora innatamente la necesidad del conocimiento, la curiosidad va dentro de nosotros, necesitamos saber qué es lo que ocurre a nuestro alrededor.
Es por esto que cuando contemplamos algo que se encuentra fuera de nuestro alcance, algo que admiramos, necesitamos saber más sobre ello, y en el caso de la pintura, no es diferente.
Ante una obra de arte nos preguntamos cuál es su nombre, quién la ha elaborado, qué significa y si hay más como ella.

BUSHO responde a esta necesidad, la necesidad de obtener información sobre los cuadros de nuestros mejores artistas, la obtención del conocimiento sobre uno de nuestros mayores tesoros, el arte.


## Descripción del proyecto ##
#### ¿Qué queremos hacer? ####

Este proyecto plantea la idea de que aprender cultura en nuestros museos sea más fácil y divertido de mano de las tecnologías multimedia. Tenemos como propósito acercar información de diferentes obras maestras expuestas en los museos a toda la población mediante una sencilla aplicación móvil.

### 1. Funcionalidades ###

**- Reconocimiento de cuadros:**

Esta será la funcionalidad principal de la aplicación. Empleando la cámara del dispositivo y "escanenado" el cuadro, la aplicación será capaz de mostrarnos información relevante sobre él como el título, el autor, la época, la técnica empleada y alguna anécdota del cuadro.

**- Mostrado de información con RA:**

Queremos hacer mucho más novedosa la lectura de la información proporcionada por la funcionalidad principal, de manera que podamos ver todo en la pantalla de nuestro dispositivo en el propio cuadro o en sus alrededores. Lo haremos mediante realidad aumentada. 

**- Personalización y diversión con los cuadros:**

Para hacer más divertido y "postureable" el descubrimiento y aprendizaje del arte. Queremos añadir mediante realidad aumentada filtros que podremos usar sobre los diferentes cuadros para por ejemplo vestir a la maja desnuda o maquillar a la Mona Lisa.



### 2. Tecnologías empleadas ##

**- Android Studio:**

Para la implementación se hará uso del que es el IDE más usado para el desarrollo de aplicaciones Android, Android Studio. 

- _Java_: Para programar utilizaremos el lenguaje Java por ser un lenguaje orientado a objetos y por ser uno de los lenguajes más utilizados para el desarrollo de aplicaciones nativas en Android, empleamos dicho lenguaje al ser el lenguaje recomendado para programar en este sistema operativo.
- _XML_: Emplearemos XML, un lenguaje basado en etiquetas, que nos ofrecerá muchas opciones para diseñar la interfaz gráfica de la aplicación, sin olvidar el uso de **Material Design** para la interfaz de usuario.

**- Google Cloud Vision:**

Para la implementación del reconocimiento de imágenes usaremos la API de Google llamada Google Cloud Vision. Esto es debido a la potencia en cuanto a la clasificación de imágenes en las diferentes categorías que posee.


**- Lends Studio Snapchat:**

Para el desarrollo de los diferentes filtros que pueda utilizar el usuario se hará uso de la API Lends Studio Snapchat, debido a la multitud de filtros disponibles y la flexibilidad para usarlos.

**- Google ARCore:**

Para mostrar la información mediante Realidad Aumentada, emplearemos la API de Google ARCore, por la compatibilidad con Android Studio y el soporte que nos presentan.

## Planificación ##

### 1. Tareas por hitos ###

#### Primer hito ####
- Creación del documento de concepto
- Creación de la presentación de la propuesta del proyecto

#### Segundo hito #### 

- Creación del esqueleto del  proyecto en Android
    * Pantalla principal 
    * Pantalla cámara
    * Información del cuadro
    * Pantalla para filtros

- Investigación de la API de Google Cloud Vision
    * Cómo enviar información
    * Cómo recibir información

- Integración de la API en la aplicación
    * Conseguir identificar el cuadro (reconocerlo y enviarlo)
    * Mostrar información por pantalla 

- Investigación de la API de ARCore
    * Cómo mostrar la info que queremos mediante RA
    * Prueba mínima de mostrar la info RA

#### Tercer hito #### 

- Intergración de la API ARCore en la aplicación
    * Mostrar la info recibida por API Cloud Vision mediante API ARcore

- Investigación de la API Lens Snapchat
    * Cómo mostrar los filtros una vez reconocido el cuadro

- Integración de la API Lens Snapchat
    * Conseguir mostrar el filtro a las imágenes

### 2. Análisis básico de riesgos ###

Hemos podido distinguir una serie de riesgos mediante un análisis de su gravedad:

#### **HIGH:** ####

  *** Falta de experiencia - personal: **

A pesar de que tres de los componentes del grupo tienen conocimiento de desarrollo de aplicaciones, consideramos un riesgo grave que Rocío no sepa. 

Por ello, se dedicará a tareas de documentación y diseño. Aunque estará presente y formará parte del desarrollo.

  * **Abandono de un miembro:**

Alguien de la plantilla abandona el proyecto antes de su finalización.

En este caso vemos dos posibilidades, por un lado, podría incluirse a un nuevo miembro que sustituya la pérdida. Aunque esto puede incluir nuevos riesgos como la falta de comunicación y conocimiento, reduciendo la eficiencia de los miembros existentes. 
Por otro lado, se podría asumir el reparto de las tareas de éste entre los miembros.

 
#### **MEDIUM:** ####

  * **Requisitos incompletos/nuevos:**

Consideramos un riesgo medio si al definir los requisitos y las funcionalidades hemos omitido alguno, o tendremos que eliminar alguno de ello, por cuestión de tiempo.

Para afrontarlo, se ajustará el nuevo contenido para las semanas de contingencias con el fin de no retrasar otras partes del proyecto.
  * **Modificación del alcance del proyecto:**

Este riesgo ocurrirá en caso de no poder cumplir con el desarrollo completo de todas las funcionalidades del proyecto establecido al comienzo del mismo.
Para ello acotaremos las funcionalidades para ajustarnos a las entregas de los hitos establecidos. 


   * **Lanzamiento de un producto similar:**

Podemos considerar un riesgo medio al lanzamiento en el mercado de un producto similar al nuestro.

Destinamos parte del presupuesto a campañas de marketing y publicidad para ser conocidos mundialmente.

   * **Poca documentación de una API:**

Para poder realizar el proyecto tendremos que contar con diversas API's, las cuáles se espera que haya buena documentación, ejemplos y/o tutoriales para entender como implementarla en nuestro proyecto.
Este riego podría incrementar en base a la dificultad de la documentación que encontremos sobre dichas API's

#### **LOW:** ####

   * **Incertidumbre técnica y tecnologías desconocidas: **

Es la primera vez que el equipo se enfrenta al desarrollo de un proyecto con estas herramientas. 
Se necesitará mayor conocimiento sobre el área que se va a tratar y cómo realizar el proyecto de forma óptima.
Este riesgo sobretodo incidiría en no entender el funcionamiento de una API de las que utilizamos o en no saber integrarla/s en nuestro proyecto.

   * **Planificación:**

Las tareas han sido organizadas de la manera más realista posible, pero el desconocimiento de las herramientas puede suponer problemas.

Para ello, se cumplirá estrictamente el calendario acordado y se harán revisiones exhaustivas del producto en cada fase, para garantizar el cumplimiento de los tiempos.

## Referencias ##

#### Tecnologías ####
* [1] "API Google Cloud Vision" [Online]. Available:(https://cloud.google.com/vision/?hl=es) 
* [2] "API Lens Studio Snapchat" [Online]. Available:(https://lensstudio.snapchat.com/lenses/) 
* [3] "API Google Realidad Aumentada" [Online]. Available:(https://developers.google.com/ar/reference/) 
* [4] "Guia de uso Android Studio" [Online]. Available:(https://developer.android.com/studio/intro) 


#### Motivación - Aplicaciones similares ####

* **Shazam:**
La aplicación móvil que averigua qué canción estás oyendo en este mismo momento.
En cuestión de segundos nos dice el nombre de la canción y el autor.

* **Smartify:**
Escanee con su teléfono una obra de arte. La aplicación va a reconocer la imagen y usted será capaz de averiguar más sobre él inmediatamente en su teléfono.



