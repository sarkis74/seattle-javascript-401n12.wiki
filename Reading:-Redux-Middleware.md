# Ways of Logging  

## Logging Manually  

Using console.log(store.getState()) after store.dispatch(action)  

### Wrapping Dispatch  

Create a function for logging  

### Monkeypatching Dispatch  

Replaces the dispatch function on the store instance  

## Crash Reporting  

Tracks Redux errors if they occur after dispatching an action  

### Hiding Monkeypatching  

Create an apply middleware function where more than one middleware function is passed  

### Removing Monkeypatching  

Chain middleware via next() dispatch function used as a parameter  

### Naïvely Applying the Middleware  

Create a middleware function that obtains the final fully wrapped dispatch() function and returns a copy of the store