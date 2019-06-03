## Librerias y Versiones Utilizadas

* Aplicación basada en **Java 8**.
* **Hibernate 5.2** con **Entity Manager** para persistencia en Base de datos.
* Base de datos MySQL.
* **Maven 4** como administrador de paquetes.
* **Springboot 2** utilizado en principio para Inyección de dependencias.

## Comunicación interna

![](https://github.com/JuanManuelVallejos/alojapp-backend/blob/master/img/arquitectura.png?raw=true)

**Tomamos como ejemplo una edición de Alojamiento para explicar el flujo**
1. _La aplicación recibe un update de un alojamiento con información a modificar en el Body del Request (JSON)._
2. _El Controller adecuado (el de alojamiento) recibe la invocación y sabe a que método del service invocar._
3. _El Service necesita guardar la modificación del alojamiento en base de datos para eso llama a su Repository._
6. _El Repository guarda la información y devuelve el DTO del objeto guardado._
7. _El dato va pasando del Repository hasta el Controller pasando por el Service._
8. _El Controller recibe el DTO y lo devuelve como Response de la invocacion como un OK._

## Separación de Layers

La aplicación sigue una rigurosa separación de Layers, esto quiere decir que un Controller bajo ninguna circunstancia podrá acceder a la base de datos ya que sólo conoce a su Service y Controllers.

La separación tambien está transversalmente, es decir, si el Service de Alojamiento quiere acceder a Información que respecta a la otro Objeto, éste deberá llamar al Service del mismo para su gestión por lo que no podrá acceder a su Repository directamente.

