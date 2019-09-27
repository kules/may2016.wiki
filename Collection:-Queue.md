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
    * **ConcurrentLinkedQueue**
    
### Queue
| Operation | Throws Exception | Return Values |
|---|---|---|
| insert | add | offer |
| remove | remove | poll |
| examine | element | peek | 

### BlockingQueue
| Operation | Throws Exception | Return Values | Blocks | Times out |
|---|---|---|---|--|
| insert | add | offer | put | offer |
| remove | remove | poll | take | poll |
| examime | element | peek | n/a | n/a |

### PriorityQueue
Backed by min heap data structure by default.

### PriorityBlockingQueue
| Operation | Non-blocking| Blocking|
|---|---|---|
| remove | poll| take |
| PriorityBlockingQueue is unbounded so `#add` and `#offer` is non-blocking. |