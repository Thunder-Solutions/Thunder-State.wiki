A big benefit to redux is its time travel debugging, so we can't have a good state management solution without that.  Enable time travel by defining the `debugVariable` property.

**NOTE:** This property should not be used in production.

The debugVariable allows you to access the state at the global scope, so things like the browser's JavaScript console can temporarily make use of it to test the state.  Setting it to "state" adds the variable `state` to the global scope and allows you to run `state.timeTravel(-2)` live in the browser, and log the result.

```js
const state = new State({

  debugVariable: 'state',

  state: {
    firstName: 'Jon',
    lastName: 'DeWitt',
  },

  actions: {
    changeName({state, payload}) {
      state.firstName = payload.firstName
      state.lastName = payload.lastName
    },
  },

})
```

The `timeTravel()` method takes one argument: a positive or negative number.  This represents how many actions to travel forward or backward through the state's history, (or "future.")  The return value is always the entire state.