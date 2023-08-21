# React Context API
## Definition
The React Context API is a way for a React app to effectively produce global variables that can be passed around. This is the alternative of moving props from grandparent to child to parent, and so on.
## How to use Context API?
1. Create a file e.g. Context.js
2. Then we need to create the Context object with the createContext() function.
```javascript
import React, { createContext } from "react";
const Context = createContext();
```
3. We need to wrap the parent component markup with the Context Provider to ensure that all child components have access to the shared data.
4. If we have an App component that acts as the parent component of the application, using the Context provider would look something like this :
```javascript
const App = () => {
  return <Context.Provider>/* ... */</Context.Provider>;
};
```
5. The Provider component accepts a "value" prop that holds the shared data, and any component that is a child of the Provider component can access that shared data.
```javascript
const App = () => {
 const [text, setText] = useState("");
  return (
    <Context.Provider value={{ txt: text }}>
      /* ... */
    </Context.Provider>
  );
};
```
6. We’ll now assume App is to render a child component named Child.
```javascript
const App = () => {
 const [text, setText] = useState("");
  return (
    <Context.Provider value={{ txt: text }}>
      <Child />
    </Context.Provider>
  );
};
```
7. We can have the Child component retrieve the current context value with the help of the useContext Hook.

# useContext()
The useContext Hook provides function components access to the context value for a context object. Takes the context object (i.e., value returned from React.createContext()) as the one argument it accepts and returns the current context value as given by the nearest context provider.

8. Now the Child component in our example use the useContext hook to access the data property available in our application context.
```javascript
const Child = () => {
  const ctx = useContext(Context);
  return <div>{ctx.txt}</div>;
};
```

## Example
if we had numerous child components within the component hierarchy tree. As an example, assume we had Child, Child2, Child3, Child4 and Child5 components where each child component is a parent to the other. We’ll have the lowest-most component (Child5) attempt to access and render the Context data value.
```javascript
import React, { createContext, useContext, useState } from "react";

const Context = createContext();

const Child5 = () => {
  const ctx = useContext(Context);
  return <div>{ctx.txt}</div>;
};

const Child4 = () => {
  return <Child5 />;
};

const Child3 = () => {
  return <Child4 />;
};

const Child2 = () => {
  return <Child3 />;
};

const Child = () => {
  return <Child2 />;
};

const App = () => {
const [text, setText] = useState("Hi");
  return (
    <Context.Provider value={{ txt: text }}>
      <Child />
    </Context.Provider>
  );
};
```
Data from the parent <App /> component will be rendered in the <Child5 /> component without the need to prop-drill data through every component in the tree.





