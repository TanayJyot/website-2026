---
tags: 
aliases:
  - UML Class Diagrams
---
# Unified Modelling Language Class Diagrams

##
- comes from the [[Function Specification|specification analysis]]
- [[noun-verb analysis]]
### Steps
- Understand the [[specification]] really really well
- Look for the [[class]]es that are needed for this context ([[noun]])
- Look for the [[Method in CS]]([[verb]])
- Look for the [[attribute]]s, ([[noun]]/[[adjective]]) that describe the core classes.
- Are there any [[collaborator]] classes for the class that we are working with.
- Look for [[MITx course - Abstraction|Abstraction]], 
- Repeat ➰

## What they look like

![[Pasted image 20241210130224.png]]
- We need the student to have its own `toString` method because we also need to consider that the student’s `toString` method will also have the `studentID`.
