# Java 5
## Varargs
Methods that take a variable number of arguments.
```java
public void printTotal(int... numbers) {
    int total = Arrays.stream(numbers).sum();
    System.out.println(String.format("Total: %s", total);
}

// method call
public static void main(String args[])  { 
    printTotal(1);         // one parameter 
    printTotal(3, 5, 6);  // three parameters 
    printTotal();            // no parameter 
} 
```
### Prior use
Arguments are passed as array. 

### Implementation
Compiler stores vargarg arguments into an array.

### Notes
* Only one vargars parameter.
* Should be the last parameter.