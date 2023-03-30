if we are updating the state and it is depending on the previous state then we should use below mentioned way

```javascript 

    const [userInput, setUserInput] = useState({
    enteredTitle: "",
    enteredAmount: "",
    enteredDate: "",
   });



```

the above one is state now if you want to update any one among this combined state 

```javascript

setUserInput( (prevState)=>{
                             ...prevState,
                          enteredDate:"someUpdatedValue"
                    }

```




