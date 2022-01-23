### Creational Design Patterns
<b> Creational design patterns provide solution to instantiate an object in the best possible way for specific situations. These are related to object creation. </b><br>
Singleton Pattern  &nbsp; [see here](https://github.com/ayushmathur94/DirectQuesAns_Prep/wiki/Design-Patterns#singleton-pattern) <br>
Factory Pattern <br>
Abstract Factory Pattern <br>
Builder Pattern <br>
Prototype Pattern

### Structural Design Patterns
Adapter Pattern <br>
Composite Pattern <br>
Proxy Pattern <br>
Flyweight Pattern <br>
Facade Pattern <br>
Bridge Pattern <br>
Decorator Pattern 
### Behavioral Design Patterns
Template Method Pattern <br>
Mediator Pattern <br>
Chain of Responsibility Pattern <br>
Observer Pattern <br>
Strategy Pattern <br>
Command Pattern <br>
State Pattern <br>
Visitor Pattern <br>
Interpreter Pattern  <br>
Iterator Pattern <br>
Memento Pattern 

### Miscellaneous Design Patterns
DAO Design Pattern <br>
Dependency Injection Pattern <br>
MVC Pattern <br>

## Singleton Pattern
1. Singleton Pattern restricts instantiation of class and ensures that only one instance of the class exists in the Java Virtual Machine. It seems to be a very simple design pattern but when it comes to implementation, it comes with a lot of implementation concerns.
2. The singleton class must provide a global access point to get the instance of the class. (ie the instance should be globally accessible.)
3. Singleton classes are used for logging, driver objects, caching and thread pool, database connections.
4. Singleton design pattern is also used in other design patterns like Abstract Factory, Builder, Prototype, Facade etc.
5. java.lang.Runtime and java.awt.Desktop are 2 singleton classes provided by JVM.
6. Outer classes should be prevented to create instance of singleton class.

<b>Implementation of Singleton class

An implementation of singleton class should have following properties:

1. It should have only one instance : This is done by providing an instance of the class from within the class. Outer classes or subclasses should be prevented to create the instance. This is done by making the constructor private in java so that no class can access the constructor and hence cannot instantiate it. 
2. Instance should be globally accessible : Instance of singleton class should be globally accessible so that each class can use it. In Java, it is done by making the access-specifier of instance public. <br>
<b>OR</b><br> 
Private static variable of the same class that is the only instance of the class. And then, declare 
Public static method that returns the instance of the class, this is the global access point for outer world to get the instance of the singleton class.

<pre>

//A singleton class should have public visibility
//so that complete application can use
public class Book {
    
  //static instance of class globally accessible
  public static Book instance = new Book();
  private Book() {
    // private constructor so that class
    //cannot be instantiated from outside
    //this class
  }
}
</pre>

Another singleton example :
<pre>public class DemoSingleton implements Serializable {
    private static final long serialVersionUID = 1L;
 
    private DemoSingleton() {
        // private constructor
    }
 
    private static class DemoSingletonHolder {
        public static final DemoSingleton INSTANCE = new DemoSingleton();
    }
 
    public static DemoSingleton getInstance() {
        return DemoSingletonHolder.INSTANCE;
    }
 
    protected Object readResolve() {
        return getInstance();
    }
}
</pre>

for detailed singleton pattern read this from [journaldev](https://www.journaldev.com/1377/java-singleton-design-pattern-best-practices-examples) and [howtodoinjava](https://howtodoinjava.com/design-patterns/creational/singleton-design-pattern-in-java)

## Factory Pattern

* Factory Design pattern is based on Encapsulation object oriented concept. Factory method is used to create different object from factory often refereed as Item and it encapsulate the creation code. So instead of having object creation code on client side we encapsulate inside Factory method in Java.
* The factory design pattern is used when we have a superclass with multiple sub-classes and based on input, we need to return one of the sub-class. This pattern takes out the responsibility of the instantiation of a class from the client program to the factory class. We can apply a Singleton pattern on the Factory class or make the factory method static. . One of the best examples of factory pattern in Java is BorderFactory Class of Swing API.


