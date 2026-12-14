---
tags: 
aliases:
---
# package
##
- packages help us organize code and help us restrict code based on [[access modifier]]s.
- you cannot restrict things within a package.
	- If you have a `use case` package then all the packages within this package should be able to interact with each other doesn’t mean anything. Your only option is to have them [[private instance attribute]] or make them [[public instance attribute]].
- just because there is a signup inside `use_case` package doesn’t mean they have some kind of *connection*. 
- [[package by layer]]
- [[package by feature]]
- [[package by inside or outside]]
- [[package by component]]
