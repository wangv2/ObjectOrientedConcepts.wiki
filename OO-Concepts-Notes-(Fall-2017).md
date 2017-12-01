Welcome to the ObjectOrientedConcepts wiki!
5011 Objected-Orientated Concepts 
**to do 

9/21/17 - Week 1, Thursday 

- Linux server 
/home/st/wangv2

- Unit testing to be done in the future. 
- Expect to do lots of documentations 

** Do Lecture 0A on your own, and 0B more thoroughly independently.
** Review overview lecture slides 
** Review documentation standards. 

# Lecture 0B: Advanced C++
- Objects are instances of ATDs (ex: struct) that represent that data and its functions


## C++ Lecture
#include <iostream> 
using namespace std;     // like importing ALL of java.util

struct Rectangle {
   // things in structs are public by default 
   // while things in classes are private by default! 
   double width; 
   double length; 
}; // structs and class requires  semicolons at the end!

int main() {
   Rectangle r; 
   r.width = 5; 
   r.length = 7; 
   cout << "width: " << r.width << endl; 
   cout << "length: " <<< r.length << endl; 

   return 0;    // signifies end of program, but is technically not needed b/c 0 is returned by default. 
}



# EXAMPLE of how to make private parts of the class accessible 
class Rectangle {
   private: 
      double width; 
      double length;
   
   public: 
       // non-destructive - within the function, things will NOT be modified 
       // const means "do not change anything in this function
       // destructive - within the function, things WILL be modified 
       double getWidth() const {
          return width; 
       } 
       double getLength() const {
          return length;
       }
       void setWidth(double w) {
           width = w; 
       }
       void setLength(double l) {
          length = l; 
       } 
}; 

int main() {
   Rectangle r; 
   r.setWidth(5); 
   r.setLength(7); 
   cout << "width: " << r.getWidth() << endl; 
   cout << "length: " <<< r.getLength() << endl; 

   return 0;    
}


# specification file (Rectangle.h)
- the only file users have access to 
- when all implementation details are removed

double Rectangle::getWidth() const {
   return width; 
} 

- add "classname::" before method name 
- Need an import! ex: #include "Rectangle.h"

# constructors in C++
- default ctors are automatically created 
- recommendation to not use the default ctor
- You can overload it and create your own. Make sure to set vars to valid state (ex: no 0 in denominator for fraction) 


## Overview lecture slides
- coupling: how tightly interrelated are two or more modules (objects), degree of dependence 
- cohesion: how integral is a module's (object's) definition, singularity of purpose 
- You generally want loose coupling and high cohesion 

## LECTURE 2 
- OO = ADT + encapsulation, type extension and substitutability(polymorphism) 
- this pointer
- internal state (value of internal data members at a given point) 

- MAIN IDEAS: Abstractions, Encapsulation, information holding, and Control of state (Central class design principle)
- Abstraction
   - implementation details are abstracted away 
   - what can I do and how can I do them?
   - doesn't need to know about type stored or manipulation 
   - external forces cannot put objects into invalid state
- information hiding 
   - idealization of abstraction 
   - implementation details are hidden 
   - application programmer has no knowledge of implementation details
   - external forces cannot put objects into invalid state
   - extensible
- Violation of encapsulation
   int getHidden() // passes a copy of the value of hidden
   int& aliased()  //returns the address of hidden, and provides address to reference (not good!) 


## In class assignment to do: 
Create a list class with a fixed size 
What will the ctor look like? 
What should be private/ public?
what is accessible to the programmer?
What do you need to track of?
What functions are needed?


Interface invariants: 
// documents stable conditions for the use of class 
// only public interface, the public face of the class 
// informs application programmer of constraints 
// to promote consistent use 
// about servies supported 
// describe restricts of use of object 
// describe pre-conditions that apply to all public functions 

Implementation invariants: 
// document internal design decisions
// internal, for software maintenance
// identifies design constraints 
// for software maintenance 
// about design specifications, describe design choices 
// describe legal values of data fields 
// define relationships b/w fields 


