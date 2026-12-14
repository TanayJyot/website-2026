---
tags:
  - csc207
aliases:
---
# Clean Architecture
##
UI | [[use case]] | Data Storage
- [[interface]]
- [[level]]
- [[use case]]
- [[entity]]
- You do not want to skip layers.
- ![[Pasted image 20241010131528.png]]
- [[dependency rule]]
- [[view]]
- [[controller]]
- [[use case interactor]]
- [[entity]]
- [[Data Access]]
- [[Presenter]]

### Numbers
- Each View may contain several user actions, each of which has 1 action method.  
Each action method has 1 Controller. Each Controller has 1 Interactor. Each  
Interactor has 1 to several Data Access Objects and 1 Presenter. The Presenter  
has 1 to several View Models. The various Views are observing the appropriate  
View Models so that each knows when to update itself.
### How Clean Architecture follow SOLID
- SRP by dividing each class to perform one particular functionality 
- OCP since each of the layers can operate separately from each other based on how much each of them need to know about the details of the program 
	- The database and view do not need to know as much about the functionings of the system which allows them to be in the outermost layer.
	- You can reuse the database for something else
	- The entities can be used for a different program that is doing something similar etc. 
- LSP - idk
- ISP since each interface does one thing and is attached to one interactor
- DIP There are hardly any dependencies on low level details of the program and the dependencies only get higher as we get deeper in the program so this is similar to [[dependency rule]].
