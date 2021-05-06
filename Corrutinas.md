Para nuestra aplicación, consideramos que no es necesario implementar corrutinas dado que para los casos de uso de la aplicación no es imprescindible realizar tareas en segundo plano.  

Se planteó la posibilidad de implementar una corrutina para almacenar la información correspondiente a una ruta y que el usuario continúe navegando por la app. Pero, inicialmente, se descarta porque el proceso de almacenamiento no conlleva mucho tiempo. 

También pensamos en que el hecho de guardar que a un usuario le gusta una ruta se hiciese en segundo plano, pero como solo hay que guardar la asociación entre la ruta y el usuario lleva un tiempo insignificante, por lo que tampoco vale la pena la implementación de la corrutina.