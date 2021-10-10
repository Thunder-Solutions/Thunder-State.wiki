Introducing the `actions` property.  Use this to define functions that update your state.  Each action is fed an object containing the state and payload, so you can destructure it like so.

```js
const state = new State({

  name: 'Demo',

  state: {
    firstName: 'Jon',
    lastName: 'DeWitt',
  },

  actions: {

    // NOTE: Use destructuring to get the state and payload
    changeName({state, payload}) {
      state.firstName = payload.firstName
      state.lastName = payload.lastName
    },
  },

})
```

Now, to _dispatch_ the action, use the `dispatchers` property to access a function that correlates to the action you defined.  This one takes a payload as the only argument, we take care of feeding it the state internally.

```js
const payload = {
  firstName: 'George',
  lastName: 'Washington',
}

state.dispatchers.changeName(payload)
```
