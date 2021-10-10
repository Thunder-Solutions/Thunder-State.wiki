Now that your state was created, you can get values from it by referencing the `getters` property, which gets created automatically from your initial state.

```js
const state = new State({

  name: 'Demo',

  state: {
    firstName: 'Jon',
    lastName: 'DeWitt',
  },

})

console.log(state.getters.firstName) // 'Jon'
console.log(state.getters.lastName) // 'DeWitt'
```