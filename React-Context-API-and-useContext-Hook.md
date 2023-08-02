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
3. To have context available in the entire component tree, we need to wrap the parent component markup with the Context provider(to ensure that all child components have access to the shared data).
4. If we have an <App /> component that acts as the parent component of the application, using the Context provider would look something like this :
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





