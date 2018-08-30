En la actualidad es muy normal hablar de multiproceso o multitarea, que se define como la capacidad de un sistema operativo para ejecutar multiples programas simultaneamente debido a su capacidad para administrar los recursos de hardware. Esta punto de referencia puede extrapolarse a los programas en sí mismos para crear el concepto de multihilos: varias tareas dentro de un programa ejecutadas de forma simultanea a través de hilos de control. Los hilos a diferencia de los procesos pueden compartir variables lo cual los hace más eficientes y son usados en mayor medida.
Ya dentro de los programas los hilos no se encargan de llevar a cabo un proceso sino que ahora se encargan de una función y no existe restricción para las funciones que puede realizar.
# Ventajas
* Distribuir programas que interactuan con el usuario para permitir la continuación de tareas.
* Sofware en el cual el uso de hilos es tácito debido a su naturaleza.
* Algoritmos que deben hacersa para ejecución paralela.

# Propiedades de los hilos
## Estados de los hilos
* new: instanciamiento de la clase Thread.
* runnable: ejecución del método start() desde la instancia creada.
* blocked: ejecución del método sleep(), espera de un proceso menor, recurso no disponible.
* dead: finalización del método run(), excepción no capturada
## Interrupción de hilos
Todo hilo termino solo cuando su método run() halla finalizado, no hay otra forma de cerrar el hilo.
El método interrupt() puede ser util en caso de que el hilo se encuentra bloqueado. Cuando se hace esto se genera un excepción que debe ser manejada o ignorada en la parte del catch, pero esto no significa que el hilo deba terminar su ejecución. Si se llama el método interrupt() mientras el hilo no está en su estado sleep la excepción no se genera.

# JAVA
* Garbage de JAVA se ejecuta en paralelo a la ejecución de programas para liberar recursos.
* Separar la interfaz de usuario del modelo interno que se encarga de las funcionalidades.

## Clase Thread ([Thread Sitio Web](https://docs.oracle.com/javase/7/docs/api/java/lang/Thread.html))
Permite crear hilos que se ejecuten independientemente dentro de JVM y el sistema operativo. Si se quiere que haya una clase dedicada a un hilo se hace uso de la herencia para controlar estos a través del método run().
### Constructores
* Thread:crea una instancia de la cual se debe sobreescribir su método run().
* Thread (String nombre): crea una instancia, con el nombre especificado, de la cual se debe sobreescribir su método run().
* Thread (Runnable objetivo): crea una instancia a partir del objeto Runnable, del cual se debe sobreescribir su método run().
### Métodos
* void run(): funcionamiento lógico del hilo.
* void start(): inicio del hilo y asignación de recursos.
* static void sleep(long msr): detener la ejecución por los ms indicados.
* boolean isAlive(): cumprueba que el hilo no haya terminado.
* final void join(): sincronización de hilos
* final sinchronized void join(long ms): sincronización de hilos con tiempo de caducidad
* void interrupt(): requerimiento de interrupción que cambia su atributo de interrupción a true.
* static boolean interrupt(): chequea si se ha producido un requerimiento de interrupción y cambia su estado a false.
* boolean isInterrupted(): estado de interrupción sin cambio del atributo
* boolean isInterrupted(boolean clear): estado de interrupción con cambio del atributo
* void setPriority: cambia el valor de prioridad de ejecución.
* static void yield: cede la ejecución a otros hilos
* final void wait: hilo en espera hasta la llamada de notify() o notifyAll()
## Interfaz Runnable
Se usa de forma alterna a la clase Thread para la creación de hilos, aunque es necesario crear un hilo con el método en la clase Thread que tiene un parametro de tipo Runnable.
