Nuestra aplicación se basa fundamentalmente en el uso de geolocalización, puesto que la idea principal es que el usuario pueda usar nuestra app para guardar el recorrido de las rutas que hace o poder ver el recorrido de rutas ya definidas por otros usuarios o por él mismo, por lo tanto las funcionalidades de geolocalización que se usarán en nuestra app son las siguientes:
* Localización: Para localizar la posición en la que se encuentra el usuario y poder guiarlo por una ruta (en caso de que el usuario haya seleccionado esa acción).
* Seguimiento: Monitorizar en tiempo real (recepción de actualizaciones de geolocalización tanto en foreground como en background) la posición del usuario para obtener las estadísticas de la ruta que realizó y también poder guardar el recorrido hecho en caso de que lo desee. **(Actualizado 15-06-2021)**
* Actividad del usuario: También puede ser interesante determinar la actividad del usuario. Para detectar, por ejemplo, si el usuario se ha parado y de esta forma tener la monitorización de la actividad. También podemos detectar si un usuario hace trampas al realizar una ruta haciendo uso de un coche o moto y, por lo tanto, que esa ruta no le cuente para la puntuación del ranking. Esta funcionalidad no se ha implementado por falta de tiempo. **(Actualizado 15-06-2021)**
* Geofencing: Cuando el usuario va a realizar una ruta que ya existe, sería interesante detectar mediante geofencing cuando el usuario está en el punto inicial de la ruta (para indicar que comienza la ruta) y también detectar cuando ya ha llegado al punto final de la ruta, dando esta como temrinada. Esta funcionalidad no se ha llegado a implementar.

El código utilizado para la geolocalización se encuentra en las siguientes clases:
* MyLocationManager.kt
* ForegroundLocationService
* LocationUpdatesBroadcastReceiver
* LocationUpdateViewModel
* SeguimientoActivity

**NOTA:** En SeguimientoActivity, antes de iniciar la geolocalización se comprueban los permisos.En el desarrollo inicial,se comprobaba si los permisos concedidos eran del tipo BACKGROUND_LOCATION (código 56), pero en las últimas pruebas hemos detectado que en Android 9 la aplicación no reconocía los permisos a pesar de que sí estuviesen activados. Es por este motivo por lo finalmente se ha cambiado la comprobación de los permisos concedidos, buscando ahora por FINE_LOCATION (código 34). Este cambio en Android 10 funciona correctamente tanto para la localización en foreground como en background, pero en Android 9 es posible que siga dando algún error.