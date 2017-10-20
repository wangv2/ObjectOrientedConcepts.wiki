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


---------------------------------------------------------------------------------------------------------------------------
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






