---
tags:
  - csc207
aliases:
---
# Java Practice Quizzes
##
- [[variable declaration]]
- [[reference type]]
- [[primitive]]
- [[function call stack]]
- [[object space]]
- [[static space]]
- [[String]]
- [[StringBuilder]]
- [[character]]
- [[__init__|constructor]]
- [[static method]]
- [[static variable]]
- [[array]]
- [[MITx course - Knowledge Base - Casting]]
- [[Aliasing]]
- [[shallow copy]]

## Quizzes 2
- [[overloading]]
- [[static variable]] #csc207/question Not sure how this works
- [[toString]]
- [[string interning]]
- [[Comparable]]
- [[comparator]]
- [[MITx course - Knowledge Base - Casting]]

## Quizzes to redo
- Quiz1.4

```java
int[] tweedle = new int[20];
int[][] dee = new int[5][10];
String[] dum = new String[22];

tweedle[1] = 1;
tweedle[2] = 100;
dum[0] = new String("Hi");

dee[0][0] = 0;
dee[0][1] = 1;
dee[0][2] = 2;
```

- ![[Pasted image 20241005172403.png]] This doesn’t work because the index does not exist
- ![[Pasted image 20241005172454.png]] `tweedle[2]` = 100, which is out of the index range
- Quiz 1.7
- ![[Pasted image 20241006120516.png]] this is a new `String` being generated which is why this is a deep copy.
- ![[Pasted image 20241006121758.png]] This is false because you cannot triple greater you can only take one at a time.

- ![[Pasted image 20241006122724.png]] [[string pool]]

- Quiz 2.3 Q4
- ![[Pasted image 20241006174216.png]]
- [[equals method]]
- ![[Pasted image 20241006174357.png]] This will check objects by default instead of values because there is no equals method defined for `SimpleClass`.
- ![[Pasted image 20241006183844.png]] We were searching for something that gives us the option to do multiple things.
- ![[Pasted image 20241007142511.png]]
- ![[Pasted image 20241007155318.png]]
