An interface which contains single abstract method,any no of default method and static method is called functional interface

@FunctionalInterface used to ensure that interface have only single abstract method,not mendatory annotation.
When using this annotation if we will have two abstract method in interface there would be compile time error.
Error : Unexpected @FunctionalInterface annotation

Important Points : 
1.In the child interface we can't define new abstract method otherwise we wil get CE.
Ex. @FunctionalInterface
    interface P{ public void m1();}
    @FunctionalInterface 
    interface C extends P{ public void m2();}

2. In above case if child interface is not declared as functional interface then it will compile.

3. Valid 
Ex. @FunctionalInterface
    interface P{ public void m1();}
    @FunctionalInterface 
    interface C extends P{ public void m1();}

4. Valid 
Ex. @FunctionalInterface
    interface P{ public void m1();}
    @FunctionalInterface 
    interface C extends P{ }

