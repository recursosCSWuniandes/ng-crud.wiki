#Uso de directivas
En AngularJS, las [directivas](https://docs.angularjs.org/guide/directive) son una herramienta que permite extender HTML para encapsular y reutilizar elementos visuales y su comportamiento. Creando una directiva es posible, por ejemplo, crear una etiqueta HTML que se renderice a una tabla, pasando como parámetro (a través de atributos HTML) los datos a desplegar y su estructura. De esta manera, funcionalidades como listar un conjunto de datos pueden encapsularse en un componente.

Las directivas pueden extender elementos HTML, atributos, clases y comentarios, aunque se sugiere evitar los dos últimos.

En el siguiente ejemplo, se puede ver el uso de tres directivas:

* `ng-hide`: Directiva de AngularJS que permite esconder el elemento HTML que la usa cuando la variable asignada es verdadera.
* `list-records`: Directiva personalizada que permite la creación de una tabla a partir de un conjunto de datos (records) y la definición de su estructura (model). Adicionalmente, permite incluir acciones por registro (actions).
* `pagination`: Directiva de `UI-Bootstrap`, una librería Javascript para AngularJS que ofrece varias utilidades. Esta directiva permite crear botones de paginación a partir de un conjunto de variables que definen la cantidad de registros, registros por página, páginas a mostrar al tiempo, entre otros.

```html
<div ng-hide="ctrl.editMode">
    <list-records
        fields="viewModel"
        records="records"
        actions="ctrl.recordActions">
    </list-records>
    <pagination total-items="ctrl.totalItems" ng-model="ctrl.currentPage" ng-change="ctrl.pageChanged()" items-per-page="ctrl.itemsPerPage" max-size="ctrl.maxSize" class="pagination-sm" boundary-links="true" rotate="false"></pagination>
</div>
```

ngCrud implementa las siguientes directivas, que pueden incluirse en cualquier plantilla siempre y cuando se importe el módulo:

##**listRecords**
Esta directiva permite desplegar un conjunto de datos en forma de tabla de acuerdo al tipo de dato que almacena. Acepta los siguientes parámetros:

Nombre|Descripción|Formato
:--:|:--|:--:
model|Estructura de los datos a desplegar. Define el id, el nombre de despliegue, y el tipo de dato que se presentará en cada columna|`[]`
records|Colección de datos a desplegar en la tabla. Los datos recibidos deben tener los campos definidos en el modelo.|`[{}]`
actions|Colección de acciones a ejecutar por registro. Cada objeto de la colección corresponde a un botón por registro y su configuración. Cada acción debe proveer una función que acepte el registro seleccionado para realizar acciones con el mismo.|`[{}]`

##**crudForm**
Esta directiva permite desplegar un formulario para editar datos correspondientes a un registro. Acepta los siguientes parámetros:

Nombre|Descripción|Formato
:--:|:--|:--:
name|Nombre para los atributos `id` y `name` de cada `input`|`String`
model|Modelo de los datos para el formulario. Es una colección de objetos que definen los atributos de cada campo a desplegar.|`[{name: '', displayName: '', required: true, type: 'String', options: [], service: ''}]`
record|Objeto en el cual se guardará la información diligenciada.|`{}`

##**toolbar**
Esta directiva permite desplegar un toolbar con acciones globales. Recibe los siguientes parámetros.

Nombre|Descripción|Formato
:--:|:--|:--:
name|Nombre para los atributos `id` de cada `button`|`String`
displayName|Nombre a mostrar en el encabezado del toolbar.|`String`
actions|Conjunto de acciones a ejecutar. Cada objeto de la colección corresponde a un botón del toolbar y su configuración.|`[{name: '', displayName: '', icon: '', fn: function, show: function}]`

##**datePicker**
Esta directiva permite incluir un elemento `input` con la opción de desplegar un calendario para seleccionar una fecha.

Nombre|Descripción|Formato
:--:|:--|:--:
value|Variable en la cual se guardará la fecha seleccionada|`String`
model|Configuración del campo|`{name: '', displayName: '', required: true, type: 'String'}`
