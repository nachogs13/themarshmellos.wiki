# Aplicación de Material Design
* Modificar los colores en el archivo res/values/colors.xml
* Mirar de cambiar el color de fondo de la actividad
* Mirar de utilizar los atributos windowBackground para cambiar el fondo de la ventana y el windowEnterTransition para definir la animación de transición de comienzo de una actividad(https://developer.android.com/training/transitions/start-activity )
* Uso de un botón de acción flotante (BAF) para activar la acción principal en la UI de la APP, en este caso iniciar una nueva ruta. (https://developer.android.com/guide/topics/ui/floating-action-button )
* Usar la barra de Apps para mostrar el nombre de la aplicación o la ubicación del usuario en ella (mis amigos, rutas, ranking…), y también para poder desplegar el menú. (https://developer.android.com/training/appbar )
* Mostrar y ocultar correctamente la navegación del menú lateral (https://developer.android.com/guide/navigation/navigation-ui#add_a_navigation_drawer )
* Usar los iconos de Material Design (https://fonts.google.com/icons?selected=Material+Icons )
* Uso de tarjetas, como por ejemplo para el listado del Ranking. Además, se aplica la elevación en las tarjetas (propiedad Z) 
 (https://developer.android.com/guide/topics/ui/layout/cardview )
* Usar animaciones para cuando se muestre la información de una ruta o el perfil de un usuario (como se muestra en el ejemplo de https://developer.android.com/guide/topics/ui/look-and-feel )

# Procesos que pueden suponer lag
* Autenticación, tanto contra nuesto backend como utilizando la autenticación de Google
* Al iniciar la ruta, puede que el mapa no se vea completamente bien si la conexión a intertet tiene dificultades, o mismo puede que llegue a no mostrarse el mapa.
* Cualquiera acción que pueda necesitar comunicarse con el backend puede que tenga lag en función de la conexión: ver listado rutas, ver perfil de amigo, ver ranking, guardar ruta...

# Adaptaciones para el Target de la app
Se puede enfatizar la posición que ocupas en el ranking mostrándolo en la toolbar o en algún otro lugar que sea bastante visible.

Tambien se puede valorar tener un tema específico para cada nivel del ranking. Por ejemplo, que si eres nivel oro la app tenga un tema distinto que con el nivel diamante.
