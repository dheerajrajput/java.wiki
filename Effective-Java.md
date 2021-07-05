
## Chapter 1

### Creating and destroying Objects

* Static factory methods instead of constructors :

  Pros and cons:
    - Can return object of sub type and you cannot return object of sub type from the constructor(tested)
    - Can cache object and returns the same, does not need to create a new object each time.
    - you can give meaning full name
    - can not subclass class with only static methods and private constructor
    - static methods do not stand out as constructors  

  
* Builder Pattern 

   Pros: We use it when the number of parameters are more and cannot be handle using the constructor.

* Sigleton  : Use ENUM to create singleton, provides in-build protection against the seriliazation, new constructor, inheritance and reflection 

* Private Constructor
* Unnecessary Objects
* Avoid finalizers
