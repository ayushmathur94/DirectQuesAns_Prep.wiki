# What is Dependency Injection ?
* Dependency Injection design pattern allows us to remove the hard-coded dependencies and make our application loosely coupled, extendable and maintainable. 
* We can implement dependency injection pattern to move the dependency resolution from compile time to runtime.
* Loose coupling between classes can be possible by defining interfaces for common functionality and the injector will instantiate the objects of required implementation. The task of instantiating objects is done by the container according to the configurations specified by the developer.

**Benefits of Dependency Injection are:** <br>
1). Separation of concerns. <br>
2). Boiler plate code reduction in application classes because all work to initialize dependencies is handled by the injector component. <br>
3). Configurable components makes application easily extendable. <br>
4). Unit testing is easy with mock  objects. <br>

**Disadvantages of Dependency Injection:** . <br>
1). If overused, it can lead to maintenance issue because effect of changes are known at "runtime".