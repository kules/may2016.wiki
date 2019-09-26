### Hierarchy

* _Queue_
  * _BlockingQueue_
    * _BlockingDeque_
      * **`LinkedBlockingDeque`**
    * _TransferQueue_
      * **LinkedTransferQueue**
    * **ArrayBlockingQueue**
    * **LinkedBlockingQueue**
    * **DelayQueue**
    * **PriorityBlockingQueue**
    * **SynchronousQueue**
  * _Deque_
    * _BlockingDeque_
      * **`LinkedBlockingDeque`**
    * **ArrayDeque**
    * **ConcurrentLinkedDeque**
    * **LinkedList**
  * **AbstractQueue**
    * **PriorityQueue**
    
### Queue
| Operation | Throws Exception | Return Values |
|---|---|---|
| insert | add | offer |
| remove | remove | poll |
| examine | element | peek | 

### PriorityQueue
Bt default, it is backed by min heap data structure.