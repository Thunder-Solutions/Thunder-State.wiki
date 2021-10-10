Say we want to react to changes on a particular property in the state...

```js
const state = new State({

  name: 'Demo',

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

This can be accomplished via the `watchers` property.  Each property on the state is also added to `watchers` as a function that takes a callback.  This callback will run every time the corresponding property is updated in the state, feeding it the new value as the first argument, and an optional clean-up function as the second argument.

```js
state.watchers.firstName((newFirstName, destroy) => {
  document.querySelector('#fname').textContent = newFirstName
  destroy() // removes this watcher so it will no longer react to changes
})
```

The same also applies to computed properties.

```js
...

 computed: {
    fullName(state) {
      return `${state.firstName} ${state.lastName}`
    },
  },

...
```
```js
state.watchers.fullName((newFirstName, destroy) => {
  document.querySelector('#name').textContent = newFullName
  destroy() // removes this watcher so it will no longer react to changes
})
```