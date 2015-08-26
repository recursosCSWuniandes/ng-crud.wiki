#API
A continuación se lista los diferentes servicios que ofrece ngCrud y el API que presentan para interactuar con los mismos.

##Actions Service
El servicio `actionsService` permite la creación de un objeto con las acciones predeterminadas para operaciones CRUD. Este servicio cuenta con dos funciones:

- `buildGlobalActions`: Crea un objeto javascript con las acciones globales (aquellas a ser usadas en el toolbar)
- `buildRecordActions`: Crea un objeto javascript con las acciones por registro (aquellas que aparecen en la vista de lista en la columna **Actions**
