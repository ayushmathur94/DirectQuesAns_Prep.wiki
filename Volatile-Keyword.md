* Volatile keyword is used as an indicator to Java compiler and Thread that do not cache the value of this variable and always read it from the main memory.
* Volatile keyword cannot be used with method or class and it can only be used with a variable.

Accessing a volatile variable synchronizes all the cached copied of the variables in the main memory. <br>
Volatile can only be applied to instance variables, which are of type object or private. <br>
A volatile object reference can be null. <br>