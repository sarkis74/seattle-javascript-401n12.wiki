## Composition vs Inheritance  

> Because everything in React is a component, we can reuse these components all across our code.  

### Containment 

* The children prop is used to pass children elements
*  It also lets other components pass children to them via JSX  
* You can come up with your own convention instead of children props  
* Because React elements are objects you can pass them as props  

### Specialization  

* We can create generic/specific relationships between similar components 
* Composition works equally well for components defined as classes  

## Thinking in React  


* Step 1: Break The UI Into A Component Hierarchy 
> Single Responsibility Principle: component should do one thing   
* Step 2: Build A Static Version in React 
> Build components that reuse other components and pass data using props 
* Step 3: Identify The Minimal (but complete) Representation Of UI State 
> DRY: use the minimum necessary to render the state   
* Step 4: Identify Where Your State Should Live  
> Try to find a common owner component  
* Step 5: Add Inverse Data Flow 
> Use callback whenever the state needs updating
 
 



 



 



