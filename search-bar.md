# Descripción
Use esta directiva para crear un formulario de búsqueda.

#Uso
Se usa como un elemento HTML
```html
<search-bar name="=String" fields="=*Array" record="=Object" submit-fn="&function"></search-bar>
```
- `name`: Identificador para poner como prefijo en todos los elementos HTML.
- `fields`: Configuración de los campos a visualizar. Ver [Modelo][model].
- `record`: Objeto en el cual se guardará la información del formulario.
- `submitFn`: Función a ejecutar al hacer clic en *Submit*.

# Ejemplo
```html
<search-bar name="'Book'" fields="model.fields" record="myRecord" submit-fn="myFunction"></search-bar>
```

[model]: https://github.com/recursosCSWuniandes/ng-crud/wiki/Modelo "Modelo"