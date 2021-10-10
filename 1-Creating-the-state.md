To create a state, instantiate the `State` class with the `new` keyword - or call the `createState()` factory function - and pass in a configuration object.  This configuration may take multiple different properties, but to initialize your state, just define two properties: `name` and `state`.

The `name` property labels this instance and differentiates it from other states created by this same constructor.  This is useful if you want to adopt a pattern using multiple smaller states with more specific concerns, instead of a single global state.

The `state` property should be initialized as an object literal.  This represents the actual structure of the state, and it supports nested objects for more complex data.

```js
const state = new State({

  name: 'Demo',

  state: {
    user: {
      username: 'demo_user',
      email: 'user@demo.com',
      preferences: {
        notifications: true,
        newsletter: false,
      },
    },
    loggedIn: true,
    alert: {
      visible: true,
      text: 'This is a demo alert'
    },
  }

})
```