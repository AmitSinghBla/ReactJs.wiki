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




