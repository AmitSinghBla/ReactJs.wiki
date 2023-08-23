**App.js**

```javascript
import Counter from './components/Counter';


function App() {
  return (
    <Counter />
  );
}

export default App;
```

**Counter.js**

```javascript
import classes from './Counter.module.css';
import { useState } from 'react'
import { useDispatch, useSelector } from 'react-redux';

const Counter = () => {
  const [value, setValue] = useState();
  const counter = useSelector((state) => state.counter);
  const show = useSelector((state) => state.show);
  const dispatch = useDispatch();
  const valueHandler = (event) => { setValue(event.target.value)}
  const incrementHandler = () => { dispatch({type:"increment"}) };
  const decrementHandler = () => { dispatch({type:"decrement"}) };
  const increaseHandler = () => { dispatch({type:"increase",amount:5}) }
  const resetHandler = () => { dispatch({type:"reset"}) };
  const showHandler = () => { dispatch({type:"show"}) };

  return (
    <main className={classes.counter}>
      <h1>Redux Counter</h1>
      {show && <div className={classes.value}>{counter}</div>}
      <input value={value} onChange={valueHandler}/>
      <button onClick={incrementHandler}>Increment</button>
      <button onClick={decrementHandler}>Decrement</button>
      <button onClick={increaseHandler}>Increase</button>
      <button onClick={resetHandler}>Reset</button>
      <button onClick={showHandler}>Show</button>

    </main>
  );
};

export default Counter;
```

**DataCenter.js**

```javascript
import { legacy_createStore as createStore } from 'redux'

const counterReducer = (state={counter:0, show:true},action)=>{
    if(action.type === "increment"){
        return { counter : state.counter +1, show : state.show }
    }

    if(action.type === "decrement"){
        return { counter : state.counter -1, show : state.show }
    }

    if(action.type === "reset"){
        return { counter : 0, show : state.show }
    }
    if(action.type === "increase"){
        return { counter : state.counter + action.amount, show : state.show }
    }
    if(action.type === "show"){
        return { counter : state.counter, show: !state.show }
    }

    return state;
}

const store = createStore(counterReducer);

export default store
```

**index.js**
```javascript
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import App from './App';

import { Provider } from 'react-redux';
import store from './Store/DataCenter';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Provider store={store}><App /></Provider>);
```