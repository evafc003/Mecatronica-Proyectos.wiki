¡BIENVENIDOS A LA WIKI DE MI PROYECTO DE MECATRÓNICA!

En esta wiki es dónde se realizará el estudio completo del proyecto, comenzando desde lo mas simple (cómo los bocetos y de dónde he sacado la idea) hasta lo más complejo (el proyecto completado)

# 1. Inspiración e idea del proyecto
## Inspiración
Cómo este proyecto es en grupo, pero yo tomé la decisión de hacerlo en solitario, buscaba un proyecto **sencillo y divertido** para que mi robot educativo mostrara el concepto de **"menos es más"**.

Pensando en qué me podría basar, recordé [este vídeo de youtube](https://youtu.be/wlslwdB9Z4g?feature=shared). Lo que me llevó a tomar la siguiente decisión.

## Mi proyecto: Cascarrabias-9000
Debido a que este robot me pareció justo lo que quería, pero a su vez demasiado simple, decidí que mi proyecto sería ampliar este robot tan gracioso, a mi propio estilo.

Para ello, lo primero que hice fue pensar en qué componentes iba a utilizar, y, al final, decidí utilizar lo siguiente:

* **Microprocesador Arduino:** Éste iba a ser el cerebro de mi robot, debido a que lo he manejado antes y no me toca aprender nada nuevo

<p align="center">
<img src= "https://github.com/user-attachments/assets/d225bc50-ad5b-4b21-bbbc-b83a73946b1b">
</p>

* **2 Servomotores:** Para lograr el movimiento del robot:

<p align="center">
<img src= "https://github.com/user-attachments/assets/054194ff-416b-44ae-aeb0-8b00e7e4221e">
</p>

Uno tendría conectado el brazo, que sólo debe dar una vuelta, demostramos el funcionamiento con este sencillo video de inkscape:

![mecanismo_brazo](https://github.com/user-attachments/assets/88ca2c73-9302-487d-82d8-be2f43970537)

Y el otro, es simplemente para abrir la caja y lleva el siguiente mecanismo:

![pinion_and_crack](https://github.com/user-attachments/assets/d5cb0554-1c1a-47b6-bf3b-b11a3a4246b2)


* **1 Sensor DHT11 de Humedad:** Éste sería para la funcionalidad nueva que quería añadir, esto es, que dejase la pata en el botón hasta que lo soples (el año pasado comprobé que si soplas este sensor sus mediciones varían)

<p align="center">
<img src= "https://github.com/user-attachments/assets/281fa0b4-9773-410a-a7b3-de6731caf929">
</p>

* **1 Sensor de Ultrasonidos:** Este sensor sería también para una funcionalidad añadida mía, esta es, que Cascarrabias tenga miedo al contacto humano y, si te acercas demasiado, éste se esconderá.

<p align="center">
<img src= "https://github.com/user-attachments/assets/ad0c70c9-0aab-4656-89cf-a984017fbf30">
</p>

* **1 LED y 1 SWITCH:** Para replicar la función de que, pulsando el botón, despiertas a Cascarrabias porque le enciendes la luz

<p align="center">
<img src= "https://github.com/user-attachments/assets/ca7f646c-17fc-4134-aba6-d7617c558ad7">
</p>

<p align="center">
<img src= "https://github.com/user-attachments/assets/b77dd1cd-b241-46e1-927a-ea8d63eae503">
</p>

Una vez pensado esto, el siguiente paso era ver cómo sería el circuito eléctrico de este proyecto, cosa que hice con thinkercad (NOTA: thinkercad no tenía sensor dht11, así que lo sustituí con el sensor negro de temperatura de la esquina inferior inzquierda) y, tampoco tenía switch, así que lo sustituí por lo que tiene un cable negro y otro amarillo:

<p align="center">
<img src= "https://github.com/user-attachments/assets/6d941478-1700-48e2-a434-dbcd26b80066">
</p>

# 2. Diseño
Para esta parte del desarrollo, lo que había que hacer era ajustar el diagrama eléctrico anterior al diseño de nuestro cascarrabias, para ello, era necesario hacer bocetos y tener claros los materiales que íbamos a necesitar.

Para los materiales, tenía claro que iba a imprimir mis diseños en 3D (que dejaré en el repositorio para que se puedan descargar) y comprar unas visagras, ya que tenía acceso a una impresora, y era lo más sencillo.

En cuanto a los bocetos, los hice primero montando el cableado de forma sencilla para ver la longitud de los cables y poder ver las medidas de todo. Después con Inkscape dibujé el cómo podría ser y por último, con Freecad, diseñé las piezas que necesitaría para traer a Cascarrabias-9000 del mundo de las ideas a la realidad. Dejo por aquí dichos bocetos:

### Montaje real para ver las medidas
Para este montaje, no utilicé todas las piezas explicadas anteriormente, ya que era sólo para orientarme a la hora de escoger el tamaño de la caja y que me entrase todo bien, así que lo consideraremos montaje versión 1:

<p align="center">
<img src= "https://github.com/user-attachments/assets/8ced0aed-f0b7-4b56-afd1-402f0036989a">
</p>

### Diseño en FreeCad de la Caja
Después del montaje versión 1, pude hacer un boceto de lo que sería la caja en FreeCad, con tapa y todo, ya que, esta se sijetaría a la base mediante unas visagras que se pueden adquirir en cualquier ferretería:

Así es cómo quedó, la caja tiene un agujero ara poder conectar el arduino al ordenador sin necesidad de sacarlo:

[video_caja.webm](https://github.com/user-attachments/assets/d3494006-34bc-4d2e-88e8-4fcd720c3a5c)

### Diseño en FreeCad de Cascarrabias
Para diseñar a cascarrabias, sólo necesitaba hacerle la cara conectada al mecanismo pinion and crank para un motor y el brazo para el otro motor

# 3. Montaje completo
# 4. Programación del comportamiento