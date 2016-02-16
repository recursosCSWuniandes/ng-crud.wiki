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

A continuación se encuentra la lista de directivas implementadas por ngCrud y su respectiva documentación.
- [listRecords](list-records)
- [gallery](gallery)
- [toolbar](toolbar)
- [datePicker](date-picker)
- [crudForm](crud-form)
- [searchBar](search-bar)

> Los ejemplos de uso en la documentación de cada directiva tienen un prefijo que corresponden al tipo de *binding* que se realiza, seguido de el tipo de dato que espera recibir la directiva. Para mayor información ver [$compile][$compile]

[$compile]: https://docs.angularjs.org/api/ng/service/$compile "$Compile de AngularJS"