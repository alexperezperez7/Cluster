# Documentación práctica Despliegue de una aplicación en "Cluster" con NodeJS y Express

## Introducción

Cuando se construye una aplicación de producción, normalmente se busca la forma de optimizar su
rendimiento llegando a una solución de compromiso. En esta práctica echaremos un vistazo a un
enfoque que puede ofrecer una victoria rápida cuando se trata de mejorar la manera en que las
aplicaciones Node.js manejan la carga de trabajo.

Una instancia de Node.js se ejecuta en un solo hilo, lo que significa que en un sistema multinúcleo
(como la mayoría de los ordenadores de hoy en día), no todos los núcleos serán utilizados por la
aplicación. Para aprovechar los otros núcleos disponibles, podemos lanzar un cluster de procesos
Node.js y distribuir la carga entre ellos.

Al tener varios hilos para manejar las peticiones, mejora el rendimiento (peticiones por segundo) del servidor, ya que varios clientes pueden ser atendidos simultáneamente. Veremos cómo crear procesos hijos con el módulo de cluster de Node.js para, más tarde, ver cómo gestionar el cluster
con el gestor de procesos PM2.

### Un vistazo rápido a los clusters

El módulo de clúster de Node.js permite la creación de procesos secundarios (workers) que se
ejecutan simultáneamente y comparten el mismo puerto de servidor. Cada hijo generado tiene su
propio ciclo de eventos y memoria. Los procesos secundarios utilizan IPC (Inter-Process
Comunication) o comunicación entre procesos, para comunicarse con el proceso principal de
Node.js.

Tener múltiples procesos para manejar las solicitudes entrantes significa que se pueden procesar
varias solicitudes simultáneamente y si hay una operación de bloqueo/ejecución prolongada en un
worker, los otros workers pueden continuar administrando otras solicitudes entrantes; la aplicación
no se detendrá hasta que finalice la operación de bloqueo.

La ejecución de varios workers también permite actualizar la aplicación en producción con poco o
ningún tiempo de inactividad. Se pueden realizar cambios en la aplicación y reiniciar los workers
uno por uno, esperando que un proceso secundario se genere por completo antes de reiniciar otro.
De esta manera, siempre habrá workers ejecutándose mientras se produce la actualización.

Las conexiones entrantes se distribuyen entre los procesos secundarios de dos maneras:
• El proceso maestro escucha las conexiones en un puerto y las distribuye entre los workers de
forma rotatoria. Este es el enfoque por defecto en todas las plataformas, excepto Windows.
• El proceso maestro crea un socket de escucha y lo envía a los workers interesados, que luego
podrán aceptar conexiones entrantes directamente.

## Usando los clusters

### Primero sin clúster

Para ver las ventajas que ofrece la agrupación en clústeres, comenzaremos con una aplicación de
prueba en Node.js que no usa clústeres y la compararemos con una que sí los usa, se trata de la
siguiente:

Se trata de una aplicación un tanto prefabricada en el sentido de que es algo que jamás
encontraríamos en el mundo real. No obstante, nos servirá para ilustrar nuestro propósito.

Esta aplicación contiene dos rutas, una ruta raíz / que devuelve la cadena Hello World! y otra ruta
/api/n donde se toma n como parámetro y va realizando una operación de suma (el bucle for) cuyo
resultado acumula en la variable count que se muestra al final.

Si a este parámetro n, le damos un valor muy alto, nos permitirá simular operaciones intensivas y
de ejecución prolongada en el servidor. Le damos como valor límite 5000000000 para evitar una
operación demasiado costosa para nuestro ordenador.

Ahora seguiremos los siguientes pasos:

1. Debéis conectaros al servidor Debian mediante SSH.

2. Debéis crear un directorio para el proyecto de esta aplicación

![Crear directorio](./img/1.png)

3. DENTRO del directorio ejecutaréis 2 comandos:
◦ npm init para crear automáticamente la estructura de carpetas y el archivo package.json
(Con ir dándole a <ENTER> a todas las preguntas, os basta)

![Comandos](./img/2.png)

◦ npm install express para instalar express para este proyecto

![Comandos](./img/3.png)

En el archivo js ponemos el siguiente código:

![Comandos](./img/4.png)

4. Tras esto, DENTRO del directorio, ya podéis iniciar la aplicación con: node nombre_aplicacion.js

![Iniciar app](./img/5.png)

Para comprobarlo, podéis acceder a http://IP-maq-virtual:3000 o a http://IP-maq-virtual:3000/
api/50 donde IP-maq-virtual es la IP del adaptador puente de vuestra Debian.

Utilizada un valor de n relativamente pequeño, como el 50 del ejemplo anterior y comprobaréis que
se ejecutará rápidamente, devolviendo una respuesta casi inmediata.

![Comprobar app](./img/6.png)

