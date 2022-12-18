# decide-part-rota-1

* Grupo 2
* Curso escolar: 2022/2023
* Asignatura: Evolución y Gestión de la Configuración

***
## Miembros del equipo
| Miembro           | Implicación  |
| ------------- | ------------- |
| Borrego Caraballo, Francisco Javier      |      10      |
| Estrada Ornedo, Rafael      |     10       |
| Pérez Santacruz, José Luis      |     10       |
| Orozco Bernández-Zerpa, Francisco     |     10     |
| Soto Berenguer, Victor     |      10      | 

***
* [repositorio de código](https://github.com/Decide-Part-Rota/decide-part-rota-1)
* [sistema desplegado](https://hub.docker.com/repository/docker/decidepartrota/decide_part_rota)
* [Repositorio conjunto de todos los equipos](https://github.com/Decide-Part-Rota/decide-part-rota-main)


<h1><a id="user-content-apartados-del-documento" class="anchor" aria-hidden="true" href="https://github.com/EGCETSII/Entregables/wiki/Documento-del-proyecto#apartados-del-documento"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a>Apartados del documento</h1>
<p>El documento del proyecto tendrá (al menos) que sintetizar los siguientes apartados:</p>
<h3><a id="user-content-indicadores-del-proyecto" class="anchor" aria-hidden="true" href="https://github.com/EGCETSII/Entregables/wiki/Documento-del-proyecto#indicadores-del-proyecto"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>Indicadores del proyecto</h3>
<p>(<em>debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces</em>)</p>

Evidencia: https://hdvirtual.us.es/discovirt/index.php/s/5AdsaZ8sbpDsj59

Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento
-- | -- | -- | -- | -- | -- | --
Borrego Caraballo, Francisco Javier | 70 | 37 | 1052 | 6 | 8 | Gráficas con resultados y métricas de una votación, interfaz de inicio para usuarios registrados. 6 tests en total: 5 unitarios y 1 con Selenium.
Estrada Ornedo, Rafael | 69 | 44 | 1252 | 8 | 10 | Crear y eliminar censo por atributos de usuario edad y género. 8 tests: 4 unitarios y 4 de Selenium.
Pérez Santacruz, José Luis | 72 | 22 | 1549 | 8 | 9 | Añadir y eliminar censo por atributos de estado civil y nacionalidad.
Orozco Bernárdez-Zerpa, Francisco de Paula |75| 45 | 1323 | 9 | 11 | Atributo 'public' en votación, añadir y eliminar del censo de una votación publica al usuario logueado, traducción al español y realización de 4 pruebas de modelo y 5 de selenium de métodos y vistas implementadas.
Soto Berenguer, Victor | 80 | 43 | 1740 | 8 | 11 | Interfaz de usuario de censo donde se puede añadir a un usuario a una votación, eliminar a un usuario de una votación, importar censo desde fichero csv, exportar censo a fichero csv, tests unitarios y de vista con selenium de estas funcionalidades, actualización del workflow con despliegue automático a DockerHub y workflow de pruebas para las ramas de desarrollo.
TOTAL | 366| 191| 6916| 39| 49| Descripción breve


<p>La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:</p>
<ul>
<li>Horas: número de horas empleadas en el proyecto</li>
<li>Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos</li>
<li>LoC (líneas de código): solo contar las líneas producidas por el 
equipo y no las que ya existían o las que se producen al incluir código 
de terceros</li>
<li>Test: solo contar los test realizados por el equipo nuevos</li>
<li>Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo</li>
<li>Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto</li>
</ul>
<h3><a id="user-content-integración-con-otros-equipos" class="anchor" aria-hidden="true" href="https://github.com/EGCETSII/Entregables/wiki/Documento-del-proyecto#integración-con-otros-equipos"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>Integración con otros equipos</h3>
<p>Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración:</p>
<ul>
<li>
<a href="https://github.com/Decide-Part-Rota/decide-part-rota-2.git">dicide-part-rota-2</a>: se ha implementado un atributo 'public' que indica si una votación es pública o no, para poder integrarlo con su sistema de votación mediante bots. Este cambio se ha hecho en el módulo de Voting. Además hemos implementado dos métodos de añadir y quitar del censo de la votación pública seleccionada al usuario que está logueado. Esta modificación se ha hecho en el módulo de Census (los métodos son add_user y delete_user_fronm_census).</li>
<li>
<a href="https://github.com/Decide-Part-Rota/decide-part-rota-3.git">El grupo 3 encargado del módulo de autenticación ha implementado para nosotros los atributos de los usuarios edad, género, estado civil y nacionalidad con el fin de que nosotros lo podamos usar a la hora de filtrar a usuarios para añdir al censo.</a>: breve descripción de la integración</li>
<li>
<a href="https://github.com/nombredeusuariodegithub">Nombre-del-equipo</a>: breve descripción de la integración</li>
</ul>
<h2><a id="user-content-resumen-ejecutivo-800-palabras-aproximadamente" class="anchor" aria-hidden="true" href="https://github.com/EGCETSII/Entregables/wiki/Documento-del-proyecto#resumen-ejecutivo-800-palabras-aproximadamente"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2>Resumen ejecutivo</h2>
<p>En primer lugar, los profesores de la asignatura nos pidieron realizar un trabajo en grupo, de los que podíamos escoger tres opciones: desarrollar funcionalidades en Decide, trabajar sobre la plataforma de Innosoft, o un trabajo de investigación con FLARE. Nosotros como equipo de seis integrantes, escogimos realizar Decide.  

Para realizar el trabajo, nos reunimos con otros dos grupos más e hicimos ‘part’. Cabe aclarar que, cada grupo escogió un módulo sobre el que trabajar las nuevas funcionalidades, pero el trabajo estaba abierto por si se querían realizar nuevas tareas de otros módulos. El grupo de ‘Decide-Part-Rota-1’ (El nuestro) se centró en censo, pero implementó tareas de otros módulos como visualización o traducción, el grupo de ’Decide-Part-Rota-2’ se dedicó a cabina de votaciones, y el grupo de ‘Decide-Part-Rota-3 se centró en autenticación. Cada tarea (Si se pueden realizar), posee su correspondiente conjunto de pruebas, ya sean unitarias, de integración con Selenium o de carga con Locust. 

Para empezar a trabajar como equipo, primero realizamos una reunión entre todos los grupos para acordar diversas plantillas (De Pull Request al fork principal, issues y la estrategia de ramificación escogida). En concreto, cada grupo en su fork crea ramas por tarea definida, se revisa por parte de otro miembro que la tarea funcione correctamente y sube los cambios a una rama ‘develop’, antes de hacerlo a ‘main’. Para realizarlo, deben completarse todas las tareas, que se encuentren en ‘develop’, y funcione la aplicación sin problemas. Una vez ocurra esto, los tres grupos hacen una Pull Request al ‘develop’ del repositorio común, se arreglan los posibles conflictos, y se sube una última Pull Request a ‘main’ del repositorio común para entregar el trabajo sin problemas. 

Una vez quedó claro para todos los integrantes de los tres grupos, empezamos a trabajar de forma individual cada grupo en su fork correspondiente. Nosotros en concreto, primero pensamos en las distintas funcionalidades que quisimos plantear de forma que involucraran al resto de grupos para realizar durante el desarrollo o al final, una integración entre todas ellas de forma correcta, y alguna que sólo afectara a nuestro grupo en sí, para que se pudieran llegar a los mínimos exigidos de la asignatura (LoC, issues, tests…). Normalmente, dichas tareas involucraban sólo a dos grupos (Como la creación de una interfaz de usuario tras iniciar sesión) o a sólo un grupo (Creación de gráficas y datos estadísticos).  

Si bien es cierto que al inicio todo parecía ir bien, hubo varios factores que hicieron que el trabajo se fuera retrasando:  

Desconocimiento de tecnologías utilizadas: Aunque ya conociéramos el lenguaje de Python, es cierto que estábamos un poco verdes con proyectos realizados con el framework de Django, por no decir que en otros grupos tuvieron que aprender a utilizar herramientas Software como React. También fue la primera vez que hicimos uso de gestores como Vagrant o CleverCloud (De hecho, este último no lo usamos porque era de pago). 

Falta de ideas para nuevas tareas: Escogimos censo, pero las tareas que había no eran suficientes o presentaban cierta complejidad, por lo que tuvimos que recurrir a pensar nuevas tareas para censo, o lo que finalmente hicimos, realizar tareas de otros módulos (No quiere decir que no hiciéramos nada de censo, de hecho, la exportación de este en formato CSV se realizó sin problemas). 

Las propias jornadas realizadas por la asignatura, los ‘Innosoft Days’, consumieron mucho tiempo de todos los equipos de trabajo, con tal de llegar a las horas mínimas exigidas, además de realización de trabajos de otras asignaturas como PGPI. 

A pesar de todo ello, al final cada miembro (Exceptuando a un compañero, que no pudo gestionar bien la creación de pruebas y tuvo que abandonar la asignatura) logró de forma satisfactoria sobrepasar los mínimos exigidos. Además, es cierto que durante el desarrollo hubo algún que otro conflicto, sobre todo a la hora de utilizar Github, ya que hubo algo de confusión a la hora de redactar las Pull Request por parte de algunos miembros. También a la hora de aceptarlas, y con ello surgió un conflicto interno, el cual fue que un compañero aceptó una Pull Request de una tarea que presentaba un pequeño fallo, y como se quería volver en la rama ‘develop’ a un estado anterior a dicha Pull Request, se realizó un ‘revert’ de la rama, lo que ocasionó un extraño bug en el que los cambios de la tarea en develop ya no estaban, pero dichos cambios ya no se podían introducir de nuevo, es decir, Github ya no dejaba hacer Pull Request para esa rama a ‘develop’. Al final, la única opción fue hacer un ‘rebase’, lo que ocasionó que algunas Pull Request ya aceptadas fueran eliminadas del registro de ramas y, por ende, se duplicaran. Aun así, logramos que el compañero pudiese subir su correspondiente tarea.</p>
<h3><a id="user-content-descripción-del-sistema-1500-palabras-aproximadamente" class="anchor" aria-hidden="true" href="https://github.com/EGCETSII/Entregables/wiki/Documento-del-proyecto#descripción-del-sistema-1500-palabras-aproximadamente"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>Descripción del sistema (1.500 palabras aproximadamente)</h3>
<p>El propósito del proyecto consiste en integrar nuevos cambios realizando un incremento funcional sobre un sistema heredado. En este caso el sistema dado se trata de “Decide”, una aplicación que describe el modelo e implementa funcionalidad básica para realizar votaciones. Dicha aplicación está dividida en distintos módulos con distintas funcionalidades: 

    Census: Este módulo se encarga de gestionar las funciones relacionadas con añadir usuarios a una votación para permitirles votar. Actualmente la aplicación solo deja crear censo desde la vista de administrador que proporciona django detallando el id del votante y el id de la votación. 

    Voting: Responsable de la gestión de votos. Define los atributos que debe tener una votación. También describe la clase ‘question’ que se refiere a la pregunta que debe tener la votación y sus opciones. 

    Visualizer: Gestiona la representación de los resultados obtenidos. 

    Cabina de votación: Interfaz para votar. Este subsistema se encarga de mostrar la interfaz de voto de una votación en concreto, permitiendo al votante votar de la forma más sencilla posible. 

    Post-procesado: Subsistema encargado de gestionar el procesado de los datos resultados de la votación. 

    MixNet: Subsistema encargado del recuento de votos. También lleva a cabo un proceso por el cual desliga a los usuarios de sus votos para que el voto sea anónimo. 

    Autenticación: Subsistema responsable de la gestión de usuarios, sus atributos y sus métodos de registro y logueo. 

Cada módulo tiene un archivo llamado tests.py en el cual prueba las funcionalidades implementadas. También posee cada uno un views.py para definir la lógica de las funcionalidades y plantillas. 

Muchos de los subsistemas tienen relación entre ellos. Está claro que el subsistema de cabina de votación puede verse afectado por los cambios en el de votación. Por ejemplo, si se añade un atributo nuevo a la votación, las interfaces que muestran los datos deberán recoger dicho cambio y ser actualizados. No solo existe la dependencia entre estos dos módulos, también se pueden encontrar en otros dependiendo de la propuesta del incremento. 

Nuestro equipo ha decidido repartir estos módulos de tal forma que cada grupo es responsable de una parte de la aplicación y en caso de que surjan conflictos o dependencias se generen incidencias entre nosotros. Nuestro grupo part-rota-1 ha escogido hacerse cargo del módulo censo, aunque también hemos implementado cambios para el módulo visualizer y voting con el fin de generar más dependencias entre grupo. 

Los cambios que se han desarrollado son: 

    Atributo público para voting: Con el fin de crear votaciones públicas, que son aquellas en las que puede votar cualquier usuario, se ha añadido un atributo boolean al modelo de voting con el fin de diferenciar aquellas privadas de públicas. 

    Crear y eliminar censos por grupo según atributos de usuario: Se ha dividido esta tarea en dos subtareas: una para los atributos de usuario edad y género, y otra para los atributos de nacionalidad y estado civil. Esta funcionalidad permite a los administradores crear muchos censos de forma simultánea o eliminarlos para la misma votación poniendo restricciones a los atributos de los usuarios a añadir o eliminar. Por ejemplo se puede añadir a un grupo de usuarios de edades que seleccione el administrador a partir de un formulario al censo de una votación. Para esta funcionalidad también se ha pedido al grupo Rota 3, encargados del módulo de autenticación, que añadan los atributos necesarios a los usuarios. 

    Usuario logueado puede unirse o eliminarse al censo de una votación pública: Esta funcionalidad consiste en mostrar una vista a los usuarios logueados con las votaciones públicas. Tendrán un botón para unirse al censo en caso de querer votar y en caso de que ya estén en el censo de una votación podrán salir. 

    Crear y eliminar censo: Como administrador se puede seleccionar una votación y un usuario por sus nombres y crear o eliminar el censo determinado. 

    Importar censo desde un fichero csv: Permite al administrador crear censos descritos en un fichero csv. 

    Exportar censo como fichero csv: Permite al administrador exportar los objetos guardados en la base de datos como ficheros csv. 

    Workflow de despliegue: Se ha descrito un workflow para github actions que se efectúa cuando se hace un push a la rama main y tras comprobar que pasa los tests. El workflow crea la imagen con docker compose build y la sube a github. 

    Workflow de tests: Se describe un workflow para la github actions que se efectúa cuando se realiza un push en cualquier rama del repositorio. Dicho workflow comprueba que todos los tests son pasados correctamente además de un análisis estático proporcionado por codacy. 

    Traducción de las vistas al español y al ruso: Se ha implementado una funcionalidad que cambia el idioma de las vistas de la aplicación ofreciendo inglés, español y ruso. 

    Interfaz de inicio: Se ha creado una interfaz a la que el usuario es redirigido una vez se ha logueado. 

    Gráfica con resultados: Imprimir en la vista de los resultados de una votación una gráfica que muestre dichos resultados. 

    Métricas de la votación: Mostrar en la misma vista de los resultados, parámetros como el ganador, el perdedor y los votos de cada opción. 

Se han creado a su vez tests de modelos (aquellos que comprueban el correcto funcionamiento de las clases), unitarios y de selenium para la mayoría de las funcionalidades. </p>
<h3><a id="user-content-visión-global-del-proceso-de-desarrollo-1500-palabras-aproximadamente" class="anchor" aria-hidden="true" href="https://github.com/EGCETSII/Entregables/wiki/Documento-del-proyecto#visión-global-del-proceso-de-desarrollo-1500-palabras-aproximadamente"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>Visión global del proceso de desarrollo (1.500 palabras aproximadamente)</h3>
<p>Debido a que nuestro grupo Rota está compuesto por 3 subgrupos, siendo el mayor grupo registrado hasta la fecha para gran parte de los alumnos de este grupo, hemos intentado ser lo más cuidadosos posibles a la hora de planificar el proceso de desarrollo del proyecto. 

Para comenzar, tenemos que destacar la herramienta GitHub, que ha sido el sistema de control de versiones sobre el cual hemos podido construir la Organización ROTA. Esta se ha subdividido en 1 Repositorio Principal y 3 Repositorios “secundarios” que corresponden a cada uno de los grupos asociados a Rota. En cada subgrupo disponemos de varias ramas:  

-Rama master: corresponde a una versión funcional del producto capaz de ser integrada con el repositorio principal sin presentar ningún error (a priori). 

-Rama develop: corresponde con una versión previa a la versión funcional en la cual se crean tareas a partir de la misma y se van integrando los cambios gracias a las pull request desde cada rama de tarea en particular las cuales son revisadas al menos por otra persona del grupo. 

-Ramas de tareas: como ya se ha introducido anteriormente, cada rama de tarea de crea a partir de develop y una vez terminada se integra el cambio hacia develop. 

La información más detallada acerca de la gestión de ramas se encuentra dentro del diario del equipo, en la estrategia de ramificación. 

Además de dicha estrategia, el grupo Rota definió ciertas directrices a seguir con respecto a ciertos procesos necesarios para el proceso de desarrollo, en concreto: 

-Plantilla de Commits: Seguimos una estructura común para todos los commits dentro de nuestro proyecto, de esta forma podremos identificar cualquier conflicto de código de una forma más rapida y sencilla. 

-Plantilla de Issues: Seguimos una estructura común para todas las issues registradas en Github, de esta forma, la gestión interna de las tareas de cada grupo es mucho más organizada. 

-Plantilla de Pull Requests. Seguimos una estructura común para todas las pull requests registradas en Github, de esta forma, cualquier integración de cambios sobre otra rama es registrada al detalle. 

Para más información relacionada con estas plantillas puede consultar el diario del equipo. 

Por otra parte, cada push a cualquiera de las ramas ha sido testeado automáticamente, esto ha sido gracias a Github Actions, con el cual hemos podido definir un workflow que ejecute test y realiza un análisis estático de código con Codacy. Todas estas comprobaciones realizadas, junto con las revisiones por pares en cada pull request, ha sido de gran ayuda en el proceso de desarrollo ya que hemos podido ir viendo cómo todo se ejecutaba correctamente. 

Si nos adentramos en el desarrollo de código en sí, la herramienta utilizada por cada uno de nuestros integrantes ha sido Visual Studio Code. No tenemos ninguna queja respecto a ella y, como ya podréis saber, es de las mejores herramientas con las que contamos actualmente para producir y gestionar nuestro código fuente. 

Además de las herramientas mencionadas anteriormente, queda un tema importante por abordar. Además de realizar los distintos procesos mencionados anteriormente en Github, gracias a las herramientas Discord y Whatsapp, hemos podido disfrutar de una comunicación satisfactoria entre los distintos integrantes de cada subgrupo de Rota.  

En caso de que quisiésemos realizar una tarea que implicase el trabajo de compañeros de diferentes subgrupos, hemos utilizado tanto las herramientas Whatsapp y Discord para una comunicación más informal entre nosotros, como la herramienta Github, la cual hemos comentado anteriormente y nos aporta grandes características para realizar una gestión del proceso de desarrollo de cualquier tarea. 

Un ejemplo de cambio sería cuando nuestro equipo, Rota-1, quería implementar una funcionalidad que agrupase mediante ciertos atributos la adición de usuarios al censo de una votación. Entonces, nuestro grupo se puso en contacto con el grupo de Autenticación (Rota-2) para que, en una de las tareas que tenían pensadas realizar solo para su grupo, añadiese algunos cambios que nos servirían para realizar la tarea. Para dicha comunicación utilizamos tanto la herramienta de WhatsApp como Discord.  

Una vez acordada cómo sería la tarea, y establecidos (de forma hablada) los tiempos para su realización, procedimos a detallarlos en la herramienta Github. Todo este proceso está explicado en su sección correspondiente (Ejercicio de Propuesta de Cambio). 

Una vez realizados la tarea por parte del grupo de Autenticación (Rota-2), se subieron los cambios al repositorio principal. También, cuando nuestro subgrupo realizó la tarea asignada (se realizó sin los atributos del grupo de autenticación, pero dejándolo todo preparado para cuando se integrasen los cambios) procedió a integrar los cambios al repositorio principal. Una vez todo estaba en la Rama Develop, se creó una rama hotfix para solucionar pequeños problemas y posteriormente se integraron con develop. A falta de incluir el resto de tareas en la rama develop del repositorio principal, tendríamos este cambio en producción. </p>
<h3><a id="user-content-entorno-de-desarrollo-800-palabras-aproximadamente" class="anchor" aria-hidden="true" href="https://github.com/EGCETSII/Entregables/wiki/Documento-del-proyecto#entorno-de-desarrollo-800-palabras-aproximadamente"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>Entorno de desarrollo (800 palabras aproximadamente)</h3>
<p>Todos los miembros del equipo han trabajado en Visual Studio Code en este proyecto.
Para hacer uso de la aplicación solo hay que clonar el repositorio con git clone. Después se deben instalar los requerimientos que están en el fichero requirements.txt con pip install -r requirements.txt. POsteriormente puede crear una base de datos postgres con sudo su - postgres, crear un usuario psql -c "create user decide with password 'decide'" y después crear una base de datos con psql -c "create database decide owner decide". Una vez creada la base de datos podemos modificar el archivo local_settings.py con los datos de esta base de datos recién creada. Finalmente, situarse al nivel de manage.py. Una vez ahí podemos hacer python manage.py runserver para lanzar la aplicación. UNa vez lanzada podemos acceder a ella desde localhost:8000</p>
<p>Si se quiere ejecutar con docker se tiene dos opciones:
<ul>
<li>Situarse en la carpeta docker proyecto y ejecutar docker compose up. Una vez se terminen de crear las imágenes y lanzar los contenedores, podremos acceder desde localhost:8000. En caso de que se quiera entrar dentro del contenedor activo, se puede realizar mediante docker exec -it nombrecontenedor /bin/bash.
<li>Descargarse las tres imágenes docker que están subidas al repositorio remoto de <a href="https://hub.docker.com/repository/docker/decidepartrota/decide_part_rota">DockerHub</a> con docker pull decidepartrota/decide_part_rota y cambiando el tag a decide_web, decide_nginx y decide_postgres y ejecutarlas mediante docker run.</ul>
</p>
<p>
También se puede ejecutar con Vagrant situándose dentro de la carpeta Vagrant y ejecutando vagrant up. Una vez arrancada la máquina virtual, podemos acceder a la aplicación desde localhost:8080. También podemos acceder al interior de la máquina virtual mediante vagrant ssh, donde nos encontraremos la carpte decide con el código en su interior. Una vez se quiera parar la máquina virtual se debe realizar vagrant halt, y si se quiere destruir vagrant destroy (siempre que esté completamente apagada).
</p>
<h3><a id="user-content-ejercicio-de-propuesta-de-cambio" class="anchor" aria-hidden="true" href="https://github.com/EGCETSII/Entregables/wiki/Documento-del-proyecto#ejercicio-de-propuesta-de-cambio"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>Ejercicio de propuesta de cambio</h3>
<p>Como grupo en una reunión que se llevó a cabo el día 19/11/2022, de la que se levantó acta en el documento “Diario de Equipo”, se tomó la decisión de realizar dos tareas o issues de parecido similar, ambas con la etiqueta de enchacement ya que son una funcionalidad. Estas dos tareas consisten en implementar dos funcionalidades que permita solamente al administrador añadir un grupo de personas que cumplan una condición a un censo. Para ello necesitamos que estos atributos existan (edad, estado civil, género y nacionalidad) y de eso se encarga el grupo de Autenticación (decide-part-rota-3). 

Tal y como tenemos definido en nuestro proceso de gestión de incidencias tenemos que abrir una issue en el fork común a los tres grupos que conforman el part (decide-part-rota-main), pidiendo al grupo encargado del módulo de authentication que añada los atributos mencionados anteriormente. Esto se haría mediante la interfaz de GitHub, siguiendo la “plantilla de issues” que contiene lo siguiente: un título único en este caso “Rota1-002-Atributo sexo y año de nacimiento registro usuario” y “Rota1-003-Atributo estado civil y nacionalidad registro usuario” (ya que se decidió dividir en dos tareas), el tipo de issue y la prioridad, ambas especificadas en el apartado de labels, y una breve descripción de la issue según el tipo (enchacement, bug, question). 

Una vez el grupo de authentication haya implementado sus cambios, realizará una release, es decir, una pull request de la develop de su repositorio a la master de su repositorio, quedando así en master aquello que quedará integrado con lo nuestro. Posteriormente hará otra pull request de la rama master del repositorio de decide-part-rota-3 a la develop del fork común. 

Seguidamente nos traemos los cambios con otra pull request desde la develop del fork común a la rama develop de nuestro repositorio (decide-part-rota-1). Los encargados de hacer las issues se crearán una rama, a partir de develop, con el identificador único de la issue asociada, que ya tendrá los cambios del otro equipo integrado. Después, de que cada responsable de la tarea haya modificado los archivos correspondientes, mandará estos al stage con el comando: “git add .” (teniendo en cuenta que no se suben todos aquellos archivos a los que se hacen referencia en .gitIgnore), posteriormente realizará un commit, con el comando: “git commit” y se abrirá una plantilla a seguir para realizar el commit (que contiene el tipo: fix, feat, test. Y una breve descripción). Luego se subirá a la rama remota en cuestión con un “git push”. 

Posteriormente se hará una pull request de estas ramas dedicadas que se mergearán con develop, comprobando que se ejecuta correctamente el workflow que compila la aplicación y que los test funcionan correctamente. Además de comprobar que el análisis estático de Codacy es correcto. Se aplicará la revisión por pares y el revisor se asegurará de los antes mencionado. 

Una vez tengamos las funcionalidades ya implementadas en la rama develop de nuestro repositorio, realizaremos otra pull request de develop a main de nuestro fork. Luego otra pull request desde la master de nuestro repositorio a la develop del fork común (decide-part-rota-main), que deberá ser revisada por dos personas, una perteneciente al menos a uno de los otros grupos. 

Cuando ya se tenga el producto final y sin fallos, se hará una pull request de la develop a la master del fork común. </p>
<h3><a id="user-content-conclusiones-y-trabajo-futuro" class="anchor" aria-hidden="true" href="https://github.com/EGCETSII/Entregables/wiki/Documento-del-proyecto#conclusiones-y-trabajo-futuro"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>Conclusiones y trabajo futuro</h3>
<p>Hemos concluido que es igual de importante definir una correcta gestión de la integración entre los diferentes grupos, que realizar la funcionalidad en sí. Con el establecimiento de un modelo sobre el que sepamos trabajar y sea efectivo, evitaremos muchísimos errores y conflictos.  

Es imprescindible establecer una buena estrategia de ramificación. Esto es un punto crítico, ya que no sólo podemos hacer que fracase nuestro proyecto, sino que podemos fastidiar al resto de grupos de part, por una mala integración. 

Igual de importante es establecer una plantilla de pull request debido a que la ausencia de esta sería todo un gran descontrol que podría retrasar el proyecto en gran medida, además de que facilita mucho la revisión por pares de las pull request. Esto no serviría de nada si no tuviésemos una buena plantilla de commits, ya que estos indican que es lo que se ha cambiado en cada push. 

Todo lo anterior, junto con una buena gestión del código fuentes (mediante GitHub), una buena gestión de equipo y un buen proceso de gestión del despliegue, es imprescindible para una buena evolución de y gestión de la configuración. 

Propuestas para el año que viene: 
<ul>

<li>Añadir una barra de navegación para el módulo de censo, para poder acceder a las funcionalidades implementadas sin necesidad de escribir en la URL.</li>

<li>Automatización de respuestas en preguntas repetidas. Por ejemplo: tengo Votación1, con la pregunta ¿Qué prefieres? Gato o perro. Si hay una votación diferente, es decir, Votación2, con la misma pregunta, se guarde la respuesta del usuario logueado. </li>

<li>Implementar un sistema de valoración que califique la votación. </li>

</ul>
</p>
