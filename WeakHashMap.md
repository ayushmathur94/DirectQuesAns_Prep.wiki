For understanding this , first we have to understand <b> What are weak references , strong references and soft references ?<b>

### Strong References 
By default any object in Java has a strong reference ie. it will be garbage collected only if there are no references to it.

<pre>
private static void strongReference(){
Employee emp = new Employee(1441,"KK");   // strong reference 
emp = null;     // emp becomes Eligible for Garbage Collection
}

</pre>



