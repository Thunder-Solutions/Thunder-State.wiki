First, make sure you've imported the necessary item ...

```js

// get the class or factory function as named exports
import { State, createState } from '@thundersolutions/state'

// or get the `State` class as a default export
import State from '@thundersolutions/state'

// You can also get the `createState()` factory function from the State class
const { createState } = State
// https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment#Object_destructuring
```
... Or include it as a UMD.
```html
<script src="https://unpkg.com/@thundersolutions/state/umd/thunderState.min.js"></script>
<script>
  const { State, createState } = ThunderState
  // https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment#Object_destructuring
</script>
```

To create a state, use the exported `State` class with the `new` keyword - or call the `createState` factory function - and pass in a configuration object.  This configuration may take multiple different properties, but to initialize your state, just define two properties: `name` and `state`.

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