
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
 




