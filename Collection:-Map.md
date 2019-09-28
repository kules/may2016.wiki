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

# Map
|  | | Performance |
|--|--|--|
| Insert | `put`<br>`putAll`<br>`putIfAbsent`<br> | |
| Update | `replace`<br>`replaceAll`<br>`compute`<br>`computeIfAbsent`<br>`computeIfPresent` | |
| Remove | `remove`<br>`clear` | |
| View | | |

### Links
* [Java 8: Declarative ways of modifying a Map using compute, merge and replace](https://www.deadcoderising.com/2017-02-14-java-8-declarative-ways-of-modifying-a-map-using-compute-merge-and-replace/)