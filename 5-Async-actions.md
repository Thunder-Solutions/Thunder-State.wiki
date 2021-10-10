You can run asynchronous actions synchronously by returning a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) in the action method, which tells the state to wait until it's finished before moving on to the next action that's dispatched.  This approach alleviates the need for an additional step, where something like Vuex splits `mutations` and `actions` into separate methods.

Remember, you may do this by returning a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) explicitly, or by using [async/await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function).  Since the latter is a bit cleaner, we'll use that in the example below.

```js
const state = new State({

  name: 'Demo',

  state: {
    firstName: 'Jon',
    lastName: 'DeWitt',
  },

  actions: {
    async changeName({state}) {
      const person = await fetch('/newPerson').then(r => r.json())
      state.firstName = person.firstName
      state.lastName = person.lastName
    },
  },

})
```

Now, actions dispatched after this one will not be fired until the previous action has finished.

***

>`done()` is deprecated.  It will still be available for backward compatibility's sake, but it's discouraged to use it in production code going forward.  Please favor the promise method above instead.

Alternatively, you may define a second parameter, which is a "done" function you can run when the asynchronous behavior is finished.  This was inspired by Jest's approach to asynchronous tests.

NOTE: If it is defined as a parameter, new actions dispatched after this one will NOT fire unless it is called.  Be careful not to define it without calling it, or else your state will get hung up waiting for something that will never happen.

```js
// CAREFUL: The done function is NOT part of the destructuring.
changeName({state}, done) {
  fetch('/newPerson').then(r => r.json()).then(person => {
    state.firstName = person.firstName
    state.lastName = person.lastName
    done()
  })
}
```
