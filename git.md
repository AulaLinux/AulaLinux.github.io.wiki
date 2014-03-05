## Instalación

* Linux: `sudo apt-get install git`
* Windows: 

## Comandos básicos

### Estado y Ramas

`git init`
Este comando permite iniciar un repositorio en un directorio

`git status`
Nos permite ver el estado de nuestro rama, si hay archivos modificados y qué posibles acciones debemos hacer para que todo vaya bien.

`git log`
Muestra un historial de los cambios hecho en el repositorio, nos dice el nombre y el correo de la persona que hizo cada cambio y un hash por si queremos referirnos a el con comandos de git.

`git branch`
Muestra las ramas del repo y marca con un '*' en cual te encuentras

`git checkout -b "nombre_rama"`
Crea una rama nueva a partir de la rama donde te encuentras


### Cambios

`git add (opción)`
Este comando añade los archivos deseados al repositorio, debe concatenarse con alguna opción, por ejemplo:
* `--all`|`.` Añade todo lo que todavía no esté añadido. 
* "nombre_archivo | directorio/" Añade el archivo o el directorio en concreto que queramos
* "expresión regular" Podemos hacer referencia a los archivo por sus expresiones regulares: \*.c, \*.java, \*.\*, etc.

`git commit`
Cuando hayamos hecho los cambios o modificaciones deseadas, confirmamos los cambios con este comando. Generalmente nos pide que incluyamos un comentario sobre el motivo del commit, muy importante si queremos saber qué cambios se han ido haciendo a lo largo del proyecto.
Podemos ahorrar escribiendo el commit de las siguientes formas:
* `git commit -m "mensaje"` Confirma los cambios que se hayan hecho en los archivo e incluye el mensaje.
* `git commit -am "mensaje"` Si además de cambios has introducido nuevos ficheros, con este comando podrás añadirlos directamente y además hacer un commit.


### Servidor

`git pull`
Este comando nos permite bajarnos la última

