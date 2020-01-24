To create a state, use the exported constructor with the `new` keyword and pass in a configuration object.  This configuration may take multiple different properties, but to initialize your state, just define an object literal inside the `state` property.

```js
const state = new State({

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