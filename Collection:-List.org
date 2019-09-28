Ordered collection. Can contain duplicate and null elements. 

### Implementations
* **ArrayList**: Array of objects. Use when retrieval/search operations are used more.
* **LinkedList**: Double-linked list. Use when insert/delete operations are used more.
* **Vector**: Synchronized
* **Stack**: 
* **CopyOnWriteArrayList** (Concurrent Collection): A thread-safe variant of ArrayList in which all mutative operations (add, set, and so on) are implemented by making a fresh copy of the underlying array.

|                      | ArrayList     | LinkedList |
| -------------------- |-------------| ----------|
| Access Indexing      | Random Access Indexing | Sequential Access Indexing |
| Internal data structure | Array | Doubly linked list |
| Search algorithm | binary search | linear search |

![](https://upload.wikimedia.org/wikipedia/commons/a/a7/Random_vs_sequential_access.svg)

### Time Complexity
|  | ArrayList | LinkedList |
|---|---|----|
| Search | O(1) for `get(index int)` | O(n) |
| Deletion | O(n) | O(1) |
| Insertion | O(n) | O(1) |

### API

| | ArrayList | LinkedList |
|---|---|---|
| Insert | `add` | `add`<br>`addFirst`<br>`addLast`|
| Delete| `remove(index)`<br>`remove(element)`<br>`removeAll(Collection)`<br>`removeIf(Predicate filter)` | `remove(index)`<br>`remove(element)`<br>`removeFirst`<br>`removeLast`<br>`removeAll(Collection)`<br>`removeIf(Predicate filter)` |
| Update | `set(index, element)` | `set(index, element)` |
| Search | `get(index)` | `get(index)` |
| Sort | `Collections.sort(list)` | `Collections.sort(list)` |

### CopyOnWriteArrayList vs Synchronized List

CopyOnWriteArrayList implements all mutative operations (add, set, and so on) by making a fresh copy of the underlying array. So there is no additional overhead during a read operation but massive overhead during a write operation

On the other hand, in case of Collections.synchronizedList(), every operation is synchronized even read operations.

### Functional
Sum of integers
Imperative
```java
int sum = 0;
for (int i : arr) {
    sum += i;
}
```
Functional
```java
int sum = InstStream.of(arr).sum();
```