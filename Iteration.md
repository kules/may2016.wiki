```
        Iterable<String> names = Arrays.asList("github", "bitbucket");

        // Java 5 enhanced for loop
        for (String name : names) {
            System.out.println(name);
        }

        // Java 8 forEach
        names.forEach(System.out::println);`
```