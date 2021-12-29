Presenting Java OOP concepts that are frequently discussed during interviews
OOP improves code reuse and readability
Java has specific code structures to facilitate each OOP principle. 

## Java Encapsulation
* an object has data and operations that manipulate that data
* encapsulation protects the data from being left in an invalid state
* **obtain by making all data private and creating "getters" and "setters"**
* example showing venerable data
* make data private
* add access modifiers aka "getters" and "setters"


## Java Inheritance
* Give objects parent/child relationships, known as Superclass and SubClass
* child objects "inherit" properties from parent object, **uses the Java extend keyword**
* no multiple inheritance in Java, but subclasses can be a parent class for another subclass (multilevel)
* promote code reuse 
* concept of generic to specific

## Abstraction
### Java Interfaces (and abstract classes)
* hide complexity, only show what is needed
* no method implementation, only method signatures
* defines a contract or specifications that a class (that implements it) must follow
* **interfaces use java keywords interface and implements** (i.e. public interface OrderInterface and PrintOrder 
* implements OrderInterface)
* **abstract classes use the keyword abstract (i.e. public abstract class OrderClass)
* interface (total abstraction) vs abstract class (partial abstraction, abstract class can have method implementation)
* Java doesnt have multiple inheritance, but you can implement numerous interfaces

## Polymorphism
### Method Overloading
* methods with same name but different parameter lists
### Method Overidding
* methods with same name and same parameter list
* when a child implements method with same signature from parent class









