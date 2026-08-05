Props (short for Properties) are used to pass data from a Parent Component to a Child Component. They make components reusable because the same component can display different data based on the props it receives. Props are read-only, which means a child component cannot modify them.

# parent
```jsx
function App() {
  return <Welcome name="Zubair" age={21} />;
}
```

# Child 

```jsx
function Welcome(props) {
  return (
    <h1>Hello {props.name}, Age: {props.age}</h1>
  );
}
```

### Using Destructuring

Instead of writing `props.name` every time, we can destructure props.

```jsx
function Welcome({ name, age }) {
  return (
    <h1>Hello {name}, Age: {age}</h1>
  );
}
```
Props can contain:

- Strings
- Numbers
- Booleans
- Arrays
- Objects
- Functions


A parent component can also pass a function to a child component.

```jsx
function App() {
  const greet = () => alert("Hello!");

  return <Button click={greet} />;
}

function Button({ click }) {
  return <button onClick={click}>Click Me</button>;
}
```

## Rules of Props

- Props are passed from Parent to Child.
- Props are read-only (immutable).
- A child component cannot change its props.
- Props help make components reusable.
- Any JavaScript value can be passed as a prop.