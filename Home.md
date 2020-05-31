# Instalación

## API Java REST (carpeta api-rest)

### Software Necesario
- apache-maven-3.5.4
- apache-tomcat-8.5.32
- jdk1.8.0
- postgresql
- postman

## Pasos
1. Ejecutar mvn install de los proyectos:
* arcCore
* arcSec

`Nota: si los tests fallan ejecutar -Dmaven.test.skip=true`

2. Configurar en Eclipse la JDK 1.8

3. Importar todos los proyectos como "Proyectos Maven" desde Eclipse

4. Agregar el Tomcat en Servidores y configurar que use JDK 1.8

5. Agregar al Tomcat los proyectos "ws-rest-parameter" y "ws-rest-authentication"

6. En la carpeta de instalación del tomcat/conf copiar los archivos que estan dentro dentro de api-rest\script-bbdd\Tomcat configuracion
> * connection-admin.properties
> * connection-cliente.properties
> * notificacion.properties

7. Crear una base en postgres con nombre educacion

8. Ejecutar los scripts de bbdd incluidos en api-rest\script-bbdd\

9. Iniciar el tomcat