------------------------------------------------------------------------------------------------------------------
WEEK 3 
### Program Memory
* Data segment: Run-time stack - static allocation 
   * Holds activation records associated with function calls 
   * Main() is a function 
   * Efficient but rigid! 
* Data segment: Heap - Dynamic allocation 
  * Memory for run- time allocations
  * Less efficient, more flexible 


### Heap memory: 
* Flexible memory allocation
   * size and frequency of allocation may vary from run to run (Ex: different array sizes) 
   * supports allocation dependent on environment factors
* Run-time overheat (--> performance hit) 
   * Explicit allocation 
       * may slow down if the heap is fragmented 
       * may be rejected if free blocks of heap memory too small 
   * Explicit deallocation 
      * C++ model, programmer responsible for releasing memory 
   * Implicit deallocation 


* List 
List.h (header) 
#ifndef LIST_H
#define LIST_H

const int CAPACITY = 10; 

class List {
public: 
   List(); 
   bool insert(int); 
   int getElement() const; 
private: 
   int size;     // num of elements in the list 
   int capacity; 
   int array[CAPACITY]; 
};


list.cpp (implementation) 
#include "List.h"

List::List() {
   size = 0; 
} 

bool List:: insert (int el)  {
   if (size < CAPACITY) {    // defensive // pbc: get rid of this check and have isFull function 
      array[size] = el;
      size++;
      return true;  
   }   
   return false; 
} 

int List::getElement(int index) const {
   return array[index];
}


* Pointer
   * MyType* ptr = new MyType;  // MyType object allocated 
   * delete ptr                  // MyType object deallocated 
   * ptr = 0;                    // ptr points to null and programmer must reset pointer 

#include <iostream> 
using namespace std; 

int main()  {
   int x; 
   x = 5; 
   cout << &x << endl;      // give us address of x variable 

   int * ptr = null ptr;    // adress 0 
   ptr = &x; 
   cout << ptr << endl;     // prints the same as above 

   // dynamically allocate on the heap (need the new keyword) 
   ptr = new int;   
   *ptr = x;                // deference the pointer, reassigned ptr to a new space in the heap 
   cout << ptr << endl;     // a new address 
   cout << *ptr << endl;    // prints 5 

   // deallocation with the delete keyword 
   // you only use the delete keyword after you use the new keyword 
   delete ptr; 

   // null it out 
   ptr = nullptr;    // or you can set it equal to zero 

   // dynamically allocate an array on the heap
   ptr = new int[5];    // creates 20 bytes of memory on the heap

   ptr[0] = 4;   // can use pointer to add stuff to the array 
   cout << ptr << endl;     // pointer is at the same address as one above because pointer lives on the stack 
   cout << *ptr << endl;     

}


* Destructor, and suppressing things
   Destructor is no ever explicitly called, it is used when the object goes out of scope 
public: 
   ~List(); 
private: 
   List(const List&);             // copy ctor
   List& operator= (const List&); // overload = operator 


* Types of relationships 
   * None
   * Uses-a
   * Has-a
   * Holds-a
   * Is-a
   * Is-implemented-as-a 
   * As-a


* Containment (holds-a)
   * little or no dependency 

* composition (has-a)
   * essential component -> type dependency 

* inheritance (is-a)
   * subtype alters of augments inherited behavior 

* Has-a, Holds-a


------------------------------------------------------------------------------------------------------------------
WEEK 5 - 19 October 2017
### Midterm notes
* Notes under modulus week 5
* code snippets and be asked "what is happening?"
* Why is this a violation of encapsulation? What is the cardinality and ownership?

* There is some type of code snippet, and you interpret relationship, memory, or some type of concept (info hiding, thinking of the hidden example )


------------------------------------------------------------------------------------------------------------------
WEEK 7 - 2 November 2017


### Software design lecture 
* Decisions are likely to change 
  * Meaning you will most likely have to do multiple iterations 
  * Identify hard design parts 

* Sftware design ppt, Slide 18
  * The first composed ctor is maybe a has-a
  * The second composed ctor is maybe a holds-a

* Design rules
  * keep it simple stupid
  * Design external before internal (interface before implementation) 

