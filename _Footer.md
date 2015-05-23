--------------
Git
-----------
Git es un sistema de control de versiones, pensado para almacenar grandes o pequeños proyectos; además fue creado pensando en la eficiencia y la confiabilidad del mantenimiento de versiones de aplicaciones cuando éstas tienen un gran número de archivos de código fuente; también Git almacena y modela la información de forma muy diferente a otros sistemas de control de versiones, a pesar de que su interfaz sea bastante similar.
Git es diferente a otros VCS (sistema de control de versiones); esa diferencia se puede analizar en cómo es que Git modela sus datos; ya que, Git modela sus datos más como un conjunto de instantáneas de un mini sistema de archivos; cada vez que se confirma un cambio, o se guarda el estado de un proyecto en Git, él básicamente hace una foto del aspecto de todos los archivos en ese momento, y guarda una referencia en ese  instante. 
--------------------
Los tres estados
------------------
Git tiene tres estados principales en los que se pueden encontrar tus archivos: 
-	Confirmado (committed) significa que los datos están almacenados de forma segura en la base local.
-	Modificado (modified) significa que se ha modificado el archivo pero todavía no se ha confirmado a la base de datos.
-	Preparado (staged)  significa que se ha marcado un archivo modificado en su versión actual para que vaya en tu próxima confirmación.
Esto nos lleva a las tres secciones principales de un proyecto de Git: 
-	El directorio de Git (Git directory), es donde Git almacena los metadatos y la base de datos de objetos para un proyecto; además es lo que se copia cuando clonas un repositorio desde otro ordenador.
-	El directorio de trabajo (working directory), es una copia de una versión del proyecto; estos archivos se sacan de la base de  datos comprimida en el directorio Git, y se colocan en disco para que se pueda usar o modificar.
-	El área de preparación (staging area), es un sencillo archivo, generalmente contenido en tu directorio de Git, que almacena información acerca de lo que va a ir en la próxima confirmación.
------------------- 
Ventajas de Git:
--------------------
-	Fusiona archivos
-	Es distribuido; es decir, esta diseñado para que un equipo de trabajo o varias personas puedan contribuir el mismo proyecto; ya que, cada uno de los usuarios tiene un clone del código del proyecto.
-	Guarda una línea de tiempo a través de los commit que se va haciendo.
------------------- 
GitHub
------------------------
GitHub es una plataforma de desarrollo colaborativo de software para alojar proyectos utilizando el sistema de control de versiones Git; es decir, GitHub es un hosting o repositorio de Git. Hay una parte gratuita para alojar proyectos en repositorios públicos; es decir cualquier persona puede leer o ver el código que se ha almacenado en el repositorio, también hay repositorios privados (se paga) en la que solo el usuario puede indicar quien puede leer algún proyecto almacenado. 
En la actualidad, GitHub es mucho más que un servicio de alojamiento de código; además de ésta, te ofrecen varias herramientas útiles para el trabajo en equipo. Entre ellas, cabe destacar:

-	Una wiki para el mantenimiento de las distintas versiones de las páginas.
-	Un sistema de seguimiento de problemas que permiten a los miembros de tu equipo detallar un problema con tu software o una sugerencia que deseen hacer.
-	Una herramienta de revisión de código, donde se pueden añadir anotaciones en cualquier punto de un fichero y debatir sobre determinados cambios realizados en un commit específico.
-	Un visor de ramas donde se pueden comparar los progresos realizados en las distintas ramas de nuestro repositorio.
