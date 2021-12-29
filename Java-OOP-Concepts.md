Questions and discussion around OOP concepts are very common in technical interviews.  It is important to not only understand these core concepts but specifically how to apply them in Java. Object Oriented Programming has many benefits including improving code reuse and readability making code easier to maintain, modify and debug. 
Java has specific code structures to facilitate each OOP principle a few of which are outlined below.   

## Encapsulation
* Data Hiding
* An object has data and operations that manipulate that data
* Encapsulation **protects the data** from being left in an invalid state (like a pill capsule protects its drug contents)
* **Obtain by making all data private and creating "getters" and "setters"**
* Method chaining from constructors and setters
* Examples: Person, Order,

## Inheritance
* Give objects parent/child relationships, known as Superclass and SubClass
* Child objects "inherit" properties from parent object, **uses the Java extend keyword**
* No multiple inheritance in Java, but subclasses can be a parent class for another subclass (multilevel)
* Promote code reusability 


## Abstraction
### Java Interfaces (and abstract classes)
* Hide complexity, only show what is needed
* No method implementation, only method signatures
* Defines a contract or specifications that a class (that implements it) must follow
* **Interfaces use java keywords interface and implements** (i.e. public interface OrderInterface and PrintOrder 
* implements OrderInterface)
* **Abstract classes use the keyword abstract (i.e. public abstract class OrderClass)
* Interface (total abstraction) vs abstract class (partial abstraction, abstract class can have method implementation)
* Java doesn't have multiple inheritance, but you can implement numerous interfaces

## Polymorphism
### Method Overloading
* Methods with same name but different parameter lists
### Method Overidding
* Methods with same name and same parameter list
* When a child implements method with same signature from parent class








