#¿Cómo crear más acciones globales?
Para crear una nueva acción global basta con añadir al objeto `globalActions` del controlador una nueva propiedad con los siguientes atributos:

* `displayName`: Texto que se mostrará en el botón.
* `icon`: Sufijo de las clases de **[glyphicon](http://getbootstrap.com/components/#glyphicons) de Bootstrap**. Por ejemplo, si se quiere usar `glyphicon glyphicon-asterisk` basta con que esta propiedad contenga el texto `asterisk`.
* `show`: Función que determina cuando debe mostrarse el botón.
* `fn`: Función a ejecutar cuando se haga clic en el botón. Esta función debe poder ejecutarse desde el contexto global y no recibe parámetros.

```javascript
this.globalActions.leastPopulated = {
    displayName: 'Least Populated',
    icon: 'star',
    fn: function () {
        self.getLeastPopulated();
    },
    show: function () {
        return true;
    }
};
```

#¿Cómo crear más acciones por registro?
Para crear una nueva acción por registro el proceso es similar al de [crear acciones globales](#cómo-crear-más-acciones-globales), con sólo dos diferencias:

* El objeto en el cual se almacenan las acciones por registro es `recordActions` en el controlador.
* La función `fn` debe recibir como parámetro el registro seleccionado.

```javascript
this.recordActions.details= {
    displayName: 'Details',
    icon: 'star',
    fn: function (record) {
        //Acción a realizar
    },
    show: function () {
        return true;
    }
};
```

##¿Cómo editar acciones?
Para editar una acción (sea global o por registro) es necesario conocer la propiedad `name` de la acción que se quiere sobreescribir. Una vez se identifique, se le puede hacer los cambios que se desee.