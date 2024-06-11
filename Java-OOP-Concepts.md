****Notes used during live help session ****

Questions and discussion around OOP concepts are very common in technical interviews.  It is important to not only understand these core concepts but specifically how to apply them in Java. Object Oriented Programming has many benefits including improving code reuse and readability making code easier to maintain, modify and debug. 
Java has specific code structures to facilitate each OOP principle, a few of which are outlined below.   

## Encapsulation
* Data Hiding
* An object has data and operations that manipulate that data
* Encapsulation **protects the data** from being left in an invalid state (like a pill capsule protects its drug contents)
* **Obtain by making all data private and creating "getters" and "setters"**
* Method chaining from constructors and setters
* How to make a read only data? Write only data? 
* Examples: Person, Order, ?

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
* **Abstract classes use the keyword abstract **(i.e. public abstract class OrderClass)
* Interface (total abstraction) vs abstract class (partial abstraction, abstract class can have method implementation)
* Java doesn't have multiple inheritance, but you can implement numerous interfaces

## Polymorphism
In Java polymorphism refers to methods with the same name taking on different forms(execution paths).  The execution path is determined either by type of the object or the number of parameters.  
### Method Overloading
* Static polymorphism (at compile time)
* Methods with same name but different parameter lists
### Method Overriding
* Dynamic polymorphism (a run time)
* Methods with same name and same parameter list
* When a child or subclass implements a method with same name and parameter list from parent class

## Common technical interview questions: 
* What is the difference between an Abstract class and an Interface? 
* Does Java support multiple inheritance? 
* What is polymorphism?
* How does Java support polymorphism? 
* How is encapsulation achieved in Java?








