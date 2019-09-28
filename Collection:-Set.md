### Set

* _Set_
  * **AbstractSet**
    * **EnumSet**
    * **CopyOnWriteArraySet** (concurrent)
    * **HashSet**
      * **LinkedHashSet**
    * **TreeSet**
  * _SortedSet_
    * _NavigableSet_
      * **ConcurrentSkipListSet** (concurrent)
      * **TreeSet**

| | Data Structure | Sorting | Iterator | Nulls |
|--|--|--|--|--|
| HashSet | HashMap| no | Fail-fast | Yes |
| LinkedHashSet | LinkedHashMap | Insertion order | fail-fast | Yes |
| EnumSet | Array of Enum | Natural Order | Weakly consistent | no |
| TreeSet | TreeMap(Red-black Tree) | Sorted | Fail-fast | depends |
| CopyOnWriteArraySet | Array | No | Snapshot | Yes |

## SortedSet
* `first`
* `last`
* `comparator`
* `subSet`
* `headSet`
* `tailSet`