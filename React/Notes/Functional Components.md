A Functional Component is a JavaScript function that returns JSX. It is the simplest way to create components in React. Functional components are reusable, easy to understand, and are the recommended way of writing React components. They can also use React Hooks like `useState` and `useEffect`.
```jsx
function Welcome() {
  return <h1>Welcome to React</h1>;
}
```

# Arrow function is widly used due to its syntax which is short and easy
```jsx
const Welcome = () => {
  return <h1>Welcome to React</h1>;
};
```

A component name should always start with a **capital letter**. React treats lowercase names as HTML elements, and if you write with small letter it show error

To display a component on the screen, import it and use it like an HTML tag.
```jsx
function App() {
  return (
    <div>
      <Welcome />
    </div>
  );
}
```

# some Features
- Simple and easy to write.
- Reusable throughout the application.
- Return JSX to display UI.
- Can receive data using Props.
- Can manage state using Hooks.
- Can perform side effects using `useEffect`.

## Rules of Functional Components

- Component name must start with a capital letter.
- A component should return only one parent element.
- Components should return valid JSX.
- Use Props to pass data from parent to child. #props means properties
- Keep components small and reusable.

## Advantages

- Less code than class components.
- Easy to read and maintain.
- Better performance and readability.
- Supports React Hooks.
- Preferred in modern React applications.