Say we want to react to changes on a particular property in the state...

```js
const state = new State({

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

This can be accomplished via the `watchers` property.  Each property on the state is also added to `watchers` as a function that takes a callback.  This callback will run every time the corresponding property is updated in the state, feeding it the new value as its only argument.

```js
state.watchers.firstName(newFirstName => {
  document.querySelector('#fname').textContent = newFirstName
})
```