JSX (JavaScript XML) is a syntax extension used in React that allows us to write HTML-like code inside JavaScript. It makes React code more readable, easier to write, and simpler to understand. Although JSX looks like HTML, it is not HTML. Before the browser runs the code, React converts JSX into normal JavaScript using `React.createElement()` also known as Babel

```jsx
const element = <h1>Welcome to React</h1>;
```
The above code is transformed by React into:

```javascript
const element = React.createElement(
  "h1",
  null,
  "Welcome to React"
); #now this is called coversion through babel so code run
```
Writing user interfaces without JSX is possible, but the code becomes difficult to read and maintain. JSX provides a cleaner and more natural way to describe the UI.
Using JSX makes the code shorter, cleaner, and easier to understand, especially in large applications.

## Using JavaScript Inside JSX

One of the biggest advantages of JSX is that it allows us to use JavaScript expressions directly inside HTML-like code. JavaScript expressions are written inside **curly braces `{}`**.

### Using Variables

```jsx
const name = "Zubair";

function App() {
  return <h1>Hello, {name}</h1>;
}
```
# Rules of JSX

When writing JSX, there are some important rules to follow.

### 1. Return Only One Parent Element

A React component must return a single root element.
You can also use a React Fragment.
Every JSX tag must be properly closed.
Since `class` is a reserved keyword in JavaScript, React uses `className`.
Comments in JSX are written using curly braces.

| HTML | JSX |
|------|------|
| class | className |
| for | htmlFor |
| style="color:red" | style={{ color: "red" }} |
| <!-- Comment --> | {/* Comment */} |
| Some tags may remain open | Every tag must be closed |

JSX have some advantages
- Makes code easier to read and write.
- Creates user interfaces in a simple way.
- Allows JavaScript and HTML-like code together.
- Reduces code complexity.
- Improves code maintainability.
- Makes React components more reusable.