
String str = "knowledge";

This creates a string literal containing "knowledge" and assigns it a reference str.

//assigns a new reference to the same string "knowledge" 
String s = str;

str = str.concat(" base");

This appends " base" to str. 

HOW IS IT POSSIBLE SINCE STRING OBJECTS ARE IMMUTABLE ?

when the above statement is executed, the JVM takes value of String str i.e. "knowledge" and appends  " base" , giving us
the value "knowledge base" . Now since strings are immutable , the JVM can't assign this value to str, so it creates a new
String object , gives it a value "knowledge base" and gives it a reference str.

An important point to note here is that, while the String objects is immutable, its reference variables is not. So, that's why in 
above example the reference was made to refer a newly formed String Object.
 


<pre><code> import java.io.*;
  
class GFG {
    public static void main(String[] args)
    {
        String s1 = "java";
        s1.concat(" rules");
  
        // Yes, s1 still refers to "java"
        System.out.println("s1 refers to " + s1);
    }
}

<strong>Output: </strong>
s1 refers to java

</code></pre>

<strong>What’s happening: </strong>

The first line is pretty straightforward: create a new String "java" and refer s1 to it.
Next, the VM creates another new String "java rules", but nothing refers to it. So, the second String is instantly lost. We can’t reach it.
The reference variable s1 still refers to the original String "java".