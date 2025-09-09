# Chapter 9.5 Access objects via Reference variables
An object's data and methods can be accessed through the dot (.) operator via the object's reference variable. 

* Newly created objects are allocated in the memory.  They can be accessed via reference variables. 
* Objects are accessed via the object's reference variables which contain references to the objects.  

*** 
     ClassName objectRefVar;

*** 


A class is essentially a programmer-defined type.
A class is a reference type, which means that a variable of the class type can reference an instance of the class.

*** 
     1.      Circle myCircle;  // the variable myCircle can reference a Circle object.
     2.      myCircle = new Circle(); // creates an object and assigns its reference to myCircle

     ClassName objectRefVar = newClassName(); // Syntax to combine declaration of an object variable, the creation of an object, and the assignment of an object 

     Circle myCircle = new Circle(); // combines 1 & 2 into one statement

*** 

# Static vs. Instance
Example from video

*** 
    public class Circle2 {
       double radius;  // every object gets its own copy of radius
       static int numberOfObjects = 0;  // numberOfObjects is shared amongst all of the objects of the class - only one copy of it          
                                      // regardless of whether there is 0 or multiple objects of class Circle2
                                      // e.g., a static variable to count the number of objects

     }
*** 
