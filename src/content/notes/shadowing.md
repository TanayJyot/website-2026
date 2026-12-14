---
tags: 
aliases:
---
# shadowing
##
- This means that if the inherited class(`Student`) has a variable of the same name as the class it is inherited from(`Person`) then if we define things like this:

```java
Person x = new Student(...);

Student.x
```
- Then the `Student.x` will give us the value of the variable x in the `Person` class.
- **Edit**: The earlier example looks more like how something with the [[static variable]] would behave. Shadowing is more about the program will be confused about which x to use if x is defined in both the places.
