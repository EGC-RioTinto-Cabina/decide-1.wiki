![GitHub Logo](https://upload.wikimedia.org/wikipedia/commons/thumb/2/29/GitHub_logo_2013.svg/150px-GitHub_logo_2013.svg.png)

# **GitHub como herramienta de control de versiones**

Nuestro equipo de desarrollo ha llevado a cabo todo el proceso de integración contínua a través del sistema de control de versiones (_Git_) más usado por la comunidad, llamado [GitHub](https://en.wikipedia.org/wiki/GitHub). Al encontrarse nuestro grupo Cabina relacionado con el grupo Votación en varias funciones como la implementación de un sistema de votaciones del tipo "Sí/No" y sus vistas, tests y funcionalidades extras, es de vital importancia seguir un flujo de trabajo organizado y seguro sin conflictos por cambios inoportunos en ficheros únicos cuyas tareas a desarrollar involucren a varios desarrolladores.

***



# **Usage model: GitFlow como flujo de trabajo**

Con GitHub nos basamos en un procedimiento bastante extendido en el desarrollo de aplicaciones web llamado GitFlow el cual se explicará brevemente haciendo uso de nuestro proyecto en el repositorio del grupo Cabina: 

![GitFlow schedule](https://buddy.works/blog/images/gitflow.png)


Tomamos como como proyecto final y más importante el que se encuentra en la rama “Master” y solo una persona autorizada y elegida por el grupo de desarrollo realizará los cambios oportunos en dicha rama para evitar estropear un proyecto en la última fase, la cual implica la siguiente rama en la escala de importancia.
 
La rama “cabina-develop” es la rama donde todos los desarrolladores irán añadiendo sus funcionalidades según se vayan finalizando, garantizando así su correcto funcionamiento antes de mandar el conjunto actualizado de la rama “develop” y de este hacer un “merge” a la rama “Master”
 
De este modo cada desarrollador tendría a su vez una rama propia con el nombre más identificativo y simplificado posible que haga referencia a la tarea que esté desempeñando (resto de ramas de la imagen). Cada vez que alguien realiza un cambio se notifica al resto del grupo para que estos hagan “pull” del nuevo contenido a sus respectivas ramas y así tener siempre el contenido de todos en local antes de unirlo cuando todo funcione correctamente.


***


# **Herramientas empleadas**

En primer lugar comentar que Git está basado en linux por lo que sería un poco obvio tratar este tema así que diremos simplemente que todos disponemos de un entorno linux instalado en nuestros terminales ya sea de manera virtualizada o como sistema operativo principal. A continuación listamos las herramientas usadas:


## **Para gestionar la integración contínua:**
 
[GitHub Desktop](https://desktop.github.com/): entorno de escritorio de GitHub empleado para resolver uniones de funcionalidades que dan lugar a más conflictos por tratarse de grandes cambios en el proyecto.

[GitBash](https://git-scm.com/downloads): empleado en aquellos sistemas con SO Windows 10 para poder ejecutar comandos git en una terminal similar a la que encontramos en un SO Linux.

Git Stagging: Plugin de Eclipse empleado para hacer sentencias “push”, “pull” y “merge” entre otras muchas sin tener que usar las consolas por la terminal, directamente desdes el IDE.

Terminal Linux: Los desarrolladores que trabajan en Linux como SO emplean la terminal por defecto o con algunos plugins para cambiar la apariencia de la misma.

## **IDES de desarrollo:**

[Eclipse IDE](https://www.eclipse.org/): Entorno de desarrollo integrado usado por la mayoría de desarrolladores estudiantes y por tanto uno de los más conocidos por nosotros.

[Visual Studio Code](https://code.visualstudio.com/): Entorno de desarrollo integrado usado por la mayoría de los desarrolladores con el que se puede codificar en cualquier lenguaje.

[PyCharm](https://www.jetbrains.com/pycharm/): lenguaje basado en Python con el que se ha desarrollado un cliente de escritorio usando el IDE GTK +3.

[GTK +3](https://www.gtk.org/): Entorno de desarrollo integrado empleado para construir el cliente de escritorio en Windows.

## **Soporte:**

[Oracle VirtualBox](https://www.virtualbox.org/): sistema de virtualización que permite a los usuarios de Windows poder usar parte del hardware para generar un entorno Linux dentro de este, y así poder trabajar todos en el mismo SO.


***

# **Indicadores de calidad:**

Integración continua con Travis CI








