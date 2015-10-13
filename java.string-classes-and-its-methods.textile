   string is a sequence of charaters like "HELLO","My name is Sahrish"etc. In java string is an immutable object which means it is constant and cannot be change once it created.
There are two ways to declare string in java.
1.string literal 
2.using new keyword
 String str1 = "Welcome";
String str2 = "Welcome";
we have not created any string object using new keyword above. The compiler does that task for us it creates a string object having the string literal (that we have provided , in this case it is “Welcome”) and assigns it to the provided string instances.

For example there are 10 string instances that have same value, it means that in memory there is only one object having the value and all the 10 string instances would be pointing to the same object
String str1 = new String("Welcome");
String str2 = new String("Welcome");
in the above case compiler created two new object in memory having same values.
# =>Java String class methods:
**1.string.uppercase()**
String s="Sahrish Shafque"
System.out.println(s.uppercase());   //SAHRISH SHAFIQUE
**2.String.lowercase()**
String s="Sahrish Shafque"
System.out.println(s.lowercase());   //sahrish shafique
# 3.String.trim()
This function will remove white spaces before and after string. 
String s="Sahrish Shafque"
System.out.println(s.trim());//SahrishShafique
# 4.String.endswith();
This function will returns the result in boolean form(true/false).
String s="Sahrish Shafque"
System.out.println(s.endswith("e")); //true
# 5.String.startswith();
This function will returns the result in boolean form(true/false).
String s="Sahrish Shafque"
System.out.println(s.startwith("Sa")); //true
# 6.String.CharAt()
The string charAt() method returns a character at specified index.
String s="Sahrish Shafque"
System.out.println(s.charAt(4));      // i
System.out.println(s.charAt(11));     // f
# 7.String.lenght();
this function will return the lenght of string.
String s="Sahrish Shafque"
System.out.println(s.lenght());  // 15 
# 8.String.concat();
this function is used to join two strings;
String s1="Sahrish";
String s2="shafiq";
str=s1.concat(s2);
System.out.println(str); //sahrishshafiq
# 9.String.replace();
this string replace the occurance of character  with new character;
str='Remind me later';
System.out.println(str.replace(('m','M'));  //Remind Me later
# 10.String.equalsIgnoreCase()
equalsIgnoreCase() determines the equality of two Strings, ignoring thier case (upper or lower case doesn't matters with this fuction ).
String str = "java";
System.out.println(str.equalsIgnoreCase("JAVA")); // JAVA
# Q:what is mutable and immutable object in java?
mutable rhat can be changed or immutable object connot be changed once declared
An Immutable object is a kind of object whose state cannot be modified after it is created. This is as opposed to a mutable object, which can be modified after it is created.In Java, objects are referred by references. If an object is known to be immutable, the object reference can be shared. For example, Boolean, Byte, Character, Double, Float, Integer, Long, Short, and String are immutable classes in Java, but the class StringBuffer is a mutable object in addition to the immutable String.
