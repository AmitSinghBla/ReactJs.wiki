# Definition
React Hooks are simple JavaScript functions that we can use to isolate the reusable part from a functional component. Hooks can be stateful and can manage side-effects.

# useState()
useState is React Hook that allows you to add state to a functional component. It returns an array with two values: the current state and a function to update it. The Hook takes an initial state value as an argument and returns an updated state value whenever the setter function is called.

To use the useState Hook, we first need to import it into our component.
```
import { useState } from "react";
```

Example

```
import { useState } from "react";

function FavoriteColor() {
  const [color, setColor] = useState(""); 
}
```
1. color, is the current state
2. setColor, is the function that is used to update our state
3. We set the initial state to an empty string: useState("")

## Update the value of state
```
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
```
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
The useEffect Hook allows you to perform side effects in your components.



