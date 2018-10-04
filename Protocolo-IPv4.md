Todas las capas gestinan los datos con distintas unidades, la capa física maneja bits, la capa de enlace de datos maneja tramas y la capa de red se encarga de los datos mediante los datagramas. Los datagramas del protocolo IPv4 en la capa de red estás formados por un encabezado y un cuerpo o carga útil.
# Encabezado
Tiene 20 bytes fijos y una parte opcional de longitud variable.
* **Versión**: registro de la versión de protocolo del datagrama.
* **IHL (Internet Header Length)** indica la longitud del encabezado en palabras de 32 bits. El valor mínimo es 5 y el máximo es 15.
* **Servicio diferenciado** sirve para marca el paquete con su clase de servicio en los 6 bits superiores y para notificar congestión en los 2 bits inferiores.
* **Longitud total** indica la longitud de todo el datagrama.
* **Identificación** permite definir cucal es el paquete al que pertenece un fragmento. Esta valor es igual para todos los fragmentos de un mismo paquete
* **DF** y **MF** son campos de un bit que indican la framentación del paquete. DF(Don't Fragment) para evitar que el enrutador particione el paquete y MF(More Fragment) para reconocer los fragmentos de un paquete.
* **Desplazamiento del fragmento** es un campo de 13 bits que indica la posición de un fragmento dentro de cierto paquete. Todos los fragmentos deben ser multiplos de 8 bytes (unidad de fragmento), excepto el último.
* **TtL (Time to Live)** indica un tiempo de vida máximo de paquete que se decrementa cada vez que hay un salto de enrutador.
* **Protocolo** permite, una vez un paquete está completo, saber a que proceso de transporte entregarlo.
* **Suma de verificación de encabezado** es útil para detectar errores durante el paquete del viaje a través de la red.
* **Dirección de origen** y **dirección de destino** indican los direcciones IP de las interfaces de salida y llegada del paquete.
## Opciones
Permite adicionar información no presenta en la versión inicial. Cada opción tiene un código de un byte al inicio que lo identifica y luego uno o más bytes de datos.
* **Seguridad** sirve para indicar la confidencialidad de la información.
* **Enrutamiento estricto** permite proveer la ruta origen-destino con una secuencia de direcciones IP.
* **Enrutamiento libre** provee una ruta con ciertas direcciones IP por la que debe pasar el paquete pero deja libre direcciones diferentes a estas.
* **Registrar ruta** le indica a los enrutadores que dejen su ruta en la sección de opciones.