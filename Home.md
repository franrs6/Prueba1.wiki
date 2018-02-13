Welcome to the Listener wiki!

## Ejecución de Listener

A continuación se detallan los pasos para el uso del listener.

Aunque no es obligatorio pero si recomendable en el siguiente enlace se explica como se puede instalar el path de python para su posterior ejecución en cmd.

[Instalador de path para python](https://silvercorp.wordpress.com/2012/05/27/pasos-de-instalacion-de-python-en-windows/)

Una vez que se tiene el código del listener (codigo.py), la forma de operar será en primer lugar abrir el simbolo del sistema, para ello basta con escribir cmd.exe en el buscador de windows.

![](https://github.com/franrs6/Prueba1/blob/master/Capture.PNG)

El siguiente paso es seleccionar el directorio donde se encuentra el script, en mi caso el escritorio por lo que ejecutamos cd desktop.

Por último, podemos ejecutar el script con python codigo.py y ya comenzará a funcionar el listener.

![](https://github.com/franrs6/Prueba1/blob/master/Capture2.PNG)

## Almacenamiento de datos

En este apartado se detalla la organización de las tablas que constituyen la base de datos. Partiendo del diagrama de entidad-relación descrito anteriormente.

![](https://github.com/franrs6/Prueba1/blob/master/Modelo_Entidad_Relaci%C3%B3n.PNG)

La principal tabla es **DB_Tweet_info**, que contiene la mayoría de la información extraída de twitter. La clave primaría de la tabla es el id_tweet que es único para cada tweet y es generado por twitter.

![](https://github.com/franrs6/Prueba1/blob/master/tweet_info.PNG)

La tabla **DB_Usuario** está relacionada con la descrita anteriormente, esta tabla contiene información de cada uno de los usuarios que interactúan con los tweets de interés el almacenamiento de información que se almacena de estos usuarios es la siguiente. La clave primaría de esta tabla es el id_usuario que para cada usuario es único y es creado por twitter.

![](https://github.com/franrs6/Prueba1/blob/master/usuario.PNG)

Las dos tablas anteriores son relacionadas por la tabla **DB_tweet_username** qué contiene la clave primaría de cada tweet y cada usuario.

![](https://github.com/franrs6/Prueba1/blob/master/tweet_username.PNG)

Cada usuario se encuentra dentro de una categoría, esta información se recoge en la tabla **DB_categoría**. La clave primaría de esta tabla es ID_usuario y almacena el nombre del usuario y la categoría del usuario o community (político, futbolísta, influencer). En esta tabla se da la casuística de que un usuario puede tener diferentes categorías o community. Ejemplo: Mariano Rajoy (Político, Influencer).

![](https://github.com/franrs6/Prueba1/blob/master/categoria.PNG)

Por otro lado, la tabla **DB_tweet_info** trae información por una keyword previamente trackeada. Por lo tanto, esta tabla está relacionada con la tabla **DB_keyword**. Esta tabla almacenada el id_keyword que es la clave primaría y única que es creada por el usuario, además almacena el keyword y el tópico.

![](https://github.com/franrs6/Prueba1/blob/master/keyword.PNG)

La relación entre estas dos tablas anteriores se efectúa mediante la tabla **DB_tweet_keyword**, que contiene el identificador de las dos tablas anteriores Id_keyword e Id_tweet.

![](https://github.com/franrs6/Prueba1/blob/master/tweet_keyword.PNG)

Por último, la tabla **DB_tópico** contiene el id_keyword y el tópico de cada keyword. Esta tabla es creada por el usuario y admite las casuísticas de que una keyword contenga mas de un tópico y que un tópico este en más de una keyword.

![](https://github.com/franrs6/Prueba1/blob/master/topico.PNG)

**NOTA**: En el diagrama entidad - relación se aprecian las relaciones que existen entre cada una de las tablas.




