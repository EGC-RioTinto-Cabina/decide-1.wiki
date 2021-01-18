## Resumen ejecutivo


Alejandro y David: Se han encargado de modificar el css en general de la página, además de implementar un sistema guiado para votar. También han implementado un registro y login propios y la posibilidad de hacer peticiones de usuarios para ser censados.

Elena y Laura: Lectura de json, parseo de fecha y hora de votaciones, implementación de votación de tipo si/no y multirespuestas en la página de cabina. También han creado la página de confirmación de la votación y añadido la traducción de la página.

Álvaro y José Joaquín: Creación de cliente de escritorio en PyCharm utilizando GTK+ 3, colaboración con el desarrollo de la multirespuesta, creación de una ventana "About" del grupo y Documentación.

***

### Indicadores del proyecto


Miembro del equipo | Horas| Commits | LoC | Test | Issues | Nivel de Implicación | Incremento |
-------------------|------|---------|-----|------|--------|----------------------|--------------
Alférez Richarte, Álvaro Jesús| 50| 6 | 350 | 0 | 4 | Intermedio | Desarrollo del entorno de escritorio el cuál incluye log in, comprobaciones de acceso y la muestra de las preguntas
Cáceres Romero, David |60 |16 |350 |6 |14  |  Asistencia | Implementados los HTML de las vistas de registro, welcome, Log-In, petición de censo para usuarios y cancelación de peticiones para administradores, además de la creación de los documentos CSS correspondientes a dichas vistas.
España González, Elena |60 |11 |220 |5  |8  | Organización | Parseo de json de preguntas, implementación de votación de tipo si/no y multirespuestas en la página de cabina. Página de confirmación de la votación y planteada la traducción de la página.
González Martín, Alejandro |60 |13 |280 |6 |14  | Asistencia | Implementados los HTML de las vistas de registro, welcome, Log-In, petición de censo para usuarios y cancelación de peticiones para administradores, además de la creación de los documentos CSS correspondientes a dichas vistas.
Portillo Soler, Laura nivel |60 |24 |230 |5 |8  | Organización |Parseo de json de preguntas, implementación de votación de tipo si/no y multirespuestas en la página de cabina. Página de confirmación de la votación y planteada la traducción de la página.
Rojas Romero, José Joaquín nivel | 39 | 13 | 160 | 0 |2 | Asistencia | Página "About" con información a cerca del proyecto y documentación.
**TOTAL** | 329 | 83 | 1.590| 22 | 50

***

