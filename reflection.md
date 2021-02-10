## Different ways to get the class class object?
```java
//There are three ways to get the class object
//1- using class name
 Class c1 = TestingReflection.class;
//2 - using object
 Class c2 = (new TestingReflection()).getClass();
//3 -  from the string
 Class c3 = Class.forName("org.data.structure.TestingReflection");
```

## What is class class object?

Class class is a special class in java. There is no constructor in this class and it's being created by JVM when we load the class in JVM. so when class loader load the class, JVM creates the class class object for the respective class and you can access it using class name.
