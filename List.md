Ordered collection. Can contain duplicate and null elements. 

### Implementations:
* **ArrayList**: Array of objects. Use when retrieval/search operations are used more.
* **LinkedList**: Double-linked list. Use when insert/delete operations are used more.
* **Vector**: Synchronized
* **Stack**: 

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
| Insertion | `add` | `add`<br>`addFirst`<br>`addLast`|
| Deletion| `remove(int)`<br>`remove(Object)`<br>`removeAll(Collection)`<br>`removeIf` | `remove(int)`<br>`remove(Object)`<br>`removeFirst`<br>`removeLast`<br>`removeAll(Collection)`<br>`removeIf` |