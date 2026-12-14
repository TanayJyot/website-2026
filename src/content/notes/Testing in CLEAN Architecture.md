---
tags: 
aliases:
---
# Testing in CLEAN Architecture
##
- You would create a controller and return a presenter. 
- In the middle you would also want to check if the [[state]] of the objects are also being maintained.
- Here the presenter is just asserting things instead of working with the view model. 
___
- The Test acts as a controller sending data to the the [[use case interactor]] then once this data is sent you would create a mock presenter. 
- Once you execute on the interactor using the controller it will come searching to the test case for the output boundary which will be your mock object.
