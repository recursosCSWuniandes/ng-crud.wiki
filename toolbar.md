# Introducción
La directiva de toolbar permite crear rápidamente un menú con acciones globales, manteniendo un estándar en la visualización de los botones que ejecutan dichas acciones.

# Uso

```html
<toolbar name="=String"
    display-name="=String"
    actions="=*Object">
</toolbar>
```

- `name`: Identificador que será usado como prefijo para todos los botones de las acciones.
- `displayName`: Nombre a mostrar en la parte izquierda del toolbar.
- `actions`: Acciones a presentar en el toolbar. Ver [Acciones][actions].

# Ejemplo
```html
<toolbar name="'book'"
    display-name="'Book'"
    actions="myActions">
</toolbar>
```

[actions]: https://github.com/recursosCSWuniandes/ng-crud/wiki/Acciones "Acciones"