# React Context API
## Definition
The React Context API is a way for a React app to effectively produce global variables that can be passed around. This is the alternative of moving props from grandparent to child to parent, and so on.
## How to use Context API?
1. Create a file e.g. Context.js
2. Then we need to create the Context object with the createContext() function.
```
import React, { createContext } from "react";
const Context = createContext();
```
3. We need to wrap the parent component markup with the Context Provider to ensure that all child components have access to the shared data.
4. If we have an App component that acts as the parent component of the application, using the Context provider would look something like this :
```
const App = () => {
  return <Context.Provider>/* ... */</Context.Provider>;
};
```
5. The Provider component accepts a "value" prop that holds the shared data, and any component that is a child of the Provider component can access that shared data.
```
const App = () => {
 const [text, setText] = useState("");
  return (
    <Context.Provider value={{ text }}>
      /* ... */
    </Context.Provider>
  );
};
```
6. We’ll now assume App is to render a child component named Child.
```
const App = () => {
 const [text, setText] = useState("");
  return (
    <Context.Provider value={{ text }}>
      <Child />
    </Context.Provider>
  );
};
```
7. We can have the Child component retrieve the current context value with the help of the useContext Hook.

# useContext()
The useContext Hook provides function components access to the context value for a context object. Takes the context object (i.e., value returned from React.createContext() as the one argument it accepts and returns the current context value as given by the nearest context provider.

8. Now the Child component in our example use the useContext hook to access the data property available in our application context.
```
const Child = () => {
  const ctx = useContext(Context);
  return <div>{ctx.data}</div>;
};
```





