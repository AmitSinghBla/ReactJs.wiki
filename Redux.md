# What is Redux?
Redux is a pattern and library for managing and updating application state, using events called "actions". It serves as a centralized store for state that needs to be used across your entire application.

## Redux Installation
We need to install the redux packages in node module.
```cmd
npm install redux react-redux
```

# Starting with Redux

1. We will first setup a Store Folder within which we will create a datacenter file named xyz.
2. install createStore 
```javascript
import { createStore } from "@reduxjs/toolkit";
```