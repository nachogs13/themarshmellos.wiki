## Activities
* **Login**: facilita el registro/login del usuario.  
* **Registro**: permite a los usuarios inscribirse en la aplicación.  
* **Filtros**: permite a los usuarios obtener un listado de rutas en función de los criterios que se indiquen.  
* **Perfil**: facilita a los usuarios la visualización de sus datos personales.
* **Estadísticas**: muestra las estadísticas tras terminar una ruta o actividad. Al pulsar el botón de finalizar se puede llamar al activity del Ranking o al del Inicio.
* **Ranking**: muestra un listado con los distintos rankings que haya, y se pueden seleccionar para ver la posición del usuario en ese ranking concreto. Es activity se llamaría desde el menú lateral.
* **Ruta**: este activity se debe iniciar al seleccionar una ruta desde el activity de Mis Rutas. Su tarea es la de mostrar información relevante sobre la ruta, así también como el mapa y también un listado de últimas usuarios/amigos que la realizaron. Si se selecciona un usuario se debería llamar al activity que muestra el perfil del usuario. Si se pulsa en "Empezar Ruta" se debería llamar al activity que hace el seguimiento. Puede ser interesante implementar los métodos onSaveInstanceState() y onRestoreInstanceState() para recuperar el estado en caso de que el activity sea destruído por el sistema.
## Services

## Content Providers
No, ya que en este aplicación no es necesario acceder a ningún tipo de información estructurada. 

## Broadcast Receivers

## Fragments
En las pantallas de Inicio y Mis rutas se considera que va a haber un fragment para mostrar la lista de las rutas, a su vez cada uno de los items de la lista será un fragment.  
En la pantalla de mis amigos, la lista de amigos y cada item de la lista se considera que serán un fragment.  
En la pantalla de Estadisticas, se puede considerar que va a haber dos fragments. El primero sería el que contiene el mapa de la ruta realizada, y el segundo sería el fragment con la lista de las estadísticas.  
En la pantalla de Ranking, la lista puede ser un fragment, donde cada uno de los items también puede ser un fragment.  
En la pantalla de Ruta concreta, podría haber un fragment para el mapa y otro para el listado de últimos usuarios/amigos.  
