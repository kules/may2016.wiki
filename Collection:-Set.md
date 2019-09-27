### Set

* _Set_
  * **AbstractSet**
    * **EnumSet**
    * **CopyOnWriteArraySet** (concurrent)
    * **HashSet**
    * **TreeSet**
    * **LinkedHashSet**
  * _SortedSet_
    * _NavigableSet_
      * **ConcurrentSkipListSet** (concurrent)
      * **TreeSet**

| | Data Structure | Sorting | Iterator | Nulls |
|--|--|--|--|--|
| HashSet | Hash Table | no | Fail-fast | Yes |
| LinkedHashSet | Hash table plus linked list | Insertion order | fail-fast | Yes |
| EnumSet | Bit Vector | Natural Order | Weakly consistent | no |
| TreeSet | Red-black Tree | Sorted | Fail-fast | depends |
| CopyOnWriteArraySet | Array | No | Snapshot | Yes |

## SortedSet
* `first`
* `last`
* `comparator`
* `subSet`
* `headSet`
* `tailSet`