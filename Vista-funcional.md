#Vista Funcional
La capa web contiene la presentación de la aplicación y el mecanismo de conexión a la capa de servivios. Esta capa está creada con elementos HTML5 y Javascript. Adicionalmente, usa librerías de terceros para satisfacer parte de las necesidades visuales y comportamiento. La librería que rige la implementación es **AngularJS**, un framework de desarrollo web que permite la creación de aplicaciones Single-Page con facilidad.

La interacción entre la capa web y la capa de servicios se hace a través de HTTP REST. Para esto, se utiliza la librería `Restangular` que permite encapsular las peticiones de acuerdo al estándar para operaciones CRUD.

![](https://cacoo.com/diagrams/WCdwhgYx0AmNnNWT-54040.png)

Dentro de WebApp se encuentra dos grandes grupos:
* `Modules`: Contiene los módulos específicos para la aplicación generada.
* `Shared`: Contiene componentes reutilizables.

![](https://cacoo.com/diagrams/WCdwhgYx0AmNnNWT-9F0BC.png)

##Modules
Cada módulo generado consta de tres partes importantes.
* `Service`: Encapsula las operaciones CRUD en funciones haciendo uso de Restangular y definiendo la URI a contactar en el backend, correspondiente a la entidad del módulo.
* `Controller`: Define el comportamiento que tendrá la vista. Hace uso de `Service` para enlazar el comportamiento de la vista con las operaciones CRUD.
* `Template`: Define la vista para el módulo, los estilos visuales, la estructura de los elementos visuales y conecta dichos elementos con el comportamiento definido en el controlador.

![](https://cacoo.com/diagrams/WCdwhgYx0AmNnNWT-1D0CF.png)

Gracias a la separación de las responsabilidades en los tres elementos anteriores, es posible reutilizar partes de un módulo en otro que los necesite a través de la inyección de dependencias de **AngularJS**. Por ejemplo, teniendo en Sport una referencia a Country, es posible que el `Controller` de Sport solicite al `Service` de Country los registros existentes para desplegarlos en una lista de valores, cuyo valor será después asignado a la referencia.

![](https://cacoo.com/diagrams/WCdwhgYx0AmNnNWT-9AC1D.png)

##Shared
Aquí se encuentran los módulos personalizados creados para ser reutilizados a lo largo de la aplicación generada. Cuenta con tres grandes módulos.

* `crud`: Contiene la lógica genérica para implementar páginas web con funcionalidad CRUD.
* `master`: Extiende el módulo CRUD para permitir la gestión de relaciones uno a muchos en las operaciones CRUD.
* `mock`: Permite simular la existencia de un Backend para operaciones CRUD.

![](https://cacoo.com/diagrams/WCdwhgYx0AmNnNWT-419C7.png)