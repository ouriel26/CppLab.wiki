##Eliminate Side Effects

* **The Problem:** C++ let's you use operators like ++ and -- to make your code very compact. It also can be used to create code that generates ambiguous results, as well as being unreadable.
* **The Hack:** Write statements that perform one operation only. Don't use ++ and -- except as standalone statements.

```C++
i = 0;
// Bad code : Two sub-expressions involving i : i++ and  i ;  
//The compiler is free to execute them in any order it wants to
array[i++] = i; 
```