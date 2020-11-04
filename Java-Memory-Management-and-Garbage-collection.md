In Java, memory management is the process of allocation and de-allocation of objects, called Memory management. Java does memory management automatically. Java uses an automatic memory management system called a garbage collector. Thus, we are not required to implement memory management logic in our application. Java memory management divides into two major parts:

JVM Memory Structure
Working of the Garbage Collector

![memory management](https://media.geeksforgeeks.org/wp-content/uploads/Memory.png)

### Method Area
* It is a logical part of the heap area which is shared among all the threads and is created on virtual machine startup.
* This memory is allocated for class structures, method data and constructor field data, and also for interfaces or special method used in class. Heap can be of fixed or dynamic size depending upon the system’s configuration.
* Though method area is logically a part of heap, it may or may not be garbage collected even if garbage collection is compulsory in heap area.
* The JVM stores the following kinds of information in the method area:
A Fully qualified name of a type (ex: String)
The type's modifiers
Type's direct superclass name
A structured list of the fully qualified names of super interfaces.

### Heap Area
* Heap stores the actual objects. It creates when the JVM starts up. 
* When you use a new keyword, the JVM creates an instance for the object in a heap. While the reference of that object stores in the stack
* There exists only one heap for each running JVM process. When heap becomes full, the garbage is collected.
