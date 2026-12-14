---
tags: 
aliases:
---
# adaptor design pattern
##
- ![[Pasted image 20241128192646.png]]
- If you want to fit a square peg into the round hole then you would need a class in the middle that would convert the square peg to the round hole.
- This class in the middle is the `SquarePegAdapter`.
- follow [[open closed principle]] since we are extending the class to fit the square pegs instead of modifying the original class.
- [[single responsibility principle]] since the adaptor does only one job which is to adapt. 
- [[Liskov substitution principle]] since the SquarePegAdaptor behaves like the RoundPeg.
