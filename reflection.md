## Different ways to get the class class object?
```java
//There are three ways to get the class object
//1- use class name
 Class c1 = TestingReflection.class;
//2 - using object
 Class c2 = (new TestingReflection()).getClass();
//3 -  from the string
 Class c3 = Class.forName("org.data.structure.TestingReflection");
```

## What is class class object?