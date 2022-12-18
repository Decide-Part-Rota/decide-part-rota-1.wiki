# Diario del Equipo 

***

## Nombre del equipo:
decide-part-rota-1 

## Miembros del equipo: 
* Rafael Estrada Ornedo, 
* Artemio Rodríguez Asensio, 
* José Luis Pérez Santacruz,	 
* Víctor Soto Berenguer, 
* Francisco Javier Borrego Caraballo, 
* Francisco de Paula Orozco Bernárdez-Zerpa

***

## Actas de Reuniones 
**Acta 2022-01**

**Fecha de reunión:** 18/11/2022 

**Tipo de reunión:** reunión general de los 3 equipos 

**Asistentes:** 

* Víctor Soto Berenguer 

* José Luis Pérez Santacruz 

* Artemio Rodríguez Asensio 

* Miembros de decide-part-rota-2: Pablo José Robledo Campa 

* Miembros de decide-part-rota-3: Alfonso Cadenas Morales y Abraham Cobelo Galindo 

**Acuerdos tomados:** 

* Acuerdo 2022-01-01: Acordada plantilla de Commits para usar. 

* Acuerdo 2022-01-02: Acordado procedimiento de registro de issues. 

* Acordado 2022-01-03: Acordado procedimiento de Pull Requests. 

* Acordado 2022-01-04: Acordado procedimiento de gestión de incidencias. 

* Acordado 2022-01-05: Acordada estrategia de ramificación y forks. 

***

**Acta 2022-02** 

**Fecha de reunión:** 19/11/2022 

**Asistentes:**  

* Rafael Estrada Ornedo 

* Víctor Soto Berenguer 

* Artemio Rodríguez Asensio 

* Francisco Javier Borrego Caraballo 

* José Luis Pérez Santacruz 

* Francisco de Paula Orozco Bernárdez-Zerpa 

    En la segunda parte de la reunión se unieron los miembros de decide-part-rota-3 Alfonso Cadenas Morales y Abraham Cobelo Galindo para la resolución de algunas dudas 

**Acuerdos tomados:** 

* Acuerdo 2022-02-01: redacción de incidencias del módulo de censo que afecta al módulo de autenticación. 

* Acuerdo 2022-02-02: redacción de incidencias del módulo de traducciones, que se ve afectado por el módulo de cabina de votación. 

* Acuerdo 2022-02-03: redacción de incidencia sobre la interfaz de usuarios registrados. 

* Acuerdo 2022-02-04: redacción de incidencia sobre el módulo de votación, que afecta al módulo de cabina de votación. 

* Acuerdo 2022-02-05: acordado método de trabajo sobre ramas. 


***


**Acta 2022-03**

**Fecha de reunión:** 24/11/2022 

**Asistentes:**  

* Víctor Soto Berenguer 

* Rafael Estrada Ornedo 

* Artemio Rodríguez Asensio 

* Francisco Javier Borrego Caraballo 

* José Luis Pérez Santacruz 

* Francisco de Paula Orozco Bernárdez-Zerpa 

**Acuerdos tomados:** 

* Acuerdo 2022-03-01: comprobación de todo el trabajo realizado 

* Acuerdo 2022-03-02: arreglo de errores 

* Acuerdo 2022-03-03: despliegue de la aplicación 


***


**Acta 2022-04**

**Fecha de reunión:** 17/12/2022 

**Asistentes:**  

* Víctor Soto Berenguer 

* Francisco de Paula Orozco Bernárdez-Zerpa 

* Alfonso Cadenas Morales (decide-part-rota-3) 

**Acuerdos tomados:** 

* Acuerdo 2022-04-01: consulta sobre fallo por una dependencia de autenticación. 


***
 
**Acta 2022-05**

* Fecha de reunión: 18/12/2022 

* Asistentes:  

* Víctor Soto Berenguer 

* Francisco de Paula Orozco Bernárdez-Zerpa 

* Rafael Estrada Ornedo 

* José Luis Pérez Santacruz

**Acuerdos tomados:**

* Acuerdo 2022-05-01: pasar todos los cambios ya completos y funcionales al fork principal. 


***
**Acta 2022-06**

* Fecha de reunión: 18/12/2022 

* Asistentes:  

* Víctor Soto Berenguer 

* Francisco de Paula Orozco Bernárdez-Zerpa 

* Miembros del grupo decide-part-rota-3: José Manuel Martín Luque y Alfonso Cadenas Morales

**Acuerdos tomados:**

* Acuerdo 2022-06-01: poner en común cambios

* Acuerdo 2022-06-02: arreglo docker


Resumen de total de reuniones empleadas en el equipo 

    Total de reuniones: 6

    Total de reuniones presenciales: 0 

    Total de reuniones virtuales: 6

    Total de tiempo empleado en reuniones presenciales: 0 

    Total de tiempo empleado en reuniones virtuales: 32 horas 

 
