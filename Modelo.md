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
- `type`: Define el tipo de atributo. Dependiendo del valor de este campo puede variar la configuración (ver [Tipos de campos](#)
- `required`: Determina si el atributo es requerido. Este valor impacta la interfaz gráfica del formulario.

## Tipos de campos
Actualmente, los tipos de campo aceptados, y sus respectivas configuraciones son los siguientes:

- 