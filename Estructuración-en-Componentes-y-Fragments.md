## Activities
* **Login**: Facilita el registro/login del usuario.  
* **Registro**: Permite a los usuarios inscribirse en la aplicación.
* **Inicio**: Listado rutas que sale tras hacer login en nuestra app, en función de nuestro nivel/ránking/preferencias. 
* **Filtros**: Permite a los usuarios obtener un listado de rutas en función de los criterios que se indiquen.  
* **Perfil**: Facilita a los usuarios la visualización de sus datos personales.
* **Estadísticas**: Muestra las estadísticas tras terminar una ruta o actividad. Al pulsar el botón de finalizar se puede llamar al activity del Ranking o al del Inicio.
* **Ranking**: Muestra un listado con los distintos rankings que haya, y se pueden seleccionar para ver la posición del usuario en ese ranking concreto. Es activity se llamaría desde el menú lateral.
* **Ruta**: este activity se debe iniciar al seleccionar una ruta desde el activity de Mis Rutas. Su tarea es la de mostrar información relevante sobre la ruta, así también como el mapa y también un listado de últimas usuarios/amigos que la realizaron. Si se selecciona un usuario se debería llamar al activity que muestra el perfil del usuario. Si se pulsa en "Empezar Ruta" se debería llamar a la activity que muestra la ruta en un mapa. Puede ser interesante implementar los métodos onSaveInstanceState() y onRestoreInstanceState() para recuperar el estado en caso de que el activity sea destruído por el sistema.
* **Iniciar Ruta**: Permite al usuario visualizar un mapa con el trayecto a seguir. Además es la activity en la cual el usuario puede iniciar el recorrido pulsando el botón correspondiente. Se accede a ella mediante el botón "Empezar Ruta" de la activity Ruta.
* **Seguimiento**: Esta activity sería la principal funcionalidad de la aplicación ya que nos muestra en un mapa el recorrido a seguir además de mostrar el tiempo empleado y la distancia recorrida. Se llama mediante el botón "Iniciar Ruta" de la activity Iniciar Ruta. Tiene la opción de finalizar el recorrido pulsando el botón "Finalizar Ruta", que abrirá un popup que dará la opción al usuario de guardar la ruta realizada e incluso añadir una foto. Al cerrar dicho popup, se nos trasladaría a la pantalla Estadísticas como resumen de nuestro recorrido.
* **Mis amigos**: Listado de personas que el usuario tiene añadidas como "amigos", de los cuales entendemos que le interesan sus rutas o comparar sus resultados. 
* **Mis rutas**: Listado de rutas similar al del inicio, pero esta vez solo incluirá las que han sido creadas por el usuario, tanto las que son exclusivas para él (privadas) como las públicas.

## Broadcast Receivers
Se usa un Broadcast Receiver **(en MyLocationManager.kt)** para poder recibir desde un Pendind Intent las actualizaciones de geolocalización. **(Actualizado 15-06-2021)**

## Services
En **ForegroundLocationService.kt** se implementa un servicio para poder seguir recibiendo en segundo plano las actualizaciones de geolocalización a través del Broadcast Receiver que acabamos de comentar. Para esto el servicio muestra una notificación en la barra de estado. Este servicio es iniciado desde **SeguimientoActivity**, el cual le pasa el Pendind Intent necesario. **(Actualizado 15-06-2021)**

## Content Providers
No, ya que en este aplicación no es necesario acceder a ningún tipo de información estructurada. 



## Fragments
En la pantallada de Inicio se había creado un fragment para los items de las rutas, y para la pantalla Mis rutas se había hecho lo mismo. Valorar si se podría reutilizar el mismo fragment para ambos casos. **(Actualizado 28-04-2021)** 

En la pantalla de mis amigos, se había creado anteriormente un fragment para los items de la lista de los amigos. **(Actualizado 28-04-2021)** 
 
En la pantalla de Estadisticas, se usa la clase SupportMapFragment, para tener en un fragment el mapa de la ruta realizada, y se implementa un segundo fragment para los item,s de la lista de estadísticas. **(Actualizado 28-04-2021)**

En la pantalla de Ranking, la lista puede ser un fragment, donde cada uno de los items también puede ser un fragment.  

En la pantalla de Ruta concreta, se usa la clase SupportMapFragment para tener en un fragment el mapa sobre la ruta, y se implementa un segundo fragment para los items de la lista de últimos usuarios que realizaron la ruta. Sobre este último fragment, habría que valorar si puede ser el mismo fragment que se usa para la lista de Mis Amigos. **(Actualizado 28-04-2021)**

En las pantallas de Iniciar Ruta y Seguimiento, se usa un fragment para mostrar el mapa de la ruta. **(Actualizado 28-04-2021)** 

En la pantalla de Seguimiento usamos un DialogFragment para mostrar el popup que nos da la opción de guardar de guardar la ruta, y en caso de elegir que sí, se mostrará otro popup para introducir el nombre que le queremos dar a la ruta. Además, en esta misma actívity, se utiliza un fragment para mostrar las estadísticas en tiempo real mientras se está haciendo una ruta (SeguimientoFragment y SeguimientoViewModel para compartir los datos entre el fragment y la activity)**(Actualizado 16-06-2021)** 

Se utiliza en fragment para mostrar un diálogo con la información correspondiente a los distintos niveles de dificultad, en la actividad de Filtros. **(Actualizado 28-04-2021)** 
