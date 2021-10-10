The `computed` property allows you to add dynamic values to your state.  Define functions here, which receive the state in the first parameter.  The state cannot be reassigned from this function, but you may read from it to combine or create new values from it.

```js
const state = new State({

  name: 'Demo',

  state: {
    firstName: 'Jon',
    lastName: 'DeWitt',
  },

  computed: {

    // CAREFUL: the state is NOT destructured here
    fullName(state) {
      return `${state.firstName} ${state.lastName}`
    },
  },

})
```

Get these computed values the same way you get the normal values from the state - the `getters` property.  Even though you defined a function, this getter will be a regular property just like all the others.
```js
console.log(state.getters.fullName) // 'Jon DeWitt'
```