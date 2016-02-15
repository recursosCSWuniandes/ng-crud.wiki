Una de las características que hace posible la reutilización de plantillas a partir de directivas, es la posibilidad de configurarlas a partir de parámetros de entrada.

Por ejemplo, la directiva **listRecords** acepta como parámetros el modelo de datos, los datos, y el conjunto de acciones por registro. Con estos parámetros despliega la información necesaria con el comportamiento que tiene predefinido.

Para entregar dichos parámetros a la directiva, el controlador debe asignar en el scope una referencia al modelo para que la directiva pueda accederlo.

![Functional view for model][model]

La plantilla genérica espera recibir un modelo, el cual es un objeto con dos atributos, uno obligatorio y el otro opcional.

- `fields` es un arreglo con los campos correspondientes a la entidad a mostrar
- `childs` es un arreglo correspondiente a las entidades hacia las cuales la entidad tiene una relación uno a muchos.

```javascript
{
    fields: [{
            name: 'name',
            displayName: 'Name',
            type: 'String',
            required: true
        }, {
            name: 'userId',
            displayName: 'UserId',
            type: 'String',
            required: true
        }, {
            name: 'product',
            displayName: 'Product',
            type: 'Reference',
            service: 'productService',
            options: [],
            required: true
        }], 
    childs: [{
            name: 'cartItems',
            displayName: 'CartItems',
            //template: '', //override generic template
            ctrl: 'cartItemsCtrl'
        }
    ]
}
```

##Configuración de fields
Actualmente, todos los objetos en el arreglo fields deben tener los siguientes atributos:
- `name`: Corresponde al identificador del atributo. Este será el nombre del atributo asignado a los registros creados y editados.
- `displayName`: Este atributo corresponde al nombre que se mostrará en la interfaz gráfica para dicho atributo.
- `type`: Define el tipo de atributo. Dependiendo del valor de este campo puede variar la configuración (ver [Tipos de campos](#tipos-de-campos))
- `required`: Determina si el atributo es requerido. Este valor impacta la interfaz gráfica del formulario.

## Tipos de campos
Actualmente, los tipos de campo aceptados son los siguientes:

- `String`: Corresponde a un campo de texto.
- `Integer`: Corresponde a un campo numérico.
- `Long`: Corresponde a un campo numérico.
- `Currency`: Se trata como un campo numérico, pero al visualizarlo se muestra como divisa.
- `Boolean`: Corresponde a un campo Booleano
- `Date`: Se trata como un campo de texto, pero al editar se despliega un datepicker.
- `Image`: Es un campo de texto destinado a almacenar la URL de una imagen. Al usar el modo galería se muestra la imagen. En modo lista se crea un link a la imagen.
- `Computed`: Es un campo calculado. Estos campos no se persisten en el servidor. Para este tipo de campos debe crearse un atributo adicional llamado `fn`, el cual debe tener una función que recibe como único parámetro un registro (instancia de la entidad) y retorna el valor calculado a partir de sus atributos.
- `Reference`: Este es un campo que hace referencia a una instancia de otra entidad. En el formulario se muestra como un campo de selección. Estos campos deben tener dos atributos adicionales:
  - `service`: Nombre del servicio encargado de hacer las peticiones REST para la entidad.
  - `options`: Arreglo donde se guarda la lista de registros de la entidad referenciada.

[model]: https://cacoo.com/diagrams/EFmA8VfGtmeqgwPC-2B32E.png "Vista funcional del modelo"