
## Chapter 1

### Creating and destroying Objects

* Static factor methods instead of constructors :

  Pros :
    - Can return object of sub type and you cannot return object of sub type from the constructor(tested)
    - Can cache object and returns the same, does not need to create a new object each time.
    - you can give meaning full name

Pros :
    - Can return object of sub type and you cannot return object of sub type from the constructor(tested)
    - Can cache object and returns the same, does not need to create a new object each time.
    - you can give meaning full name
 Cons : 
    - can not subclass class with only static methods and private constructor
    - static methods do not stand out as constructors  

  
* Builder Pattern 
   Pros: We use it when the number of parameters are more and cannot be handle using the constructor.

* Sigleton 
* Private Constructor
* Unnecessary Objects
* Avoid finalizers
