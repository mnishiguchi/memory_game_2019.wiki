Custom-redux for simple redux-like state management capability

**store/appStore.js**

I define custom state management logic using `useReducer`, and export `useAppStore` custom hook that exposes state and state updater functions as an object.
That way, I can encapsulate all the redux-like implementation detail.

https://github.com/mnishiguchi/memory_game_2019/blob/master/src/store/appStore.js

**components/App.js**

- I import and use `useAppStore` in the top-level `App` component.
- I define `AppContext` that make the store available to any children.

https://github.com/mnishiguchi/memory_game_2019/blob/master/src/components/App.js