* Design == choice
  * PRIORITIES: efficiency, usability, maintainability, security
  * Usability - Costco layout as a treasure map
  * Maintainability - is it going to change a lot? or is it going to be stable?
      * Maintainability is huge!
      * Things are likely to change!


### Inheritance lecture
* Type extension ("pure"), code reuse ("impure")

* A lot times, you will not be starting from scratch. Mostly likely you will be working with legacy code and things will not be written well/backwards (with no standards) 

* What is defined in the parent SHOULD be less than or equal to what is defined in the child - for good practice

* If the child cannot stand in for the parent, then you should question the use of inheritance, or not have a relationship between them at all

* Type Entension
  * Pure form of inheritance
  * IS-A relationship
  * Parent type not compromised 
  * Child class retains all properties of parent class
  * Child class adds attributes and/or methods

* Code Reuse
  * Impure from of inheritance 
  * Does not completely support IS-A relationship
  * Child class inherits all from parent class BUT
    * redefines or limits properties
    * overrides or redefines inherited behavior
    * suppresses all or part of parent interface 

* Subclass vs. subtype
  * A uses a subclass of B asserts that A if formed using inheritance
  * A is a subtype of B asserts that A preserves all functionality of B

## Applications of inheritance (The good and the bad) 
* Specialization: Ducks that have different quacks
* Specification: Priority Queue and queue 
* Construction: child makes use of parent behavior but is not a subtype of parent - bad practice! 
  * Just because two classes need to do the same things, doesn't mean that one should be inherited 
* Generalization: Child provides more functionality, but does not override - bad practice!  
* Extension: Child provides more functionality, but does change inherited behavior 
* Limitation: Child restricts some parts of the parent - bad practice! 
* Variance: A knight can be a ninja and a ninja can be a knight - bad practice! 
  * The idea of parent and child is irrelevant 
* Combination: Multiple inheritance 


------------------------------------------------------------------------------------------------------------------
WEEK 8
9 November 2017

* In inheritance: children can stand in for the parent 

* Virtual 
  * functions that is going to be implemented in the child class 
  * pure virtual function 
  * virtual void fun() = 0; <-- the zero means that it is a pure abstract function and implementation is not happening in parent, but in child
  * Base abstract class is abstract, and it's methods can only be called through it's child that implements the bases' virtual functions
  * An abstract class is true when it has a least one virtual function whether it is private or public

* Specification 
  * no implementation to implementation 
  * abstract virtualization 
* Specialization 
  * implementation to implementation 
* Generalization 
  * 
* Extension 
  * 

* Polymorphism
  * You can do polymorphism when the child can stand in for the parent

------------------------------------------------------------------------------------------------------------------
WEEK 9
16 November 2017
JAVA - LAND!

* In java, everything is DYNAMIC by default (no option for static binding) 
* If you have at least one abstract function in Java, then it is an abstract class
* You cannot make an instance of a class that is abstract
* "final" means it cannot be overridden - this will cause an error 
  * final void fun() { S.O.P("base is called"); }
*  You either in "abstract" or you need implementation 
* "Interface" keyword used to create an interface (headers only, no implementation)
  * versus is C++, you just create a class and set all function headers to = 0; 
  * "I implement... "
* "Abstract" classes means that there is at least one class that does not have implementation
  * "I extend... "
* "super" is a keyword that means you are calling the parent
  * can be used to call the constructor
  * as the object that is calling a function 
* "virtual" + pointer = dynamic binding 

------------------------------------------------------------------------------------------------------------------
WEEK 10!!
30 November 2017
* implements Comparable - Java 
  * You'll need to implement compareTo
* Object is the superclass of all objects in Java 
  * It is the root of the class hierarchy
  * some of it's methods can be overridden: equals(Object obj), hashCode, toString  
* Overriding equals in a class hierarchy 
  * 
* Testing - Unit testing 
  * If it isn't there already then go to... properties > java build path > import the junit 4 library 
  * Junit functions: assertSame, assertEquals, assertTrue, assertFalse
  * try and catch to catch exceptions 
  * fail() automatically fails a test 
*
*
*



