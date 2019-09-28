### Hierarchy
* _Map_
  * **AbstractMap**
    * **EnumMap**
    * **HashMap**
      * **LinkedHashMap**
    * **WeakHashMap**
  * _SortedMap_
    * _NavigableMap_
      * **TreeMap**
      * _ConcurrentNavigableMap_
        * **ConcurrentSkipListMap**  
  *  _ConcurrentMap_
    * **ConcurrentHashMap**
    * _ConcurrentNavigableMap_
      * **ConcurrentSkipListMap** 

### Map
|  | | Performance |
|--|--|--|
| Insert | `put`<br>`putAll`<br>`putIfAbsent`<br> | |
| Update | `replace`<br>`replaceAll`<br>`compute`<br>`computeIfAbsent`<br>`computeIfPresent` | |
| Remove | `remove`<br>`clear` | |
| Read | `get`<br>`getOrDefault`<br>`containsValue`<br>`containsKey`<br>`forEach`<br>`isEmpty` | |
| View | `entrySet`<br>`keySet`<br>`values` | |

### SortedMap
| | | |
|--|--|--|
| Read | `firstKey`<br>`lastKey`<br>`comparator` | |
| View | `headMap`<br>`subMap`<br>`tailMap` | |
 
### NavigableMap
| | | |
|--|--|--|
| Mutation | `pollFirstEntry`<br>`pollLastEntry` | | 
| Read | `ceilingKey`<br>`floorKey`<br>`higherKey`<br>`lowerKey`<br>`ceilingEntry`<br>`floorEntry` |
| View | `descendingMap`<br>`descendingKeySet`<br>`navigableKeySet`<br>`headMap`<br>`tailMap` |

### Links
* [Java 8: Declarative ways of modifying a Map using compute, merge and replace](https://www.deadcoderising.com/2017-02-14-java-8-declarative-ways-of-modifying-a-map-using-compute-merge-and-replace/)