Todas las capas gestinan los datos con distintas unidades, la capa física maneja bits, la capa de enlace de datos maneja tramas y la capa de red se encarga de los datos mediante los datagramas. Los datagramas del protocolo IPv4 en la capa de red estás formados por un encabezado y un cuerpo o carga útil.
# Encabezado
Tiene 20 bytes fijos y una parte opcional de longitud variable.
* **Versión**: registro de la versión de protocolo del datagrama.
* **IHL()** indica la longitud del encabezado en palabras de 32 bits. El valor mínimo es 5 y el máximo es 15.
* **Servicio diferenciado** sirve para marca el paquete con su clase de servicio en los 6 bits superiores y para notificar congestión en los 2 bits inferiores.
* **Longitud total** indica la longitud de todo el datagrama.
* **Identificación** permite definir cucal es el paquete al que pertenece un fragmento. Esta valor es igual para todos los fragmentos de un mismo paquete
* **DF** y **MF** son campos de un bit que indican la framentación del paquete. DF(Don't Fragment) para evitar que el enrutador particione el paquete y MF(More Fragment) para reconocer los fragmentos de un paquete.
* **Desplazamiento del fragmento** indica la posición de un fragmento dentro de cierto paquete. Todos los fragmentos deben ser multiplos de 8 bytes excepto el último.