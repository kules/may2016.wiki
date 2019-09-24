## Varargs
Methods that take a variable number of arguments.
```java
public void printTotal(int... numbers) {
    int total = Arrays.stream(numbers).sum();
    int total2 = IntStream.of(numbers).sum();
    System.out.format("Total: %s, %s", total, total2);
}

// method call
public static void main(String args[])  { 
    printTotal(1);         // one parameter 
    printTotal(3, 5, 6);   // three parameters 
    printTotal();          // no parameter 
} 
```
### Prior use
Arguments are passed as array. 

### Implementation
Compiler stores vararg arguments into an array resulting in a _leaky abstraction_.

### Notes
* Only one vararg parameter.
* Should be the last parameter.
* Generic methods that include vararg input parameters can cause heap pollution.