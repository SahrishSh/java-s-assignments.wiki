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

