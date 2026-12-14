---
tags: 
aliases:
---
# facade design pattern
##
- you create an facade which just calls other functions without needing to break the program as a whole.
- ![[Pasted image 20241210152025.png]]
- Functions from 3 different locations and interactions in the program act from the Facade so we can have the same functionality while having 3 different classes.
	- The initial class is still attached to only one class.
- We want one interface to access everything from a more complex system. 
- ![[Pasted image 20241210195329.png]]
