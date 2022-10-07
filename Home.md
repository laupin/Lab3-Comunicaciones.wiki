### **LAB 3 COMUNICACIONES**
Comunicación IOT y Servicios

Grupo

Edgar Delgadillo, Laura Pineda, Juan Vargas, Sebastián Pérez.

******************************************************************************************
Resumen: Para este informe, se realizó un programa de agricultura proyecto practico en el cual se busca realizar una toma del sensor de humedad en la huerta para capacitarlo para que se activé el riego a través del i2c donde se busca ilustrar en la LCD, 

Palabras clave - Arduino, Comunicación, Bluetooth, maestro, esclavo, transmisión de datos, Portátil y procesamiento de información.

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
Figura 3.
****
COMO FUNCIONA: Principalmente, el software de un servidor HTTP es el encargado de proporcionar los datos para la visualización del contenido web. Para ello, el programa se comunica con un cliente web (por lo general, un navegador o un crawler de los motores de búsqueda).
Para abrir una página web, el usuario solo tiene que escribir el URL correspondiente en la barra de direcciones de su navegador web. El navegador envía una solicitud al servidor web, quien responde, por ejemplo, entregando una página HTML. Él protocolo utilizado para la transmisión es HTTP (o su variante cifrada HTTPS), que se basa, a su vez, en los protocolos de red IP y TCP (y muy rara vez en [UDP]. Un servidor web puede entregar los contenidos simultáneamente a varios ordenadores o navegadores web. La cantidad de solicitudes y la velocidad con la que pueden ser procesadas depende, entre otras cosas, del hardware y la carga (número de solicitudes) del host.

CARACTERISITICAS: Generalmente hace la Transferencia de contenido web, muchos programas de servidor web ofrecen características adicionales:
 
![image](https://user-images.githubusercontent.com/111610135/194596364-45be5098-5955-49cd-b32b-7384e8602200.png)
Figura 2.

> > - FTP: