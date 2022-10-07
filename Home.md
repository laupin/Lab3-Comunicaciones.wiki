### **LAB 3 COMUNICACIONES**
Comunicación IOT y Servicios

Grupo

Edgar Delgadillo, Laura Pineda, Juan Vargas, Sebastián Pérez.

******************************************************************************************
Resumen: Para este informe, Se desea diseñar un sistema que 
nos posibilite monitorear el cuidado de un cultivo, para esto se busca poder regular el abasto de agua que se le da a un cultivo por  medio de la utilización de un potenciómetro,  con el cual se graduara la rapidez de salida  del caudal de agua, este potenciómetro va a estar conectado a un protocolo RS485 el cual  nos ayudará a transmitir los datos del costo  del potenciómetro para conocer la rapidez de caudal de la bomba por medio de una LCD. Por otro lado con la utilización de un sensor de humedad y temperatura vamos a monitorear estas cambiantes del sensor en el 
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

> > - DNS: Los servidores D.N.S. reciben el nombre de Domain Name System o sistema de nombres de dominio. Funcionan tanto en redes públicas como privadas, LAN y WAN pero siempre traducen nombres de máquinas o computadoras para conectar con los identificadores binarios de cada red, tanto si es dentro de una empresa como si es en todo el mundo. Los servidores DNS no son solamente útiles para redirigir un nombre de dominio a una página web, sino para habilitar el propio funcionamiento de los servidores de[ correo electrónico] a través de los registros MX (Mail Exchange), de modo que se asocia un nombre de dominio a una lista de servidores de intercambio de correo para ese dominio, habilitando así también sistemas de balanceo de carga y prioridad de uso de uno o más servicios de correo.

COMO FUNCIONA: Para el funcionamiento de los DNS es necesaria una base de datos en donde están almacenados y correctamente identificados los nombres de dominio y las direcciones IP, tanto de los servidores de correo como de otros tipos de servidores. Gracias a su utilidad es mucho más fácil navegar por internet. En lugar de escribir números (direcciones IP) puede accederse a ellos escribiendo una url o el nombre de un dominio como google.es








