Se utiliza Firebase para el almacenamiento de usuarios y rutas.  
En el caso de las rutas, se necesitan ficheros .kml con las coordenadas. Tanto el listado de ficheros como el de imágenes, son listados dinámicos ya que los usuarios podrán crear rutas y añadir fotos de las mismas. Se ha decido almacenar ambas cosas en Firebase (siempre y cuando lo desee el usuario) y se cachearán en el almacenamiento interno de la aplicación.
El almacenamiento de estos archivos en Firebase se realiza desde  **EstadisticasActivity**, mientras que la comprobación de si el archivo existe en local, y su correspondiente descarga en caso negativo, se realiza desde **InicioActivity**.

En cuanto a la imágenes de perfil del usuario, solo se tendrá almacenada la última que suba, el resto serán eliminadas.  
Por último, se guardará en /res/raw (almacenamiento interno) un fichero estático .txt que contendrá el EULA de la aplicación.