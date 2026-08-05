useEffect is a React Hook that is used to perform side effects in a component. Side effects are operations that happen outside of rendering the UI, such as fetching data from an API, setting a timer, updating the document title, or adding event listeners.

By default, `useEffect` runs after the component is rendered.

```jsx
useEffect(() => {
  // Side effect code
}, []);
```

The first argument is a callback function, and the second argument is called the dependency array

## Running useEffect Once
If the dependency array is empty, the effect runs only once after the component is mounted.
```jsx
import { useEffect } from "react";

function App() {
  useEffect(() => {
    console.log("Component Mounted");
  }, []);

  return <h1>Hello React</h1>;
}
```
If no dependency array is provided, `useEffect` runs after every render.

```jsx
useEffect(() => {
  console.log("Runs after every render");
});
```

If a variable is added to the dependency array, the effect runs only when that value changes.

```jsx
useEffect(() => {
  console.log("Count changed");
}, [count]);
```

# Rules of useEffect
- Always call `useEffect` at the top level of a component.
- Import it from React before using it.
- Use the dependency array to control when the effect runs.
- Return a cleanup function if needed.
