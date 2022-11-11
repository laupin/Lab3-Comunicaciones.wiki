### **LAB 3 COMUNICACIONES**
Comunicación IOT y Servicios

Grupo

Edgar Delgadillo, Laura Pineda, Juan Vargas, Sebastián Pérez.

******************************************************************************************
Resumen: Para este informe, Se desea diseñar un sistema que sea posible monitorear el cuidado de un cultivo, para esto se busca poder regular el abasto de agua que se le da a un cultivo por  medio de la utilización de un potenciómetro,  con el cual se graduara la rapidez de salida  del caudal de agua, este potenciómetro va a estar conectado a un protocolo RS485 el cual  nos ayudará a transmitir los datos del costo  del potenciómetro para conocer la rapidez de caudal de la bomba por medio de una LCD. Por otro lado con la utilización de un sensor de humedad y temperatura vamos a monitorear estas cambiantes del sensor en el 
sistema, para que al instante de que la temperatura se encuentre bastante alta se active la bomba de agua para regar la planta y una vez que la humedad se encuentre bastante baja, además se active esta misma bomba de agua, se van a recopilar dichos datos por medio de el lector tarjeta MicroSD bus SPI el cual nos ayudará a además de tener dichos datos presentes para el control , lograr tener una bitácora o informe de dichos datos de temperatura y humedad por medio de alguna interfaz de visualización.

Palabras clave - Arduino, Comunicación, Bluetooth, internet de las cosas, ubidots , transmisión de datos, Portátil y procesamiento de información.

**********************************************************
Objetivo General:
-Conocer el funcionamiento y aplicaciones del internet de las cosas (IOT).
***********************************************************
INTRODUCCION:
> > Se presentan en diversos protocolos de comunicación por ejemplo, existen muchos protocolos al establecer una conexión a internet y según el tipo que se necesita establecer, dichos protocolos van a variar. Además, la comunicación a internet no es el único tipo de comunicación cuando hablamos de transmisión de datos e intercambio de mensajes en redes. En todos los casos, los protocolos de red definen las características de la conexión. A diario usamos los diferentes tipos de protocolos de comunicación para la transmisión de datos, desde enviar un correo hasta escuchar música online.

> > El uso de la tecnología en la agricultura es inminente de acuerdo con los expresado por [1], la incorporación de la tecnología cada vez cobra mayor relevancia, por lo tanto, es pertinente el uso de este conjunto de técnicas, como lo expresa [2], donde recomienda el uso de métodos exactos y eficientes de monitoreo y medición de las variaciones que pueden darse en cada una de las propiedades del suelo de un cultivo por medio de sensores.

En esta practica se describe un kit tecnológico de bajo costo con dispositivos disponibles en el mercado Colombiano, analiza el uso de sensores comerciales para la toma de datos, y la presentación de información en una pantalla LCD genérica y el desarrollo de software para la interpretación de datos.
***

