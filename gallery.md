# Descripción
Use esta directiva para listar una colección de datos como fichas, con la capacidad de mostrar imágenes.

#Uso
Se usa como un elemento HTML
```html
<list-records
    fields="=*Object"
    records="=*Array"
    actions="=*?Array"
    checklist="=?boolean">
</list-records>
```

- `fields`: Configuración de los campos a visualizar. Ver [Modelo][model].
- `records`: Colección de datos a mostrar. Se mostrará únicamente los atributos incluidos en el modelo.
- `actions`: Configuración de las acciones por registro. Ver [Acciones][actions].
- `checklist`: Bandera para indicar si se debe mostrar la casilla de selección.

# Ejemplo
```html
<list-records
    fields="myFields"
    records="myRecords"
    actions="myActions"
    checklist="showCheckList">
</list-records>
```

[model]: https://github.com/recursosCSWuniandes/ng-crud/wiki/Modelo "Modelo"
[actions]: https://github.com/recursosCSWuniandes/ng-crud/wiki/Acciones "Acciones"