1. Abrir el postman, seleccionar el tab Collections y click en el botón indicado en la imagen para agregar una Collection.

![image](https://user-images.githubusercontent.com/57450529/83548348-057b1680-a4da-11ea-8b39-d300cf331582.png)

2. Ponerle un nombre "Pruebas login y consulta" y presionar el botón "Create"

![image](https://user-images.githubusercontent.com/57450529/83549813-45db9400-a4dc-11ea-91c5-325be565d2b3.png)

3. Click en los 3 puntos (...) y seleccionar "Add request"

![image](https://user-images.githubusercontent.com/57450529/83548599-63a7f980-a4da-11ea-8e6b-208819d19635.png)
 
4. Poner la url http://localhost:8080/ws-rest-authentication/auth

![image](https://user-images.githubusercontent.com/57450529/83548739-a4077780-a4da-11ea-93d4-613dd29e5487.png)

5. Seleccionarlo en el menu de la izquierda

![image](https://user-images.githubusercontent.com/57450529/83548857-d31de900-a4da-11ea-9345-bfae68e20906.png)

6. Seleccionar en cada campo lo indicado

![image](https://user-images.githubusercontent.com/57450529/83549444-b3d38b80-a4db-11ea-9061-709229b06aa4.png)

7. Presionar Send y ver la respuesta

![image](https://user-images.githubusercontent.com/57450529/83549929-6efc2480-a4dc-11ea-8232-91d61a38483a.png)

8. Ese token que nos devolvió la respuesta lo vamos a usar para hacer una consulta (seleccionarlo y copiarlo). Para ello seguimos los pasos para crear un request nuevo y lo completamos de la siguiente manera.

![image](https://user-images.githubusercontent.com/57450529/83550160-c69a9000-a4dc-11ea-81b6-ea4e5ddf6005.png)

9. Presionamos Send y vemos la respuesta (recodar ingresar algo en la tabla "Parameters", sino no va a devolver nada... ya me pasó... 😅)

![image](https://user-images.githubusercontent.com/57450529/83550411-30b33500-a4dd-11ea-9c17-d0a589b651a1.png)

### IMPORTANTE! 
En el caso de tener que cambiar el puerto del 8080 puerto default, dentro del server.xml, hay que cambiar también el puerto en los archivos _connection-admin.properites_ y _connection-cliente.properties_.
Suponiendo que el mismo fué cambiado por el 8090 las siguientes lineas deberían quedar modificadas de la siguiente manera:

_**connection-admin.properites **_

security.endpoint=http://localhost:**8090**/ws-rest-authentication/user/

_**connection-cliente.properties**_

security.endpoint=http://localhost:**8090**/ws-rest-authentication-cliente/cliente

Caso contrario, la aplicación va a levantar el auth service va a devolver el token, pero al momento de usar el token según indica el paso 8, el resultado va a ser 401. 