### Integración con otros equipos
Equipos con los que se ha integrado: 
* [RioTinto-PostProcesado](https://github.com/RioTinto-PostProcesado/decide)
* [EGC-RioTinto-Visualizacion](https://github.com/EGC-RioTinto-Visualizacion/decide) 
* [RioTinto-Votaciones](https://github.com/RioTinto-Votaciones/decide)

Por problemas con el equipo de RioTinto-Votaciones no hemos podido realizar la integración continua dada la falta de comunicación y el impedimento de la no realización de su trabajo a tiempo.

***

### Descripción del sistema 
El proyecto Decide-RioTinto-Cabina consiste en un sistema de votaciones electrónico. Este sistema nos facilita la recogida de información y la disponibilidad de realizar votaciones en cualquier dispositivo, ya sea accediendo desde un navegador web o desde la aplicación Decide Desktop en el escritorio. El sistema facilita dos tipos principales de votaciones:
* Votación multirespuesta: Estas votaciones pueden contener entre una a varias respuesta en una misma pregunta. Se pretende facilitar la recogida de información y su posterior procesado con este tipo de votaciones a la vez que se crean votaciones mas completas y dinámicas.
* Votación Si/No: Votaciones de respuesta dual la cuál nos permite hacer preguntas mas concretas con una respuesta acotada.

Para facilitar el acceso a estas votaciones se ha desarrollado un cliente de escritorio y se han implementado una serie de funcionalidades en el sistema actual. Por un lado, el cliente de escritorio esta pensado para el uso en cabinas de votación con la posibilidad de la implementación en un equipo de uso privado. Este cliente nos permitirá acceder a una votación introduciendo nuestros datos en un formulario de verificación. Se comprobará el acceso a la votación y si ya se ha realizado o no el voto con el usuario introducido. Una vez entremos en la votación, se nos mostrarán las diferentes preguntas y opciones las cuales podremos enviar una vez cumplimentadas. En cuanto las funcionalidades introducidas en el sistema actual se encuentran las siguientes:
* Se ha actualizado el diseño del CSS para hacer la aplicación más atractiva e intuitiva.
* Se añade la posibilidad de realizar una traducción de los campos de la web a diferentes idiomas.
* La posibilidad de realizar una petición para participar en una votación, la cuál se mostrará al usuario administrador en un listado para su aprobación y posterior tratamiento.
* Acceder a un panel con todas las votaciones disponibles para el usuario conectado actualmente, el cuál permitirá redirigir al usuario conectado a la votación seleccionada y continuar con el proceso a realizar.
* Se facilita una página de about en la cuál mostrar toda la información relevante del proyecto así como de sus miembros

se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 


***


### Visión global del proceso de desarrollo 
El proceso a seguir para el correcto desarrollo del proyecto se divide en diferentes aspectos que serán enunciados a continuación.
* Reuniones: Las reuniones son un aspecto principal a la hora de realizar un proyecto el cuál requiere de la interacción de varios equipos y personas. Podemos distinguir entre reuniones formales e informales. Como reuniones formales entendemos aquellas previstas con antelación que tienen una fecha de inicio y una fecha de fin concertadas. Estas reuniones son principalmente realizadas para la puesta en común de diferentes puntos del proyecto, como se van ha realizar y el seguimiento de este. Estas reuniones se han llevado a cabo en dos partes. La primera es la reunión de los jefes de equipo y personas de interés para dicha reunión y la posterior comunicación con el resto del equipo por parte de dicho jefe de equipo. También se realizan internamente entre los equipos para el seguimiento, reparto de tarea y correcciones a realizar. El segundo tipo, las reuniones informales, son aquellas que pueden surgir en cualquier momento y son realizadas por diferentes medios de comunicación, principalmente utilizando la herramienta WhatsApp. Las reuniones formales hacen uso de Discord, así como alguna de las reuniones informales.


* Issues: Las Issues son cualquier tarea, incremento o arreglo a implementar en el proyecto. Está issue es asignada a un miembro del equipo el cuál debe encargarse de realizarla. Una issue puede tener diferentes estados, entre los cuales encontramos los tres principales (TODO, In progress y Done). Para administrar el seguimiento de estas issues se ha utilizado la herramienta Zenhub, de la cuál disponen todos los miembros del equipo.


* Branchs: Para cada incremento funcional se utiliza una rama independiente, la cuál estará lo más actualizada posible con el resto de funcionalidades implementadas. Estas ramas son creadas en GitHub por la persona encargada de la tarea.


* Desarrollo: Se desarrollará la funcionalidad o el arreglo en la rama creada para este. El proceso de este desarrollo debe de tener una correlación con las issues listadas en Zenhub para poder seguirlo. Una vez el desarrollo es completado se realizará un Push a la rama encomendada y una posterior Pull Request a la rama principal donde se congregan todas las funcionalidades del sistema. Esta Pull Request será aceptada por el miembro del equipo que desarrolla la funcionalidad y podrá ser denegada por el jefe del equipo.


* Fixes: En el caso de que exista algún conflicto se crearan una series de Fixes. Estos Fixes nos permitirán saber que falla, el estado de su arreglo y la persona encargada del mismo. Los Fixes se incluyen dentro de las Issues por lo que se podrán ver en el tablero de Zenhub.
* Travis-CI: Travis-CI nos permitirá realizar todas aquellas pruebas de nuestro sistema facilitando la integración continua y ahorrándonos tiempo. Este proceso se ejecutará cada vez que se realice un Push a cualquiera de las ramas, pudiendo ver el estado de las pruebas una vez finalizadas.


* Codacy: Con Coday podemos recoger información util al implementarlo con el servicio de Travis-CI. Está información contiene, entre otras, la cobertura de pruebas. Esto nos facilita el desarrollo de un producto completo y que funcione de la manera esperada.


* Heroku: Heroku nos permite desplegar nuestra aplicación en la nube a través de Travis-CI, solo si todos los tests realizados son validados por Travis.

***

### Entorno de desarrollo 
El equipo de desarrollo ha utilizado diferentes entornos de desarrollo. Estos entornos han sido elegidos individualmente ya sea por preferencias o facilidad de implementación con el proyecto. Se detallan a continuación:
* Utilización de una maquina virtual en VirtualBox 6 con Ubuntu 20.04 LTS Server, utilizando Visual Studio Code para el desarrollo.
* Instalación en el equipo de Ubuntu 20.04 LTS Desktop con Python 3.8.5  y Visual Studio Code.
* Instalación de Ubuntu 20.04 LTS Desktop con Python 3.8.5 y Eclipse DE.
* Instalación de Ubuntu 20.04 LTS Desktop con Python 3.8.5 y PyCharm EDU 2020.3.


La instalación del proyecto requiere de ciertas dependencias para el correcto funcionamiento del mismo. Estas dependencias se instalan siguiendo la guía propuesta en la asignatura y son las siguientes:


* Django 2.0
* Pycryptoddome 3.6.6
* Django REST Framework 3.7.7
* Django Cors Headers 2.1.0
* Requests 2.18.4
* Django Filter 1.1.0
* Pyscopg2 Binary en la versión 2.7.4
* Django REST Swagger en la versión 2.2.0
* Coverage en la versión 4.5.2
* Django Nose 1.4.6
* Jsonnet en la versión 0.12.1
* Heroku

La instalación de nuestro sistema puede ser totalmente personalizable como se puede ver en los distintos entornos de desarrollo descritos anteriormente. Todos siguen los siguientes pasos que vamos a mostrar a continuación:


* Primero debemos de crear un entorno de desarrollo utilizando la consola y el comando `python3 -m env nombreDelEntorno`.
* A continuación debemos de clonar el proyecto principal de nuestro repositorio introduciendo `git clone https://github.com/EGC-RioTinto-Cabina/decide-1`
* Una vez hecho esto pasaremos a activar el entorno con `source/nombreDelEntorno/activate` y accedemos al directorio decide dentro de este con `cd decide`.
* Pasaremos a instalar las dependencias utilizando el comando `pip install wheel` seguido de `pip install -r requirements.txt`.
* Una vez instaladas nuestras dependencias debemos de acceder a nuestra base de datos con el comando `sudo su - postgres`.
* Debemos de crear el usuario asignado a la base de datos, por lo que debemos introducir `psql -c "create user decide with password 'decide'"`, y la base de datos con `psql -c "create database decide owner decide"`.
* Una vez hecho esto debemos de salir de postgres con `exit` y acceder a decide dentro del directorio actual con `cd decide`
* Al estar dentro realizaremos una copia de local_settings.example.py con `cp local_settings.example.py local_settings.py` y modificaremos aquellas direcciones ips con la nuestra, es decir, localhost:8000 para el desarrollo en local.
* Una vez hecho estos cambios pasaremos a migrar la base de datos con `./manage.py migrate`
* Necesitaremos un super usuario para acceder al sistema, por lo que para crearlo utilizaremos `./manage.py createsuperuser` y rellenaremos por consola todos los datos que se nos piden.
* Para finalizar, solo nos queda la ejecución de nuestra aplicación. Esta se ejecuta con el comando `./manage.py runserver`, la cual podrá accederse desde http://localhost:8000

Si queremos desarrollar el cliente de escritorio primero debemos de tener cualquier versión de PyCharm 2020.3. Una vez abierta debemos de dirigirnos al directorio de nuestro proyecto. Este se encuentra en decide/decide/booth/desktopClient. Al abrirlo nos pedirá instalar ciertas dependencias como pueden ser Django o Psyopg2. Aceptaremos la instalación de estas y podremos empezar a ejecutarlo.
***

### Gestión de incidencias 


En el siguiente enlace puede observar con detalle nuestro DashBoard de ZenHub con todas las incidencias del grupo:

* https://github.com/EGC-RioTinto/decide#workspaces/egc-riotinto-5fe3b53cc011e80011f51d2c/board?repos=319744321

Las incidencias internas se han tratado mediante reuniones con miembros de la pareja o del grupo en general en un canal privado de Discord hasta conseguir solucinarlas y finalmente poder tener funcionando la parte del código en cuestión. Así, cada vez que un desarrollador obtenía la solución a un problema, se probaba en local, luego se comunicaba que iba a ser _mergeada_ a la rama _develop_ y finalmente se creaba el _commit_ con la solución.

![ImagenEjemploIssues](https://blog.zenhub.com/content/images/2020/09/twitter_automatedworkflows_workflow_v1-1.gif)

* Ejemplo de solución la _issue_ "about": https://github.com/EGC-RioTinto/decide/issues/29


* Ejemplo de solución la _issue_ "URL Personalizable": https://github.com/EGC-RioTinto/decide/issues/5


Así mismo cuando un miembro ha cambiado de _issue_ porque no era capaz de seguir con su desarrollo o porque dependía de código de compañeros de otros grupos que aún no estaba presente, se ha marcado como "Invalid" para dejar claro que no funciona dicha versión que no se va a seguir con su desarrollo por parte del miembro en cuestión.

* Ejemplo de cambio de _issue_ a otra que se pueda hacer: https://github.com/EGC-RioTinto/decide/issues/24



Por otro lado, a la hora de indicar los diferentes _Fixes_ de esas incidencias era mediante _commits_ cuyo mensaje indicase la solución aportada.

* Ejemplo de _commit_ que arregla incidencia de que faltaba el css de la página: 

https://github.com/EGC-RioTinto-Cabina/decide-1/commit/06a23d134ba9df5a4d3702b78689124c76026a9d

* Arreglo de b-fom-radio: 

https://github.com/EGC-RioTinto-Cabina/decide-1/commit/8046d0dbf695e98524de00abc3bde0dc5a0c4d3b


Hemos hecho uso del sistema de etiquetado que nos ofrece ZenHub para marcar aquellar _issues_ que necesitan ser implementadas con "_Implementation_" y aquellas que no tienen aún su totalidad del funcionamiento o que no se comportan de manera esperada se marcan con "Bug".

* Ejemplo de bug en el proyecto: https://github.com/EGC-RioTinto/decide/issues/26



En cuanto al método de comunicación con otros grupos, hemos empleado Whatsapp para comunicar lo antes posible los problemas inoportunos surgidos.

La siguiente figura no es de nuestro proyecto pero nos permite visualizar de una manera muy similar como quedaría nuestro DashBoard una vez que entran en juego todas las incidencias anteriormente mencionadas con un etiquetado con nombres muy parecidos y sugerentes y ocupando las mismas columnas:

![ImagenDeEjemplo](https://user-images.githubusercontent.com/163561/45906786-497fc380-bdaa-11e8-956d-abcea2f10442.png)


Para realizar todos los _commits_ se ha usado la plantilla que viene por defecto, en la cual simplemente mediante un comando por consola del tipo: **git commit -m "Funcion y breve descripción"** añadimos el contenido a la rama correspondiente y el _commit_ que lo especifica.

* Ejemplo de _commit_ genérico: https://github.com/EGC-RioTinto-Cabina/decide-1/commit/dc4b8d6c9fa0bb8824b21cc03f2e2335ba219c7e








***

### Gestión del código fuente

El principal foco de la gestión del código fuente es el respositorio central https://github.com/EGC-RioTinto/decide. En el se centrará todo el código realizado por los miembros de EGC-RioTinto, por lo que es la mayor fuente de conflictos. Para evitar estos conflictos cada grupo dispondrá de una rama en la cuál se subirá el desarrollo individual de los subequipos para su posterior merge a la rama principal. Esta rama principal debe estar lo más actualizada posible para que no se produzcan incongruencias imposibilitando el correcto desarrollo del proyecto.

Nuestro repositorio, https://github.com/EGC-RioTinto-Cabina/decide-1, contendrá todo el código referente al desarrollo de Cabina. En el se creará una rama auxiliar llamada cabina-develop de la cuál dependerán el resto de ramas creadas para cada uno de los incrementos funcionales del sistema. Estos incrementos tienen un correlación con las tareas encomendadas a nuestro subequipo de trabajo, las cuales se traducen en issues.

Los commits dentro de nuestro repositorio se realizarán cada vez que se considere que aumenta un incremento funcional y estemos seguros de que no tendrá conflictos con cualquier otra parte del sistema. Si se diera algún tipo de conflicto o la detección de un error, este será notificado y se realizará el subsecuente commit para arreglarlo. Los commits deben de seguir la siguiente estructura para que sean debidamente identificados:

`<type>: <subject> [; <issue>]`

* Type: grupo de cambios al que pertenece el commit, entre los que se encuentra [Fix](https://github.com/EGC-RioTinto-Cabina/decide-1/pull/20), [Feature](https://github.com/EGC-RioTinto-Cabina/decide-1/commit/6d4dda26fc8c5a281e3d091ae1122fbde638819d), Doc y [Test](https://github.com/EGC-RioTinto-Cabina/decide-1/pull/17).
* Subject: descripción breve del commit.
* Issue: campo opcional en el que se indica el identificador de la incidencia.
* Body: descripción detallada de los cambios que realizará el commit.

***

### Gestión de la construcción e integración continua 
![GitHub Logo](https://upload.wikimedia.org/wikipedia/commons/thumb/2/29/GitHub_logo_2013.svg/150px-GitHub_logo_2013.svg.png)

## **GitHub como herramienta de control de versiones**

Nuestro equipo de desarrollo ha llevado a cabo todo el proceso de integración contínua a través del sistema de control de versiones (_Git_) más usado por la comunidad, llamado [GitHub](https://en.wikipedia.org/wiki/GitHub). Al encontrarse nuestro grupo Cabina relacionado con el grupo Votación en varias funciones como la implementación de un sistema de votaciones del tipo "Sí/No" y sus vistas, tests y funcionalidades extras, es de vital importancia seguir un flujo de trabajo organizado y seguro sin conflictos por cambios inoportunos en ficheros únicos cuyas tareas a desarrollar involucren a varios desarrolladores.

***



## **Usage model: GitFlow como flujo de trabajo**

Con GitHub nos basamos en un procedimiento bastante extendido en el desarrollo de aplicaciones web llamado GitFlow el cual se explicará brevemente haciendo uso de nuestro proyecto en el repositorio del grupo Cabina: 

![GitFlow schedule](https://buddy.works/blog/images/gitflow.png)


Tomamos como como proyecto final y más importante el que se encuentra en la rama “Master” y solo una persona autorizada y elegida por el grupo de desarrollo realizará los cambios oportunos en dicha rama para evitar estropear un proyecto en la última fase, la cual implica la siguiente rama en la escala de importancia.
 
La rama “cabina-develop” es la rama donde todos los desarrolladores irán añadiendo sus funcionalidades según se vayan finalizando, garantizando así su correcto funcionamiento antes de mandar el conjunto actualizado de la rama “develop” y de este hacer un “merge” a la rama “Master”
 
De este modo cada desarrollador tendría a su vez una rama propia con el nombre más identificativo y simplificado posible que haga referencia a la tarea que esté desempeñando (resto de ramas de la imagen). Cada vez que alguien realiza un cambio se notifica al resto del grupo para que estos hagan “pull” del nuevo contenido a sus respectivas ramas y así tener siempre el contenido de todos en local antes de unirlo cuando todo funcione correctamente.


***


## **Herramientas empleadas**

En primer lugar comentar que Git está basado en linux por lo que sería un poco obvio tratar este tema así que diremos simplemente que todos disponemos de un entorno linux instalado en nuestros terminales ya sea de manera virtualizada o como sistema operativo principal. A continuación listamos las herramientas usadas:

***



### **Para gestionar la integración contínua:**
 
[GitHub Desktop](https://desktop.github.com/): entorno de escritorio de GitHub empleado para resolver uniones de funcionalidades que dan lugar a más conflictos por tratarse de grandes cambios en el proyecto.

[GitBash](https://git-scm.com/downloads): empleado en aquellos sistemas con SO Windows 10 para poder ejecutar comandos git en una terminal similar a la que encontramos en un SO Linux.

Git Stagging: Plugin de Eclipse empleado para hacer sentencias “push”, “pull” y “merge” entre otras muchas sin tener que usar las consolas por la terminal, directamente desdes el IDE.

Terminal Linux: Los desarrolladores que trabajan en Linux como SO emplean la terminal por defecto o con algunos plugins para cambiar la apariencia de la misma.

***

### **IDES de desarrollo:**

[Eclipse IDE](https://www.eclipse.org/): Entorno de desarrollo integrado usado por la mayoría de desarrolladores estudiantes y por tanto uno de los más conocidos por nosotros.

[Visual Studio Code](https://code.visualstudio.com/): Entorno de desarrollo integrado usado por la mayoría de los desarrolladores con el que se puede codificar en cualquier lenguaje.

[PyCharm](https://www.jetbrains.com/pycharm/): lenguaje basado en Python con el que se ha desarrollado un cliente de escritorio usando el IDE GTK +3.

[GTK +3](https://www.gtk.org/): Entorno de desarrollo integrado empleado para construir el cliente de escritorio en Windows.

***

### **Soporte:**

[Oracle VirtualBox](https://www.virtualbox.org/): sistema de virtualización que permite a los usuarios de Windows poder usar parte del hardware para generar un entorno Linux dentro de este, y así poder trabajar todos en el mismo SO.


***

## **Indicadores de calidad:**

### Fixes:

Tenemos un área individual para tratar los fallos originados en el código. De esta manera cada vez que algún desarrollador encuentra algdún fallo o comportamiento inadecuado que no consigue solucionar, automáticamente se crea una nueva _issue_ en el bloque del tablero ZenHub llamado "_Fixes_" para que el resto del grupo podamos ayudar y estar actualizados en todo momento.


### Travis-CI: 

Travis-CI nos permitirá realizar todas aquellas pruebas de nuestro sistema facilitando la integración continua y ahorrándonos tiempo. Este proceso se ejecutará cada vez que se realice un Push a cualquiera de las ramas, pudiendo ver el estado de las pruebas una vez finalizadas.

### Todo a la última versión:

Actualmente disponemos de todo el software implementado en el proyecto actualizado a la última versión, tal y como se muestra en el desarrollo práctico de la asignatura con lo que disponemos de una amplia compatibilidad a la hora de introducir las funcionalidades más novedosas que se puedan implementar. 













***

### Gestión de liberaciones, despliegue y entregas 
Se explicarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto: 
* Proceso definido para las liberaciones con un apartado explícito de cómo ha elegido la licencia de software para su proyecto
* Proceso definido para el despliegue
* Proceso definido para las entregas
* Política de nombrado e identificación de los entregables

## Proceso definido para el despliegue en Docker:


_En primer lugar tenemos que instalar [Docker](https://docs.docker.com/engine/install/ubuntu/), eligiendo la versión compatible con nuestro sistema, en_ _nuestro caso, Ubuntu._
_Para ello vamos a la terminal y desinstalamos cualquier versión antigua de Docker con el siguiente comando:_


**sudo apt-get remove docker docker-engine docker.io containerd runc**


_Luego instalamos las dependencias que nos sugiere y finalmente el paquete con la llave de Docker:_


**sudo apt-get update \sudo apt-get install \apt-transport-https \ca-certificates \curl \gnup-agent \software-properties-common**


**curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -**
 
 
 
_Ahora actualizamos e instalamos Docker:_


**sudo apt-get update**

**sudo apt-get install docker-ce docker-ce-cli containerd.io**

 
_Añadimos al grupo Docker nuestro usuario:_


**sudo usermod -aG docker $USER**


_Comprobamos si se ha instalado correctamente:_

**docker --version**
 

_Instalamos Docker compose:_

**sudo apt install docker-compose**

_Probamos docker:_

**docker run hello-world**

Una vez comprobado que todo esta instalado nos dirigimos al directorio "/decide-1/docker" y hacemos un build desde el Dockerfile:
**docker build -t decidee .**

Comprobamos las imagenes:

**docker images**

Lanzamos la aplicacion en el puerto 5000:80

**docker run -p 5000:80 decidee**


***

## Proceso definido para las entregas:

Para esta entrega pretendemos tener todo el código en la rama "master" de nuestro proyecto en GitHub y toda la documentación del mismo en el apartado Wiki del repositorio de Cabina. En cuando al proceso de entrega pretendemos tenerlo todo actualizado y realizar el envío tal y como se pide en la entrega del M3.


***



## Política de nombrado e identificación de los entregables:

Los nombres de los recursos necesarios siguen un modelo estándar en cuanto sistema de nombrado, pues todos los nombres son tal cual hacen referencia en el formato de la entrega. En nuestro repositorio podrán encontrar la aplicación y la documentación del M3.

_Repositorio GitHub de RioTinto/Cabina:_ **https://github.com/EGC-RioTinto-Cabina/decide-1**


_Wiki del proyecto:_ **https://github.com/EGC-RioTinto-Cabina/decide-1/wiki/Decide-RioTinto-Cabina**


_Diario del equipo:_ **https://github.com/EGC-RioTinto-Cabina/decide-1/wiki/Diario-del-Equipo**


_Documento del proyecto:_ **https://github.com/EGC-RioTinto-Cabina/decide-1/wiki/Documento-del-proyecto**



En caso de enviar un fichero con la anterior información, este se llamará: **M3_Cabina_20_21.pdf**


En la entrega deberá aparecer un video en formato "MP4" llamado: **Video_RioTinto_Cabina_M3.mp4**


En cuando a los subapartados del documento del proyecto, todos se llaman igual que en el documento plantilla del proyecto y sus títulos están presentados con tamaños distintos de fuente (más grandes) para diferenciar bien la estructura del documento.


***




### Ejercicio de propuesta de cambio
se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

***

### Conclusiones y trabajo futuro
Sabemos que la situación sobrevenida ha dificultado en muchos aspectos el desarrollo de la asignatura y nos hemos visto obligados a tomar medidas óptimas. El proyecto nos ha supuesto un verdadero reto al agruparnos aleatoriamente y tener que hacer un proyecto con tantas personas involucradas que al final hemos sabido sobrellevar aunque con esfuerzo por parte de todos los miembros del equipo. Creemos que hemos obtenido quizás un proyecto con un nivel funcional indirectamente proporcional al número de horas empleadas aunque satisfechos con el producto final. Todos estamos de acuerdo en que tal vez un poco de documentación extra a cerca del uso y funcionamiento básico de Django y unas bases simplificadas del uso del lenguaje Python para emplearlas en el desarrollo hubiesen ahorrado muchas labores de documentación externa en la web cuyo esfuerzo podría haberse enfocado en desarrollo de más funcionalidades en la aplicación.