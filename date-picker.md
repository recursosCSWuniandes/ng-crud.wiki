# Descripción
Usar esta directiva cuando se necesite crear rápidamente un campo de selección de fecha. 
- `model`: Definición del campo de acuerdo al modelo de datos. Ver [Modelo][model].
- `value`: Variable a enlazar con el valor seleccionado. Este campo es asociado con la directiva `ng-model`

# Uso

```html
<date-picker value="=myValue" model="=fieldModel"></date-picker>
```
# Ejemplo
```html
<date-picker value="record.birthDate" model="myModel.birthDate"></date-picker>
```

[model]: https://github.com/recursosCSWuniandes/ng-crud/wiki/Modelo "Modelo"