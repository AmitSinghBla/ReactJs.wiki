# What is Redux?
Redux is a pattern and library for managing and updating application state, using events called "actions". It serves as a centralized store for state that needs to be used across your entire application.

## Redux Installation
We need to install the redux packages in node module.
```cmd
npm install redux react-redux
```

# Starting with Redux

1. We will first setup a Store Folder within which we will create a datacenter file named xyz.
2. Install createStore 
```javascript
import { createStore } from "@reduxjs/toolkit";
```
3. **Reducer function**
* Reducers are functions that take the current state and an action as arguments, and return a new state result. A Redux app really only has one reducer function: the "root reducer" function that you will pass to createStore later on.
* The reducer function is responsible for handling all of the actions that are dispatched, and calculating what the entire new state result should be every time.

**Note** They are not allowed to modify the existing state. Instead, they must make immutable updates, by copying the existing state and making changes to the copied values.

```javascript
const counterReducer = (state,action)=>{}
```

4. We will pass the Reducer Function to the createStore, whose result will be stored in a variable.
```javascript
const store = createStore(counterReducer)
```

5. Export the variable
```javascript
export default store
```

This is what it should look like:
```javascript
import { createStore } from "@reduxjs/toolkit";
const counterReducer = (state,action)=>{}
const store = createStore(counterReducer)
export default store
```

# Understanding with Example
