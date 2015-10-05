### **Q=>What is Abstract and interface class in java?**
# ## `**(i).Abstract()**`
A class must be declared abstract when it has one or more abstract methods. A method is declared abstract when it has a method heading, but no body – which means that an abstract method has no implementation code inside curly braces like normal methods do.
When to use abstract methods in Java?

Why you would want to declare a method as abstract is best illustrated by an example. Take a look at the code below:

/* the Figure class must be declared as abstract 
   because it contains an abstract method  */

public abstract class Figure
{
	/* because this is an abstract method the 
	   body will be blank  */
	public abstract float getArea();	
}

public class Circle extends Figure
{
	private float radius;

	public float getArea()
	{
		return (3.14 * (radius ^ 2)); 	
	}
}

public class Rectangle extends Figure
{
	private float length, width;

	public float getArea(Figure other)
	{
		return length * width;
	}
}
# ## (ii)Interface in java:
An interface differs from an abstract class because an interface is not a class. An interface is essentially a type that can be satisfied by any class that implements the interface.

Any class that implements an interface must satisfy 2 conditions:

It must have the phrase "implements Interface_Name" at the beginning of the class definiton.
It must implement all of the method headings listed in the interface definition.
This is what an interface called "Dog" would look like:

public interface Dog
{
	public boolean Barks();

	public boolean isGoldenRetriever();
}
Now, if a class were to implement this interface, this is what it would look like:

public class SomeClass implements Dog
{
	public boolean Barks{
	// method definition here
	
	}

	public boolean isGoldenRetriever{
	// method definition here
	}
}