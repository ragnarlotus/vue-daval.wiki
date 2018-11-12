### Definitions
To define the rules of each data path you must include `vdRules` in your component, imitating the data path.

The array elements will take rules defined for the array.

Example:
``` javascript
data: () => ({
   owner: {
      name: undefined,
      email: undefined
   },

   phones: [
      '123456789',
      '987654321'
   ],

   addressBook: [{
      name: 'name 1',
      addres: 'addres 1'

   }, {
      name: 'name 1',
      addres: 'addres 1'
   }]
}),

vdRules: {
   owner: {
      name: { required: true, minlen: 4 },
      email: { type: 'email' }
   },

   phones: { required: true, minlen: 9 },

   addressBook: {
      name: { required: true },
      addres: { required: true, minlen: 10 }
   }
}
```

### Validations
Paths are reached through the shorthand variable `$vd` in the component.

To validate a defined path use that path and call `$validate` which will return a promise.

To validate just the owner data we would use:

``` javascript
this.$vd.owner.$validate().then(() => {
   // Owner data is correct

}).catch(() => {
   // Owner data has errors
});
```

To validate just the addres book:
``` javascript
this.$vd.addressBook.$validate().then(() => {
   // Address book data is correct

}).catch(() => {
   // Some address book data has error
});
```

To validate all the data:
``` javascript
this.$vd.$validate().then(() => {
   // All data is correct

}).catch(() => {
   // Some data has error
});
```

### Validation path properties

For each validation path having rules you can retrieve the following properties

| Property | Description |
|----------|-------------|
| $validated | Indicates if it has been already validated |
| $hasError | Indicates if has any error |
| $error | Will return the first error message |
| $errors | Return an array of error messages |

This are mostly used in the template to display the error of a related field.

You can also retrieve `$errors` from a parent path and will get an object with the path as key and an array of error messages for each child with errors.
