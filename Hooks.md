# Definition
React Hooks are simple JavaScript functions that we can use to isolate the reusable part from a functional component. Hooks can be stateful and can manage side-effects.

# useState()
useState is React Hook that allows you to add state to a functional component. It returns an array with two values: the current state and a function to update it. The Hook takes an initial state value as an argument and returns an updated state value whenever the setter function is called.

To use the useState Hook, we first need to import it into our component.
```javascript
import { useState } from "react";
```

Example

```javascript
import { useState } from "react";

function FavoriteColor() {
  const [color, setColor] = useState(""); 
}
```
1. color, is the current state
2. setColor, is the function that is used to update our state
3. We set the initial state to an empty string: useState("")

## Update the value of state
```javascript
import { useState } from "react";

function FavoriteColor() {
  const [color, setColor] = useState("red");

  return (
    <div>
      <h1>My favorite color is {color}!</h1>
      <button type="button" onClick={() => setColor("blue")}>Blue</button>
    </div>
  )}
```

## Updating Objects and Array in State
```javascript
import { useState } from "react";

function Car() {
  const [car, setCar] = useState({
    brand: "Ford",
    model: "Mustang",
    year: "1964",
    color: "red"
  });

  const updateColor = () => {
    setCar(previousState => {
      return { ...previousState, color: "blue" }
    });
  }

  return (
    <>
      <h1>My {car.brand}</h1>
      <p>It is a {car.color} {car.model} from {car.year}.</p>
      <button type="button" onClick={updateColor}>Blue</button>
    </>
  )
}
```
# useEffect()
The useEffect Hook allows you to perform side effects in your components. Some examples of side effects are: fetching data, directly updating the DOM, and timers. It will be called at last.
useEffect accepts two arguments. The second argument is optional. 
```javascript
useEffect(<function>, <dependency>)
```

## No dependency passed
```javascript
useEffect(() => {
  //Runs on every render
});
```

## An empty array
```javascript
useEffect(() => {
  //Runs only on the first render
}, []);
```

## Props or state values
```javascript
useEffect(() => {
  //Runs on the first render
  //And any time any dependency value changes
}, [prop, state]);
```
Example
```javascript
import { useState, useEffect } from "react";

function App() {
    const [count, setCount] = useState(0);
    const [calculation, setCalculation] = useState(0);
  
    useEffect(() => {
      console.log("inside useEffect")
      setCalculation(() => count * 2);
    }, [count]); // <- add the count variable here
  
    const onClickFunc = ()=>{
        console.log("inside onClickFunc")
        setCount((count) => count + 1)
        console.log(count)
    }
    console.log(count, calculation)

    return (
      <>
        <p>Count: {count}</p>
        <button onClick={onClickFunc}>+</button>
        <p>Calculation: {calculation}</p>
      </>
    );
  }

export default App
```

# React Memo
React Memo is a higher-order component that wraps around a component to memorize the rendered output and avoid unnecessary renderings. A memorized component will only re-render when there is a change in props value or when the state and context of the component change.
You can wrap your component with React.memo() like this
```javascript
const myComponent = (props) => {
    /* render using props */
};

export const MemoizedComponent = React.memo(myComponent);
```
Use it when your component often renders with the same props. This happens to child components who are forced to re-render with the same props whenever the parent component renders.

# useMemo()
The useMemo is a hook used in the functional component of react that returns a memorized value. useMemo() accepts 2 arguments — a function compute that computes a result, and the dependencies array. 
```javascript
useMemo(()=>{
  doSomething();
}, [dependencies]);
```
1. If the dependencies don't change during the next renderings, then useMemo() doesn't invoke compute, but returns the memorized value.
2. If the dependencies change during re-rendering, then useMemo() invokes compute, memorizes the new value, and returns it.

# useCallback()
useCallback is a hook that will return a memorized version of the callback function that only changes if one of the dependencies has changed. 
```javascript
useCallback(()=>{
  doSomething();
}, [dependencies]);
```
Example
```javascript
function App() {
  const [listTitle, setListTitle] = useState('My List');

  const changeTitleHandler = useCallback(() => {
    setListTitle('New Title');
  }, []); // No Dependency. It will render only once 

  const listItems = useMemo(() => [5, 3, 1, 10, 9], []); // No Dependency. It will render only once 

  return (
    <div className="app">
      <DemoList title={listTitle} items={listItems} /> // If there is No change in listItems, then DemoOutput will not re-render.
      <Button onClick={changeTitleHandler}>Change List Title</Button>
    </div>
  );
}

export default App;
```
**The main difference between useMemo and useCallback hook is, useMemo returns memoized value and useCallback returns memoised function.**




