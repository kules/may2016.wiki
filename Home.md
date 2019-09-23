# Java 5
## Varargs
Methods that take a variable number of arguments.
```java
public void method(String... names) {
    int length = names.length;
    for (String n : names) {}
}

// method call
public static void main(String args[])  { 
    method("name1");         // one parameter 
    method("name1", "name2", "name3");  // three parameters 
    method();            // no parameter 
} 
```
### Prior use
Arguments are passed as array. 

### Implementation
Compiler stores vargarg arguments into an array.

### Notes
* Only one vargars parameter.
* Should be the last parameter.