MARCO TEORICO:
Para lograr entender el objetivo de esta practica debemos definir algunos conceptos antes de seguir con el cumplimiento de cada requisito propuesto por la guía:
Un servidor, es un ordenador muy potente que sirve para almacenar datos de trabajo. Existen diferentes tipos como Web, FTP, DNS Proxy o virtual. Cada uno de ellos necesita un software o aplicaciones para poder funcionar. Debido al avance de la tecnología en la actualidad todos tienen similitudes, componentes de hardware pero también diferencias según sus usos. Así que como hay muchos, vamos a ver cada uno de ellos:
Tipos de servidores:
> > - Servidor web: Los servidores web (también conocidos como servidores HTTP) son un tipo de servidores utilizados para la distribución (entrega) de contenido web en redes internas o en Internet. Si se habla exactamente se refiere a dos cosas principales =>
Al software del servidor (es decir, al programa en sí) y al equipo en el que el software del servidor web se está ejecutando. Cuando se trata de este último, se habla del host (un host puede alojar múltiples soluciones de software para servidores web). A continuación, nos referiremos explícitamente a alguno de estos significados, ya sea al software de servidor web/software servidor HTTP (o programa) o al host.
![image](https://user-images.githubusercontent.com/111610135/194596638-a8a399e0-9fdb-4f51-85be-c6564ed5e897.png)
Figura 1.
****
COMO FUNCIONA: Principalmente, el software de un servidor HTTP es el encargado de proporcionar los datos para la visualización del contenido web. Para ello, el programa se comunica con un cliente web (por lo general, un navegador o un crawler de los motores de búsqueda).
Para abrir una página web, el usuario solo tiene que escribir el URL correspondiente en la barra de direcciones de su navegador web. El navegador envía una solicitud al servidor web, quien responde, por ejemplo, entregando una página HTML. Él protocolo utilizado para la transmisión es HTTP (o su variante cifrada HTTPS), que se basa, a su vez, en los protocolos de red IP y TCP (y muy rara vez en [UDP]. Un servidor web puede entregar los contenidos simultáneamente a varios ordenadores o navegadores web. La cantidad de solicitudes y la velocidad con la que pueden ser procesadas depende, entre otras cosas, del hardware y la carga (número de solicitudes) del host.

CARACTERISITICAS: Generalmente hace la Transferencia de contenido web, muchos programas de servidor web ofrecen características adicionales:
 
![image](https://user-images.githubusercontent.com/111610135/194596364-45be5098-5955-49cd-b32b-7384e8602200.png)
Figura 2.

Ejemplos de Servidores: Apache HTTP, Internet Information Services, Sun Java System Web Server. Microsoft llS.
![image](https://user-images.githubusercontent.com/111610135/194598029-2ac0e8c4-4b99-41ba-a1d5-b33d98e52bb8.png)
Figura 3.

**********
> > ## IOT:
El Internet de las cosas (IoT) es el proceso que permite conectar elementos físicos cotidianos al Internet: desde objetos domésticos comunes, como las bombillas de luz, hasta recursos para la atención de la salud, como los dispositivos médicos; también abarca prendas y accesorios personales inteligentes e incluso los sistemas de las ciudades inteligentes.
![image](https://user-images.githubusercontent.com/111610135/194643584-d63749bf-b282-4e15-9a86-20bb81289a5a.png)
Figura 4.

La Internet de las cosas (IoT) describe la red de objetos físicos ("cosas") que llevan incorporados sensores, software y otras tecnologías con el fin de conectarse e intercambiar datos con otros dispositivos y sistemas a través de Internet. Estos dispositivos van desde objetos domésticos comunes hasta herramientas industriales sofisticadas.
****************
COMO FUNCIONA: 
Si bien la idea de IoT existe desde hace mucho tiempo, una colección de avances recientes en una serie de tecnologías diferentes la ha hecho práctica.

Los dispositivos necesitan combinar tres factores fundamentales para funcionar como IoT. El primer factor es el dispositivo o equipo en sí mismo, como puede ser un electrodoméstico, un reloj o una televisión. Estos dispositivos deben disponer de la tecnología necesaria para poder realizar funciones de formas inteligente como sensores, antenas, etc.

La conectividad es otro aspecto fundamental de IoT, haciendo uso de tecnologías como Wi-Fi, Bluetooth o datos móviles (3G, 4G y la nueva tecnología que viene, 5G). Cada dispositivo dispondrá de su propia IP específica, mediante la cual puede recibir instrucciones y enviar y recibir datos.

Es necesario disponer de un sistema de control eficiente para capturar la información y gestionar la comunicación con y entre los distintos dispositivos.

El verdadero IoT es donde se despliegan diferentes aplicaciones por razones específicas, y los datos recogidos de las máquinas y objetos que se están supervisando se ponen a disposición de aplicaciones de terceros. De ahí que sea universal su funcionamiento en muchos equipos.

La expectativa es que el IoT proporcionará más valor que lo que se puede derivar de islas de información. Para que trabaje en centros de datos, las plataformas de los proveedores competidores deben ser capaces de comunicarse entre sí. Esto requiere que la interfaz de programación de aplicaciones estándar de todos los vendedores y equipos se puedan conectar, tanto para los sistemas como para varios dispositivos.

Un ejemplo de ello es el protocolo Message Queuing Telemetry Transport (MQTT) de IBM, el cual es un estándar abierto que ayudaría a varios proveedores a participar en esta industria del Internet de las Cosas.
******************
CARACTERISTICAS: 
* Conectividad: Los dispositivos deben conectarse a la red para poder interrelacionarse con los usuarios y otros dispositivos o sistemas. Para ellos utilizan principalmente conexiones Wi-Fi (aunque también es posible que utilicen otros tipos de acceso como Ethernet o Bluetooth).
* Sensibilidad: A través de los sensores los dispositivos pueden detectar movimiento, temperaturas y otros parámetros.
-Interacción: IoT utiliza una interfaz y sistemas de comunicación que permiten establecer la relación necesaria entre las personas, los dispositivos y el mundo físico.
* Seguridad: Los equipos o dispositivos están conectados a la red transmitiendo y recibiendo datos, por lo que deben de disponer de medios de seguridad que protejan y garanticen la integridad y privacidad de los mismos.
*******
> > ### MQT:
MQTT se ejecuta sobre TCP/IP utilizando una topología PUSH/SUBSCRIBE. En la arquitectura MQTT, hay dos tipos de sistemas: clientes y corredores. Un intermediario es el servidor con el que se comunican los clientes. El corredor recibe comunicaciones de los clientes y las envía a otros clientes. Los clientes no se comunican directamente entre sí, sino que se conectan con el corredor. Cada cliente puede ser un editor, un suscriptor o ambos.
MQTT es un protocolo basado en eventos. No hay transmisión de datos periódica o continua. Esto mantiene la transmisión al mínimo. Un cliente solo publica cuando hay información para enviar, y un corredor solo envía información a los suscriptores cuando llegan nuevos datos.
![image](https://user-images.githubusercontent.com/111610135/194650694-8ea92a7f-2e5e-4180-a8a9-b21239d0b085.png)
Figura 5.

**************
# DESARROLLO DE LA PRACTICA
## MATERIALES:
- Bomba de agua
- Arduino
- MQTT
- Lector MicroSD (SPI)
- LCD
- Potenciómetro
- DHT11 sensor de humedad y temperatura
- Sensor Sharp
- Jumpers
- Resistencias
- Ubidots
- Modulo ESP8266
- Potenciómetro
****************
Esquema: 
![image](https://user-images.githubusercontent.com/111610135/194728116-9388e0ac-7e77-4c01-8f4e-203ba4e520cb.png)

Figura 6.

## DESCRIPCION:

Para el desarrollo de la practica se inicia añadiendo las librerías para Arduino del modulo ESP32, teniendo esto se programa en Arduino para la comunicación y transferencia de datos con Ubidots, ya que se describe el token y pin de variables de la plataforma, logrando el intercambio de los datos propuestos por cada sensor: en el caso de del Sharp la identificación de movimiento en el huerto, se puede determinar como amenaza del cultivo y en el caso del Higrómetro reconoce la humedad de la tierra. Se configura un botón en Ubidots, al oprimirlo se enviara una alerta o notificación al correo. Esta alarma se configura mediante NodeRed por medio de bloques donde se programa que reciba una señal de entrada, en este caso el botón y reenvié el aviso al correo. 
* Implementación del Circuito

![image](https://user-images.githubusercontent.com/111610135/201230249-d93b70c6-cc13-46c1-8ff1-42aeaf944086.png)

Figura 7.

Como se puede observar en la Fig [7] se implemento el sensor de humedad para el intercambio de datos al Ubidots en el cual se logra reflejar el comportamiento del sensor de humedad, como el del Sharp identificando una distancia, para el sensor de temperatura se dejo un potenciómetro ya que en el momento no nos había llegado. 
* Variables de Ubidots = Comportamiento de los sensores.
![image](https://user-images.githubusercontent.com/111610135/197270525-f76be5cb-9eb4-4ad1-8def-c498c99ffc37.png)

Figura 8.

El comportamiento reflejado es del sensor Sharp el cual se interactuó variando la distancia, de allí se programo en Ubidots que cada vez que la distancia fuera mayor a 2000 enviara una notificación al correo, informando que habría posibilidades de que haya presencia de un animal frente al fruto del cultivo. 


Por ultimo, se deja el código usado en el panel de Code el cual se logró transferir y controlar el envió de datos de informacion. 
## CONLCUSIONES:

* Se logra determinar la interferencia de datos con el módulo de wifi mediante Ubidots se alcanza a reflejar los datos como la distancia,  con el sensor sharp y se actualiza cada vez que lo requiera.
* Se utilizó el aplicativo de Ubidots para enviar una notificación o alerta de los dispositivos vinculados al programa cuando se cumplía un límite programado con antelación, recibimos esta alerta al correo electrónico, aunque también podríamos haber enviado está alerta por llamado, mensaje o algunas otras posibilidades que nos brinda la ubidots para este tipo de notificaciones.
* Es importante recalcar que los corredores del MQTT son de gran ayuda para la información que se busca transferir ya que intermedian para la comunicación entre los clientes.