## Plantilla de Commits 

La plantilla de Commits acordada por los tres equipos de decide-part-rota es la siguiente:

type: description

[optional body]

(Important this is template to be erase before you do a commit. DO NOT FORGET TO ERASE ALL THE INFO IN THIS TEMPLATE!)

Types of type:

	-fix: this commit patches a bug in your codebase

	-feat: this commit introduces a new feature to the codebase

	-test: this commit introduces new test for a funtionality in the codebase

description: An usuful an short summary  of the work done in the commit

body: A more in depth description of the new functionality (optional)
 

## Procedimiento de Registro de Issues

Titulo 

	[RotaX-YYY-Funcionalidad]

	[RotaX-YYY]==>(Id)

	Siendo X el numero del grupo al que pertenece la Issue, YYY es un número individual asignado para la issue y "Funcionalidad" el titulo de la issue en si el cual debe ser descriptivo.

Labels Tipo

	-Bug: Para reportar algún fallo dentro de la aplicación

	-Question: Para preguntar por alguan dudad del funcionamiento de alguna funcionalidad

	-Enhancement: Para solictar el desarrollo de una nueva funcionalidad.

Labels Prioridad

	-Urgent: Realizar la tarea lo más rápido posible dentro de un margen de 24 horas  

	-Medium: Realizar la tarea dentro de un margen de 3 días

	-Low: Realizar la tarea dentro de un margen 5 días.

Descripción según el tipo de Label

	-Bug
		-Información sobre el entorno de la configuración 

		-Cual es el error?

		-Cuales son los pasos para replicar dicho error?

 		-Posibles soluciones aplicar (opcional)

	-Question

		-Contexto de la pregunta

		-Enunciado de la pregunta

	-Enhancement

		-Descripción de la nueva funcionalidad

		-Módulo a los que afecta

		-Indicación de los cambios a introducir en los otros modulos 

## Procedimiento de Pull Requests 
Plantilla para las PR al fork principal
	
	Id

	-RotaX-ZZZ Siendo X el numero del grupo al que pertenece la PR y ZZZ el número individual asigando a la pr
	
	Descripción

	-Descripción de la funcionalidad implementada
	
	Resumen

	-Línea de ejcución de los cambios introducidos

	-Enumerar impacto en otros módulos, cuando sea posible y estimable 
	
	Cambios

	-Listado de los cambios introducidos
	
	Notas(Opcional)

	-Notas Adicionales
 

## Estrategia de ramificación y forks 

Fork Principal (Proyecto Común)

-main/master: 

	Descripción: Rama principal del proyecto común sobre la que se despliega la aplicación

-develop:

	Descripción: Rama principal de desarrollo del proyecto
	Donde hacen PR: Hacen pr a la rama develop del Fork Principal

-hotfix:

	Nombre de la Rama: hotfix-[RotaX-ZZZ] (Id de la Pr)

Nota para aceptar los merges que venga desde las ramas main de los particulares a la develop del principal la pr debe de haber sido verificada por parte de un responsable de los otros grupos. Asi mismo para mergear de esta rama a master se debe verificar que la aplicación funciona correctamente por parte de todos los responsables de los grupos, en caso de no ser asi se debe de abrir uan rama tipo hotfix para arreglarlo.

Fork Particulares

-main/master:

	Descripción: La rama principal del proyecto sobre la que se despliega la aplicación
	Donde hacen PR: Hacen pr a la rama develop del Fork Principal

-develop:

	Descripción: La rama principal de desarrollo del proyecto
	Donde hacen PR: Esta ramas hacen pr a la rama de main/master del fork particular

-Features

	-Nombre de la Rama: El nombre de la rama deberá seguir la pauta del Id de la Issue, es decir [RotaX-YYY]
	-Descripción: Ramas designadas para el desarrollo de las distintas funcionalidades
	-Donde Hacen PR: Estas ramas hacen pr a la rama develop del fork particular 

Nota para aceptar el Merge de una rama feature a la rama develop debe de haber sido revisada a conciencia por porte de otro miembro del mismo grupo. A su vez para mergear la rama develop a la main todo el grupo debe indicar que está de acuerdo con el incremento creado.
 

## Tareas e Incidencias 

Las tareas están definidas por medio de las Issues. 

- Rota1-001-Interfaz de censo con email (Víctor Soto Berenguer): Esta tarea incluye crear una interfaz de usuario para el censo, es decir, poder añadir un usuario a una votación concreta a través de una GUI. Además, se añadirá al usuario a la votación a través de su correo electrónico, en lugar de por id. Para ello, los usuarios deben poder registrarse con correo electrónico. 

