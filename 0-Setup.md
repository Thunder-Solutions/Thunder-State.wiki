This package may be used with or without the use of ES modules or Node.

Assuming you do have a standard modern project with a `package.json` file, you can open your terminal and run `npm install @thundersolutions/state`.  Then, to use it, you can use [import](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import).

You can get the class or factory function as named exports:
```js
import { State, createState } from '@thundersolutions/state'
```
Or get the `State` class as a default export:
```js
import State from '@thundersolutions/state'
```
You can also get the `createState()` factory function from the `State` class:
```js
const { createState } = State
```
If that syntax looks unfamiliar, you can read more about [object destructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment#Object_destructuring) on MDN.
***
Alternatively, if your project does not support Node modules, you can still take advantage of this package by including it as a [UMD](https://github.com/umdjs/umd) with a script tag via [unpkg](https://unpkg.com).
```html
<script src="https://unpkg.com/@thundersolutions/state/umd/thunderState.min.js"></script>
<script>
  const { State, createState } = ThunderState
</script>
```
Read more about [object destructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment#Object_destructuring) on MDN.