Cuando deseas trabajar en un proyecto personal, el desarrollo en ramas es opcional y lo único de lo que debes preocuparte es por el enlace de tu repositorio. En el primer capítulo, se te mostrará el resumen de cómo elaborar un _repositorio local_; en el segundo hablaremos de cómo generar un token de autenticación en GitHub; en el tercero sobre cómo subir información al repositorio web en GitHub; y en el cuarto se resume cómo importar información del repositorio web al repositorio local.

# __1. Repositorio local__

El repositorio local se trata de una carpeta en tu ordenador personal en dónde tendrás todos los documentos de trabajo de tu repositorio web y en dónde trabajarás directamente en tu trabajo individual. Para crear un repositorio local, lo único que debes hacer es:

1. Crear una carpeta en una ubicación de interés.
2. Copias la dirección de la carpeta. Por ejemplo: `C:\Users\juand\Desktop\Trabajo\Misión TIC\Software`.
3. Abres la terminal y empleas el comando:

>    `cd <dir_rep_local>`

`cd` significa _"change directory"_, o en español: cambio de directorio.

4. Inicializa el repositorio local con el comando:

>    `git init`

5. Se conecta el repositorio local con la web mediante el comando:

>    `git remote add origin <url_repo>`

Un ejemplo de la `<url_repo>` sería: `https://github.com/jdarguello/Ciclo2_Java`

En este punto, ya tienes creado el repositorio local y estará conectado con el repositorio web.

# __2. Generar token__

El token es un código que permite autenticar al usuario que intente manipular el repositorio web subido en GitHub. Es requerido para poder subir y descargar contenido. 

1. Abres tu cuenta personal en GitHub.
2. Ubicas el avatar en la zona de la derecha de la pantalla.
3. Abres la opción 'Settings'.
4. Buscas y accedes a la opción 'Developer settings'.
5. Te diriges a la opción 'Personal access tokens'.
6. Generas un nuevo token con la opción 'Generate new token'.
7. Especificas los datos y los permisos del token y presionas sobre el botón 'Generate token'.

# __3. Subir contenido__

Al comando que permite subir contenido se le conoce como _"push"_ en el lenguaje Git. Para subir contenido necesitas dos cosas: primero, tener actualizado el repositorio local con el contenido del repositorio web; es decir, que los dos estén en la misma versión. Y segundo, que el repositorio local esté conectado con el repositorio web (como se explicó en el primer capítulo).

1. Copias la dirección de la carpeta. Por ejemplo: `C:\Users\juand\Desktop\Trabajo\Misión TIC\Software`.
2. Abres la terminal y empleas el comando:

>    `cd <dir_rep_local>`

`cd` significa _"change directory"_, o en español: cambio de directorio.

3. (Opcional) Para observar las diferencias entre el repositorio local y el web:

>    `git status`

4. Añades todo el contenido "nuevo".

>    `git add .`

5. Brindas un comentario sobre lo que estás subiendo.

>    `git commit -m "comentario"`

6. Subes el contenido.

>    `git push origin master`

## 3.1. Primer contenido

Si es la primera vez que subes contenido, es probable que debas especificar quién eres:

```
git config --global user.email "tucorreo@gmail.com"
git config --gloabl user.name "Tu nombre"
```

Además, es probable que debas utilizar el token que generaste en el capítulo 2.

# __4. Importar información__

El comando Git que permite importar información se conoce como _"pull"_. Para importar la información del repositorio web a tu repositorio local, debes:

1. Copias la dirección de la carpeta. Por ejemplo: `C:\Users\juand\Desktop\Trabajo\Misión TIC\Software`.
2. Abres la terminal y empleas el comando:

>    `cd <dir_rep_local>`

`cd` significa _"change directory"_, o en español: cambio de directorio.

3. Importar el contenido:

>    `git pull origin master`