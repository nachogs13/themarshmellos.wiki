Se utiliza Firebase para el almacenamiento de usuarios y rutas.  
En el caso de las rutas, se necesitan ficheros .kml con las coordenadas. Tanto el listado de ficheros como el de imágenes, son listados dinámicos ya que los usuarios podrán crear rutas y añadir fotos de las mismas. Se ha decido almacenar ambas cosas en Firebase (siempre y cuando lo desee el usuario) y se cachearán en el almacenamiento interno de la aplicación.
El almacenamiento de estos archivos en Firebase se realiza desde  **EstadisticasActivity**, mientras que la comprobación de si el archivo existe en local, y su correspondiente descarga en caso negativo, se realiza desde **InicioActivity**. **(Actualizado 15-06-2021)**

En cuanto a la imágenes de perfil del usuario, solo se tendrá almacenada la última que suba, el resto serán eliminadas.  
Por último, se guardará en /res/raw (almacenamiento interno) un fichero estático .txt que contendrá el EULA de la aplicación.

Además, se ha implementado una base de datos Room para poder almacenar toda la información obtenida de las actualizaciones de geolocalización, y una vez terminada la ruta poder obtener esta información de manera sencilla. Todo el código desarrollado para utilizar la BD Room se encuentra en el directorio **com.muei.apm.fasterwho.db**. **(Actualizado 15-06-2021)**

**NOTA:** durante el transcurso del desarrollo se han realizado algunas cambios en la base de datos, por lo que si previamente se ha instalado una versión de la aplicación anterior a la última, es probable que haya que desisntalarla, ya que el esquema actual de esta base de datos es incompatible con los anteriores.