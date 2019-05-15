# Three Principles  

## Single Source of Truth  

* State of applications stored in objects tree w/single store 
* Easier to create universal applications  
* Single state tree easier to debug 

## State is Read Only  

* Only way to change state is to emit an action(object)  
* Ensures views and callbacks will not overwrite state  
* Changes are centralized therefore no need to watch subtle race conditions  

## Changes Made w/Pure Functions  

* Pure reducers used to specify state tree transformations  
* Reducers are pure function that take in state and action and return new state  
* We always return new objects  
* With reducers being functions:  
You can control the order in which they are called  
Pass additional data  
Make reusable reducers for common tasks 

***

## Actions  

* Payloads of info that send data from app to store  
* Only source of info  
* `store.dispatch()` used to send actions  

## Actions Creators  

* Functions that create actions  
* They return actions  
* Portable and easy to test
*  Trigger a dispatch when invoked

