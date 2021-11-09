## Actions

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

## Dispatchers

Now, to _dispatch_ the action, use the `dispatchers` property to access a function that correlates to the action you defined.  This one takes a payload as the only argument, we take care of feeding it the state internally.

```js
const payload = {
  firstName: 'George',
  lastName: 'Washington',
}

state.dispatchers.changeName(payload)
```

## Getters and Dispatchers Within Actions

As of version 0.2.0, you are now able to access `getters` and `dispatchers` within each action.  The `state` object from the previous examples contains the mutable setters, therefore they do not include computed values.  The `getters` object is a reference to the public immutable values of the state, which is useful if you just need a reference to the computed values, or if you prefer to more clearly mark which values are not being set by the action.  
```js
addDuplicate({state, getters, payload}) {

  // getters.fullName is a computed property, and state.fullName
  // doesn't exist because it's not defined as a value that can be set.
  if (getters.fullName === payload.fullName) {
    state.duplicates += 1
  }
},
```

The `dispatchers` object is the same as the public one used to dispatch actions from the outside.  This provides actions access to call other actions on the state.
```js
changeName({state, dispatchers, payload}) {
  state.firstName = payload.firstName
  state.lastName = payload.lastName
  dispatchers.clearDuplicates()
},
```
One caveat to be aware of concerns the order in which actions are recorded in the [Thunder State: Dev Tools](https://github.com/Thunder-Solutions/Thunder-State/wiki/7-Time-travel-debugging).

Dispatchers are all inherently asynchronous, even if you did not define an async action.  This allows the state to keep track of an action queue, so nothing is dispatched out of order.  Ordinarily, this does not impact behavior for the developer, however it may be useful to know under certain circumstances.  For example, when dispatching actions within other actions, the actions may be recorded out of order.  To address this issue, you may await the action calling other dispatchers.
```js
const changeName = async (newName) => {
  await state.dispatchers.changeName(newName)
  state.dispatchers.addName(newName)
}
```