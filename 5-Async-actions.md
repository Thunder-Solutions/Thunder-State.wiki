You can accomplish asynchronous actions by defining a second parameter, which is a function you can run to tell the state  this action is finished.  This is inspired by Jest's approach to asynchronous tests, and alleviates the need for an additional property, where something like vuex splits `mutations` and `actions` into separate steps.

```js
const state = new State({

  state: {
    firstName: 'Jon',
    lastName: 'DeWitt',
  },

  actions: {
    changeName({state}, done) {
      fetch('/newPerson').then(r => r.json()).then(person => {
        state.firstName = person.firstName
        state.lastName = person.lastName
        done()
      })
    },
  },

})
```

Now, actions dispatched after this one will not be fired until each previous action has finished.