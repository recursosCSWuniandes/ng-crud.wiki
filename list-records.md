# Descripción
Use esta directiva para listar una colección de datos siguiendo una estructura definida.

#Uso
Se usa como un elemento HTML
```html
<list-records
    fields="Object"
    records="Array"
    actions="Array"
    checklist="boolean">
</list-records>
```

# Ejemplo
```html
<list-records
    fields="myFields"
    records="myRecords"
    actions="myActions"
    checklist="showCheckList">
</list-records>
```

```javascript
$scope.myFields = [{
                name: 'name',
                displayName: 'Name',
                type: 'String',
                required: true
            }];
$scope.myRecords = [{id: 1, name: 'Goku'}, {id: 2, name: 'Gohan'}, {id: 3, name: 'Goten'}];
$scope.myActions = {
        save: {
            displayName: 'Save',
            icon: 'save',
            fn: function () {
                ctrl.saveRecord();
            },
            show: function () {
                return !ctrl.readOnly && ctrl.editMode;
            }
        },
        cancel: {
            displayName: 'Cancel',
            icon: 'remove',
            fn: function () {
                ctrl.fetchRecords();
            },
            show: function () {
                return !ctrl.readOnly && ctrl.editMode;
            }
        }
    };
$scope.showCheckList = true;
```