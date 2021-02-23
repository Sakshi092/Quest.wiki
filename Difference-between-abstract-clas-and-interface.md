[Answer](https://www.javatpoint.com/difference-between-abstract-class-and-interface)[Answer](https://beginnersbook.com/2013/05/java-abstract-class-method/)

Abstract Class :
 1.can have abstract and non abstract method.

 2.abstract class can have final ,non final,static and non static members.

 3.abstract class can extends another class and implement interface 

 4.A class derived from the abstract class must implement all those methods that are declared as abstract in the parent class

 5.Abstract class cannot be instantiated which means you cannot create the object of it. To use this class, you need to create another class that extends this this class and provides the implementation of abstract methods, then you can use the object of that child class to call non-abstract methods of parent class as well as implemented methods(those that were abstract in parent but implemented in child class).

 6. If a child does not implement all the abstract methods of abstract parent class, then the child class must need to be declared abstract as well
