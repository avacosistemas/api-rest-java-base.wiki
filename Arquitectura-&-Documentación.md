# Arquitectura

![arquitectura-overview](https://user-images.githubusercontent.com/57450529/83411754-3e8a8c80-a3ef-11ea-82be-c62e1b16106f.png)

## Proyecto WS-REST 
Proyecto Java que contendrá los puntos de entrada para las consultas REST

**RestController:** Clase que contiene los metódoso de los EndPoints

**EPService:** Clase que realiza la conversion de DTO a Entity y viceversa. Puede contener validaciones de formato.

**DTO:** Clases planas para interfacear con la vista y el EPService.

## Proyecto DOMAIN
Proyecto Java que contendrá el negocio de la aplicación que consumirá WS-REST

**Service:** Clase que contiene el negocio de la entidad. Contiene validaciones de negocio.

**Repository:** Clase que contiene los acceso a la base de datos.

**Entity:** Clase que representa una entidad mapeada a la base de datos.

## Clases Proyecto WS-REST

### RestController

Puede extender de 3 clases Abstractas:

* AbsctractRestController.java (Deprecada)
* AbstractDTORestController.java
* AbstractRestBaseController.java

### EPService
Compuesta por una interfaz y su implementado.
La interfaz debe extender de CRUDEPService
El implementado debe extender de CRUDEPBaseService e implementar la interfaz anterior.

### DTO
Debe ser lo más sencilla y «plana» posible. Debe extender de DTOEntity

## Clases Proyecto DOMAIN

### Service: 
Compuesta por una interfaz y su implementado.
La interfaz debe extender de NJService
El implementado debe extender de NJBaseService e implementar la interfaz anterior.

### Repository
Compuesta por dos interfaces y un implementado (esta es la mas vueltera)

* La interfaz [Entidad]RepositoryCustom contiene los métodos a implementar en el implementado
* La interfaz [Entidad]Repository extiende de NJRepository y [Entidad]RepositoryCustom.  Contiene los métodos para delegar la implementación a SpringData en base al nombre del método.
* [Entidad]RepositoryImpl: extiende de NJBaseRepository e implementa [Entidad]RepositoryCustom

### Entity
Entidad de dominio mapeada con annotations de hibernate. Deben extender de ar.com.avaco.arc.core.domain.Entity
