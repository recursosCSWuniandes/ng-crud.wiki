# Descripción
Use esta directiva para crear formularios a partir de la definición del modelo de datos.

#Uso
Se usa como un elemento HTML
```html
<crud-form name="=String" fields="=*Array" record="=Object"></crud-form>
```
- `name`: Identificador para poner como prefijo en todos los elementos HTML.
- `fields`: Configuración de los campos a visualizar. Ver [Modelo][model].
- `record`: Objeto en el cual se guardará la información del formulario.

# Ejemplo
```html
<crud-form name="'Book'" fields="model.fields" record="myRecord"></crud-form>
```

[model]: https://github.com/recursosCSWuniandes/ng-crud/wiki/Modelo "Modelo"