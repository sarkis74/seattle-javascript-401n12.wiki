# React JS Components

## Function Components  

* Plain JS function w/props as argument  

* Returns React element  

* Stateless

## Class Components  

* Extends the React.Component class  

* Allows use of setState()  

* Stateful  

# React JS States  

* An objects managed within a component  

Example  

`class Clock extends React.Component {`  
`constructor(props) {`  
`super(props);`  
`this.state = {date: new Date()};`  
`}`  

`render() {`  
  `return (`  
     `<div>`  
        `<h1>Hello, world!</h1>`  
        `<h2>It is {this.state.date.toLocaleTimeString()}.</h2>`  
     `</div>`  
    `);`  
   `}`  
`}`

In this example, this.state functions as a variable that is rendered onto the frontend.  

# React JS Lifecycle  

* Custom functionality executed during different phases of a component  

### Lifecycle Methods Available When:  

* Component gets created and inserted into the DOM  

* Component updates  

* Component gets removed from the DOM 







