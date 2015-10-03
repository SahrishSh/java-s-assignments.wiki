=> 10 classes of Util.java .
Java.util package contains the collections framework, legacy collection classes, event model, date and time facilities, internationalization, and miscellaneous utility classes.
The classes of java.util are :+1: 

1.java.util Array
2.java.util Currency
3.java.util date
4.java.util calender
5.java.util Hashset
6.java.util Local
7.java.util Oservable
8.java.util Random
9.java.util stake
10.java.util vector
11.java.util Scanner
=> Methods used in Scanner are:

Method	Description
nextByte()	Accept a byte
nextShort()	Accept a short
nextInt()	Accept an int
nextLong()	Accept a long
next()	        Accept a single word
nextLine()	Accept a line of String
nextBoolean()	Accept a boolean
nextFloat()	Accept a float
nextDouble()	Accept a double
=>We import the Scanner class using the following line. 

import java.util.Scanner;
The import statement should be the first line in our program. And then as usual we write the code for our class or program, similar to what we have done earlier. 

import java.util.Scanner;
   public class Addition {
      public static void main(String[] args) {
      // some code here
=> The following code shows the complete program which accepts two numbers from the user and adds them and displays the result. 

import java.util.Scanner;
public class Addition {
   public static void main(String[] args) {
      Scanner s = new Scanner(System.in);
      System.out.print("Enter first number: ");
      int firstNumber = s.nextInt();
      System.out.print("Enter second number: ");
      int secondNumber = s.nextInt();
      int sum = firstNumber + secondNumber;
      System.out.println("The result of addition was " + sum);
   }
} 
   }
}  

=>Other Pakages that use util.java are:

1.java.applet
2.java.awt
3.java.lang
4.java.math
5.java.net
6.java.sql
7.java.security
8.java.Beans
9.java.io
10.java.text
