useState is a React Hook that allows functional components to store and manage data. Whenever the state changes, React automatically re-renders the component and updates the UI.
Before Hooks, only class components could manage state. With `useState`, functional components can also have their own state.


```jsx
const [state, setState] = useState(initialValue);
```

- **state** → Stores the current value.
- **setState** → Updates the state.
- **initialValue** → The default value of the state.


# Why useState
- Stores data inside a component.
- Automatically updates the UI when data changes.
- Makes components interactive.
- Removes the need for class components to manage state.

# Rules of useState
- Always call `useState` at the top level of a component.
- Never call Hooks inside loops or conditions.
- Never update state directly.
- Always use the setter function (`setState`) to update state.
