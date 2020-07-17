## Why use React?
### 1. Reduce unnecessary page reloading
- React uses a separate React DOM which compares its elements and children and update only the elements with changes made.

### 2. Interactive
- Combines usage of Javascript and HTML in JSX
- Allows use of Javascript variables/expression directly in HTML
- Easy to handles complex and interactive actions that needs to be implemented in webpages.

### 3. Reusable code
- Use of React Components allow cleaner and reusable code
- In JSX, React Components can be used like HTML tags

### 4. Security
- By default, React DOM escapes any values embedded in JSX before rendering them
- Everything is converted to a string before being rendered. This helps prevent XSS (cross-site-scripting) attacks

### 5. Compatibility
- Has native libraries for IOS and Android.

##
## Element
- Smallest building blocks of React apps.
- Immutable objects, cheap to create

```JSX
const element = <h1>Hello, world</h1>;
```

##
## Components
- Accepts arbitrary inputs (called props)
- Returns React elements
- Can be defined as a function or a class, but class has additional features

```JSX
// defined as a function
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

// defined as a class
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

### Props
- Immutable parameters(attributes) passed when React components are created

### State
- Local, private and mutable variables which are fully controlled by the component.
- Usually declared in the component constructor
- State changes uses setState() method

##
## Lifecycles
- Components go through series of lifecycle
    - Mounting
    - Updating
    - Unmounting
![](http://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/ogimage.201804100050.png)

### Mounting
- When an instance of a component is being created and inserted into the DOM
- Will call the following methods in the order:
```Java
constructor()
static getDerivedStateFromProps()
render()
componentDidMount()
```

### Updating
- An update can be caused by changes to props or state.
- Will call the following methods in the order:
```Java
static getDerivedStateFromProps()
shouldComponentUpdate()
render()
getSnapshotBeforeUpdate()
componentDidUpdate()
```

### Unmounting
- When a component is being removed from the DOM
- Will call the following methods in the order:
```Java
componentWillUnmount()
```