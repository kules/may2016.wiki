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

// Java 8 Iterable#forEach with lambda expression / method reference
names.forEach(System.out::println);
```

### Map
```
Map<String, Integer> map = new HashMap<>();
map.put("first", 1);

// Old school
for(Map.Entry<String, Integer> entry: map.entrySet()) {
    System.out.printf("Key: %s | Value: %d", entry.getKey(), entry.getValue());
}

// Java 8 Iterable#forEach with lambda expression
map.forEach((key, value) -> System.out.println(key + " " + value));

// Java 8 Stream
map.entrySet().stream().forEach(e ->
    System.out.printf("Key : %s | value : %d",e.getKey(), e.getValue())
);
```

### Iterator vs ListIterator

| Iterator | ListIterator|
|---------|---------|
| Can traverse in forward direction only | Can traverse both forward and backward directions |
| | Can add/remove/update(`#set`) elements to the collection |