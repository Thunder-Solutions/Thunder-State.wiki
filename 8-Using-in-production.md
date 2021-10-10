When using this package for a project in production, it's recommended to disable the Dev Tools, which play no role in assisting the end user anyway.  You can do this by defining the property "enableDevTools" in the state configuration.  By default, this value will be true, if it's not defined.

```js
new State({

  enableDevTools: false,
  
  name: 'Demo',
  state: {/* see the "Creating the state" page for details */},
  actions: {/* see the "Changing the state" page for details */},
})
```

When dev tools are enabled, the state will log each mutation and store it in the history, then publish an event so you can traverse the actions from the [Thunder State: Dev Tools](https://chrome.google.com/webstore/detail/thunder-state-dev-tools/dgjfpfpdpcjkildgafemjcojafkppoib) extension in Chrome.  This can get especially costly when Arrays are modified, since the mutation of an array is stored by deep-cloning the array twice - once for the "before" value, and once again for the "after" value.  This is not necessary in production, because the end user will never rewind/replay the actions.