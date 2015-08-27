#¿Cómo extender un servicio?
ngCrud permite extender servicios de AngularJS añadiéndoles la funcionalidad requerida para realizar solicitudes *HTTP REST* al servidor evitando repetir código. De esta forma se estandariza la manera de comunicarse con el servidor y facilitar la creación de nuevos servicios especificando únicamente la URI con la que debe comunicarse.

Para poder usar el módulo CRUD es necesario crear un servicio encargado de realizar peticiones *HTTP REST* al servidor. Este servicio heredará las funcionalidades ofrecidas por el módulo. Esto se hace invocando la función `extendService` del servicio `CRUDCreator`, la cual añadirá a quien hereda, todas las opciones para realizar peticiones HTTP REST al servidor siguiendo un estándar para operaciones CRUD.

![](https://cacoo.com/diagrams/TJt463DiEOeK3uZL-BE225.png)

```javascript
mod.service('countryService', ['CrudCreator', 'country.uri', function (CrudCreator, uri) {
    CrudCreator.extendService(this, uri); //extensión de servicio

    //Se sobreescribe función de deleteRecord
    this.deleteRecord = function (record){
        //nuevo código
    };

    //Función nueva personalizada
    this.getMostPopulated = function(param){
            //Llamado a URI personalizada /countries/mostPopulated
            return this.api.customGET('mostPopulated');
    };

    //Se borra función para guardar objetos
    delete this.fetchRecord;
}]);
```

Al extender un servicio, se crean en él las siguientes propiedades:

* `api`: Objeto de **Restangular** configurado para realizar peticiones a la URI de la entidad asociada. Se debe usar este objeto cuando se quiera añadir funcionalidad al servicio.
* `url`: URI donde se encuentran desplegados los servicios correspondientes a la entidad asociada.
* `fetchRecords`: Función que realiza solicitud al backend de los registros de la entidad. Acepta paginación.
* `fetchRecord`: Función que realiza solicitud al backend de un registro específico.
* `saveRecord`: Función encargada de enviar una petición al servidor para crear o actualizar un registro. Si el registro tiene un atributo `id`, se envía una petición para actualizar, de lo contrario se envía una petición para crear el registro.
* `deleteRecord`: Función encargada de realizar una petición al backend para eliminar un registro a partir de su `id`.

#¿Cómo extender un controlador?
El módulo CRUD ofrece también la posibilidad de añadir funcionalidad a controladores con el fin de proveer el comportamiento necesario para las operaciones CRUD a otros controladores, que después serán asociados a una plantilla.

![](https://cacoo.com/diagrams/TJt463DiEOeK3uZL-11044.png)

Para extender un controlador igualmente se inyecta el servicio `CrudCreator`, y se invoca la función `extendController`

```javascript
countryModule.controller('countryCtrl', ['CrudCreator', '$scope', 'countryService', 'countryModel', function (CrudCreator, $scope, svc, model) {
    CrudCreator.extendController(this, svc, $scope, model, 'country', 'Country');
    this.loadrefOptions(); //Carga las referencias a otros modelos
    this.fetchRecords(); //Obtiene la primer página de registros
}]);
```

Al extender un controlador, se crean en él las siguientes propiedades:

##Variables del controlador
* `editMode`: Esta variable define si la aplicación se encuentra en modo de edición o no. En modo edición, es posible crear o editar un registro. De lo contrario se despliega la lista de registros.
* `readOnly`: Esta variable permite configurar la vista para esconder la funcionalidad de edición y permitir únicamente acciones de sólo lectura.
* `error`: Esta variable permite mostrar en pantalla un mensaje. No se debe interactuar directamente con esta variable. Para desplegar un mensaje debe usarse las funciones correspondientes.
* `globalActions`: Arreglo en que se almacenan las acciones globales disponibles en el controlador.
* `recordActions`: Arreglo en que se almacenan las acciones por registro disponibles en el controlador.

##Variables del scope
* `name`: establece el nombre con el cual se identificará los elementos del DOM.
* `displayName`: Nombre de despliegue a usar en el componente **toolbar**
* `model`: Variable que referencia el modelo de datos. Dicho modelo es definido en una constante del módulo y referenciado desde esta variable para poder accedido en el scope.
* `currentRecord`: Variable que almacena los datos del registro que está siendo editado en un momento específico.
* `records`: Variable que almacena los registros a listar.

##Funciones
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

##Atributos de paginación
Estas variables son creadas en el controlador y son usadas para definir el comportamiento de la paginación
* `pageChanged`: Función que determina el comportamiento de la aplicación cuando se selecciona una página distinta (correspondiente a la paginación de los datos)
* `maxSize`: Indica la cantidad máxima de páginas a mostrar en el paginador simultáneamente. En caso de haber más páginas que lo establecido, se muestra flechas para navegar a las siguientes.
* `itemsPerPage`: Indica la cantidad de registros a mostrar en cada página.
* `totalItems`: Cantidad total de registros en el servidor. Esta variable se usa para calcular la cantidad de páginas disponibles.
* `currentPage`: Variable que almacena la página que está siendo consultada actualmente.