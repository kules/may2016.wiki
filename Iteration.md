### List and Queue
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
```java
Map<String, Integer> map = new HashMap<>();
map.put("first", 1);

// Old school
Iterator<Map.Entry<String, Integer>> itr = map.entrySet().iterator();
while(itr.hasNext()) {
    Map.Entry<String, Integer> e = itr.next();
    String key = e.getKey();
    Integer value = e.getValue();
}

// Java 5 enhanced for loop
for(Map.Entry<String, Integer> e: map.entrySet()) {
    System.out.printf("%s %d", e.getKey(), e.getValue());
}

// Java 8 Iterable#forEach with lambda expression
map.forEach((k, v) -> System.out.printf("%s %d", k, v));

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
| | Can get index of element |

### Reverse Iteration
```
ListIterator itr = list.listIterator(list.size());
while (itr.hasPrevious()) {
    itr.previousIndex();
    itr.previous();
}
```

### Fast Fail Iteration
If another thread modifies the list while iterating, java runtime throws `ConcurrentModificationException`.

### Split Iterator?
