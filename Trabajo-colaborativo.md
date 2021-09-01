En la presente sección, se presenta un resumen de cómo subir contenido al repositorio oficial del proyecto grupal a través de esta herramienta.

1. El dueño del repositorio oficial cree el repositorio en su cuenta personal. 
2. Los desarrolladores del proyecto, exceptuando al dueño, creen un _fork_ del proyecto haciendo clic sobre el botón `fork` del repositorio oficial.

_NOTA:_ `fork` es una copia del repositorio oficial.
        `branch` es una rama de trabajo individual.

# 1. Clonar repositorio

Se debe clonar el repositorio para generar un repositorio local en el ordenador personal.


1. Copiar el `<url_oficial>`.
2. Abrir la terminal en una dirección de interés y utilizar el comando:
>    `git clone <url_oficial>`

Ejemplo `<url_oficial>`: `https://github.com/MillerSamqC/Project-CoWork`

# 2. Administrar repositorio local

Se gestiona la __primera vez__ el repositorio para vincular la cuenta "personal" (fork - copia) y crear ramas de trabajo (_branch_).

1. Abrir la terminal en una dirección de interés.
2. (Opcional) Observamos direcciones remotas a través del comadno:

>    `git remote -v`

3. Crear conexión con el fork personal.

>    `git remote add fork <url_fork_personal>`

Ejemplo de `<url_fork_personal>`: `https://github.com/jdarguello/Project-CoWork`

4. Crear rama de trabajo personal y acceder a ella:

>   `git checkout -b <nombre_rama_trabajo>`

# 3. Generar `pull request`

El comando _pull request_ permite subir contenido a la rama `master` del repositorio oficial. Teniendo un desarrollo particular que consideramos listo para subir al repositorio oficial, se emplean los comandos:

1. Añadir contenido:

>    `git add .`

2. Comentar el desarrollo efectuado:

>   `git commit -m "comentario"`

3. Subirlo a la rama de trabajo en el repositorio _copia_:

>   `git push fork <nombre_rama_trabajo>`

4. Acceder al repositorio copia y solicitar el `pull request`.