- Rota1-002-Grupos en censo para filtrado y agrupado por edad y género (Rafael Estrada Ornedo): Esta tarea se basa en la creación de distintos filtros y agrupaciones los cuales deben complementar la funcionalidad de Censo que se encuentra actualmente creada en el proyecto Decide. Para que dicha tarea sea llevada a cabo al 100% es necesario que se añadan los nuevos campos Edad y Género en el registro de usuarios. Para ello se ha creado una incidencia en el fork común llamada Rota1-002- Atributo sexo y año de nacimiento usuario registrado dirigida al grupo encargado del módulo de autenticación. 

- Rota1-003-Grupos en censo para filtrado y agrupado por estado civil y nacionalidad (José Luis Pérez Santacruz): Descripción: Esta tarea se basa en la creación de distintos filtros y agrupaciones los cuales deben complementar la funcionalidad de Censo que se encuentra actualmente creada en el proyecto Decide. Para que dicha tarea sea llevada a cabo al 100% es necesario que se añadan los nuevos campos Organización y Nacionalidad en el registro de usuarios. Para ello se ha creado una incidencia en el fork común llamada Rota1-003- Atributo estado civil y nacionalidad usuario registrado dirigida al grupo encargado del módulo de autenticación. 

- Rota1-004-Hacer la interfaz traducible (Artemio Rodríguez Asensio, Francisco de Paula Orozco Bernárdez-Zerpa): implementar traducción en las vistas que se indiquen. 

- Rota1-005-Votaciones públicas (Francisco de Paula Orozco Bernárdez-Zerpa): implementación de votaciones públicas a las que un usuario cualquiera puede acceder y participar.  

- Rota1-006-Acceso a una votación pública (Francisco de Paula Orozco Bernárdez-Zerpa). 

- Rota1-007-Interfaz de inicio para usuarios registrados (Francisco Javier Borrego Caraballo): implementación de una interfaz para usuarios registrados. 

- Rota1-008-Configuración del entorno (Rafael Estrada Ornedo): Configurar el proyecto para su correcto desarrollo. Consiste en crear el fichero local_settings.py y cambiar el requirements.txt. 

- Rota1-009-Configuración del workflow (Rafael Estrada Ornedo): Se trata de configurar el proyecto según lo visto en la práctica 3, creando un workflow de integración continua. 

- Rota1-010-Tests de la interfaz de usuario de censo (Victor Soto Berenguer): Implementación de tests de vista para probar la interfaz de usuario implementada en Rota1-001. 

- Rota1-011-Realizar traducción (Francisco de Paula Orozco Bernárdez-Zerpa): traducción de las vistas disponibles del proyecto. 

- Rota1-012-Importación y Exportación de Censo (Víctor Soto Berenguer): Implementación de importación y exportación de censo desde/a fichero csv a través de la interfaz de usuario 

- Rota1-013-Tests de importación y exportación de censo (Víctor Soto Berenguer): Implementación de los tests para importación y exportación de censo. 

- Rota1-014-Agrupación de la funcionalidad propuesta en las issues Rota1-002 y Rota1-003 (Rafael Estrada Ornedo y José Luis Pérez Santacruz) 

- Rota1-016-Solución problemas tests (Víctor Soto Berenguer): solución de problemas en los tests al añadir un nuevo atributo a las votaciones y no tener un valor por defecto para que no haya conflicto. 

- Rota1-015-Arreglar problemas con locale (Artemio Rodríguez Asensio). 

- Rota1-016-Solución problemas tests (Víctor Soto Berenguer): 

- Rota1-017-Adaptar todas las html a la interfaz traducible (Artemio Rodríguez Asensio): 

- Rota1-018-Subir cambios a main. (Rafael Estrada Ornedo) 

- Rota1-019-Preparación Vagrant (Víctor Soto Berenguer): Preparación del sistema para el despliegue con vagrant. 

- Rota1-021-Pintado de gráficas y estudio de datos (Francisco Javier Borrego Caraballo): Implementación de una interfaz con diferentes gráficas que muestran datos sobre las votaciones realizadas por los usuarios. 

- Rota1-022-Grupos para censo (Estado Civil y Nacionalidad) versión borrado(José Luis Pérez Santacruz): Implementación de funcionalidad de borrado para los atributos aportados por el subgrupo de autenticación. 

- Rota1-023 Mergear cambios de Develop a Master- (José Luis Pérez Santacruz) Para comenzar con el proceso de integración continua, se mergean los cambios introducidos hasta el momento de la rama de tareas (develop) a la rama main de nuestro fork 

- Rota1-024 Mergear cambios de Rota1 master a Rota:Main develop - (José Luis Pérez Santacruz) Un paso más para el proceso de la integración continua. Procedemos a integrar los cambios con el repositorio principal del proyecto. 

