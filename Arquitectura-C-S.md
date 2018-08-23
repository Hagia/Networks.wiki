La arquitectura Cliente/Servidor es la integración distribuida de dos elementos principales: el cliente, consumidor de servicios y el servidor, prestador de estos servicios. Esta arquitectura cuenta con tres capas, la capa de presentación referida a la interfaz de usuario, la capa lógica o funcional que establece la forma en que cliente y servidor se comunican y la capa de datos en la cual la reside la materia prima para la prestación de servicios.

### Características
* Transparencia de localización: el servidor puede resider en una misma maquina o en una maquina diferente en la red.
* Encapsulación : un cliente solicita un servicio y el servidor se encarga de determinar cómo prestar el servicio. 
* Escalabilidad: es posible escalar horizontal y verticalmente la arquitectura.
* Heterogeneidad: independencia de hardware y software de los clientes.

## Variantes de Arquiectura
### Dos niveles
El cliente es responsable de la capa de presentación y el servidor de la capa de datos, la capa de funcionalidad se distribuye entre cliente y servidor.
### Tres niveles
Existe una máquina por cada capa donde a diferencia de la arquitectura de dos niveles la capa de procesamiento se asigna a una máquina llamada agente que hará de intermediario entre el cliente y el servidor. Las funciones del agente son:
- Monitorear las transacciones (peticiones de servicio)
- Entregar solicitudes a los servidores
- Recolectar resultados
- Entregar los resultados al cliente
### n niveles
En está arquitectura se puede contar con un conjunto de servidores que prestan diferentes servicios al cliente, estos servidores pueden ser directamente accesados por el cliente o pueden existir varias capas de servidores en las que los servidores de la capas bajas son clientes de los que se encuentran en las capas altas.