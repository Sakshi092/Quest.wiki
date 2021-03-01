Difference between HashTable and concurrentHashMap

1) Hashtable is belongs to the Collection framework; ConcurrentHashMap belongs to the Executor framework.

2) Hashtable uses single lock for whole data. ConcurrentHashMap uses multiple locks on segment level (16 by default) instead of object level i.e. whole Map.

3) ConcurrentHashMap locking is applied only for updates. In case of retrievals, it allows full concurrency, retrievals reflect the results of the most recently completed update operations. So reads can happen very fast while writes are done with a lock.

4) ConcurrentHashMap doesn't throw a ConcurrentModificationException if one thread tries to modify it while another is iterating over it and does not allow null values.

5) ConcurrentHashMap returns Iterator, which fails-safe (i.e. iterator will make a copy of the internal data structure) on concurrent modification.

6) ConcurrentHashMap uses a database shards logic (Segment[] segments), i.e. divides the data into shards(segments) than puts locks on each shard (segment) instead of putting a single lock for whole data (Map).

7) ConcurrentHashMap is more efficient for threaded applications.

Synchronized HashMap Vs HashTable Vs ConcurrentHashMap In Java :

                        Synchronized HashMap    	                               HashTable	                               ConcurrentHashMap
Locking Level	       1)  Object Level	                                              1) Object Level	                                1)  Segment Level

Synchronized operations	1)All operations are synchronized.	                      1)All operations are synchronized.	Only update operations are synchronized.

How many threads can enter into a map at a time?	1)Only one thread	       1)Only one thread	                1)By default, 16 threads can perform update operations and any number of threads can perform read operations at a time.

Null Keys And Null Values	1)Allows one null key and any number of null values.	1)Doesn’t allow null keys and null values.	1)Doesn’t allow null keys and null values.

Nature Of Iterators	        1)Fail-Fast	                                        1)Fail-Safe	                               1)Fail-Safe

Introduced In?	                1)JDK 1.2	                                        1)JDK 1.1	                               1)JDK 1.5

When To Use?	                1)Use only when high level of data consistency is required in multi threaded environment.	1)Don’t Use. Not recommended as it is a legacy class.	1)Use in all multi threaded environment except where high level of data consistency is required.
