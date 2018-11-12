### In a custom rule

In a custom rule you, when the result is not valid, you can return a string, that will be the error message returned.

Example:
``` javascript
vdRules: {
   address: {
      field: 'Address',
      myCustomValidation(data, validation) {
         if (data !== 'anyValue')
            return true;

         return '{field} is not a valid {rule}';
      }
   }
}
```

### With own validators

If you have defined your own validators you can also add your messages to the already built ones.

To do so define the messages the follofing way in you component.

``` javascript
vdMessages: {
   customValidator: 'This is not a valid {rule}',
   myOtherValidator: '{field} has wrong value for {rule}'
}
```