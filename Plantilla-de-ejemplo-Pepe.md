## Gestión de incidencias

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






