# ¿Cómo extender un controlador?
El módulo CRUD ofrece la posibilidad de extender controladores con el fin de añadir el comportamiento necesario para ejecutar operaciones CRUD. De esta manera, el desarrollador puede crear rápidamente interfaces para el manejo de operaciones básicas y dedicar mayor esfuerzo a las funcionalidades más especializadas.

![](https://cacoo.com/diagrams/TJt463DiEOeK3uZL-11044.png)

Para extender un controlador se inyecta el servicio `CrudCreator`, y se invoca la función `extendController`

```javascript
bookModule.controller('bookCtrl', ['CrudCreator', '$scope', 'bookContext', 'bookModel',
function (ngCrud, $scope, url, model) {
    ngCrud.extendController({
        name: 'book', //Prefijo para ID de todos los elementos HTML
        displayName: 'Book', //Nombre a desplegar en el toolbar
        ctrl: this, //Controlador a extender
        scope: $scope, //Variable de $scope donde guardar los datos
        model: model, //Modelo de datos
        url: url //URL del API REST a la cual hacer las peticiones
    });
    this.loadRefOptions();
    this.fetchRecords();
}]);
```

Al extender un controlador, se crea en él las siguientes propiedades:

## Variables del controlador
* `editMode`: Esta variable define si la aplicación se encuentra en modo de edición o no. En modo edición, es posible crear o editar un registro. De lo contrario se despliega la lista de registros.
* `readOnly`: Esta variable permite configurar la vista para esconder la funcionalidad de edición y permitir únicamente acciones de sólo lectura.
* `error`: Esta variable permite mostrar en pantalla un mensaje. No se debe interactuar directamente con esta variable. Para desplegar un mensaje debe usarse las funciones correspondientes.
* `globalActions`: Objeto que almacena las acciones globales disponibles en el controlador.
* `recordActions`: Objeto que almacena las acciones por registro disponibles en el controlador.

## Variables del scope
* `name`: establece el nombre con el cual se identificará los elementos del DOM.
* `displayName`: Nombre de despliegue a usar en el componente **toolbar**
* `model`: Variable que referencia el modelo de datos. Dicho modelo es definido en una constante del módulo y referenciado desde esta variable para poder accedido en el scope.
* `currentRecord`: Variable que almacena los datos del registro que está siendo editado en un momento específico.
* `records`: Variable que almacena los registros a listar.

## Funciones
* `showInfo`: Muestra el mensaje recibido por parámetro con la clase `alert-info` de Bootstrap.
* `showSuccess`: Muestra el mensaje recibido por parámetro con la clase `alert-success` de Bootstrap.
* `showWarning`: Muestra el mensaje recibido por parámetro con la clase `alert-warning` de Bootstrap.
* `showDanger`: Muestra el mensaje recibido por parámetro con la clase `alert-danger` de Bootstrap.
* `closeError`: Función usada para cerrar el mensaje desplegado actualmente.
* `fetchRecords`: Se encarga de solicitar la lista de registros al servicio, y mostrarlos en pantalla cuando se reciba la respuesta.
* `editRecord`: Se encarga de solicitar un registro específico al servicio de la entidad, para después desplegar sus atributos en el formulario con la posibilidad de editarlos.
* `createRecord`: Se encarga de desplegar el formulario para crear un nuevo registro.
* `deleteRecord`: Se encarga de indicar al servicio que se debe eliminar el registro seleccionado.
* `saveRecord`: Se encarga de pasar al servicio la entidad creada o modificada para que la persista en el backend.
* `loadRefOptions`: Se encarga de cargar en el modelo las opciones para los atributos tipo `Reference`. Esta función obtiene el servicio (cuyo nombre es almacenado en el campo `service` del atributo en el modelo), lo inyecta, y asigna al atributo `options` el valor retornado por `fetchRecords` (sin paginar).

## Atributos de paginación
Estas variables son creadas en el controlador y son usadas para definir el comportamiento de la paginación
* `pageChanged`: Función que determina el comportamiento de la aplicación cuando se selecciona una página distinta (correspondiente a la paginación de los datos)
* `maxSize`: Indica la cantidad máxima de páginas a mostrar en el paginador simultáneamente. En caso de haber más páginas que lo establecido, se muestra flechas para navegar a las siguientes.
* `itemsPerPage`: Indica la cantidad de registros a mostrar en cada página.
* `totalItems`: Cantidad total de registros en el servidor. Esta variable se usa para calcular la cantidad de páginas disponibles.
* `currentPage`: Variable que almacena la página que está siendo consultada actualmente.