![Comprobar app](./img/7.png)

Hagamos otra simple comprobación para valores de n más grandes. Desplegada e iniciada la
aplicación, acceded a la ruta http://IP-maq-virtual:3000/api/5000000000.

![Comprobar app](./img/8.png)

Mientras esta solicitud que tarda unos segundos se está procesando, acceded en otra pestaña del
navegador a http://IP-maq-virtual:3000 o a http://IP-maq-virtual:3000/api/n siendo n el valor que
le queráis dar.

![Comprobar app](./img/9.png)

Utilizando las developer tools, podemos ver el tiempo que tardan en procesarse las solicitudes:
1. La primera solicitud, al tener un valor de n grande, nos lleva unos cuantos segundos
completarla.
2. La segunda solicitud, pese a tener un valor de n que ya habíamos comprobado que ofrecía una
respuesta casi inmediata, también se demora unos segundos.

#### ¿Por qué ocurre esto?

Porque el único subproceso estará ocupado procesando la otra operación de ejecución prolongada.
El único núcleo de la CPU tiene que completar la primera solicitud antes de que pueda encargarse
de la otra.

### ¡Ahora con más clúster!

Ahora usaremos el módulo de clúster en la aplicación para generar algunos procesos secundarios y
ver cómo eso mejora las cosas.

A continuación se muestra la aplicación modificada:

![App con cluster](./img/10.png)

Esta aplicación hace lo mismo que antes pero esta vez estamos generando varios procesos
secundarios que compartirán el puerto 3000 y que podrán manejar las solicitudes enviadas a este
puerto. Los procesos de trabajo se generan utilizando el método child_process.fork(). El método
devuelve un objeto ChildProcess que tiene un canal de comunicación incorporado que permite que
los mensajes se transmitan entre el hijo y su padre.

Creamos tantos procesos secundarios como núcleos de CPU hay en la máquina en la que se ejecuta
la aplicación. Se recomienda no crear más workers que núcleos lógicos en la computadora, ya que
esto puede causar una sobrecarga en términos de costos de programación. Esto sucede porque el
sistema tendrá que programar todos los procesos creados para que se vayan ejecutando por turnos
en los núcleos.

Los workers son creados y administrados por el proceso maestro. Cuando la aplicación se ejecuta
por primera vez, verificamos si es un proceso maestro con isMaster. Esto está determinado por la
variable process.env.NODE_UNIQUE_ID. Si process.env.NODE_UNIQUE_ID tiene valor undefined, entonces
isMaster será true.

Si el proceso es un maestro, llamamos a cluster.fork() para generar varios procesos. Registramos
los ID de proceso maestro y worker. Cuando un proceso secundario muere, generamos uno nuevo
para seguir utilizando los núcleos de CPU disponibles.

Ahora repetiremos el mismo experimento de antes, primero realizamos una solicitud al servidor
con un valor alto n:

![Comprobar app](./img/11.png)

Y ejecutamos rápidamente otra solicitud en otra pestaña del navegador, midiendo los tiempos de
procesamiento de ambas:

![Comprobar app](./img/12.png)

Comprobaremos que éstos se reducen drásticamente.

Ejecutar una solicitud en una pestaña del navegador y ejecutar rápidamente otra en una segunda
pestaña sirve para mostrarnos la mejora que ofrece la agrupación en clústeres para nuestro
ejemplo de una forma más o menos rápida, pero es un método un tanto chapucero y no es una
forma adecuada o confiable de determinar las mejoras de rendimiento.

En el siguiente apartado echaremos un vistazo a algunos puntos de referencia que demostrarán
mejor cuánto ha mejorado la agrupación en clústeres nuestra aplicación.

## Métricas de rendimiento

Realizaremos una prueba de carga en nuestras dos aplicaciones para ver cómo cada una maneja
una gran cantidad de conexiones entrantes. Usaremos el paquete loadtest para esto.

El paquete loadtest nos permite simular una gran cantidad de conexiones simultáneas a nuestra
API para que podamos medir su rendimiento.

Para usar loadtest, primero debemos instalarlo globalmente. Tras conectaros por SSH al servidor
Debian:

![Instalar loadtest](./img/13.png)

Luego ejecutamos la aplicación que queremos probar (node nombre_aplicacion.js). Comenzaremos
probando la versión que no utiliza la agrupación en clústeres.

Mientras ejecutamos la aplicación, en otro terminal realizamos la siguiente prueba de carga:

![Comprobar loadtest](./img/14.png)

Intentémoslo de nuevo, pero esta vez con más solicitudes 500000000 (y sin clústeres).

![Comprobar loadtest](./img/15.png)

Vemos que las métricas arrojan resultados aún peores.

