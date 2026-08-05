List Rendering is used to display multiple items from an array. In React, we usually use the `map()`method to loop through an array and render each item as a JSX element.

```jsx
function App() {
  const fruits = ["Apple", "Banana", "Orange"];

  return (
    <ul>
      {fruits.map((fruit) => (
        <li>{fruit}</li>
      ))}
    </ul>
  );
}
```

The `map()` method creates a new JSX element for each item in the array.

Arrays often contain objects instead of simple strings.

```jsx
function App() {
  const students = [
    { id: 1, name: "Ali" },
    { id: 2, name: "Ahmed" },
    { id: 3, name: "Zubair" }
  ];

  return (
    <ul>
      {students.map((student) => (
        <li key={student.id}>{student.name}</li>
      ))}
    </ul>
  );
}
```
# What is a Key?

A key is a special prop that helps React identify each item in a list. It allows React to efficiently update, add, or remove items without re-rendering the entire list.

```jsx
<li key={student.id}>{student.name}</li>
```

Always use a unique value as the key, such as an `id`
If your list doesn't have a unique ID, you can use the array index.

```jsx
{
  fruits.map((fruit, index) => (
    <li key={index}>{fruit}</li>
  ));
}
```

># Note:
# Using the index as a key is okay for static lists, but it is not recommended for dynamic lists where items can be added, removed, or reordered etc.(Important)

# Rules of List Rendering
- Use `map()` to render arrays.
- Every item should have a unique `key`.
- Prefer `id` over `index` as the key.
- Return valid JSX inside the `map()` function.