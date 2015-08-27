#API
A continuación se lista los diferentes servicios que ofrece ngCrud y el API que presentan para interactuar con los mismos.

##Actions Service
El servicio `actionsService` permite la creación de un objeto con las acciones predeterminadas para operaciones CRUD. Este servicio cuenta con dos funciones:

Atributo|Tipo|Descripción|Parámetros|Retorno|Formato
:---:|:---:|:---:|:---:|:---:|:---:
buildGlobalActions|Función|Crea un objeto javascript con las acciones globales (aquellas a ser usadas en el toolbar)|*Ninguno*|Objeto con acciones globales genéricas|`{accion1: {displayName: '', icon: '', fn: function(){}, show: function(){}}}`
buildRecordActions|Función|Crea un objeto javascript con las acciones por registro (aquellas que aparecen en la vista de lista en la columna **Actions**|*Ninguno*|Objecto con acciones por registro genéricas|`{accion1: {displayName: '', icon: '', fn: function(){}, show: function(){}}}`