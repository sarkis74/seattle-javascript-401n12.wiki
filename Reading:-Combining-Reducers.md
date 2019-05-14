## combineReducers

* Helpful when due to complexity there are too many components  
* Turns object w/different values reducing functions into a single reducer  
* The resulting reducer can be passed to createStore  
* It calls every child reducer and gathers their result in one object

### Arguments  
Object w/values referencing different reducers  

### Return  
Reducer that invokes reducers and reducers inside reducers  

### combineReducers Rules  
* Actions not recognized must return first argument  
* Must never return undefined  
* If state/argument is undefined must return initial state 

** Example ** 

`import { combineReducers } from 'redux `  
`import todos from './todos'`  
`import visibilityFilter from './visibilityFilter'`  
  
`export default combineReducers({  `  
`todos,   `  
`visibilityFilter  `  
`})`