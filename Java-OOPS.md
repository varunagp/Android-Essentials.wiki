1. Abstraction : Abstraction is implemented in Java using interface and abstract class.

2. Encapsulation : Encapsulation is implemented using four types of access level modifiers: public, protected, no modifier and private.

3. Inheritance : Son inheriting the properties of Mother and Father.
   - Do it by extends keyword.

4. Polymorphism : Which can take more than one form.
   - Example a method
   - Runtime Polymorphism/ dynamic binding : Method overriding is an example of dynamic binding.
   - Compile time polymorphism/ static binding : Method overloading is an example of static binding.

5. What is the meaning of “IS-A” and “HAS-A” relationship?
 “IS-A” relationship implies inheritance. A sub class object is said to have “IS-A” relationship with the super class or interface. If class A extends B then A “IS-A” B. It is transitive, that is, if class A extends B and class B extends C then A “IS-A” C. The “instanceof” operator in java determines the “IS-A” relationship.

When a class A has a member reference variable of type B then A “HAS-A” B. It is also known as Aggregation.

6. What is Aggregation?
Aggregation is also known as “HAS-A” relationship. When class Car has a member reference variable of type Wheel then the relationship between the classes Car and Wheel is known as Aggregation. Aggregation can be understood as “whole to its parts” relationship.

Car is the whole and Wheel is part. Wheel can exist without the Car. Aggregation is a weak association.

7. Can we override the final method in Java? (answer)
No, you cannot override a final method in Java, final keyword with the method is to prevent method overriding. You use final when you don't want subclass changing the logic of your method by overriding it due to security reason. This is why String class is final in Java. This concept is also used in template design pattern where template method is made final to prevent overriding.

8. Can we have a non-abstract method inside interface? (answer)
From Java 8 onward you can have a non-abstract method inside interface, prior to that it was not allowed as all method was implicitly public abstract. From JDK 8, you can add static and default method inside an interface.

9. Final class - cannot be extended
10. Final method - cannot be overidden
11. Final variable - cannot change its value

12. Exceptions : 
try, catch and Finally block

Checked/Compile time exceptions : File not found exception.
Unchecked/Runtime exceptions : Null pointer exception.

Difference between throws and throw keywords, throws is used to postpone the handling of a checked exception and throw is used to invoke an exception explicitly.

13. Static keyword and Static block

14. Super keyword : We can use super keyword to access the data member or field of parent class.
Example : 

`class Animal{  `

`String color="white";  `

`}  `
`class Dog extends Animal{  `

`String color="black";  `

`void printColor(){  `

`System.out.println(color);//prints color of Dog class  `

`System.out.println(super.color);//prints color of Animal class  `

`}  `

`}  `

**15. Strings**

- There are two ways to create string objects in java. One is using new operator and another one is using string literals. The objects created using new operator are stored in the heap memory and objects created using string literals are stored in string constant pool.

  String s1 = new String("abc");//Creating string object using new operator
  String s2 = "abc";//Creating string object using string literal

- Immutable objects are like constants. You can’t modify them once they are created. They are final in nature. Where as mutable objects, you can perform modifications to them.

- This is main reason why StringBuffer and StringBuilder are introduced. As objects of String class are immutable, objects of **StringBuffer and StringBuilder class are mutable**. **You can change the contents of StringBuffer and StringBuider objects at any time of execution. When you change the content, new objects are not created. Instead of that the changes are applied to existing object. Thus solving memory issues may caused by String class.**

- Any immutable object in java is thread safety. Because they are unchangeable once they are created. Any type of thread can’t change the content of immutable object. This applies to objects of String class also. **Of the StringBuffer and StringBuilder objects, only StringBuffer objects are thread safety. All necessary methods in StringBuffer class are synchronized so that only one thread can enter into it’s object at any point of time. Where as StringBuilder objects are not thread safety.**

- String, StringBuffer and StringBuilder are final classes.

- **equals() method because it compares two string objects based on their content. That provides more logical comparison of two string objects. If you use “==” operator, it checks only references of two objects are equal or not**

- 