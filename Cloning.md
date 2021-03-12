### How to clone object in java?




* **Serialization**

* **Clone Method**

  > issues with the inheritance : We don’t have any control over object construction because Object.clone() doesn’t invoke any constructor.
If we are writing a clone method in a child class, e.g. Person, then all of its superclasses should define the clone() method in them or inherit it from another parent class. Otherwise, the super.clone() chain will fail.

  > final variable :  We can not manipulate final fields in Object.clone() because final fields can only be changed through constructors. 

  > throws checked exception : clone method returns the checked exception that you need to handle explictly.

  > you don't have to cast from Object class to required class : This is self explanatory.

* **Copy constructor**

* **Reflection**

  

* copy constructor



### why clone for arrays are preferable?

### cloning and generics