> > - FTP: Transmission Control Protocol. Es parecido al servidor web solo que este resuelve peticiones mediante el protocolo FTP O Protocolo de transferencia de archivos) en lugar del HTTP. El servidor FTP sirve para guardar archivos, imágenes e información importante y valiosa.
Para conectar con uno de ellos es necesario un programa especial, generalmente denominados como “cliente ftp” aunque también se puede acceder a ellos con el navegador. En lugar de escribir la url que comienza por “http” hay que escribir la que comienza por “ftp”.
Este tipo de servidores de archivos son utilizados para subir y descargar datos a mayor velocidad que mediante el protocolo http. Hoy en día son imprescindibles para actualizar páginas web y almacenar datos de empresas de forma rápida.
![image](https://user-images.githubusercontent.com/111610135/194598503-f75323d2-75b0-4277-a0f3-7e4de1af4ccb.png)
Figura 4. 
**********
COMO FUNCIONA: Un ordenador A se conecta directamente a un ordenador B, y podrá ver los archivos que tiene disponible para compartir. Al verlos, simplemente podrá descargarlos directamente en el equipo que se ha conectado al otro. Las conexiones FTP tienen una relación de cliente y servidor. Esto quiere decir que un ordenador tiene que estar configurado como servidor FTP, ese en el que se aloja el contenido, y luego tú te conectas a él como un cliente. En los ordenadores, los datos del protocolo FTP se envían a través de los puertos 20 y 21, que son los que están asignados en todos los equipos para llevar a cabo sus transferencias de archivos.

CARACTERISTICAS:
- Consta de una estructura de carpetas y subcarpetas en donde se guarda la información.
- Sirve en cualquier sistema operativo, esto lo convierte en un protocolo multiplataforma.
- No cuenta con un [sistema de seguridad], lo que implica que los archivos guardados en el servidor se encuentran expuestos. Debido a esto, hay quienes recurren [al FTPS o al SFTP]. Estos protocolos funcionan igual que el FTP, la diferencia radica en que toda [la información es encriptada] con la finalidad de protegerla de posibles amenazas externas.

TIPOS DE FTP: 
- Autenticado: requiere de usuario y clave para acceder al servidor.
- Embebido: es un protocolo anónimo que permite que el usuario se conecte automáticamente desde internet para realizar alguna descarga.
- Público: no exige usuario ni contraseña para acceder. En este caso, existen restricciones que limitan las posibles acciones.

Ejemplos de FTP: FileZilla Server, CrushFTP, Cerberus FTP Server, FTP Serv-U.
![image](https://user-images.githubusercontent.com/111610135/194601563-f53043f1-2f27-4b7e-9726-2393063f0c40.png)
Figura 5.

> > IOT: El Internet de las cosas (IoT) es el proceso que permite conectar elementos físicos cotidianos al Internet: desde objetos domésticos comunes, como las bombillas de luz, hasta recursos para la atención de la salud, como los dispositivos médicos; también abarca prendas y accesorios personales inteligentes e incluso los sistemas de las ciudades inteligentes.
![image](https://user-images.githubusercontent.com/111610135/194643584-d63749bf-b282-4e15-9a86-20bb81289a5a.png)
Figura 6.

La Internet de las cosas (IoT) describe la red de objetos físicos ("cosas") que llevan incorporados sensores, software y otras tecnologías con el fin de conectarse e intercambiar datos con otros dispositivos y sistemas a través de Internet. Estos dispositivos van desde objetos domésticos comunes hasta herramientas industriales sofisticadas.
****************
COMO FUNCIONA: 
Si bien la idea de IoT existe desde hace mucho tiempo, una colección de avances recientes en una serie de tecnologías diferentes la ha hecho práctica.

Accede a la tecnología de sensores de bajo costo y potencia. Los sensores asequibles y fiables están haciendo posible la tecnología IoT para más fabricantes.
Conectividad. Una gran cantidad de protocolos de red para Internet ha facilitado la conexión de sensores a la nube y a otras cosas para lograr una transferencia de datos eficiente
Plataformas de informática en la nube. El aumento en la disponibilidad de plataformas en la nube permite a las empresas y a los consumidores acceder a la infraestructura que necesitan para escalar sin tener que administrarlo todo.
Aprendizaje automático y analítica. Con los avances en aprendizaje automático y analítica, junto con el acceso a cantidades grandes y variadas de datos almacenados en la nube, las empresas pueden recopilar información de forma más rápida y fácil. Por un lado, el surgimiento de estas tecnologías aliadas sigue traspasando los límites de IoT; por otro, los datos producidos por IoT también alimentan estas tecnologías.
Inteligencia artificial (IA) conversacional. Los avances en las redes neuronales han llevado el procesamiento del lenguaje natural (PLN) a los dispositivos IoT (como los asistentes personales digitales Alexa, Cortana y Siri) y los han hecho atractivos, asequibles y viables para uso doméstico.


### # MQT:
MQTT se ejecuta sobre TCP/IP utilizando una topología PUSH/SUBSCRIBE. En la arquitectura MQTT, hay dos tipos de sistemas: clientes y corredores. Un intermediario es el servidor con el que se comunican los clientes. El corredor recibe comunicaciones de los clientes y las envía a otros clientes. Los clientes no se comunican directamente entre sí, sino que se conectan con el corredor. Cada cliente puede ser un editor, un suscriptor o ambos.
MQTT es un protocolo basado en eventos. No hay transmisión de datos periódica o continua. Esto mantiene la transmisión al mínimo. Un cliente solo publica cuando hay información para enviar, y un corredor solo envía información a los suscriptores cuando llegan nuevos datos.
![image](https://user-images.githubusercontent.com/111610135/194650694-8ea92a7f-2e5e-4180-a8a9-b21239d0b085.png)


**************
DESARROLLO DE LA PRACTICA
-MATERIALES
-