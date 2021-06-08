**Última revisión: 08/06/2021**

_En esta sección se tratará de manera detallada, una guía para poder hacer el deploy a el ambiente de staging de la aplicación Donde. Al momento de la realización de esta guía, la versión de la aplicación no se encuentra dockerizada en este ambiente._

## Paso 1: Conexión al servidor
Para conectarse al servidor, lo realizamos vía ssh. De esta manera necesitamos previamente la key de acceso (.ppk o .pem) de parte del equipo de infraestructura, si no no vamos a poder acceder.

Si contás con la key y el permiso necesario, nos contectamos de la siguiente manera:

`ssh -i [UBICACIÓN DE TU CARPETA]/[NOMBRE DE KEY.PEM] ubuntu@stg.donde.huesped.org.ar`

donde ubuntu es el nombre del usuario a conectarse y lo que sigue posteriormente al arroba es el servidor a donde deseamos contectarnos.

## Paso 2: Revisión de configuración de nginx

Donde utiliza como server a nginx. Si sos nuevx utilizando este server, podés leer más info al respecto en el siguiente link: [¿Qué es nginx?](https://kinsta.com/es/base-de-conocimiento/que-es-nginx/)

Debemos revisar la configuración del mismo. Para eso vamos a ver la información con el comando cat de la siguiente manera:

`cat /etc/nginx/sites-enabled/donde`

Aquí vamos a encontrar información pertinente como la ubicación de la aplicación, parámetros de ssl, etc. Por el momento nos interesa saber la ubicación de la misma. Debemos encontrar algo similar a esto:

`/var/www/DONDE/public`

Esto quiere decir que si queremos saber si un archivo nuestro está actualizado o si solo reemplazamos unos pocos, podemos verificar en esta ubicación.

## Paso 3: Hacer backup de la aplicación actual

Vamos a realizar una copia de la versión actual en STG, por las dudas de que nos encontremos con un resultado no esperado. Accedemos a donde están desplegadas las aplicaciones de la siguiente manera:

`cd /var/www/`

Para hacer una copia de la misma lo hacemos de la siguiente manera:

`cp -R [NOMBRE APP] [UBICACIÓN NUEVA CON NOMBRE DE CARPETA CON SUFIJO BKP]`

## Paso 4: Realizar el clone del branch correspondiente

Ahora que tenemos resguardo en una copia, tenemos que hacer el clone de la aplicación desde el branch correspondiente:

git clone [URL DE APP DE DONDE]

## Paso 5: Verificar el archivo .env

Debemos asegurarnos que el archivo .env se encuentra dentro de donde. Si no está, realizar una copia desde la carpeta de backup.

## Paso 6: Reiniciar el server de nginx

Reiniciar el server de nginx de la siguiente manera:

`sudo nginx -s reload`

## Paso 7: Ver que la aplicación está andando

Ingresar a [DONDE STG](https://stg.donde.huesped.org.ar/#/)

### ¿Qué sucede si tengo un error?

Si por alguna razón ocurre un error, verificar los errores en la carpeta de log del server de la siguiente manera:

`cat var/log/nginx/error.log`

Si creés que la solución demandará más tiempo de lo que hayas pensado, renombrar la carpeta del último branch, y poner en disposición la carpeta de backup.
