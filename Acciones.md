# Introducción
Las acciones son tareas que pueden invocarse a través de elementos de la interfaz gráfica. Es decir, ofrecen a la interfaz la posibilidad de responder ante estímulos por parte del usuario. En esta librería se maneja dos tipos de acciones:

- **Acciones por registro**: Están relacionadas con un registro específico. Por ejemplo la acción «Eliminar», que debe estar asociada a un registro que será eliminado.
- **Acciones globales**: No tienen ninguna relación con algún registro. Un ejemplo de estas es la acción «Refrescar», que se encarga de solicitar al servidor una lista actualizada de registros.

# Estructura de las acciones
Las directivas de ngCrud usan objetos para configurar acciones disponibles. Cada propiedad del objeto de acciones corresponde a la configuración de una acción y el nombre de esta es su identificador. Esto implica que todos los atributos HTML `id` que estén relacionados con la acción tendrán como prefijo dicho nombre.

Igualmente, cada una de las acciones debe ser un objeto y tener la siguiente estructura:

```javascript
var acciones = { //Contenedor de acciones
    create: { //Configuración de una acción
        displayName: 'String',
        icon: 'String',
        fn: function(){},
        show: function(){}
    }
}
```

* `displayName`: Texto que se mostrará en el botón.
* `icon`: Sufijo de las clases de **[glyphicon][glyphicons] de Bootstrap**. Por ejemplo, si se quiere usar `glyphicon glyphicon-asterisk` basta con que esta propiedad contenga el texto `asterisk`.
* `show`: Función que determina cuando debe mostrarse el botón. La acción asociada se mostrará únicamente cuando esta función retorne un valor verdadero.
* `fn`: Función a ejecutar cuando se haga clic en el botón. Esta función debe poder ejecutarse desde el contexto global. Cuando se trata de una acción por registro, recibe como parámetro dicho registro, de lo contrario no recibe parámetros.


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

[glyphicons]: http://getbootstrap.com/components/#glyphicons "Glyphicons de Bootstrap"