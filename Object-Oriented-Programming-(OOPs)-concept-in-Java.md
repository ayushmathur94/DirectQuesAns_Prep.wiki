1.) What are concepts of Object Oriented Programming (OOPs) ?
    
    1.   Absraction 
    2.   Encapsulation
    3.   Polymorphism 
    4.   Inheritance
    5.   Association
    6.   Composition
    7.   Aggregation


2.)  What is Abstraction ? 

    Abstraction is the concept of hiding of internal implementation while showing only basic interface/functionality 
    to the user. 
    For example, a method that adds two integers. The internal processing of the method is hidden from the outer 
    world.
    Since all the methods of the interface are abstract and the user doesn’t know how a method is written except the 
    method signature/prototype. Using interfaces, you can achieve (complete) abstraction.




Another way to achieve abstraction in Java, is with interfaces.


3.) What is an interface in Java?
    
    Interface looks like a class but it is not a class. The methods declared in interface are by default 
    abstract (only method signature, no body). Also, the variables declared in an interface are public, static
    & final by default. To access the interface methods, the interface must be  "implemented" (kinda like inherited) 
    by another class with the implements keyword (instead of extends). The body of the interface method is provided
    by the "implement" class. The class that implements interface must implement all the methods of that interface. 
    Also, java programming language does not allow you to extend more than one class, However you can implement more
    than one interfaces in your class.
    Eg. 
                 


             interface Inf1{
             public void method1();
             }
           interface Inf2 extends Inf1 {
           public void method2();
           }
           public class Demo implements Inf2{
       /* Even though this class is only implementing the
        * interface Inf2, it has to implement all the methods 
        * of Inf1 as well because the interface Inf2 extends Inf1
        */
          public void method1(){
         System.out.println("method1");
        }
        public void method2(){
	System.out.println("method2");
        }
        public static void main(String args[]){
	 Inf2 obj = new Demo();
	obj.method2();
        } 
      }