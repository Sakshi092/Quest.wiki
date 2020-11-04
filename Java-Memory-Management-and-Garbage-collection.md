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

### Stack Area
* A stack is created at the same time when a thread is created and is used to store data and partial results which will be needed while returning value for method and performing dynamic linking.
* Stacks can either be of fixed or dynamic size. The size of a stack can be chosen independently when it is created.
* The stack memory is allocated per thread
* The variables which are stored in the stack have certain visibility, called scope.
**Stack Frame:** Stack frame is a data structure that contains the thread?s data. Thread data represents the state of the thread in the current method.

* It is used to store partial results and data. It also performs dynamic linking, values return by methods and dispatch exceptions.
* When a method invokes, a new frame creates. It destroys the frame when the invocation of the method completes.
* Each frame contains own Local Variable Array (LVA), Operand Stack (OS), and Frame Data (FD).
* The sizes of LVA, OS, and FD determined at compile time.
* Only one frame (the frame for executing method) is active at any point in a given thread of control. This frame is called the current frame, and its method is known as the current method. The class of method is called the current class.
* The frame stops the current method, if its method invokes another method or if the method completes.
* The frame created by a thread is local to that thread and cannot be referenced by any other thread.

### Native Method Stack
* Also called as C stacks, native method stacks are not written in Java language. This memory is allocated for each thread when its created. And it can be of fixed or dynamic nature.
*  Java Native Interface (JNI) calls the native stack. The performance of the native stack depends on the OS.

### PC Registers
Each JVM thread which carries out the task of a specific method has a program counter register associated with it. The non native method has a PC which stores the address of the available JVM instruction whereas in a native method, the value of program counter is undefined. PC register is capable of storing the return address or a native pointer on some specific platform.