Ahora detenemos nuestra aplicación sin clústers y ejecutamos la que sí los tiene (node
nombre_aplicacion_cluster.js). Ejecutaremos exactamente las mismas pruebas con el objetivo de
realizar una comparación:

![Comprobar loadtest](./img/16.png)

Intentémoslo de nuevo, pero esta vez con más solicitudes 500000000 (y sin clústeres).

![Comprobar loadtest](./img/17.png)

Es obvio que los clústers permiten manejar una mayor cantidad de peticiones por segundo con una
menor latencia.

## Uso de PM2 para administrar un clúster de Node.js

En nuestra aplicación, hemos usado el módulo cluster de Node.js para crear y administrar
manualmente los procesos.

Primero hemos determinado la cantidad de workers (usando la cantidad de núcleos de CPU como
referencia), luego los hemos generado y, finalmente, escuchamos si hay workers muertos para
poder generar nuevos.

En nuestra aplicación de ejemplo muy sencilla, tuvimos que escribir una cantidad considerable de
código solo para administración la agrupación en clústeres. En una aplicación de producción es
bastante probable que se deba escribir aún más código.

Existe una herramienta que nos puede ayudar a administrar todo esto un poco mejor: el
administrador de procesos PM2. PM2 es un administrador de procesos de producción para
aplicaciones Node.js con un balanceador de carga incorporado.

Cuando está configurado correctamente, PM2 ejecuta automáticamente la aplicación en modo de
clúster, generando workers y se encarga de generar nuevos workers cuando uno de ellos muera.

PM2 facilita la parada, eliminación e inicio de procesos, además de disponer de algunas
herramientas de monitorización que pueden ayudarnos a monitorizar y ajustar el rendimiento de
su aplicación.

Para usar PM2, primero instalamos globalmente en nuestra Debian:

![Instalar pm2](./img/18.png)

Vamos a utilizarlo con nuestra primera aplicación, la que no estaba clusterizada en el código. Para
ello ejecutaremos el siguiente comando:

![Prueba pm2](./img/19.png)

Por detrás, PM2 también utiliza el módulo cluster de Node.js, así como otras herramientas que
facilitan la gestión de procesos.

Podemos detener la aplicación con el siguiente comando:

![Detener app](./img/20.png)

La aplicación se desconectará y la salida por terminal mostrará todos los procesos con un estado
stopped.

En vez de tener pasar siempre las configuraciones cuando ejecuta la aplicación con pm2 start
app.js -i 0, podríamos facilitarnos la tarea y guardarlas en un archivo de configuración separado,
llamado Ecosystem.

Este archivo también nos permite establecer configuraciones específicas para diferentes
aplicaciones.

Crearemos el archivo Ecosystem con el siguiente comando:

![Crear ecosystem](./img/21.png)

Que generará un archivo llamado ecosystem.config.js. Para el caso concreto de nuestra aplicación,
necesitamos modificarlo como se muestra a continuación:

![Contenido archivo ecosystem](./img/22.png)

Al configurar exec_mode con el valor cluster, le indica a PM2 que balancee la carga entre cada
instancia. instances está configurado a 0 como antes, lo que generará tantos workers como núcleos
de CPU.

Ahora podemos ejecutar la aplicación con:

![Ejecutar app](./img/23.png)

Podremos iniciar, reiniciar, recargar, detener y eliminar una aplicación con los siguientes
comandos, respectivamente:

**pm2 start nombre_aplicacion**
**pm2 restart nombre_aplicacion**
**pm2 stop nombre_aplicacion**
**pm2 delete nombre_aplicacion**

El comando restart elimina y reinicia inmediatamente los procesos, mientras que el comando
reload logra un tiempo de inactividad de 0 segundos donde los workers se reinician uno por uno,
esperando que aparezca un nuevo worker antes de matar al anterior.

También puede verificar el estado, los registros y las métricas de las aplicaciones en ejecución.

**pm2 ls**: Muestra una lista de todos los procesos gestionados por PM2, su estado (online/stopped), uso de CPU, memoria y su ID.

**pm2 logs**: Muestra en tiempo real la salida de los registros (logs) de las aplicaciones, combinando la salida estándar (console.log) y de errores.

**pm2 monit**: Abre un panel de control en la terminal que permite monitorear en tiempo real el uso de CPU y memoria de cada proceso individualmente.

![pm2 monit](./img/24.png)

## Cuestiones

**¿Sabrías decir por qué en algunos casos concretos, como este, la aplicación sin clusterizar tiene mejores resultados?**

Esto suele ocurrir cuando la carga de trabajo es muy pequeña o el número de peticiones es bajo. La gestión de clusters conlleva una sobrecarga: crear procesos hijos, la comunicación entre procesos (IPC) y la distribución de tareas consumen recursos. Si la tarea es trivial, el coste de gestionar el cluster supera al beneficio de la paralelización.