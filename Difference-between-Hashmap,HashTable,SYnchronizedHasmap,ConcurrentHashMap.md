Difference between HashTable and concurrentHashMap

1) Hashtable is belongs to the Collection framework; ConcurrentHashMap belongs to the Executor framework.

2) Hashtable uses single lock for whole data. ConcurrentHashMap uses multiple locks on segment level (16 by default) instead of object level i.e. whole Map.

3) ConcurrentHashMap locking is applied only for updates. In case of retrievals, it allows full concurrency, retrievals reflect the results of the most recently completed update operations. So reads can happen very fast while writes are done with a lock.

4) ConcurrentHashMap doesn't throw a ConcurrentModificationException if one thread tries to modify it while another is iterating over it and does not allow null values.

5) ConcurrentHashMap returns Iterator, which fails-safe (i.e. iterator will make a copy of the internal data structure) on concurrent modification.

6) ConcurrentHashMap uses a database shards logic (Segment[] segments), i.e. divides the data into shards(segments) than puts locks on each shard (segment) instead of putting a single lock for whole data (Map).

7) ConcurrentHashMap is more efficient for threaded applications.