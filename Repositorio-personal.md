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

El token es un código que permite autenticar el usuario que intenta.