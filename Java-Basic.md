# Oops concepts include:

1. Inheritance
1. Encapsulation
1. Polymorphism
1. Abstraction
1. Interface

## Inheritance
Inheritance means one class can extend to another class. So that the codes can be reused from one class to another class.

## Encapsulation
Protects the code from others.
Code maintainability.
We can make the variable as private or protected one.

## Polymorphism
A single object can refer the super class or sub-class depending on the reference type which is called polymorphism.
List<Integer> list = new ArralyList();



## overriding

Method overriding happens if the sub class method satisfies the below conditions with the Super class method:
* Method name should be same; 
* Argument should be same; 
* Return type also should be same

## overloading

For method overloading, subclass method should satisfy the below conditions with the Super class method (or) * methods in the same class itself; 
* Same method name; 
* Different argument type; 
* May have different return types

## interface

Multiple inheritance cannot be achieved in java. To overcome this problem Interface concept is introduced.
* All the methods in the interface are internally public abstract void.
* All the variables in the interface are internally public static final that is constants.
* Classes can implement the interface and not extends.
* The class which implements the interface should provide an implementation for all the methods declared in the interface.
