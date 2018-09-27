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

**- Collection Framework**

1. - Difference between arraylist and linked list
2. - Difference between iterator and list iterator
3. - Difference between List and set

* The List can contain duplicate elements whereas Set includes unique items.
* The List is an ordered collection which maintains the insertion order whereas Set is an unordered collection which does not preserve the insertion order.
* The List interface contains a single legacy class which is Vector class whereas Set interface does not have any legacy class.
* The List interface can allow n number of null values whereas Set interface only allows a single null value.

4. - difference between HashSet and TreeSet?

* HashSet maintains no order whereas TreeSet maintains ascending order.
* HashSet impended by hash table whereas TreeSet implemented by a Tree structure.
* HashSet performs faster than TreeSet.
* HashSet is backed by HashMap whereas TreeSet is backed by TreeMap.

5. - difference between Set and Map?

* Set contains values only whereas Map contains key and values both.
* Set contains unique values whereas Map can contain unique Keys with duplicate values.
* Set holds a single number of null value whereas Map can include a single null key with n number of null values.

6. - difference between HashSet and HashMap?

* HashSet contains only values whereas HashMap includes the entry (key, value). HashSet can be iterated, but HashMap needs to convert into Set to be iterated.
* HashSet implements Set interface whereas HashMap implements the Map interface
* HashSet cannot have any duplicate value whereas HashMap can contain duplicate values with unique keys.
* HashSet contains the only single number of null value whereas HashMap can hold a single null key with n number of null values.

7. - difference between HashMap and TreeMap?

* HashMap maintains no order, but TreeMap maintains ascending order.
* HashMap is implemented by hash table whereas TreeMap is implemented by a Tree structure.
* HashMap can be sorted by Key or value whereas TreeMap can be sorted by Key.
* HashMap may contain a null key with multiple null values whereas TreeMap cannot hold a null key but can have multiple null values.

8. - difference between Comparable and Comparator?

1)	Comparable provides only one sort of sequence.	The Comparator provides multiple sorts of sequences.
2)	It provides one method named compareTo().	It provides one method named compare().
3)	It is found in java.lang package.	It is located in java.util package.
4)	If we implement the Comparable interface, The actual class is modified.	The actual class is not changed.

9.- How to remove duplicates from ArrayList?

There are two ways to remove duplicates from the ArrayList.

Using HashSet: By using HashSet we can remove the duplicate element from the ArrayList, but it will not then preserve the insertion order.
Using LinkedHashSet: We can also maintain the insertion order by using LinkedHashSet instead of HashSet.

The Process to remove duplicate elements from ArrayList using the LinkedHashSet:
Copy all the elements of ArrayList to LinkedHashSet.
Empty the ArrayList using clear() method, which will remove all the elements from the list.
Now copy all the elements of LinkedHashset to ArrayList.

**More questions - https://www.javatpoint.com/java-collections-interview-questions**


Android :

 - Activity Life cycle
 - Android Architecture
 - Activity
 - Fragment
 - Services
 - Intent Service
 - Async Task
 - Threads
 - Handlers
 - Broadcast receivers
 - Intent - Sticky intent, Pending intent, Implicit and explicit intent
 - Local broadcast,push notifications
 - Android architecture components - room etc..
 - Sqlite and Realm with Syntax
 - Doze mode in android
 - Serilization ?
 - Parcelable ?
 - Recycler view and list view diff ?
 - Gradle
 - RxJava
 - Retrofit
 - Butter Knife
 - Volley
 - Picasso and Glide

Questions :

1. What happens to ongoing Async task if you rotate the device ?

An AsyncTask is not tied to the life cycle of the Activity that contains it. So, for example, if you start an AsyncTask inside an Activity and the user rotates the device, the Activity will be destroyed (and a new Activity instance will be created) but the AsyncTask will not die but instead goes on living until it completes.

Then, when the AsyncTask does complete, rather than updating the UI of the new Activity, it updates the former instance of the Activity (i.e., the one in which it was created but that is not displayed anymore!). This can lead to an Exception (of the type java.lang.IllegalArgumentException: View not attached to window manager if you use, for instance, findViewById to retrieve a view inside the Activity).

There’s also the potential for this to result in a memory leak since the AsyncTask maintains a reference to the Activity, which prevents the Activity from being garbage collected as long as the AsyncTask remains alive.

How to avoid this ? **Put the AsyncTask in a Fragment.**

2. Modes - Standard, Single top etc.. diff ?
3. Product flavors
4. Android 5  vs 6 vs 7 vs 8
5. Battery Optimizations
6. Memory Leak
7. GIT, bitbucket
8. Gradle ?? - https://www.javapedia.net/Gradle-interview-questions#qanda1664

Kotlin :

 - var and val
 - data classes
 - companion
 - Singleton in Kotlin
 - Syntax of all - methods, class etc..

General :

 - MVC, MVP and MVVM
 -

Xarmarin :

- Data binding
- Observable collection

Flutter :

- Widgets
- UI 

Data Structures :

 - Linked list
 - Stack
 - Queue

Design Patterns :

 - Factory
 - Abstract factory
 - Builder
 - Prototype
 - Singleton
 - 

SQL :

- General Queries - CRUD operations