- Rota1-025-Actualización del workflow de GitHub Actions (Victor Soto Berenguer): se ha actualizado el workflow de GitHub Actions para añadir el despliegue automático a DockerHub. 

- Rota1-026 Integrar cambios de Master a Develop - (José Luis Pérez Santacruz) Una vez integrados los cambios con el repositorio principal y traidos también a la rama main de nuestro repositorio, nos los traemos a la rama develop para poder tener dichos cambios cuando creemos nuevas tareas a partir de la rama develop. 

- Rota1-027 Test de agregación de usuarios a censo por Estado Civil y Nacionalidad - (José Luis Pérez Santacruz) Se realizan los test tanto unitarios como de vistas (selenium) de la funcionalidad de agregar usuarios al censo por estado civil y por nacionalidad. 

- Rota1-028 Test de borrado de usuarios del censo (Estado Civil y Nacionalidad) -(José Luis Pérez Santacruz) Se realizan los test tanto unitarios como de vistas (selenium) de la funcionalidad de borrar usuarios al censo por estado civil y por nacionalidad. 

- Rota1-029-Tests de creación de censos por atributos de edad y género de usuarios (Rafael Estrada Ornedo): Implementar tests para esta funcionalidad ya que faltaban. Los test son unitarios y de Selenium. 

- Rota1-030- Tests de vista de agregado y eliminado de censo (Victor Soto Berenguer): Implementación de tests de agregado y borrado de censo usando Selenium. 

- Rota1-031-Tests de vista de importación y exportación de censo (Víctor Soto Berenguer): Implementación de tests de importación y exportación de censo con ficheros csv usando Selenium. 

 - Rota1-032 Crear censos de votaciones públicas (Francisco de Paula Orozco Bernárdez-Zerpa): Implementación de una nueva funcionalidad que te permite añadir al usuario logueado al censo de una votación pública en la que no participa. 

-  Rota1-033-Test de pintado de gráficas y estudio de datos (Francisco Javier Borrego Caraballo): Implementación de tests para pintado de gráficas y estudio de datos. 

-  Rota1-034-Vista inicio posterior inicio sesión (Francisco Javier Borrego Caraballo): Enlace de interfaz de usuario registrado a la cuál poder redirigir una vez se hagan nuevos registros o se inicie sesión. 

- Rota1-035-Error al lanzar la imagen docker por un problema de autenticación (Victor Soto Berenguer)(Issue del repositorio main): está Issue es una incidencia en el fork principal para preguntar sobre un fallo en una dependencia de autenticación. 

- Rota1-035 Test de votación con atributo público (Francisco de Paula Orozco Bernárdez-Zerpa): implementación de tests para creación de votaciones públicas y no públicas. 

- Rota1-036 Tests crear censos de votaciones públicas (Francisco de Paula Orozco Bernárdez-Zerpa): implementación de tests para añadir y eliminar al usuario del censo de votaciones públicas. 

- Rota1-037-Datos estadísticos para votaciones (Francisco Javier Borrego Caraballo): Implementación de estudio estadístico para una votación concreta. 

- Rota1-038-Eliminar del censo por atributos de usuario edad y género (Rafael Estrada Ornedo): Implementar la funcionalidad y los tests asociados. 

- Rota1-039-Test de datos estadísticos para votaciones (Francisco Javier Borrego Caraballo): Implementación de tests para datos estadísticos para votaciones. 

- Rota1-040 Botón para vista de votaciones públicas (Francisco Javier Borrego Caraballo): Crear un acceso a la vista "/voting/listadoVotaciones", para que así el usuario puede acceder a las votaciones públicas en las que participa para darse de alta o baja. 

- Rota1-041 Traducción de la interfaz de usuario logueado al español (Francisco de Paula Orozco Bernárdez-Zerpa): Realizar traducción de la vista de interfaz de usuario logueado. 

- Rota1-042-Correción test census y visualizer (Francisco de Paula Orozco Bernárdez-Zerpa): solución de error al ejecutarse el build en los tests. 

- Rota1-043-Traducción de vistas de gráficas al español y algunas vistas (Francisco de Paula Orozco Bernárdez-Zerpa): traducir la interfaz de usuario al español. 

- Rota1-044 Test de traducción de español a inglés (Francisco de Paula Orozco Bernárdez-Zerpa): implementación de un test que traduce la vista "voting/listadoVotaciones" del español, al inglés. 

- Rota1-045-Subir cambios a main desde develop (Rafael Estrada Ornedo). 

- Rota1-046-Fix codacy issues. Corrige los errores reportados por codacy static analysis de la rama develop. (Rafael Estrada Ornedo). 

- Rota1-047-Mergear los cambios de Rota1 Master a rota:main develop (Rafael Estrada Ornedo). 