Conditional Rendering means displaying different UI based on a condition. Instead of always showing the same content, React allows us to render components or elements depending on a value, such as whether a user is logged in or not.

We can use an `if` statement before the `return` statement.

```jsx
function App() {
  const isLoggedIn = true;

  if (isLoggedIn) {
    return <h1>Welcome Back!</h1>;
  }

  return <h1>Please Login</h1>;
}
```
The ternary operator is the most common way to perform conditional rendering.

```jsx
function App() {
  const isLoggedIn = true;

  return (
    <div>
      {isLoggedIn ? <h1>Welcome Back!</h1> : <h1>Please Login</h1>}
    </div>
  );
}
```
# Using Logical AND (&&)

The `&&` operator is used when you want to display something only if the condition is true.

```jsx
function App() {
  const isAdmin = true;

  return (
    <div>
      {isAdmin && <h2>Admin Panel</h2>}
    </div>
  );
}
```
If `isAdmin` is `false`, nothing will be displayed.

You can also store JSX inside a variable and render it later.


# When to Use Conditional Rendering

- Show Login or Logout button.
- Display loading messages.
- Show user profile after login.
- Hide or show specific sections.
- Display error or success messages.

# Rules

- Use `if` for complex conditions.
- Use the ternary operator for two possible outputs.
- Use `&&` when you only want to show something if the condition is true.
- Keep conditions simple to make the code readable.
