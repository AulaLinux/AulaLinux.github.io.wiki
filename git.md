Esta guía pretende hacer una introducción rápida al servicio de control de versiones git, no es ni mucho menos una guía definitiva ni oficial. El propósito de esta guía es de consulta rápida y no de documentación.

## Instalación

* Linux: `sudo apt-get install git`
* Windows & Mac: [Git Download](http://git-scm.com/download/)

## Comandos básicos

### Estado

`git init`
Este comando permite iniciar un repositorio en un directorio

`git status`
Nos permite ver el estado de nuestro rama, si hay archivos modificados y qué posibles acciones debemos hacer para que todo vaya bien.

`git log`
Muestra un historial de los cambios hecho en el repositorio, nos dice el nombre y el correo de la persona que hizo cada cambio y un hash por si queremos referirnos a el con comandos de git.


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

### Ramas

`git branch`
Muestra las ramas del repo y marca con un '*' en cual te encuentras

`git checkout "nombre_rama"`
Con este comando saltamos de una rama a otra, en nuestro directorio ahora tendremos la versión más actualizada de la rama objetivo del comando.

`git checkout -b "nombre_rama"`
Crea una rama nueva a partir de la rama donde te encuentras.

`git merge`
Permite "juntar" dos ramas. Si nos situamos en una rama y hacemos merge con otra, el resultado será que en la rama donde nos hemos situado tendremos los cambios efectuados en la rama objetivo. Por ejemplo:
`git checkout master`
`git merge rama_objetivo`
Tendremos como resultado los cambios de la rama objetivo en nuestro rama master.

### Servidor

`git pull`
Este comando nos permite bajarnos la última versión del servidor. Generalmente nos bajamos la versión de la rama en la que estemos situados, pero también podemos hacer referencia al origen de la rama:
`git pull origin "nombre_rama"`

`git push`
Es el análogo del comando anterior, solo que este sirve para subir los cambios a la rama deseada del repositorio. Si quieres enviar tu rama maestra (master) a tu servidor origen (origin), ejecutarías esto para enviar tu trabajo al servidor:
`git push origin master`

`git clone`
"clonamos" en el directorio donde estemos situados cuando ejecutamos el comando. El comando debe incluir la referencia al repositorio, normalmente una URL, por ejemplo:
`git clone https://github.com/AulaLinux/AulaLinux.github.io.git`
Clonaría este repositorio en un directorio. Con clonar nos referimos a hacer una copia exacta de lo que hay ahora mismo, esta copia es totalmente funcional con los comandos de git anteriormente comentados.


### Deshaciendo cambios


## Referencias

Por favor, consulta la [página oficial de git](http://git-scm.com/) donde encontrarás una documentación más amplia y profunda sobre git.

### Consulta

http://librosweb.es/pro_git/

http://pcottle.github.io/learnGitBranching/

### Tutoriales
http://try.github.io/levels/1/challenges/1

https://www.codeschool.com/courses/try-git