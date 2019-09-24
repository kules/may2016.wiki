```java
Iterable<String> names = Arrays.asList("github", "bitbucket");

// Old-fashioned
Iterator<String> iter = names.iterator(); 
while( iter.hasNext() ) { 
  System.out.println(iter.next()); 
}

// Java 5 enhanced for loop
for (String name : names) {
    System.out.println(name);
}

// Java 8 forEach with lambda expression / method reference
names.forEach(System.out::println);`
// Map#forEach
namesMap.forEach((key, value) -> System.out.println(key + " " + value));

// Using Stream
Map<Integer, String> customers = new HashMap<>();
customers.entrySet().stream().forEach(e ->
    System.out.println("Key : " + e.getKey() + " value : " + e.getValue())
);

```