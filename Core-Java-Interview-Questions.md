Q1. What is <b>difference between == and .equals() method </b> in Java with an example ? 

<pre>


	public static void main(String[] args) {
		
	
	String s1 = new String("HELLO");
	
	String s2 = new String("HELLO");
	
	System.out.println(s1==s2); //   false  coz different addresses in memory
 	System.out.println(s1.equals(s2));   // true coz  comparing only values
	
	}

</pre>


Q2. Method overloading and Method Overriding with runtime polymorphism example. 


Q3. Difference between String , String Builder and String Buffer with an example ?

Q.4. What is difference between abstract class and interface ?
<table class="alt">
<tr><th>Abstract Class</th><th>Interface</th></tr>
<tr><td>Abstract class has a default constructor and it is called whenever the concrete class is instantiated </td> <td>Interface doesn't have any constructor and it can't be instantiated<td>
</table>