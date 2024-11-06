¡BIENVENIDOS A LA WIKI DE MI PROYECTO DE MECATRÓNICA!

En esta wiki es dónde se realizará el estudio completo del proyecto, comenzando desde lo mas simple (cómo los bocetos y de dónde he sacado la idea) hasta lo más complejo (el proyecto completado).

Todas las piezas que se usarán para este proyecto se pueden [descargar aquí](https://github.com/evafc003/Mecatronica-Proyectos/tree/main/Dise%C3%B1os_definitivos_imprimibles) para imprimirlas en 3D.

# 1. Inspiración e idea del proyecto
## Inspiración
Cómo este proyecto es en grupo, pero yo tomé la decisión de hacerlo en solitario, buscaba un proyecto **sencillo y divertido** para que mi robot educativo mostrara el concepto de **"menos es más"**.

Pensando en qué me podría basar, recordé [este vídeo de youtube](https://youtu.be/wlslwdB9Z4g?feature=shared). Lo que me llevó a tomar la siguiente decisión.

## Mi proyecto: Cascarrabias-9000
Debido a que este robot me pareció justo lo que quería, pero a su vez demasiado simple, decidí que mi proyecto sería ampliar este robot tan gracioso, a mi propio estilo.

Para ello, lo primero que hice fue pensar en qué componentes iba a utilizar, y, al final, decidí utilizar lo siguiente:

* **Microprocesador Arduino:** Éste iba a ser el cerebro de mi robot, debido a que lo he manejado antes y no me toca aprender nada nuevo

<p align="center">
<img src= "https://github.com/user-attachments/assets/d225bc50-ad5b-4b21-bbbc-b83a73946b1b" width="500">
</p>

* **2 Servomotores:** Para lograr el movimiento del robot:

<p align="center">
<img src= "https://github.com/user-attachments/assets/054194ff-416b-44ae-aeb0-8b00e7e4221e" width="500">
</p>

Uno tendría conectado el brazo, que sólo debe dar una vuelta, demostramos el funcionamiento con este sencillo video de inkscape:

<p align="center">
<img src= "https://github.com/evafc003/Mecatronica-Proyectos/blob/main/Multimedia/V%C3%ADdeos/mecanismo_brazo.gif" width="500">
</p>

Y el otro, es simplemente para abrir la caja y lleva el siguiente mecanismo:

<p align="center">
<img src= "https://github.com/evafc003/Mecatronica-Proyectos/blob/main/Multimedia/V%C3%ADdeos/pinion_and_crack.gif" width="500">
</p>


* **1 Sensor DHT11 de Humedad:** Éste sería para la funcionalidad nueva que quería añadir, esto es, que dejase la pata en el botón hasta que lo soples (el año pasado comprobé que si soplas este sensor sus mediciones varían)

<p align="center">
<img src= "https://github.com/user-attachments/assets/281fa0b4-9773-410a-a7b3-de6731caf929" width="500">
</p>

* **1 Sensor de Ultrasonidos:** Este sensor sería también para una funcionalidad añadida mía, esta es, que Cascarrabias tenga miedo al contacto humano y, si te acercas demasiado, éste se esconderá.

<p align="center">
<img src= "https://github.com/user-attachments/assets/ad0c70c9-0aab-4656-89cf-a984017fbf30" width="500">
</p>

* **1 LED y 1 SWITCH:** Para replicar la función de que, pulsando el botón, despiertas a Cascarrabias porque le enciendes la luz

<p align="center">
<img src= "https://github.com/user-attachments/assets/ca7f646c-17fc-4134-aba6-d7617c558ad7" width="500">
</p>

<p align="center">
<img src= "https://github.com/user-attachments/assets/b77dd1cd-b241-46e1-927a-ea8d63eae503" width="500">
</p>

Una vez pensado esto, el siguiente paso era ver cómo sería el circuito eléctrico de este proyecto, cosa que hice con thinkercad (NOTA: thinkercad no tenía sensor dht11, así que lo sustituí con el sensor negro de temperatura de la esquina inferior inzquierda) y, tampoco tenía switch, así que lo sustituí por lo que tiene un cable negro y otro amarillo:

<p align="center">
<img src= "https://github.com/user-attachments/assets/6d941478-1700-48e2-a434-dbcd26b80066">
</p>

# 2. Diseño
Para esta parte del desarrollo, lo que había que hacer era ajustar el diagrama eléctrico anterior al diseño de nuestro cascarrabias, para ello, era necesario hacer bocetos y tener claros los materiales que íbamos a necesitar.

Para los materiales, tenía claro que iba a imprimir mis diseños en 3D (que dejaré en el repositorio para que se puedan descargar) ya que tenía acceso a una impresora, y era lo más sencillo.

En cuanto a los bocetos, los hice primero montando el cableado de forma sencilla para ver la longitud de los cables y poder ver las medidas de todo. Después con Inkscape dibujé el cómo podría ser y por último, con Freecad, diseñé las piezas que necesitaría para traer a Cascarrabias-9000 del mundo de las ideas a la realidad. Dejo por aquí dichos bocetos:

### Montaje real para ver las medidas
Para este montaje, no utilicé todas las piezas explicadas anteriormente, ya que era sólo para orientarme a la hora de escoger el tamaño de la caja y que me entrase todo bien, así que lo consideraremos montaje versión 1:

<p align="center">
<img src= "https://github.com/evafc003/Mecatronica-Proyectos/blob/main/Multimedia/Fotos/Montaje_V1.jpeg">
</p>

### Diseño en FreeCad de la Caja
Después del montaje versión 1, pude hacer un boceto de lo que sería la caja en FreeCad, con tapa y todo, aunque, aún sin mecanismo de apertura.

Así es cómo quedó el primer boceto, la caja tiene un agujero para poder conectar el arduino al ordenador sin necesidad de sacarlo:

[video_caja.webm](https://github.com/user-attachments/assets/d3494006-34bc-4d2e-88e8-4fcd720c3a5c)

Para hacer el mecanismo de apertura, me fijé en este mecanismo que tiene la siguiente caseta de hámster:

<p align="center">
<img src= "https://github.com/user-attachments/assets/ca064926-6f62-40fe-9488-5d3570fb8f93" width="500">
</p>

<p align="center">
<img src= "https://github.com/user-attachments/assets/267b6c2c-5c3c-4f7d-97a3-48f2a15792a0" width="500">
</p>

Y, con esta guía, pude hacer el mecanismo de paertura de mi caja y por fin terminar su diseño, dejo por aquí los planos de la caja y su tapa, los diseños definitivos se encuentran [aquí para descargarlos](https://github.com/evafc003/Mecatronica-Proyectos/tree/main/Dise%C3%B1os_definitivos_imprimibles/Caja):

#### Caja

<p align="center">
<img src= "https://github.com/evafc003/Mecatronica-Proyectos/blob/main/Planos/Planos_caja.jpeg">
</p>

#### Tapa

<p align="center">
<img src= "https://github.com/evafc003/Mecatronica-Proyectos/blob/main/Planos/Planos_tapa.jpeg">
</p>

Lamentablemente, las piezas no encajaron bien cuando se imprimieron, y, las visagras de la caja se rompieron, por lo que, a la hora del montaje, en lugar de usar la idea del modelo, utilicé unas visagras que compré para este propósito.

Una vez montada la caja, quedó así:

<p align="center">
<img src= "">
</p>

El modelo arreglado de la caja, para que funcione bien, lo adjunto a continuación (si vas a replicar el proyecto, descarga este en lugar del anterior)

#### Tapa Arreglada
#### Caja Arreglada

### Diseño en FreeCad de Cascarrabias
Para diseñar a cascarrabias, sólo necesitaba hacerle la cara conectada al mecanismo pinion and crank para un motor y el brazo para el otro motor.

El mecanismo, lo encontré en [este enlace](https://www.thingiverse.com/thing:3878385), por lo que lo puse a imprimir y ya está.

Pero, para cascarrabias, había pensado basarme en esta imagen que encontré por internet:

<p align="center">
<img src= "https://github.com/user-attachments/assets/1d3d5871-a8eb-4ccf-959d-7f4b84a80bc0">
</p>

Para diseñar nuestro cascarrabias, empecé por los bocetos.

Para ello que hice fue abrir esta imagen en inkscape, y, con una tableta gráfica, la calqué de la forma que habíamos visto en clase:

<p align="center">
<img src= "https://github.com/evafc003/Mecatronica-Proyectos/blob/main/Diagramas_y_Bocetos/Boceto_cascarrabias/cascarrabias.svg">
</p>

Después, llevé el dibujo a FreeCad, y lo extruí y añadí un rectángulo para hacer una especie de "moneda cascarrabias", aunque, los bordes que marcan la diferencia de colores no salienron, pero da igual porque se pueden pintar, o dejarlo en blanco para que cascarrabias parezca más un fantasma o criatura extraña:

[cascarrabias_v1.webm](https://github.com/user-attachments/assets/fdeec026-37fd-418a-866e-73079f9f104e)

Después, para hacer el diseño imprimible, pasé el stl generado por freecad a Blander para recortar los trozos los sobrantes, para así tener a cascarrabias terminado:


Para imprimir este modelo, puedes visitar este [enlace para descargarlo](https://github.com/evafc003/Mecatronica-Proyectos/tree/main/Dise%C3%B1os_definitivos_imprimibles/Caja):

# 3. Montaje completo

Una vez impresas todas las piezas, podemos pasar a lo divertido del proyecto. ¡El montaje!

Para que quede un explicación clara y más entretenida de seguir, aquí dejo un vídeo del montaje a modo de tutorial:

# 4. Programación del comportamiento
Una vez que cascarrabias está montado, ha llegado la hora de hacerle ser cascarrabias programando su comportamiento.

Para ello, los componentes electrónicos que se mencionan al principio de esta wiki serán los protagonistas.