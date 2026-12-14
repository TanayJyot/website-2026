---
tags: 
aliases:
---
# hybrid translation
##
- This is what [[Java]] does
### What [[Java]] does
- It first translates code to [[bytecode]] which is an intermediate phase that looks a lot like [[assembly]]. 
```shell
javac HelloWorld.java
```

- A [[build system]] then takes the `HelloWorld.class` file and makes it into something that we can use.
- When we actually want to run the code, the [[build system]] will take the `HelloWorld.class` and run the [[__main__]] from this class.
